<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>打楽器作品データベース</title>
  <style>
    :root {
      --bg:#f5f7fb;
      --card:#fff;
      --text:#111827;
      --muted:#6b7280;
      --accent:#1d4ed8;
      --accent-soft:#eff6ff;
      --border:#e5e7eb;
    }
    * { box-sizing: border-box; }
    body { margin:0; font-family: system-ui, -apple-system, sans-serif; background:var(--bg); color:var(--text); }
    header { background:#fff; border-bottom:1px solid var(--border); padding:14px 16px; position:sticky; top:0; z-index:10; }
    .wrap { max-width:960px; margin:0 auto; }
    h1 { margin:0 0 10px; font-size:1.18rem; }

    .controls { display:grid; grid-template-columns:1fr; gap:8px; }
    @media (min-width:640px) {
      .controls { grid-template-columns: 2fr 1fr 1fr 1fr; }
    }
    .sub-controls { display:flex; gap:8px; margin-top:8px; flex-wrap:wrap; align-items:center; }
    .sub-controls select { width:auto; min-width:170px; padding:7px 10px; font-size:0.86rem; }

    input, select {
      width:100%; padding:10px 12px; border:1px solid var(--border);
      border-radius:10px; font-size:0.96rem; background:#fff; color:var(--text);
    }

    .tags-bar { display:flex; align-items:center; justify-content:space-between; gap:8px; margin-top:10px; flex-wrap:wrap; }
    .tags-label { font-size:0.78rem; color:var(--muted); font-weight:600; }
    .tags-actions { display:flex; gap:6px; }
    .mini-btn {
      border:1px solid var(--border); background:#f9fafb; color:#374151;
      border-radius:8px; padding:4px 9px; font-size:0.76rem; cursor:pointer;
    }
    .tags {
      display:flex; gap:6px; margin-top:6px;
      overflow-x:auto; padding-bottom:4px; -webkit-overflow-scrolling:touch;
    }
    .tags.expanded { flex-wrap:wrap; overflow-x:visible; }
    .tag-btn {
      flex:0 0 auto;
      border:1px solid var(--border); background:#fff; color:#374151;
      border-radius:999px; padding:6px 11px; font-size:0.8rem; cursor:pointer;
      display:inline-flex; align-items:center; gap:5px; transition:.15s;
    }
    .tag-btn .cnt { color:var(--muted); font-size:0.74rem; }
    .tag-btn.active {
      background:var(--accent); color:#fff; border-color:var(--accent); font-weight:600;
    }
    .tag-btn.active .cnt { color:#dbeafe; }

    main { padding:16px; }
    .meta { color:var(--muted); font-size:0.88rem; margin-bottom:12px; display:flex; justify-content:space-between; flex-wrap:wrap; gap:8px; }
    .debug { background:#fffbeb; border:1px solid #fcd34d; color:#78350f; border-radius:8px; padding:10px 12px; font-size:0.82rem; margin-bottom:12px; word-break:break-all; }
    .list { display:grid; gap:10px; }
    .card { background:var(--card); border:1px solid var(--border); border-radius:12px; padding:14px; cursor:pointer; }
    .card:hover { border-color:#bfdbfe; }
    .card-title { font-weight:700; font-size:1rem; line-height:1.4; }
    .card-sub { color:var(--muted); font-size:0.86rem; margin-top:4px; }
    .pills { display:flex; flex-wrap:wrap; gap:6px; margin-top:8px; }
    .pill { background:var(--accent-soft); color:#1e40af; border-radius:6px; padding:3px 8px; font-size:0.76rem; }
    .pill.size { background:#f3f4f6; color:#374151; font-weight:600; }

    .more-wrap { text-align:center; margin:18px 0 28px; }
    .more-btn {
      border:1px solid var(--accent); background:#fff; color:var(--accent);
      border-radius:10px; padding:10px 22px; font-size:0.92rem; font-weight:600; cursor:pointer;
    }
    .more-btn:hover { background:var(--accent-soft); }

    dialog { border:none; border-radius:14px; max-width:640px; width:calc(100% - 24px); padding:18px; box-shadow:0 20px 40px rgba(0,0,0,.22); }
    dialog::backdrop { background:rgba(0,0,0,.45); }
    .close-btn { float:right; border:1px solid var(--border); background:#fff; border-radius:8px; padding:6px 10px; cursor:pointer; }
    dl { margin:12px 0 0; }
    dt { font-size:0.78rem; color:var(--muted); margin-top:10px; }
    dd { margin:2px 0 0; white-space:pre-wrap; word-break:break-word; }
    .composer-box {
      margin-top:16px; padding-top:12px; border-top:1px solid var(--border);
    }
    .composer-box h3 { margin:0 0 6px; font-size:0.95rem; color:#1e3a8a; }
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <h1>打楽器作品データベース</h1>
      <div class="controls">
        <input id="q" type="search" placeholder="作品名・作曲家・解説で検索..." />
        <select id="cat"><option value="">すべての編成カテゴリ</option></select>
        <select id="sizeFilter">
          <option value="">すべての人数・編成規模</option>
          <option value="1">ソロ（1人）</option>
          <option value="2">デュオ（2人）</option>
          <option value="3+">アンサンブル（3人以上）</option>
          <option value="3-4">3〜4人</option>
          <option value="5-7">5〜7人</option>
          <option value="8+">8人以上</option>
        </select>
        <select id="composer"><option value="">すべての作曲家</option></select>
      </div>

      <div class="sub-controls">
        <select id="sortOrder">
          <option value="default">並び替え：登録順</option>
          <option value="year_desc">作曲年：新しい順</option>
          <option value="year_asc">作曲年：古い順</option>
          <option value="title_asc">作品名順</option>
        </select>
        <button type="button" class="mini-btn" id="resetAll">条件をすべてリセット</button>
      </div>

      <div class="tags-bar">
        <span class="tags-label" id="tagsStatus">主要楽器タグ</span>
        <div class="tags-actions">
          <button type="button" class="mini-btn" id="clearTag" style="display:none;">解除</button>
          <button type="button" class="mini-btn" id="toggleTags">もっと見る</button>
        </div>
      </div>
      <div id="tags" class="tags"></div>
    </div>
  </header>

  <main class="wrap">
    <div id="meta" class="meta">データを読み込み中...</div>
    <div id="debug" class="debug" style="display:none;"></div>
    <div id="list" class="list"></div>
    <div class="more-wrap" id="moreWrap" style="display:none;">
      <button type="button" class="more-btn" id="loadMore">もっと見る</button>
    </div>
  </main>

  <dialog id="modal">
    <button class="close-btn" id="closeModal">閉じる</button>
    <div id="modalBody"></div>
  </dialog>

  <script>
    // =========================================================
    // スプレッドシートの「ウェブに公開（CSV）」URL
    // =========================================================
    const WORKS_CSV_URL = 'https://docs.google.com/spreadsheets/d/e/2PACX-1vRXLHz7g6nN2yoPW_pwh_bD7Uq0kz0AbUqlYWD0yP9WfwvR_I5nuRsZOJsXla_9b8p-ZMpTgutpJlvN/pub?gid=465981193&single=true&output=csv';
    const COMPOSERS_CSV_URL = 'https://docs.google.com/spreadsheets/d/e/2PACX-1vRXLHz7g6nN2yoPW_pwh_bD7Uq0kz0AbUqlYWD0yP9WfwvR_I5nuRsZOJsXla_9b8p-ZMpTgutpJlvN/pub?gid=62397966&single=true&output=csv';
    // =========================================================

    const PAGE_SIZE = 50;

    function resolveUrl(configUrl, fallbackPath) {
      if (!configUrl || configUrl.includes('ここに')) return fallbackPath;
      const sep = configUrl.includes('?') ? '&' : '?';
      return configUrl + sep + 'v=' + Date.now();
    }

    function parseCSV(text) {
      const clean = String(text ?? '').replace(/^\uFEFF/, '');
      const rows = [];
      let row = [], val = '', inQuotes = false;
      for (let i = 0; i < clean.length; i++) {
        const c = clean[i], next = clean[i + 1];
        if (inQuotes) {
          if (c === '"' && next === '"') { val += '"'; i++; }
          else if (c === '"') { inQuotes = false; }
          else { val += c; }
        } else {
          if (c === '"') inQuotes = true;
          else if (c === ',') { row.push(val); val = ''; }
          else if (c === '\n' || c === '\r') {
            if (c === '\r' && next === '\n') i++;
            row.push(val); val = '';
            if (row.some(v => v !== '')) rows.push(row);
            row = [];
          } else { val += c; }
        }
      }
      if (val !== '' || row.length) { row.push(val); rows.push(row); }
      if (!rows.length) return { headers: [], rows: [] };
      const headers = rows[0].map(h => h.replace(/^\uFEFF/, '').trim());
      const records = rows.slice(1).map(r => {
        const obj = {};
        headers.forEach((h, idx) => {
          if (h) obj[h] = (r[idx] ?? '').trim();
        });
        return obj;
      });
      return { headers, rows: records };
    }

    function pick(obj, keys) {
      if (!obj) return '';
      for (const k of keys) {
        if (obj[k]) return obj[k];
      }
      return '';
    }

    function getPlayerInfo(w) {
      const explicit = pick(w, ['人数', '奏者数', 'Players', 'Ensemble Size']);
      if (explicit) {
        const rangeMatch = explicit.match(/^(\d+)\s*[-〜~]\s*(\d+)$/);
        if (rangeMatch) {
          const min = parseInt(rangeMatch[1], 10);
          const max = parseInt(rangeMatch[2], 10);
          return { min, max, label: `${min}〜${max}人` };
        }
        const num = parseInt(explicit, 10);
        if (!Number.isNaN(num) && num > 0) {
          return { min: num, max: num, label: `${num}人` };
        }
        return { min: null, max: null, label: explicit };
      }

      const cat = pick(w, ['編成カテゴリ', 'Category']).toLowerCase();
      const detail = pick(w, ['編成詳細', 'Instrumentation']);
      const patterns = [
        /(\d+)\s*(?:players?|perc(?:ussion)?|soli|musicians?)/i,
        /(\d+)\s*(?:重奏|人)/,
        /(?:trio|3重奏)/i,
        /(?:quartet|4重奏)/i,
        /(?:quintet|5重奏)/i,
        /(?:sextet|6重奏)/i,
        /(?:septet|7重奏)/i,
        /(?:octet|8重奏)/i
      ];
      for (const re of patterns) {
        const m = detail.match(re);
        if (m) {
          let n = m[1] ? parseInt(m[1], 10) : null;
          if (!n) {
            if (/trio|3重奏/i.test(m[0])) n = 3;
            else if (/quartet|4重奏/i.test(m[0])) n = 4;
            else if (/quintet|5重奏/i.test(m[0])) n = 5;
            else if (/sextet|6重奏/i.test(m[0])) n = 6;
            else if (/septet|7重奏/i.test(m[0])) n = 7;
            else if (/octet|8重奏/i.test(m[0])) n = 8;
          }
          if (n) return { min: n, max: n, label: `${n}人目安` };
        }
      }

      if (cat.includes('solo')) return { min: 1, max: 1, label: '1人目安' };
      if (cat.includes('duo')) return { min: 2, max: 2, label: '2人目安' };
      if (cat.includes('ensemble')) return { min: 3, max: 99, label: '3人以上' };
      return { min: null, max: null, label: '' };
    }

    function matchesSizeFilter(w, filterVal) {
      if (!filterVal) return true;
      const info = getPlayerInfo(w);
      const cat = pick(w, ['編成カテゴリ', 'Category']).toLowerCase();
      if (filterVal === '1') return (info.min === 1 && info.max === 1) || cat.includes('solo');
      if (filterVal === '2') return (info.min !== null && info.min <= 2 && info.max >= 2) || cat.includes('duo');
      if (filterVal === '3+') return (info.max !== null && info.max >= 3) || cat.includes('ensemble');
      if (filterVal === '3-4') return info.min !== null && info.min <= 4 && info.max >= 3;
      if (filterVal === '5-7') return info.min !== null && info.min <= 7 && info.max >= 5;
      if (filterVal === '8+') return info.max !== null && info.max >= 8;
      return true;
    }

    function parseYearNum(y) {
      const m = String(y ?? '').match(/(1[789]\d{2}|20\d{2})/);
      return m ? parseInt(m[1], 10) : null;
    }

    const state = {
      works: [],
      workHeaders: [],
      composersById: new Map(),
      composersByName: new Map(),
      q: '',
      cat: '',
      size: '',
      composer: '',
      tag: '',
      sort: 'default',
      tagsExpanded: false,
      visibleCount: PAGE_SIZE
    };

    function findComposer(w) {
      const id = pick(w, ['作曲家ID', 'Composer ID']);
      const name = pick(w, ['作曲家名', '作曲家名（日本語表記）', '作曲家']);
      return (id && state.composersById.get(id))
        || (name && state.composersByName.get(name))
        || {};
    }

    function getTitle(w) {
      const jp = pick(w, ['邦題', '日本語タイトル', 'Title (JP)']);
      const orig = pick(w, ['原題', '作品名', 'タイトル', 'Title']);
      if (jp && orig && jp !== orig) return `${jp} / ${orig}`;
      return jp || orig || pick(w, ['作品ID', 'ID']) || '(無題)';
    }

    function getComposerName(w, comp) {
      return pick(comp, ['作曲家名（日本語表記）', '作曲家名', '名前'])
        || pick(w, ['作曲家名', '
