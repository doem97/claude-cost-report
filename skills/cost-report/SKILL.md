---
name: cost-report
description: "Analyze Claude Code token usage for the last 30 days and open an HTML cost report. Invoke when user runs /cost-report."
---

# Claude Code Cost Report

Generate and open a token usage cost report for the last 30 days.

## Execution Rules

1. Write the Python script below (everything inside `<SCRIPT>`) **verbatim** to `/tmp/claude-cost-report.py`
2. Run: `python3 /tmp/claude-cost-report.py`
3. If it errors, you may make **environment-adaptation fixes only** (Python version compat, path separators, missing stdlib fallbacks). Do NOT change: pricing values, report sections, or output path.
4. Detect OS with `uname -s`: Darwin → `open ~/.claude/cost-report.html`, Linux → `xdg-open ~/.claude/cost-report.html`
5. Reply with one line only: total cost + cache savings. No other commentary.

<SCRIPT>
import json, os, glob, html as html_mod, sys
from datetime import datetime, timezone, timedelta
from collections import defaultdict

cutoff = datetime.now(timezone.utc) - timedelta(days=30)
TODAY = datetime.now().strftime('%Y-%m-%d')
HOME = os.path.expanduser('~')

PRICING = {
    'claude-opus-4-6':           {'input': 15,   'cache_create': 18.75, 'cache_read': 1.50, 'output': 75},
    'claude-sonnet-4-6':         {'input': 3,    'cache_create': 3.75,  'cache_read': 0.30, 'output': 15},
    'claude-haiku-4-5-20251001': {'input': 0.8,  'cache_create': 1.0,   'cache_read': 0.08, 'output': 4},
}
DEFAULT_P = PRICING['claude-sonnet-4-6']

MODEL_LABEL = {
    'claude-opus-4-6': 'Opus 4.6',
    'claude-sonnet-4-6': 'Sonnet 4.6',
    'claude-haiku-4-5-20251001': 'Haiku 4.5',
}
MODEL_COLOR = {
    'claude-opus-4-6': '#7c3aed',
    'claude-sonnet-4-6': '#2563eb',
    'claude-haiku-4-5-20251001': '#059669',
}

def pricing(model):
    for k, v in PRICING.items():
        if k in (model or ''):
            return v
    return DEFAULT_P

def cost(usage, model):
    p = pricing(model); M = 1_000_000
    return (usage.get('input_tokens', 0) * p['input']
          + usage.get('cache_creation_input_tokens', 0) * p['cache_create']
          + usage.get('cache_read_input_tokens', 0) * p['cache_read']
          + usage.get('output_tokens', 0) * p['output']) / M

def cost_nocache(usage, model):
    p = pricing(model); M = 1_000_000
    return ((usage.get('input_tokens', 0) + usage.get('cache_read_input_tokens', 0)) * p['input']
           + usage.get('cache_creation_input_tokens', 0) * p['cache_create']
           + usage.get('output_tokens', 0) * p['output']) / M

# ── Load session meta ────────────────────────────────────────────────────────
session_meta = {}
for f in glob.glob(os.path.join(HOME, '.claude/usage-data/session-meta/*.json')):
    try:
        d = json.load(open(f, encoding='utf-8'))
        sid = d.get('session_id')
        if sid:
            session_meta[sid] = d
    except Exception:
        pass

# ── Parse JSONL files ────────────────────────────────────────────────────────
sessions = defaultdict(lambda: {
    'cost': 0, 'nocache_cost': 0,
    'input': 0, 'cache_create': 0, 'cache_read': 0, 'output': 0,
    'models': defaultdict(int), 'calls': 0,
    'project_dir': '', 'first_ts': None,
    'full_first_prompt': '',   # full text of first user message
})
model_totals = defaultdict(lambda: {
    'input': 0, 'cache_create': 0, 'cache_read': 0, 'output': 0,
    'cost': 0, 'nocache_cost': 0, 'calls': 0,
})

jsonl_files = glob.glob(os.path.join(HOME, '.claude/projects/**/*.jsonl'), recursive=True)

for fpath in jsonl_files:
    parts = fpath.replace('\\', '/').split('/')
    try:
        ci = parts.index('.claude')
        project_dir = parts[ci + 2]
    except (ValueError, IndexError):
        project_dir = ''

    # Two-pass: collect assistant usage + first user message per session
    file_sessions_first_user = {}   # sid -> full content text
    file_sessions_first_ts   = {}   # sid -> ts of first user msg

    try:
        lines = open(fpath, encoding='utf-8', errors='ignore').readlines()
    except Exception:
        continue

    for line in lines:
        line = line.strip()
        if not line:
            continue
        try:
            d = json.loads(line)
        except Exception:
            continue

        ts_str = d.get('timestamp', '')
        try:
            ts = datetime.fromisoformat(ts_str.replace('Z', '+00:00'))
        except Exception:
            continue
        if ts < cutoff:
            continue

        sid = d.get('sessionId', '')
        dtype = d.get('type', '')

        # Capture first user message (full prompt)
        if dtype == 'user' and sid:
            if sid not in file_sessions_first_ts or ts < file_sessions_first_ts[sid]:
                msg = d.get('message', {})
                content = msg.get('content', '')
                if isinstance(content, list):
                    # content blocks
                    parts_text = []
                    for blk in content:
                        if isinstance(blk, dict) and blk.get('type') == 'text':
                            parts_text.append(blk.get('text', ''))
                    content = '\n'.join(parts_text)
                if isinstance(content, str) and content.strip():
                    file_sessions_first_ts[sid] = ts
                    file_sessions_first_user[sid] = content.strip()

        # Collect assistant usage
        if dtype != 'assistant':
            continue
        msg = d.get('message', {})
        usage = msg.get('usage')
        if not usage:
            continue

        model = msg.get('model', '')
        s = sessions[sid]
        s['cost']         += cost(usage, model)
        s['nocache_cost'] += cost_nocache(usage, model)
        s['input']        += usage.get('input_tokens', 0)
        s['cache_create'] += usage.get('cache_creation_input_tokens', 0)
        s['cache_read']   += usage.get('cache_read_input_tokens', 0)
        s['output']       += usage.get('output_tokens', 0)
        s['models'][model] += 1
        s['calls']        += 1
        if not s['project_dir']:
            s['project_dir'] = project_dir
        if s['first_ts'] is None or ts < s['first_ts']:
            s['first_ts'] = ts

        mt = model_totals[model or 'unknown']
        mt['input']        += usage.get('input_tokens', 0)
        mt['cache_create'] += usage.get('cache_creation_input_tokens', 0)
        mt['cache_read']   += usage.get('cache_read_input_tokens', 0)
        mt['output']       += usage.get('output_tokens', 0)
        mt['cost']         += cost(usage, model)
        mt['nocache_cost'] += cost_nocache(usage, model)
        mt['calls']        += 1

    # Merge first-user prompts
    for sid, txt in file_sessions_first_user.items():
        if sid in sessions and not sessions[sid]['full_first_prompt']:
            sessions[sid]['full_first_prompt'] = txt

# ── Enrich sessions ──────────────────────────────────────────────────────────
for sid, s in sessions.items():
    meta = session_meta.get(sid, {})
    s['duration_minutes'] = meta.get('duration_minutes', 0)
    proj = meta.get('project_path', '')
    s['project_path'] = proj if proj else s['project_dir']
    s['dominant_model'] = max(s['models'], key=lambda m: s['models'][m]) if s['models'] else ''
    # fallback: use meta first_prompt if JSONL one is empty
    if not s['full_first_prompt']:
        s['full_first_prompt'] = meta.get('first_prompt', '')

# ── Aggregates ───────────────────────────────────────────────────────────────
total_cost    = sum(s['cost'] for s in sessions.values())
total_nocache = sum(s['nocache_cost'] for s in sessions.values())
total_savings = total_nocache - total_cost
total_calls   = sum(s['calls'] for s in sessions.values())
top_model     = max(model_totals, key=lambda m: model_totals[m]['cost']) if model_totals else ''

top_sessions  = sorted(sessions.items(), key=lambda x: x[1]['cost'], reverse=True)[:10]
anomalies     = sorted(
    [(sid, s) for sid, s in sessions.items() if s['output'] > 500_000],
    key=lambda x: x[1]['output'], reverse=True
)

projects = defaultdict(lambda: {'cost': 0, 'calls': 0, 'sessions': 0})
for sid, s in sessions.items():
    p = s['project_path'] or s['project_dir'] or 'unknown'
    projects[p]['cost']     += s['cost']
    projects[p]['calls']    += s['calls']
    projects[p]['sessions'] += 1
top_projects  = sorted(projects.items(), key=lambda x: x[1]['cost'], reverse=True)[:10]
max_proj_cost = top_projects[0][1]['cost'] if top_projects else 1

# ── Helpers ───────────────────────────────────────────────────────────────────
def fmt_tok(n):
    if n >= 1e9: return f'{n/1e9:.2f}B'
    if n >= 1e6: return f'{n/1e6:.2f}M'
    if n >= 1e3: return f'{n/1e3:.1f}K'
    return str(n)

def fmt_dur(mins):
    if not mins: return '—'
    if mins >= 60: return f'{mins//60}h {mins%60}m'
    return f'{mins}m'

def short_path(p, n=45):
    if not p: return '—'
    if len(p) <= n: return p
    segs = p.split('/')
    if len(segs) > 4:
        return segs[0] + '/' + segs[1] + '/…/' + '/'.join(segs[-2:])
    return '…' + p[-(n-1):]

def badge(model):
    label = MODEL_LABEL.get(model, model[:12] if model else 'unknown')
    color = MODEL_COLOR.get(model, '#64748b')
    for k in MODEL_COLOR:
        if k in (model or ''):
            color = MODEL_COLOR[k]
            label = MODEL_LABEL.get(k, label)
            break
    return (f'<span style="background:{color};color:#fff;padding:2px 8px;'
            f'border-radius:99px;font-size:11px;font-weight:600">'
            f'{html_mod.escape(label)}</span>')

# modal id counter
_mid = [0]
def next_mid():
    _mid[0] += 1
    return f'm{_mid[0]}'

def prompt_cell(full_text, preview_len=55):
    preview = (full_text or '')[:preview_len]
    if not full_text:
        return '<td class="prompt-cell">—</td>'
    mid = next_mid()
    escaped_full = html_mod.escape(full_text)
    escaped_prev = html_mod.escape(preview) + ('…' if len(full_text) > preview_len else '')
    return (f'<td class="prompt-cell">'
            f'<span class="prompt-link" onclick="showModal(\'{mid}\')">{escaped_prev}</span>'
            f'<div id="{mid}" class="modal-data" style="display:none">{escaped_full}</div>'
            f'</td>')

# ── Suggestions ───────────────────────────────────────────────────────────────
suggestions = []
if top_projects:
    p0, pd0 = top_projects[0]
    pct = pd0['cost'] / total_cost * 100 if total_cost else 0
    suggestions.append(
        f'<strong>{html_mod.escape(short_path(p0))}</strong> 占总费用 <strong>{pct:.0f}%'
        f'（${pd0["cost"]:.2f}）</strong>，建议审查是否存在过度的 agent 循环调用或大上下文操作。'
    )
opus_sessions = [(sid, s) for sid, s in sessions.items() if 'claude-opus-4-6' in s['dominant_model']]
if opus_sessions:
    opus_cost = sum(s['cost'] for _, s in opus_sessions)
    save_est  = opus_cost * (1 - PRICING['claude-sonnet-4-6']['input'] / PRICING['claude-opus-4-6']['input'])
    suggestions.append(
        f'{len(opus_sessions)} 个 session 主要使用 Opus 4.6，总花费 ${opus_cost:.2f}。'
        f'部分任务改用 Sonnet 4.6 可估计节省 <strong>${save_est:.2f}</strong>（约 1/5 价格）。'
    )
cache_pct = total_savings / total_nocache * 100 if total_nocache else 0
suggestions.append(
    f'Prompt Cache 已节省 <strong>${total_savings:.2f}</strong>（{cache_pct:.0f}% 折扣）。'
    f'保持长上下文复用；短小独立任务可新建 session 避免缓存污染。'
)
if anomalies:
    suggestions.append(
        f'⚠️ 检测到 {len(anomalies)} 个异常 session（output&gt;500K tokens），请检查是否有失控的递归或无限循环。'
    )

# ── HTML Rows ─────────────────────────────────────────────────────────────────
rows_sessions = ''
for i, (sid, s) in enumerate(top_sessions):
    proj = html_mod.escape(short_path(s['project_path'], 48))
    rows_sessions += (
        f'<tr>'
        f'<td class="rank">#{i+1}</td>'
        f'<td class="cost-cell">${s["cost"]:.4f}</td>'
        f'<td>{badge(s["dominant_model"])}</td>'
        f'<td>{fmt_dur(s["duration_minutes"])}</td>'
        f'<td class="tok">{fmt_tok(s["cache_read"])}</td>'
        f'<td class="path-cell" title="{html_mod.escape(s["project_path"])}">{proj}</td>'
        + prompt_cell(s['full_first_prompt'])
        + '</tr>\n'
    )

rows_projects = ''
for path, pd in top_projects:
    pct = pd['cost'] / total_cost * 100 if total_cost else 0
    bar_w = pd['cost'] / max_proj_cost * 100
    rows_projects += (
        f'<tr>'
        f'<td class="path-cell" title="{html_mod.escape(path)}">{html_mod.escape(short_path(path, 42))}</td>'
        f'<td class="cost-cell">${pd["cost"]:.4f}</td>'
        f'<td class="pct-cell">{pct:.1f}%</td>'
        f'<td class="bar-cell"><div class="bar-wrap"><div class="bar-fill" style="width:{bar_w:.1f}%"></div></div></td>'
        f'<td class="muted">{pd["sessions"]}s / {fmt_tok(pd["calls"])} calls</td>'
        f'</tr>\n'
    )

rows_models = ''
for model, mt in sorted(model_totals.items(), key=lambda x: x[1]['cost'], reverse=True):
    if model == '<synthetic>':
        continue
    rows_models += (
        f'<tr>'
        f'<td>{badge(model)}</td>'
        f'<td class="tok">{fmt_tok(mt["input"])}</td>'
        f'<td class="tok">{fmt_tok(mt["cache_create"])}</td>'
        f'<td class="tok">{fmt_tok(mt["cache_read"])}</td>'
        f'<td class="tok">{fmt_tok(mt["output"])}</td>'
        f'<td class="cost-cell">${mt["cost"]:.4f}</td>'
        f'<td class="save-cell">${mt["nocache_cost"]-mt["cost"]:.4f}</td>'
        f'</tr>\n'
    )

rows_anomalies = ''
if anomalies:
    for sid, s in anomalies[:8]:
        proj = html_mod.escape(short_path(s['project_path'], 45))
        rows_anomalies += (
            f'<tr>'
            f'<td class="path-cell">{proj}</td>'
            f'<td>{badge(s["dominant_model"])}</td>'
            f'<td class="cost-cell">${s["cost"]:.4f}</td>'
            f'<td class="tok anomaly">{fmt_tok(s["output"])} ⚠️</td>'
            f'<td class="muted">{s["calls"]} calls</td>'
            + prompt_cell(s['full_first_prompt'])
            + '</tr>\n'
        )
else:
    rows_anomalies = '<tr><td colspan="6" style="text-align:center;color:#64748b;padding:20px">无异常 session ✓</td></tr>'

suggestion_items = ''.join(f'<li>{s}</li>' for s in suggestions)
top_model_label  = MODEL_LABEL.get(top_model, top_model[:16]) if top_model else '—'
top_model_share  = model_totals[top_model]['cost'] / total_cost * 100 if top_model and total_cost else 0

# ── Full HTML ─────────────────────────────────────────────────────────────────
PAGE = f'''<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Claude Code 费用报告 · {TODAY}</title>
<style>
:root{{
  --bg:#0f172a;--surface:#1e293b;--surface2:#273349;
  --border:#334155;--text:#e2e8f0;--muted:#94a3b8;
  --accent:#7c3aed;--green:#10b981;--amber:#f59e0b;--red:#ef4444;--blue:#3b82f6;
}}
*{{box-sizing:border-box;margin:0;padding:0}}
body{{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;background:var(--bg);color:var(--text);padding:24px 16px 64px;}}
h1{{font-size:1.5rem;font-weight:700;margin-bottom:4px}}
.subtitle{{color:var(--muted);font-size:.875rem;margin-bottom:28px}}
.section{{margin-bottom:32px}}
.section-title{{font-size:1rem;font-weight:700;margin-bottom:12px;display:flex;align-items:center;gap:8px}}
.section-title::before{{content:"";display:inline-block;width:3px;height:18px;background:var(--accent);border-radius:2px}}
.cards{{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:14px}}
.card{{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:18px 20px}}
.card.hl{{border-color:var(--accent)}}.card.gn{{border-color:var(--green)}}
.card-label{{font-size:.72rem;font-weight:600;text-transform:uppercase;letter-spacing:.05em;color:var(--muted);margin-bottom:6px}}
.card-value{{font-size:1.7rem;font-weight:800;line-height:1}}
.card-sub{{font-size:.78rem;color:var(--muted);margin-top:6px}}
.v-cost{{color:var(--amber)}}.v-calls{{color:var(--blue)}}.v-model{{color:var(--accent)}}.v-save{{color:var(--green)}}
.table-wrap{{overflow-x:auto;border-radius:12px;border:1px solid var(--border)}}
table{{width:100%;border-collapse:collapse;font-size:.83rem}}
thead th{{background:var(--surface2);color:var(--muted);font-weight:600;font-size:.72rem;text-transform:uppercase;letter-spacing:.04em;padding:10px 12px;text-align:left;white-space:nowrap}}
tbody tr{{border-top:1px solid var(--border);transition:background .15s}}
tbody tr:hover{{background:var(--surface2)}}
td{{padding:9px 12px;vertical-align:middle}}
.rank{{color:var(--muted);font-weight:700;font-size:.75rem}}
.cost-cell{{font-weight:700;color:var(--amber);font-variant-numeric:tabular-nums}}
.save-cell{{color:var(--green);font-variant-numeric:tabular-nums}}
.tok{{color:var(--muted);font-variant-numeric:tabular-nums;font-size:.8rem}}
.muted{{color:var(--muted);font-size:.8rem}}
.path-cell{{font-family:"SF Mono","Fira Code",monospace;font-size:.75rem;color:var(--muted);max-width:260px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}}
.pct-cell{{color:var(--muted);font-size:.78rem}}
.bar-cell{{width:160px;min-width:100px}}
.bar-wrap{{background:var(--border);border-radius:99px;height:6px;width:100%}}
.bar-fill{{background:linear-gradient(90deg,var(--accent),var(--blue));border-radius:99px;height:6px}}
.anomaly{{color:var(--red)!important;font-weight:700}}
.prompt-cell{{max-width:220px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}}
.prompt-link{{color:var(--blue);cursor:pointer;font-size:.8rem;text-decoration:underline dotted;text-underline-offset:3px}}
.prompt-link:hover{{color:#93c5fd}}
.suggestions{{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:18px 22px}}
.suggestions ul{{list-style:none;display:flex;flex-direction:column;gap:10px}}
.suggestions li{{padding-left:22px;position:relative;font-size:.875rem;line-height:1.6}}
.suggestions li::before{{content:"→";position:absolute;left:0;color:var(--accent);font-weight:700}}
footer{{margin-top:40px;text-align:center;color:var(--muted);font-size:.75rem;line-height:1.9}}
/* Modal */
.overlay{{display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:100;align-items:center;justify-content:center}}
.overlay.active{{display:flex}}
.modal{{background:var(--surface);border:1px solid var(--border);border-radius:14px;width:min(720px,90vw);max-height:80vh;display:flex;flex-direction:column}}
.modal-header{{display:flex;justify-content:space-between;align-items:center;padding:16px 20px;border-bottom:1px solid var(--border)}}
.modal-title{{font-weight:700;font-size:.95rem}}
.modal-close{{background:none;border:none;color:var(--muted);font-size:1.3rem;cursor:pointer;line-height:1;padding:2px 6px;border-radius:6px}}
.modal-close:hover{{background:var(--surface2);color:var(--text)}}
.modal-body{{padding:20px;overflow-y:auto;font-size:.875rem;line-height:1.75;white-space:pre-wrap;word-break:break-word;color:var(--text);flex:1}}
@media(max-width:600px){{.cards{{grid-template-columns:1fr 1fr}}.card-value{{font-size:1.3rem}}}}
</style>
</head>
<body>

<h1>Claude Code 费用报告</h1>
<p class="subtitle">最近 30 天 · 生成于 {TODAY} · 数据来源：~/.claude/projects &amp; ~/.claude/usage-data</p>

<div class="section">
  <div class="section-title">总览</div>
  <div class="cards">
    <div class="card hl">
      <div class="card-label">总费用估算</div>
      <div class="card-value v-cost">${total_cost:,.2f}</div>
      <div class="card-sub">过去 30 天 API 调用</div>
    </div>
    <div class="card">
      <div class="card-label">总 API 调用次数</div>
      <div class="card-value v-calls">{fmt_tok(total_calls)}</div>
      <div class="card-sub">跨 {len(sessions)} 个 session</div>
    </div>
    <div class="card">
      <div class="card-label">最贵模型</div>
      <div class="card-value v-model" style="font-size:1.1rem;padding-top:6px">{html_mod.escape(top_model_label)}</div>
      <div class="card-sub">${model_totals[top_model]["cost"]:.2f} · 占总费用 {top_model_share:.0f}%</div>
    </div>
    <div class="card gn">
      <div class="card-label">Cache 节省金额</div>
      <div class="card-value v-save">${total_savings:,.2f}</div>
      <div class="card-sub">对比不用 Cache 节省 {cache_pct:.0f}%</div>
    </div>
  </div>
</div>

<div class="section">
  <div class="section-title">Top 10 Sessions（按费用）</div>
  <div class="table-wrap">
    <table>
      <thead><tr><th>#</th><th>费用</th><th>主要模型</th><th>时长</th><th>Cache Read</th><th>项目路径</th><th>首条提示（点击查看完整）</th></tr></thead>
      <tbody>{rows_sessions}</tbody>
    </table>
  </div>
</div>

<div class="section">
  <div class="section-title">Top 10 项目（按总费用）</div>
  <div class="table-wrap">
    <table>
      <thead><tr><th>项目路径</th><th>费用</th><th>占比</th><th style="min-width:160px">费用分布</th><th>Sessions / Calls</th></tr></thead>
      <tbody>{rows_projects}</tbody>
    </table>
  </div>
</div>

<div class="section">
  <div class="section-title">按模型分解</div>
  <div class="table-wrap">
    <table>
      <thead><tr><th>模型</th><th>Input Tokens</th><th>Cache Create</th><th>Cache Read</th><th>Output Tokens</th><th>费用</th><th>Cache 节省</th></tr></thead>
      <tbody>{rows_models}</tbody>
    </table>
  </div>
</div>

<div class="section">
  <div class="section-title">异常检测（Output &gt; 500K tokens）</div>
  <div class="table-wrap">
    <table>
      <thead><tr><th>项目路径</th><th>模型</th><th>费用</th><th>Output Tokens</th><th>调用次数</th><th>首条提示（点击查看完整）</th></tr></thead>
      <tbody>{rows_anomalies}</tbody>
    </table>
  </div>
</div>

<div class="section">
  <div class="section-title">节省建议</div>
  <div class="suggestions"><ul>{suggestion_items}</ul></div>
</div>

<footer>
  ⚠️ 此为按量计费估算，基于公开 API 定价。<strong>订阅制用户（Pro/Max/Team）实际账单为固定月费</strong>，本报告仅供了解相对使用量参考。<br>
  定价参考（每百万 tokens）：Opus 4.6 $15/$18.75/$1.5/$75 · Sonnet 4.6 $3/$3.75/$0.3/$15 · Haiku 4.5 $0.8/$1/$0.08/$4
  <br>（input / cache_create / cache_read / output）
</footer>

<!-- Modal overlay -->
<div class="overlay" id="overlay" onclick="if(event.target===this)closeModal()">
  <div class="modal">
    <div class="modal-header">
      <span class="modal-title">完整提示内容</span>
      <button class="modal-close" onclick="closeModal()">✕</button>
    </div>
    <div class="modal-body" id="modal-body"></div>
  </div>
</div>

<script>
function showModal(id) {{
  var data = document.getElementById(id);
  if (!data) return;
  document.getElementById('modal-body').textContent = data.textContent;
  document.getElementById('overlay').classList.add('active');
}}
function closeModal() {{
  document.getElementById('overlay').classList.remove('active');
}}
document.addEventListener('keydown', function(e) {{
  if (e.key === 'Escape') closeModal();
}});
</script>

</body>
</html>'''

out = os.path.join(HOME, '.claude/cost-report.html')
with open(out, 'w', encoding='utf-8') as f:
    f.write(PAGE)

print(f"DONE|{total_cost:.2f}|{total_savings:.2f}|{cache_pct:.0f}")
</SCRIPT>
