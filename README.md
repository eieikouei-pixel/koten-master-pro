```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="theme-color" content="#ffffff">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="mobile-web-app-capable" content="yes">
<title>共通テスト 古文・漢文 マスター Pro</title>
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 128 128'%3E%3Crect width='128' height='128' rx='28' fill='%230f172a'/%3E%3Crect x='22' y='20' width='84' height='88' rx='10' fill='none' stroke='%2338bdf8' stroke-width='6'/%3E%3Ctext x='64' y='76' text-anchor='middle' fill='%23f8fafc' font-size='40' font-weight='bold' font-family='serif'%3E%E5%8F%A4%3C/text%3E%3C/svg%3E">
<link rel="manifest" href="data:application/manifest+json;charset=utf-8,%7B%22name%22%3A%22%E5%85%B1%E9%80%9A%E3%83%86%E3%82%B9%E3%83%88%20%E5%8F%A4%E6%96%87%E3%83%BB%E6%BC%A2%E6%96%87%20%E3%83%9E%E3%82%B9%E3%82%BF%E3%83%BC%20Pro%22%2C%22short_name%22%3A%22%E5%8F%A4%E5%85%B8Pro%22%2C%22start_url%22%3A%22.%2F%22%2C%22display%22%3A%22standalone%22%2C%22background_color%22%3A%22%23ffffff%22%2C%22theme_color%22%3A%22%23ffffff%22%7D">
<style>
:root{
  --bg:#f8fafc;--bg2:#ffffff;--bg3:#e2e8f0;--bd:#cbd5e1;
  --tx:#0f172a;--tx2:#475569;
  --ac:#0284c7;--ac2:#4f46e5;--ac-soft:rgba(2,132,199,.10);--ac-grad:linear-gradient(135deg,#0284c7,#4f46e5);
  --ok:#22c55e;--ng:#ef4444;--wn:#f59e0b;
  --safe-b:env(safe-area-inset-bottom,12px);
}
body[data-subj="kanbun"]{
  --ac:#e11d48;--ac2:#be123c;--ac-soft:rgba(225,29,72,.10);--ac-grad:linear-gradient(135deg,#e11d48,#be123c);
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;padding:0;background:var(--bg);color:var(--tx);font-family:-apple-system,BlinkMacSystemFont,"Hiragino Sans","Noto Sans JP",sans-serif;line-height:1.55;overscroll-behavior-y:contain}
button,input,textarea,select{font:inherit;color:inherit}
button{cursor:pointer;border:none;background:none;padding:0;transition:transform .1s,opacity .15s,border-color .15s}
button:active{transform:scale(.97)}
.app{max-width:600px;margin:0 auto;min-height:100dvh;display:flex;flex-direction:column}
.screen{display:none;flex-direction:column;min-height:100dvh}
.screen.active{display:flex}
.hdr{display:flex;align-items:center;justify-content:space-between;padding:10px 14px;background:rgba(255,255,255,.94);backdrop-filter:blur(8px);position:sticky;top:0;z-index:20;border-bottom:1px solid var(--bd);gap:8px}
.hdr-title{font-size:.96rem;font-weight:800;display:flex;align-items:center;gap:6px;white-space:nowrap}
.icon-btn{min-width:36px;height:36px;border-radius:10px;background:var(--bg2);border:1px solid var(--bd);display:inline-flex;align-items:center;justify-content:center;font-size:.84rem;font-weight:700;padding:0 9px;white-space:nowrap}
.icon-btn.on{border-color:var(--wn);color:var(--wn);background:rgba(245,158,11,.15)}
.icon-btn.ac-on{border-color:var(--ac);color:var(--ac);background:var(--ac-soft)}
.icon-btn.red-on{border-color:var(--ng);color:#b91c1c;background:rgba(239,68,68,.12)}
.main{flex:1;padding:12px 14px 96px;display:flex;flex-direction:column;gap:12px}

/* Subject Switcher */
.subj-tabs{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.subj-btn{padding:10px 8px;border-radius:12px;background:var(--bg2);border:1.5px solid var(--bd);font-size:.86rem;font-weight:800;color:var(--tx2);text-align:center}
.subj-btn.active{background:var(--ac-grad);border-color:transparent;color:#fff;box-shadow:0 3px 10px rgba(0,0,0,.3)}

/* Progress Card */
.card{background:var(--bg2);border:1px solid var(--bd);border-radius:16px;padding:13px}
.prog-head{display:flex;justify-content:space-between;align-items:baseline;margin-bottom:8px}
.prog-pct{font-size:1.35rem;font-weight:900;color:var(--ac)}
.prog-sub{font-size:.76rem;color:var(--tx2);font-weight:600}
.seg-bar{height:10px;background:var(--bg);border-radius:999px;overflow:hidden;display:flex}
.seg-ok{background:var(--ok);transition:width .3s}
.seg-lr{background:var(--wn);transition:width .3s}
.seg-no{background:#cbd5e1;transition:width .3s}
.legend{display:flex;gap:12px;font-size:.72rem;color:var(--tx2);margin-top:6px;flex-wrap:wrap}
.dot{width:8px;height:8px;border-radius:50%;display:inline-block;margin-right:4px}

/* Mode Tabs (5 modes) */
.mode-tabs{display:grid;grid-template-columns:repeat(5,1fr);gap:4px;background:var(--bg2);padding:4px;border-radius:14px;border:1px solid var(--bd)}
.tab{padding:8px 2px;border-radius:10px;font-size:.66rem;font-weight:700;color:var(--tx2);display:flex;flex-direction:column;align-items:center;gap:2px;text-align:center;line-height:1.2}
.tab.active{background:var(--ac-grad);color:#fff}
.tab span.ico{font-size:1.05rem;line-height:1}

/* Controls Row */
.ctrl-grid{display:flex;gap:6px;flex-wrap:wrap;align-items:center}
.sel-inp{background:var(--bg2);border:1px solid var(--bd);border-radius:10px;padding:7px 10px;font-size:.78rem;font-weight:600;color:var(--tx)}
.chip{padding:7px 10px;border-radius:999px;font-size:.75rem;font-weight:700;background:var(--bg2);border:1px solid var(--bd);color:var(--tx2)}
.chip.active{background:var(--ac-soft);border-color:var(--ac);color:var(--ac)}

/* Unit Roadmap */
.sec-h{font-size:.8rem;font-weight:800;color:var(--tx2);letter-spacing:.03em;margin-top:2px}
.unit-list{display:flex;flex-direction:column;gap:8px}
.unit-btn{width:100%;text-align:left;background:var(--bg2);border:1px solid var(--bd);border-radius:14px;padding:12px 14px;display:flex;align-items:center;justify-content:space-between;gap:10px}
.unit-btn:active{border-color:var(--ac)}
.unit-btn.empty{opacity:.45}
.unit-info{flex:1;min-width:0}
.unit-tag{font-size:.68rem;font-weight:700;padding:2px 7px;border-radius:6px;display:inline-block;margin-bottom:4px;background:var(--ac-soft);color:var(--ac)}
.unit-name{font-size:.93rem;font-weight:800}
.unit-sub{font-size:.74rem;color:var(--tx2);margin-top:2px}
.pbar-wrap{width:68px;text-align:right;flex-shrink:0}
.pbar{height:6px;background:var(--bg);border-radius:99px;overflow:hidden;margin-top:4px}
.pbar-fill{height:100%;background:linear-gradient(90deg,var(--ac),var(--ok));border-radius:99px}

/* Exercise Screen */
.ex-main{flex:1;padding:14px 16px 110px;display:flex;flex-direction:column;gap:12px;overflow-y:auto}
.prog-line{height:4px;background:var(--bg2);width:100%}
.prog-line-fill{height:100%;background:var(--ac-grad);transition:width .25s}
.q-meta{display:flex;align-items:center;justify-content:space-between;gap:6px;flex-wrap:wrap;font-size:.74rem}
.q-badges{display:flex;gap:6px;align-items:center;flex-wrap:wrap}
.q-badge{padding:3px 9px;border-radius:99px;background:var(--bg3);color:var(--tx);font-weight:700}
.st-badge{padding:3px 8px;border-radius:99px;font-weight:700;font-size:.7rem}
.st-none{background:#e2e8f0;color:#334155}
.st-learning{background:rgba(245,158,11,.15);color:#b45309;border:1px solid rgba(245,158,11,.4)}
.st-mastered{background:rgba(34,197,94,.15);color:#15803d;border:1px solid rgba(34,197,94,.4)}
.q-card{background:var(--bg2);border:1px solid var(--bd);border-radius:18px;padding:16px;display:flex;flex-direction:column;gap:10px}
.q-text{font-size:1.12rem;font-weight:700;line-height:1.75;word-break:break-word}
.hint-box{background:var(--ac-soft);border:1px solid var(--ac);color:var(--ac);padding:6px 10px;border-radius:10px;font-size:.8rem;font-weight:700;align-self:flex-start}
.hl{color:var(--ac);font-weight:800;border-bottom:2px solid var(--ac);padding:0 2px}
.fc-card{min-height:220px;background:var(--bg2);border:1.5px solid var(--bd);border-radius:20px;padding:22px 16px;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;gap:12px;cursor:pointer;position:relative}
.fc-card.flipped{border-color:var(--ac);background:#f0f9ff}
.fc-hint{font-size:.75rem;color:var(--tx2);position:absolute;bottom:10px}
.fc-ans{font-size:1.22rem;font-weight:800;color:var(--ac);line-height:1.5}
.opts{display:flex;flex-direction:column;gap:9px}
.opt-btn{width:100%;text-align:left;padding:13px 14px;border-radius:14px;background:var(--bg2);border:1.5px solid var(--bd);font-size:.94rem;font-weight:600;display:flex;align-items:center;gap:10px;line-height:1.45}
.opt-btn .opt-k{width:26px;height:26px;border-radius:8px;background:var(--bg);border:1px solid var(--bd);display:inline-flex;align-items:center;justify-content:center;font-size:.78rem;color:var(--tx2);flex-shrink:0}
.opt-btn.sel{border-color:var(--ac);background:var(--ac-soft)}
.opt-btn.sel .opt-k{background:var(--ac);color:#0f172a;border-color:var(--ac);font-weight:800}
.opt-btn.ok{border-color:var(--ok);background:rgba(34,197,94,.16)}
.opt-btn.ok .opt-k{background:var(--ok);color:#0f172a;border-color:var(--ok)}
.opt-btn.ng{border-color:var(--ng);background:rgba(239,68,68,.16)}
.opt-btn.ng .opt-k{background:var(--ng);color:#fff;border-color:var(--ng)}
.opt-btn.miss{border-color:var(--wn);border-style:dashed;background:rgba(245,158,11,.1)}
.exp-box{display:flex;flex-direction:column;gap:8px;margin-top:4px}
.exp-step{background:#f8fafc;border-left:3px solid var(--ac);border-radius:10px;padding:10px 12px;font-size:.86rem;line-height:1.55}
.exp-step.s2{border-left-color:var(--wn)}
.exp-step.s3{border-left-color:var(--ok)}
.exp-lbl{font-size:.72rem;font-weight:800;margin-bottom:2px;display:block;color:var(--ac)}
.exp-step.s2 .exp-lbl{color:#b45309}
.exp-step.s3 .exp-lbl{color:#15803d}
.jump-ref-btn{padding:10px 12px;border-radius:10px;background:var(--ac-soft);border:1px solid var(--ac);color:var(--ac);font-size:.82rem;font-weight:700;text-align:center;width:100%}

/* Flow */
.flow-wrap{display:flex;flex-direction:column;gap:6px;width:100%}
.flow-node{padding:9px 12px;border-radius:10px;background:var(--bg);border:1.5px solid var(--bd);font-size:.84rem;font-weight:700}
.flow-node.cur{border-color:var(--ac);background:var(--ac-soft)}
.flow-node.done{border-color:var(--ok);background:rgba(34,197,94,.14);color:#15803d}
.flow-arrow{text-align:center;font-size:.74rem;color:var(--tx2)}

/* Bottom Bar */
.bot-bar{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:100%;max-width:600px;background:rgba(255,255,255,.95);backdrop-filter:blur(10px);border-top:1px solid var(--bd);padding:10px 14px calc(10px + var(--safe-b));display:flex;gap:8px;z-index:30}
.btn{flex:1;min-height:46px;border-radius:13px;font-size:.88rem;font-weight:700;display:inline-flex;align-items:center;justify-content:center;gap:5px;padding:0 10px}
.btn-pri{background:var(--ac-grad);color:#fff}
.btn-sec{background:var(--bg2);border:1px solid var(--bd);color:var(--tx)}
.btn-ok{background:var(--ok);color:#052e16}
.btn-wn{background:rgba(245,158,11,.14);border:1px solid var(--wn);color:#b45309}
.btn-ng{background:rgba(239,68,68,.12);border:1px solid var(--ng);color:#b91c1c}
.btn:disabled{opacity:.45;pointer-events:none}

/* Reference & Word List Screen */
.seg-tabs{display:grid;grid-template-columns:1fr 1fr;gap:6px;background:var(--bg2);padding:4px;border-radius:12px;border:1px solid var(--bd)}
.seg-tab{padding:8px;border-radius:9px;font-size:.82rem;font-weight:700;color:var(--tx2);text-align:center}
.seg-tab.active{background:var(--ac-grad);color:#fff}
.search-wrap{position:relative;display:flex;align-items:center}
.search-inp{width:100%;background:var(--bg2);border:1px solid var(--bd);border-radius:12px;padding:9px 36px 9px 12px;font-size:.86rem}
.search-clr{position:absolute;right:8px;width:26px;height:26px;border-radius:50%;background:var(--bg3);color:var(--tx2);font-size:.78rem;display:none;align-items:center;justify-content:center}
.word-row{background:var(--bg2);border:1px solid var(--bd);border-radius:14px;padding:12px;display:flex;flex-direction:column;gap:6px}
.word-head{display:flex;justify-content:space-between;align-items:center;gap:8px}
.word-title{font-size:1rem;font-weight:800;color:var(--tx)}
.word-read{font-size:.78rem;color:var(--tx2);margin-left:6px;font-weight:600}
.mk{background:var(--ac-soft);color:var(--ac);padding:2px 6px;border-radius:6px;font-weight:700;display:inline-block}
.mask-on .mk{background:#dc2626;color:transparent;border:1px solid #b91c1c;cursor:pointer;user-select:none}
.mask-on .mk.open{background:rgba(34,197,94,.14);color:#15803d;border-color:var(--ok)}

.ref-pills{display:flex;gap:6px;flex-wrap:wrap}
.ref-pill{padding:6px 11px;border-radius:999px;background:var(--bg2);border:1px solid var(--bd);font-size:.75rem;font-weight:700;color:var(--tx2)}
.ref-pill.active{background:var(--ac-grad);color:#fff;border-color:transparent}
.svg-box{background:#f8fafc;border:1px solid #cbd5e1;border-radius:12px;padding:10px;display:flex;flex-direction:column;align-items:center;overflow-x:auto}
.svg-box svg{max-width:100%;height:auto;display:block}
.jd-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:6px}
.jd-cell{border-radius:9px;padding:7px 4px;text-align:center;font-size:.76rem;font-weight:700;border:1px solid #cbd5e1;cursor:pointer;line-height:1.25;display:flex;flex-direction:column;gap:2px}
.jd-cell.sel{outline:2px solid #0f172a}
.jd-mizen{background:#e0f2fe;color:#0369a1}
.jd-renyo{background:#dcfce7;color:#15803d}
.jd-shushi{background:#fef3c7;color:#b45309}
.jd-taigen{background:#ede9fe;color:#6d28d9}

/* Result & Data */
.res-hero{text-align:center;padding:22px 16px;background:var(--bg2);border-radius:18px;border:1px solid var(--bd)}
.res-score{font-size:2.6rem;font-weight:900;color:var(--ac)}
.ta{width:100%;min-height:110px;background:var(--bg);border:1px solid var(--bd);border-radius:12px;padding:10px;font-size:.82rem;resize:vertical}
.toast{position:fixed;top:62px;left:50%;transform:translateX(-50%);background:#1e293b;border:1px solid var(--ac);color:#fff;padding:8px 16px;border-radius:999px;font-size:.82rem;font-weight:600;z-index:50;display:none;box-shadow:0 4px 16px rgba(0,0,0,.4);max-width:92%;text-align:center}
code{background:#f1f5f9;padding:1px 5px;border-radius:4px;font-size:.84em;color:#0369a1}
</style>
</head>
<body data-subj="kobun">
<div id="toast" class="toast"></div>
<div class="app">

<!-- ① ホーム画面（単元選択・設定ハブ） -->
<section id="scr-home" class="screen active">
  <header class="hdr">
    <div class="hdr-title">📜 古文・漢文マスター <span style="font-size:.68rem;background:var(--ac-soft);padding:2px 6px;border-radius:99px;color:var(--ac)">Pro</span></div>
    <div style="display:flex;gap:6px">
      <button class="icon-btn" id="btn-sound-home" onclick="toggleSound()">🔊</button>
      <button class="icon-btn" onclick="openRef('list')">📚 一覧</button>
      <button class="icon-btn" onclick="go('data')" title="CSV・保存">⚙️</button>
    </div>
  </header>
  <div class="main">
    <div class="subj-tabs">
      <button class="subj-btn active" id="sub-kobun" onclick="setSubj('kobun')">📜 古文</button>
      <button class="subj-btn" id="sub-kanbun" onclick="setSubj('kanbun')">🀄 漢文</button>
    </div>

    <div class="card">
      <div class="prog-head">
        <span style="font-weight:800;font-size:.88rem" id="prog-label">古文 定着率</span>
        <span class="prog-pct" id="prog-pct">0%</span>
      </div>
      <div class="seg-bar">
        <div class="seg-ok" id="bar-ok" style="width:0%"></div>
        <div class="seg-lr" id="bar-lr" style="width:0%"></div>
        <div class="seg-no" id="bar-no" style="width:100%"></div>
      </div>
      <div class="legend" id="prog-legend"></div>
    </div>

    <div class="mode-tabs" id="mode-tabs">
      <button class="tab active" data-m="card" onclick="setMode('card')"><span class="ico">🃏</span>カード</button>
      <button class="tab" data-m="quiz" onclick="setMode('quiz')"><span class="ico">⚡</span>基礎4択</button>
      <button class="tab" data-m="context" onclick="setMode('context')"><span class="ico">📖</span>短文識別</button>
      <button class="tab" data-m="flow" onclick="setMode('flow')"><span class="ico">🔄</span>識別フロー</button>
      <button class="tab" data-m="multi" onclick="setMode('multi')"><span class="ico">☑️</span>すべて選べ</button>
    </div>

    <div class="ctrl-grid">
      <select id="sel-filter" class="sel-inp" onchange="setFilter(this.value)">
        <option value="all">対象: すべて</option>
        <option value="unmastered">未習得＋学習中</option>
        <option value="none">未習得のみ</option>
        <option value="pin">📌 ピン留め</option>
      </select>
      <select id="sel-count" class="sel-inp" onchange="setCountLimit(this.value)">
        <option value="10">10問セット</option>
        <option value="20">20問セット</option>
        <option value="ALL">全問</option>
      </select>
      <button class="chip" id="btn-weak-prio" onclick="toggleWeakPrio()">🎯 苦手優先</button>
      <button class="chip" id="btn-hint-home" onclick="toggleHint()">💡 ヒントOFF</button>
      <button class="chip" id="btn-dir" style="display:none" onclick="toggleDir()">見出し→意味</button>
    </div>

    <div class="sec-h" id="roadmap-title">🟣 分野を選んで演習スタート（タップで演習画面へ）</div>
    <div class="unit-list" id="unit-list"></div>
  </div>
  <div class="bot-bar">
    <button class="btn btn-sec" style="flex:0.75" onclick="openRef('guide')">🗺️ 図録・資料</button>
    <button class="btn btn-pri" onclick="startUnit('ALL')">🚀 全範囲から出題</button>
  </div>
</section>

<!-- ② 全画面集中・演習画面（範囲選択後に切り替わる） -->
<section id="scr-ex" class="screen">
  <header class="hdr">
    <button class="icon-btn" onclick="endSession(true)">✕ 戻る</button>
    <div style="font-size:.84rem;font-weight:800;overflow:hidden;text-overflow:ellipsis;white-space:nowrap" id="ex-title">演習</div>
    <div style="display:flex;gap:5px">
      <button class="icon-btn" id="btn-hint-ex" onclick="toggleHint()" title="ヒント">💡</button>
      <button class="icon-btn" id="btn-pin" onclick="togglePin()" title="ピン留め">📌</button>
    </div>
  </header>
  <div class="prog-line"><div class="prog-line-fill" id="ex-prog" style="width:0%"></div></div>
  <div class="ex-main" id="ex-body"></div>
  <div class="bot-bar" id="ex-bot"></div>
</section>

<!-- ③ リザルト画面 -->
<section id="scr-res" class="screen">
  <header class="hdr">
    <div class="hdr-title">📊 演習リザルト</div>
    <button class="icon-btn" onclick="go('home')">ホーム</button>
  </header>
  <div class="main" id="res-body"></div>
  <div class="bot-bar">
    <button class="btn btn-sec" onclick="go('home')">🏠 単元選択へ</button>
    <button class="btn btn-pri" id="res-retry" onclick="retryMiss()">🔥 間違いを復習</button>
  </div>
</section>

<!-- ④ 一覧・図録＆赤シート画面 -->
<section id="scr-ref" class="screen">
  <header class="hdr">
    <button class="icon-btn" onclick="backFromRef()">← 戻る</button>
    <div class="hdr-title">📚 一覧・図録資料</div>
    <button class="icon-btn" id="btn-mask" onclick="toggleMask()">🟥 赤シート</button>
  </header>
  <div class="main" style="padding-top:10px;gap:10px">
    <div class="seg-tabs">
      <button class="seg-tab active" id="rtab-list" onclick="setRefMode('list')">📋 収録語句一覧</button>
      <button class="seg-tab" id="rtab-guide" onclick="setRefMode('guide')">🗺️ 識別フロー・図録</button>
    </div>
    <div class="search-wrap">
      <input id="ref-search" class="search-inp" type="search" placeholder="🔍 語句・読み・意味・文法で検索..." oninput="onRefSearch()">
      <button id="ref-search-clr" class="search-clr" onclick="clearRefSearch()">✕</button>
    </div>
    <div id="ref-subbar"></div>
    <div id="ref-content" style="display:flex;flex-direction:column;gap:10px"></div>
  </div>
  <div class="bot-bar">
    <button class="btn btn-sec" onclick="resetMasks()">👁️ 全て再隠蔽</button>
    <button class="btn btn-pri" onclick="startFromRef()">📝 この教科を演習</button>
  </div>
</section>

<!-- ⑤ CSV追加 & JSONバックアップ画面 -->
<section id="scr-data" class="screen">
  <header class="hdr">
    <button class="icon-btn" onclick="go('home')">← 戻る</button>
    <div class="hdr-title">⚙️ CSV追加 &amp; バックアップ</div>
    <div style="width:40px"></div>
  </header>
  <div class="main">
    <div class="card" style="display:flex;flex-direction:column;gap:10px">
      <div style="font-weight:800;font-size:.94rem">📥 CSVで問題を追加する</div>
      <div style="font-size:.75rem;color:var(--tx2);line-height:1.6">
        形式: <code>教科(古文/漢文),カテゴリ,見出し語,読み,意味,攻略ポイント[,短文例文,現代語訳,正解選択肢,ダミー1,ダミー2,ダミー3]</code>
      </div>
      <textarea id="csv-inp" class="ta" placeholder="ここにCSVを貼り付け..."></textarea>
      <div style="display:flex;gap:8px">
        <button class="btn btn-sec" style="flex:0.6" onclick="fillSampleCSV()">サンプル入力</button>
        <button class="btn btn-pri" onclick="importCSV()">＋ CSVを取り込む</button>
      </div>
    </div>

    <div class="card" style="display:flex;flex-direction:column;gap:10px">
      <div style="font-weight:800;font-size:.94rem">💾 学習データ バックアップ・復元 (JSON)</div>
      <div style="display:flex;gap:6px;flex-wrap:wrap">
        <button class="btn btn-sec" onclick="exportJSON()">📤 JSON書出</button>
        <button class="btn btn-sec" onclick="copyJSON()">📋 コピー</button>
        <button class="btn btn-wn" onclick="importJSON()">📥 復元</button>
      </div>
      <textarea id="json-box" class="ta" placeholder="JSONデータがここに表示されます / 貼り付けて復元"></textarea>
      <button class="btn btn-ng" id="btn-reset-prog" onclick="resetProgress()">🗑️ 進捗リセット</button>
    </div>
  </div>
</section>

</div>

<script>
// === 1. localStorage 安全ラッパー ===
const KEY_PROG = 'koten_pro_progress_v1';
const KEY_CUSTOM = 'koten_pro_custom_v1';
const KEY_SET = 'koten_pro_settings_v1';
const MEM = {};
function lsGet(k, fb) {
  try { const r = window.localStorage.getItem(k); return r ? JSON.parse(r) : fb; }
  catch (e) { return k in MEM ? MEM[k] : fb; }
}
function lsSet(k, v) {
  MEM[k] = v;
  try { window.localStorage.setItem(k, JSON.stringify(v)); } catch (e) {}
}

// === 2. テキスト整形 & 音声読み上げ ===
function esc(s) { return String(s ?? '').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }
function fmtTxt(s) { return esc(s).replace(/\[\[(.+?)\]\]/g, '<span class="hl">$1</span>'); }
function fmtMask(s) { return fmtTxt(s).replace(/\{\{(.+?)\}\}/g, '<span class="mk" onclick="event.stopPropagation();this.classList.toggle(\'open\')">$1</span>'); }

function speak(text) {
  if (!settings.sound || !text) return;
  try {
    if ('speechSynthesis' in window) {
      window.speechSynthesis.cancel();
      const u = new SpeechSynthesisUtterance(text.replace(/\[\[|\]\]/g, ''));
      u.lang = 'ja-JP';
      u.rate = 0.95;
      window.speechSynthesis.speak(u);
    }
  } catch (e) {}
}

// === 3. カテゴリ定義（ベースサイト準拠：古文4・漢文4） ===
const CATS = {
  kobun: [
    { id: 'kb_verb', name: '多義語・重要動詞', sub: '文脈で意味が変わる最重要動詞' },
    { id: 'kb_adj', name: '重要形容詞・形容動詞', sub: '心情・評価を表す頻出語' },
    { id: 'kb_adv', name: '重要副詞・連語・接続', sub: '呼応・陳述・文脈のつなぎ' },
    { id: 'kb_keigo', name: '敬語・助動詞・重要識別', sub: '敬意の方向と紛らわしい語の識別' }
  ],
  kanbun: [
    { id: 'kn_hango', name: '反語・疑問・詠嘆', sub: '豈〜乎・不亦〜乎・無乃〜乎' },
    { id: 'kn_hitei', name: '否定・二重・部分', sub: '未・不敢・不常・無不' },
    { id: 'kn_shieki', name: '使役・受身・仮定・限定', sub: '使A B・為A所B・微・但' },
    { id: 'kn_adv', name: '頻出重要副詞・再読・重要語', sub: '将・須・猶・蓋・是以' }
  ]
};

// === 4. 内蔵問題データ ===
const BASE_ITEMS = [
  {"id": "kv1", "subj": "kobun", "cat": "kb_verb", "w": "おぼゆ", "r": "おぼゆ（ヤ下二）", "m": "思われる・思い出される・似ている", "tip": "自発「思われる」が核。Aに似る＝「似ている」。", "ex": "亡き母の面影ぞ[[おぼゆる]]。", "tr": "亡き母の面影が思い出される。", "cq": "思い出される", "cd": ["忘れる", "頼みとする", "驚く"]},
  {"id": "kv2", "subj": "kobun", "cat": "kb_verb", "w": "しのぶ", "r": "しのぶ（バ四／バ上二）", "m": "四段：堪え忍ぶ・隠す / 上二：恋しく思う", "tip": "活用の種類で意味が変わる代表語。上二段「しのび・しのぶる」は慕う。", "ex": "昔の御ことを[[しのび]]給ふ。", "tr": "昔のことを恋しくお思いになる。", "cq": "恋しくお思いになる", "cd": ["我慢なさる", "こっそり隠れる", "恐ろしく思う"]},
  {"id": "kv3", "subj": "kobun", "cat": "kb_verb", "w": "ながむ", "r": "ながむ（マ下二）", "m": "物思いにふけりながらぼんやり見る", "tip": "ただ「見る」のではなく、憂いや物思いを伴うのが定番。", "ex": "ひとり月を[[ながめ]]て明かす。", "tr": "ひとり物思いにふけって月を見て夜を明かす。", "cq": "物思いにふけって見つめる", "cd": ["大きな声で歌う", "長く伸ばす", "遠くへ旅立つ"]},
  {"id": "kv4", "subj": "kobun", "cat": "kb_verb", "w": "わたる", "r": "わたる（ラ四）", "m": "一面になる・ずっと〜し続ける・おいでになる", "tip": "補助動詞「〜わたる」は継続「ずっと〜」または広がり「一面に〜」。", "ex": "霧の[[わたり]]たる朝ぼらけ。", "tr": "霧が一面に立ち込めた明け方。", "cq": "一面に広がる", "cd": ["川を泳ぐ", "物を譲る", "言い争う"]},
  {"id": "kv5", "subj": "kobun", "cat": "kb_verb", "w": "おどろく", "r": "おどろく（カ四）", "m": "目を覚ます・はっと気づく", "tip": "現代語の「びっくりする」より「目が覚める・気づく」が重要。", "ex": "鐘の声に[[おどろき]]て起き出づ。", "tr": "鐘の音に目を覚まして起き出す。", "cq": "目を覚ます", "cd": ["ひどく怯える", "怒り出す", "逃げ出す"]},
  {"id": "kv6", "subj": "kobun", "cat": "kb_verb", "w": "ののしる", "r": "ののしる（ラ四）", "m": "大声で騒ぐ・大評判になる", "tip": "現代語の「悪口を言う」ではなく、多くの人が大声で騒ぎ立てる意。", "ex": "世の中ゆすりて[[ののしり]]あへり。", "tr": "世間中が大騒ぎして大評判になった。", "cq": "大声で騒ぎ立てる", "cd": ["悪口を言い合う", "静かに祈る", "こっそり泣く"]},
  {"id": "kv7", "subj": "kobun", "cat": "kb_verb", "w": "念ず", "r": "ねんず（サ変）", "m": "祈る・我慢する・じっとこらえる", "tip": "仏に祈る意味と、感情をこらえて我慢する意味の2つが頻出。", "ex": "涙を抑へて[[念じ]]居たり。", "tr": "涙を抑えてじっと我慢していた。", "cq": "じっと我慢する", "cd": ["大声で唱える", "疑いを持つ", "急いで走る"]},
  {"id": "kv8", "subj": "kobun", "cat": "kb_verb", "w": "わぶ", "r": "わぶ（バ上二）", "m": "つらく思う・思い悩む・困り果てる", "tip": "「〜わぶ（〜しかねる）」の補助動詞用法も共通テストで超頻出。", "ex": "待ち[[わび]]て帰り給ひぬ。", "tr": "待ちくたびれてお帰りになった。", "cq": "待ちあぐねる", "cd": ["謝罪する", "喜ぶ", "自慢する"]},
  {"id": "kv9", "subj": "kobun", "cat": "kb_verb", "w": "すさぶ", "r": "すさぶ（バ四）", "m": "思いのままにする・気が向くまま楽しむ・衰える", "tip": "「すさむ」とも。趣味を気ままに楽しむ意と、勢いが衰える意がある。", "ex": "琴を弾き[[すさび]]給ふ。", "tr": "気の向くままに琴を弾いてお楽しみになる。", "cq": "気の向くままに楽しむ", "cd": ["激しく怒る", "無理に強制する", "すっかり忘れる"]},
  {"id": "kv10", "subj": "kobun", "cat": "kb_verb", "w": "あそぶ", "r": "あそぶ（バ四）", "m": "管弦（音楽）を奏でる・詩歌を楽しむ・狩りをする", "tip": "貴族の「遊び」＝音楽・詩歌などの教養的な催しを指すのが基本。", "ex": "舟にて[[あそび]]給ふ。", "tr": "舟の上で管弦の演奏をお楽しみになる。", "cq": "音楽を奏でて楽しむ", "cd": ["鬼ごっこをする", "仕事をサボる", "昼寝をする"]},
  {"id": "kv11", "subj": "kobun", "cat": "kb_verb", "w": "まかる", "r": "まかる（ラ四）", "m": "退出する・行く（謙譲）・死ぬ（謙譲）", "tip": "貴い場所から低い場所へ移動するのが核。自分の移動をへりくだる。", "ex": "都より田舎へ[[まかり]]ぬ。", "tr": "都から田舎へ参りました。", "cq": "行きました（謙譲）", "cd": ["おいでになる", "おっしゃる", "ご覧になる"]},
  {"id": "kv12", "subj": "kobun", "cat": "kb_verb", "w": "ありく", "r": "ありく（カ四）", "m": "歩き回る・あちこち移動する・いつも〜する", "tip": "「ありく」は単なる歩行だけでなく、出歩いて生活する様子にも使う。", "ex": "夜ごとに通ひ[[ありき]]けり。", "tr": "毎晩のように通い続けた。", "cq": "通い続けた", "cd": ["立ち止まった", "座り込んだ", "眠り込んだ"]},
  {"id": "kv13", "subj": "kobun", "cat": "kb_verb", "w": "おこたる", "r": "おこたる（ラ四）", "m": "病気が少し良くなる・油断する・怠ける", "tip": "「病おこたる＝病気が快方に向かう」は古文特有の超重要語義！", "ex": "御心地少し[[おこたり]]給ひぬ。", "tr": "ご病気が少し快方に向かいなさった。", "cq": "病気が良くなる", "cd": ["病気が悪化する", "仕事をさぼる", "約束を破る"]},
  {"id": "kv14", "subj": "kobun", "cat": "kb_verb", "w": "あつらふ", "r": "あつらふ（ハ下二）", "m": "注文する・頼む・依頼する", "tip": "現代語の「おあつらえ向き」の元。人に何かを頼んで作らせること。", "ex": "唐の衣を[[あつらへ]]て縫はす。", "tr": "中国風の着物を注文して縫わせる。", "cq": "注文して頼む", "cd": ["断る", "奪い取る", "捨てる"]},
  {"id": "kv15", "subj": "kobun", "cat": "kb_verb", "w": "かかづらふ", "r": "かかづらふ（ハ四）", "m": "かかわり合う・執着する・細々と暮らす", "tip": "世俗や恋愛などに引きずられて関係を持ち続けること。", "ex": "世の営みに[[かかづらひ]]て過ぐ。", "tr": "世間の仕事にかかわり合って過ごす。", "cq": "かかわり合う", "cd": ["きっぱり断ち切る", "逃げ隠れする", "羨ましがる"]},
  {"id": "kv16", "subj": "kobun", "cat": "kb_verb", "w": "ぐす", "r": "ぐす（サ変）", "m": "伴う・連れ立つ・備わる", "tip": "漢字は「具す」。人を連れて行く、また才能などが備わっている意。", "ex": "女房二人を[[ぐし]]て参りぬ。", "tr": "女房を二人連れて参上した。", "cq": "連れて", "cd": ["残して", "追いかけて", "見捨てて"]},
  {"id": "kv17", "subj": "kobun", "cat": "kb_verb", "w": "いたはる", "r": "いたはる（ラ四）", "m": "大切にする・看護する・苦労する", "tip": "「病をいたはる＝療養する」「人をいたはる＝大事に世話する」。", "ex": "老いたる母を[[いたはり]]て暮らす。", "tr": "年老いた母を大切に世話して暮らす。", "cq": "大切に世話する", "cd": ["厳しく叱る", "無理に働かせる", "置き去りにする"]},
  {"id": "kv18", "subj": "kobun", "cat": "kb_verb", "w": "たのむ", "r": "たのむ（マ四／マ下二）", "m": "四段：頼りにする・あてにする / 下二段：頼みにさせる", "tip": "四段は「自分が頼る」、下二段は「相手に期待させる（約束する）」。", "ex": "行く末を深く[[たのめ]]給ふ。", "tr": "将来を深く期待させなさる（約束なさる）。", "cq": "期待させなさる", "cd": ["自分からお願いする", "すっかり諦める", "疑い深く見る"]},
  {"id": "kv19", "subj": "kobun", "cat": "kb_verb", "w": "まねぶ", "r": "まねぶ（バ四）", "m": "学ぶ・まねる・そのまま語る（話す）", "tip": "「学ぶ」と同源。見聞きしたことをそのまま人に伝える意味も頻出。", "ex": "見しことをそのままに[[まねび]]聞こゆ。", "tr": "見たことをそのままお伝え申し上げる。", "cq": "そのまま語る", "cd": ["嘘をつく", "書き写す", "秘密にする"]},
  {"id": "kv20", "subj": "kobun", "cat": "kb_verb", "w": "ゆづる", "r": "ゆづる（ラ四）", "m": "譲り渡す・遠慮する・（責任を）押し付ける", "tip": "「位をゆづる」だけでなく、遠慮して一歩引く場面でも使われる。", "ex": "この役を人に[[ゆづり]]て退く。", "tr": "この役目を人に譲って身を引く。", "cq": "譲って", "cd": ["奪い取って", "断って", "引き受けて"]},
  {"id": "ka1", "subj": "kobun", "cat": "kb_adj", "w": "いとほし", "r": "いとほし（シク）", "m": "気の毒だ・かわいそうだ・おそれ多い", "tip": "「痛し」と同根で、見ていて胸が痛む＝不憫だ・かわいそうだ。", "ex": "幼き人の泣くさま、いと[[いとほし]]。", "tr": "幼い子が泣く様子は、たいへんかわいそうだ。", "cq": "かわいそうだ", "cd": ["とても愛らしい", "ひどく憎らしい", "素晴らしい"]},
  {"id": "ka2", "subj": "kobun", "cat": "kb_adj", "w": "あさまし", "r": "あさまし（シク）", "m": "驚きあきれるほどだ（善悪両面）", "tip": "予想をはるかに超えた事態に対する衝撃。文脈でプラスかマイナスか判断。", "ex": "[[あさまし]]きまで美しき御声。", "tr": "驚くほど美しいお声。", "cq": "驚くほどだ", "cd": ["浅はかだ", "朝が早い", "つまらない"]},
  {"id": "ka3", "subj": "kobun", "cat": "kb_adj", "w": "おぼつかなし", "r": "おぼつかなし（ク）", "m": "はっきりしない・気がかりだ・待ち遠しい", "tip": "視覚・聴覚・心理の「ぼんやりして不安」が核。", "ex": "便りのなきこそ[[おぼつかなけれ]]。", "tr": "便りがないのは本当に気がかりだ。", "cq": "気がかりだ", "cd": ["頼もしい", "おぼろげで美しい", "恥ずかしい"]},
  {"id": "ka4", "subj": "kobun", "cat": "kb_adj", "w": "いたづらなり", "r": "いたづらなり（ナリ）", "m": "むなしい・無駄だ・何もしないでいる", "tip": "漢字は「徒らなり」。「いたづらに＝むなしく」が鉄板。", "ex": "[[いたづらに]]年月を送りけり。", "tr": "むなしく年月を過ごしてしまった。", "cq": "むなしく・無駄に", "cd": ["いたずらをして", "静かに", "急いで"]},
  {"id": "ka5", "subj": "kobun", "cat": "kb_adj", "w": "ゆかし", "r": "ゆかし（シク）", "m": "見たい・知りたい・聞きたい", "tip": "「行く」が語源で対象へ心が引かれる知的欲求。「奥ゆかしい」とは別。", "ex": "[[ゆかし]]き御文かな。", "tr": "見たいお手紙だなあ。", "cq": "見たい・知りたい", "cd": ["奥ゆかしい", "恐ろしい", "懐かしい"]},
  {"id": "ka6", "subj": "kobun", "cat": "kb_adj", "w": "あはれなり", "r": "あはれなり（ナリ）", "m": "しみじみ趣深い・かわいそうだ・いとしい", "tip": "感動・悲哀・愛情など人間の心が深く揺さぶられる感情全般。", "ex": "秋の夕暮れ、いと[[あはれなり]]。", "tr": "秋の夕暮れは、たいへんしみじみと趣深い。", "cq": "しみじみ趣深い", "cd": ["滑稽で笑える", "腹立たしい", "退屈だ"]},
  {"id": "ka7", "subj": "kobun", "cat": "kb_adj", "w": "をかし", "r": "をかし（シク）", "m": "趣がある・美しい・滑稽だ・かわいい", "tip": "知的な興味や明るさのある美しさ。「あはれ」との対比が定番。", "ex": "春はあけぼの、いと[[をかし]]。", "tr": "春は明け方が、たいへん趣があってよい。", "cq": "趣があってよい", "cd": ["悲しくて涙が出る", "不気味だ", "みすぼらしい"]},
  {"id": "ka8", "subj": "kobun", "cat": "kb_adj", "w": "さらなり", "r": "さらなり（ナリ）", "m": "言うまでもない・もちろんだ", "tip": "「言ふもさらなり」が定番。副詞「さらに＋打消」は「まったく〜ない」。", "ex": "花の美しさ、言ふも[[さらなり]]。", "tr": "花の美しさは、言うまでもない。", "cq": "言うまでもない", "cd": ["今さら遅い", "珍しい", "さっぱりしている"]},
  {"id": "ka9", "subj": "kobun", "cat": "kb_adj", "w": "うたてし", "r": "うたてし（ク）", "m": "いやだ・情けない・ひどい・気味が悪い", "tip": "事態がどんどん悪い方向へ進んで不快になる感じ。", "ex": "[[うたて]]ある人の心かな。", "tr": "いやで情けない人の心だなあ。", "cq": "いやで情けない", "cd": ["歌がうまい", "とても嬉しい", "堂々としている"]},
  {"id": "ka10", "subj": "kobun", "cat": "kb_adj", "w": "あいなし", "r": "あいなし（ク）", "m": "つまらない・わけがわからない・不都合だ", "tip": "「あやなし」の音変化。道理に合わず面白くない・気が利かないの意。", "ex": "[[あいなく]]涙ぞこぼるる。", "tr": "わけもなく涙がこぼれる。", "cq": "わけもなく・つまらなく", "cd": ["愛らしい", "ちょうどよい", "頼りになる"]},
  {"id": "ka11", "subj": "kobun", "cat": "kb_adj", "w": "めざまし", "r": "めざまし（シク）", "m": "驚くほど素晴らしい・心外だ（あきれる）", "tip": "「目が覚めるほど」が原義。プラスにもマイナスにも使われる。", "ex": "[[めざまし]]きまでよく弾き給ふ。", "tr": "驚くほど見事に琴をお弾きになる。", "cq": "驚くほど見事だ", "cd": ["眠くてたまらない", "目立たない", "みっともない"]},
  {"id": "ka12", "subj": "kobun", "cat": "kb_adj", "w": "かたはらいたし", "r": "かたはらいたし（ク）", "m": "恥ずかしい・気の毒だ・（人の言動が）見苦しい", "tip": "そばで見ていてハラハラする・いたたまれない気持ち。", "ex": "人のあわつるさま、いと[[かたはらいたし]]。", "tr": "人が慌てる様子は、そばで見ていて見苦しい（気の毒だ）。", "cq": "見ていて気の毒だ", "cd": ["体が痛い", "とても誇らしい", "退屈である"]},
  {"id": "ka13", "subj": "kobun", "cat": "kb_adj", "w": "心もとなし", "r": "心もとなし（ク）", "m": "じれったい・待ち遠しい・不安だ・はっきりしない", "tip": "「心もとない」だけでなく、早く知りたいという「じれったさ」が頻出。", "ex": "返事の遅きこそ[[心もとなけれ]]。", "tr": "返事が遅いのは本当にじれったい。", "cq": "じれったい・待ち遠しい", "cd": ["安心できる", "冷淡だ", "満足だ"]},
  {"id": "ka14", "subj": "kobun", "cat": "kb_adj", "w": "やむごとなし", "r": "やむごとなし（ク）", "m": "高貴だ・尊い・格別だ・放っておけない", "tip": "「止む事無し＝そのままにしておけないほど大切・尊い」。", "ex": "いと[[やむごとなき]]際の人。", "tr": "たいへん身分の高い（高貴な）人。", "cq": "高貴な・尊い", "cd": ["仕方がない", "つまらない", "貧しい"]},
  {"id": "ka15", "subj": "kobun", "cat": "kb_adj", "w": "あたらし", "r": "あたらし（シク）", "m": "もったいない・惜しい（惜し）", "tip": "現代語の「新しい」は古文では「あらたし」。「あたらし」は「惜しい」！", "ex": "[[あたら]]命を捨て給ふな。", "tr": "もったいない命をお捨てになるな。", "cq": "もったいない・惜しい", "cd": ["新品の", "愚かな", "悲しい"]},
  {"id": "ka16", "subj": "kobun", "cat": "kb_adj", "w": "いみじ", "r": "いみじ（シク）", "m": "たいへんだ・非常に素晴らしい・ひどい", "tip": "程度の甚だしさを表す最強の形容詞。文脈でプラス・マイナス両用。", "ex": "[[いみじ]]く泣き給ふ。", "tr": "ひどくお泣きになる。", "cq": "ひどく・非常に", "cd": ["少しばかり", "わざとらしく", "静かに"]},
  {"id": "ka17", "subj": "kobun", "cat": "kb_adj", "w": "つれなし", "r": "つれなし（ク）", "m": "冷淡だ・平気だ・何食わぬ顔だ", "tip": "「連れ無し＝相手と調和しない」から、冷たい・無関心・平然としている意。", "ex": "[[つれなく]]知らぬ顔にて過ぐ。", "tr": "何食わぬ顔で素通りする。", "cq": "何食わぬ顔で", "cd": ["寂しそうに", "優しく", "慌てて"]},
  {"id": "ka18", "subj": "kobun", "cat": "kb_adj", "w": "すさまじ", "r": "すさまじ（シク）", "m": "興ざめだ・ものすごい・荒涼としている", "tip": "季節外れや期待外れでしらける「興ざめだ」が最頻出。", "ex": "冬の月こそ[[すさまじ]]けれ。", "tr": "冬の月は（寒々として）興ざめだ。", "cq": "興ざめだ・寒々しい", "cd": ["とても美しい", "恐ろしいほど立派だ", "賑やかだ"]},
  {"id": "ka19", "subj": "kobun", "cat": "kb_adj", "w": "なまめかし", "r": "なまめかし（シク）", "m": "上品で優美だ・みずみずしく美しい", "tip": "現代語の「艶めかしい（色っぽい）」ではなく、平安文学では「上品な美」。", "ex": "若く[[なまめかし]]き御姿。", "tr": "若々しく上品で優美なお姿。", "cq": "上品で優美だ", "cd": ["いやらしい", "派手で下品だ", "年老いている"]},
  {"id": "ka20", "subj": "kobun", "cat": "kb_adj", "w": "むつかし", "r": "むつかし（シク）", "m": "気味が悪い・うっとうしい・面倒だ・むさくるしい", "tip": "「難しい」ではなく、不快・気味が悪い・面倒くさいの意。", "ex": "暗き森の中、いと[[むつかし]]。", "tr": "暗い森の中は、たいへん気味が悪い。", "cq": "気味が悪い", "cd": ["理解しにくい", "楽しい", "輝かしい"]},
  {"id": "kad1", "subj": "kobun", "cat": "kb_adv", "w": "え〜ず", "r": "え〜ず（陳述）", "m": "〜できない（不可能）", "tip": "「え」＋打消（ず・じ・まじ等）で必ず「〜できない」。", "ex": "悲しみに[[え]]堪へ[[ず]]。", "tr": "悲しみに堪えることができない。", "cq": "堪えることができない", "cd": ["ようやく堪えた", "かえって堪えた", "まったく堪えない"]},
  {"id": "kad2", "subj": "kobun", "cat": "kb_adv", "w": "さらに〜ず", "r": "さらに〜ず（陳述）", "m": "まったく〜ない（全否定）", "tip": "「さらに」単体なら「改めて」、打消と組むと「決して〜ない」。", "ex": "[[さらに]]音も[[せざり]]けり。", "tr": "まったく音もしなかった。", "cq": "まったく音もしなかった", "cd": ["改めて音がした", "ますます音がした", "今さら音がしない"]},
  {"id": "kad3", "subj": "kobun", "cat": "kb_adv", "w": "かつは", "r": "かつは（接続・副）", "m": "一方では・そのうえ（また）", "tip": "2つの理由や心情を並べて「一つには〜、また一方では〜」と展開。", "ex": "[[かつは]]世の聞こえも憚りあり。", "tr": "一方では世間の評判も気がかりだ。", "cq": "一方では・そのうえ", "cd": ["かつては", "辛うじて", "たちまち"]},
  {"id": "kad4", "subj": "kobun", "cat": "kb_adv", "w": "おほかた", "r": "おほかた（副・名）", "m": "だいたい・おおむね / まったく（＋打消）", "tip": "打消を伴うと「まったく〜ない」になる点に注意。", "ex": "[[おほかた]]人影も見え[[ず]]。", "tr": "まったく人影も見えない。", "cq": "まったく〜ない", "cd": ["たくさんの人が", "ほとんどすべて", "だいたいのところ"]},
  {"id": "kad5", "subj": "kobun", "cat": "kb_adv", "w": "つゆ〜ず", "r": "つゆ〜ず（陳述）", "m": "少しも〜ない・まったく〜ない", "tip": "露の一滴ほども〜ない、という強調の陳述副詞。", "ex": "[[つゆ]]疑ふ心[[なし]]。", "tr": "少しも疑う心がない。", "cq": "少しも〜ない", "cd": ["いつも疑う", "ようやく疑う", "ひそかに疑う"]},
  {"id": "kad6", "subj": "kobun", "cat": "kb_adv", "w": "をさをさ〜ず", "r": "をさをさ〜ず（陳述）", "m": "ほとんど〜ない・めったに〜ない", "tip": "「つゆ〜ず（まったく）」より少し弱く「ほとんど〜ない」。肯定なら「しっかり」。", "ex": "人にも[[をさをさ]]会ひ給は[[ず]]。", "tr": "人にもほとんどお会いにならない。", "cq": "ほとんど〜ない", "cd": ["まったく会わない", "よくお会いになる", "必ずお会いになる"]},
  {"id": "kad7", "subj": "kobun", "cat": "kb_adv", "w": "いかで", "r": "いかで（疑問・反語・願望）", "m": "どうやって・どうして / なんとかして（願望）", "tip": "文末に推量（む・らむ）なら疑問・反語、願望（ばや・なむ）なら「なんとかして」。", "ex": "[[いかで]]見奉らばや。", "tr": "なんとかしてお会い申し上げたい。", "cq": "なんとかして", "cd": ["なぜ〜か", "いつごろ", "とても"]},
  {"id": "kad8", "subj": "kobun", "cat": "kb_adv", "w": "など（か）", "r": "など（疑問・反語）", "m": "どうして・なぜ（疑問・反語）", "tip": "「などて」も同じ。現代語の「〜など」と区別すること。", "ex": "[[など]]かくは泣き給ふぞ。", "tr": "どうしてそのように泣きなさるのか。", "cq": "どうして・なぜ", "cd": ["〜など", "どのように", "いつ"]},
  {"id": "kad9", "subj": "kobun", "cat": "kb_adv", "w": "もし", "r": "もし（副）", "m": "ひょっとして・もしかすると / もしも（仮定）", "tip": "古文の「もし」は疑問文中で「ひょっとして〜か」の意味になることが多い。", "ex": "[[もし]]御心や変はり給はむ。", "tr": "ひょっとしてお心が変わりなさるだろうか。", "cq": "ひょっとして", "cd": ["もちろん", "たちまち", "ようやく"]},
  {"id": "kad10", "subj": "kobun", "cat": "kb_adv", "w": "あなかしこ", "r": "あなかしこ（感動・副）", "m": "決して（〜するな）・なんと恐れ多い・謹んで", "tip": "禁止「な〜そ」と呼応して「決して〜するな」。手紙の結びなら「敬具」。", "ex": "[[あなかしこ]]、人に語り給ふな。", "tr": "決して、人に話しなさるな。", "cq": "決して〜するな", "cd": ["なんと賢い", "さようなら", "おお素晴らしい"]},
  {"id": "kad11", "subj": "kobun", "cat": "kb_adv", "w": "せめて", "r": "せめて（副）", "m": "無理に・強いて・しいて / 切実に", "tip": "現代語の「少なくとも」ではなく、「無理やり・どうしても」が本来の意味。", "ex": "[[せめて]]問ひ給へば答へつ。", "tr": "無理にお尋ねになるので答えた。", "cq": "無理に・強いて", "cd": ["少なくとも", "ようやく", "ひそかに"]},
  {"id": "kad12", "subj": "kobun", "cat": "kb_adv", "w": "やうやう", "r": "やうやう（副）", "m": "だんだん・しだいに / ようやく", "tip": "「やっと（ようやく）」だけでなく「だんだん（次第に）」の訳も超重要。", "ex": "空[[やうやう]]白みゆく。", "tr": "空がだんだん白んでいく。", "cq": "だんだん・しだいに", "cd": ["突然に", "すでに", "まったく"]},
  {"id": "kad13", "subj": "kobun", "cat": "kb_adv", "w": "なほ", "r": "なほ（副）", "m": "やはり・それでもやはり・いっそう", "tip": "逆接を受けて「それでもやはり」と展開する文脈が非常に多い。", "ex": "されど[[なほ]]忘るる世なし。", "tr": "けれどもやはり忘れる時がない。", "cq": "それでもやはり", "cd": ["すぐに", "少しも", "もともと"]},
  {"id": "kad14", "subj": "kobun", "cat": "kb_adv", "w": "ただ〜", "r": "ただ〜（副）", "m": "ひたすら・ただもう・ほんの", "tip": "「ただ泣く」「ただ頼む」など、他のことは考えずひたすら、の意。", "ex": "[[ただ]]涙のみこぼる。", "tr": "ひたすら涙ばかりがこぼれる。", "cq": "ひたすら", "cd": ["無料で", "やっと", "すぐに"]},
  {"id": "kad15", "subj": "kobun", "cat": "kb_adv", "w": "おのづから", "r": "おのづから（副）", "m": "自然と・ひとりでに・たまたま", "tip": "「自然と」と「偶然・たまたま」の2つの意味を押さえる。", "ex": "[[おのづから]]知る人もありなむ。", "tr": "自然と知る人もきっといるだろう。", "cq": "自然と", "cd": ["自分から進んで", "無理やり", "決して"]},
  {"id": "kad16", "subj": "kobun", "cat": "kb_adv", "w": "さすがに", "r": "さすがに（副）", "m": "そうはいうもののやはり・とはいえ", "tip": "逆接の気持ちを含みつつ肯定する接続的な副詞。", "ex": "[[さすがに]]捨てがたくて留まりぬ。", "tr": "そうはいうもののやはり捨てにくくて留まった。", "cq": "そうはいうもののやはり", "cd": ["立派なことに", "もちろん", "たちまち"]},
  {"id": "kad17", "subj": "kobun", "cat": "kb_adv", "w": "まして", "r": "まして（副）", "m": "いうまでもなく・なおさら", "tip": "前の事柄を挙げて「Aでさえそうなのだから、ましてBはなおさら」と強める。", "ex": "[[まして]]幼き人は堪へがたし。", "tr": "まして幼い子は堪えがたい。", "cq": "なおさら", "cd": ["反対に", "たまたま", "しだいに"]},
  {"id": "kad18", "subj": "kobun", "cat": "kb_adv", "w": "なかなか", "r": "なかなか（副）", "m": "かえって・むしろ / 中途半端に・なまじ", "tip": "現代語の「とても」ではなく、古文では「かえって・なまじ」が鉄則！", "ex": "見ぬよりは[[なかなか]]苦し。", "tr": "見ないよりはかえって苦しい。", "cq": "かえって・なまじ", "cd": ["非常に", "なかなか〜ない", "やっと"]},
  {"id": "kad19", "subj": "kobun", "cat": "kb_adv", "w": "いとど", "r": "いとど（副）", "m": "いっそう・ますます", "tip": "「いと（とても）」が重なった語。すでに〜なのにさらにいっそう、の意。", "ex": "雨降りて[[いとど]]寂し。", "tr": "雨が降っていっそう寂しい。", "cq": "いっそう・ますます", "cd": ["少しも", "初めて", "たちまち"]},
  {"id": "kad20", "subj": "kobun", "cat": "kb_adv", "w": "かくて", "r": "かくて（接）", "m": "こうして・このようにして", "tip": "指示語「かく（このように）」＋「て」。場面転換や要約のつなぎ。", "ex": "[[かくて]]三年ばかり過ぎぬ。", "tr": "こうして三年ほど過ぎた。", "cq": "こうして", "cd": ["けれども", "それなのに", "なぜなら"]},
  {"id": "kk1", "subj": "kobun", "cat": "kb_keigo", "w": "奏す／啓す", "r": "そうす／けいす（謙譲）", "m": "奏す：帝・上皇へ申し上げる / 啓す：中宮・東宮へ", "tip": "最高級の謙譲語。誰に申し上げているかで人物関係が確定する。", "ex": "大臣、帝にこの由を[[奏し]]給ふ。", "tr": "大臣が帝にこの事情を申し上げなさる。", "cq": "（帝に）申し上げる", "cd": ["（帝が）おっしゃる", "（帝が）ご覧になる", "（大臣が）お聞きになる"]},
  {"id": "kk2", "subj": "kobun", "cat": "kb_keigo", "w": "給ふ（四段 vs 下二段）", "r": "たまふ", "m": "四段：〜なさる（尊敬） / 下二段：〜させていただく（謙譲）", "tip": "下二段「給ふ」は「思ふ・見る・聞く」に付き、会話・心内文に多い。", "ex": "いと悲しく思ひ[[給ふる]]なり。", "tr": "たいへん悲しく存じ上げるのです。", "cq": "謙譲（〜存じ上げる）", "cd": ["尊敬（お思いになる）", "丁寧（〜でございます）", "自発（思わず〜する）"]},
  {"id": "kk3", "subj": "kobun", "cat": "kb_keigo", "w": "男もす[[なる]]日記", "r": "なり（伝聞推定 vs 断定）", "m": "終止形（ラ変連体）＋なり＝伝聞・推定「〜という・〜そうだ」", "tip": "「す」はサ変終止形なので伝聞推定。体言・連体形なら断定。", "ex": "男もす[[なる]]日記といふものを。", "tr": "男も書くという日記というものを。", "cq": "伝聞・推定の「なり」", "cd": ["断定の「なり」", "形容動詞の語尾", "ラ変動詞「成る」"]},
  {"id": "kk4", "subj": "kobun", "cat": "kb_keigo", "w": "おほす／のたまふ", "r": "おほす／のたまふ（尊敬）", "m": "おっしゃる・お命じになる（尊敬）", "tip": "「仰す」「宣ふ」。「言ふ」の尊敬語。命令の文脈も多い。", "ex": "帝、かく[[のたまふ]]。", "tr": "帝が、このようにおっしゃる。", "cq": "おっしゃる", "cd": ["申し上げる", "お聞きになる", "ご覧になる"]},
  {"id": "kk5", "subj": "kobun", "cat": "kb_keigo", "w": "御覧ず", "r": "ごらんず（サ変・尊敬）", "m": "ご覧になる（尊敬）", "tip": "「見る」の最高級に近い尊敬語。補助動詞「〜て御覧ず」は「〜してみる」の尊敬。", "ex": "帝、この文を[[御覧じ]]て笑み給ふ。", "tr": "帝はこの手紙をご覧になってお笑いになる。", "cq": "ご覧になって", "cd": ["お見せになって", "お読みになって", "お書きになって"]},
  {"id": "kk6", "subj": "kobun", "cat": "kb_keigo", "w": "聞こし召す", "r": "きこしめす（サ四・尊敬）", "m": "お聞きになる・召し上がる・お治めになる", "tip": "「聞く」「飲む・食う」「統治する」の尊敬語。文脈で訳し分ける。", "ex": "帝、この由を[[聞こし召し]]て驚く。", "tr": "帝はこの事情をお聞きになってお驚きになる。", "cq": "お聞きになって", "cd": ["申し上げて", "ご覧になって", "お思いになって"]},
  {"id": "kk7", "subj": "kobun", "cat": "kb_keigo", "w": "おぼしめす", "r": "おぼしめす（サ四・尊敬）", "m": "お思いになる・お考えになる（尊敬）", "tip": "「思ふ」の最高級尊敬語。「おぼす」より敬意が高い。", "ex": "母宮、深く[[おぼしめし]]嘆く。", "tr": "母宮が深くお思いになってお嘆きになる。", "cq": "お思いになり", "cd": ["申し上げ", "ご覧になり", "おっしゃり"]},
  {"id": "kk8", "subj": "kobun", "cat": "kb_keigo", "w": "奉る（本動詞／補助動詞）", "r": "たてまつる（謙譲）", "m": "本動詞：差し上げる / 補助動詞：〜申し上げる", "tip": "「乗る・着る」の尊敬語になる例外もある点に注意（御車に奉る）。", "ex": "御文を[[奉り]]給ふ。", "tr": "お手紙を差し上げなさる。", "cq": "差し上げなさる", "cd": ["お受け取りになる", "お書きになる", "ご覧になる"]},
  {"id": "kk9", "subj": "kobun", "cat": "kb_keigo", "w": "聞こゆ（本動詞／補助動詞）", "r": "きこゆ（謙譲）", "m": "本動詞：申し上げる / 補助動詞：〜申し上げる", "tip": "「言ふ」の謙譲語。また「聞こえる（ヤ下二の普通動詞）」との見分けに注意。", "ex": "姫君に語り[[聞こえ]]給ふ。", "tr": "姫君にお話し申し上げなさる。", "cq": "お話し申し上げ", "cd": ["お聞きになり", "おっしゃり", "ご覧になり"]},
  {"id": "kk10", "subj": "kobun", "cat": "kb_keigo", "w": "参る", "r": "まゐる（ラ四・謙譲）", "m": "参上する・差し上げる（飲食・乗物・仕える）", "tip": "「行く・来る」の謙譲だけでなく「差し上げる（御酒参る）」の意も頻出。", "ex": "宮の御前に[[参り]]ぬ。", "tr": "宮のお前に参上した。", "cq": "参上した", "cd": ["おいでになった", "退出した", "おっしゃった"]},
  {"id": "kk11", "subj": "kobun", "cat": "kb_keigo", "w": "侍り／候ふ", "r": "はべり／さぶらふ（丁寧・謙譲）", "m": "丁寧：〜あります・ます / 謙譲：お仕えする・控える", "tip": "会話文・手紙文にあれば丁寧語。貴人のそばに「控える」なら謙譲。", "ex": "この山里に住み[[侍り]]。", "tr": "この山里に住んでおります。", "cq": "住んでおります（丁寧）", "cd": ["お住みになる（尊敬）", "住み申し上げる（謙譲）", "住んでいた（過去）"]},
  {"id": "kk12", "subj": "kobun", "cat": "kb_keigo", "w": "せ給ふ／させ給ふ", "r": "せたふ／させたふ（二重尊敬）", "m": "〜あそばす・〜ていらっしゃる（最高敬語）", "tip": "尊敬の助動詞「す・さす」＋尊敬の補助動詞「給ふ」。天皇・皇族・摂関クラスに使う。", "ex": "帝、涙を流し[[させ給ふ]]。", "tr": "帝は涙をお流しあそばす。", "cq": "お流しあそばす（最高敬意）", "cd": ["お流しになるよう命じる", "お流し申し上げる", "自然とお流しになる"]},
  {"id": "kk13", "subj": "kobun", "cat": "kb_keigo", "w": "花咲か[[ぬ]]", "r": "ぬ（打消 vs 完了）", "m": "未然形＋「ぬ」＝打消「ず」の連体形", "tip": "連用形＋「ぬ」なら完了「〜てしまった」。直前の活用形で一発判定。", "ex": "月やあら[[ぬ]]。", "tr": "月が昔と同じでないことがあろうか。", "cq": "打消「ず」の連体形", "cd": ["完了「ぬ」の終止形", "完了「ぬ」の連体形", "ナ変動詞の活用語尾"]},
  {"id": "kk14", "subj": "kobun", "cat": "kb_keigo", "w": "花咲き[[ぬ]]", "r": "ぬ（完了）", "m": "連用形＋「ぬ」＝完了「〜てしまった」・強意", "tip": "「咲き」が連用形なので完了の助動詞「ぬ」の終止形。", "ex": "春の夜も明け[[ぬ]]。", "tr": "春の夜も明けてしまった。", "cq": "完了「ぬ」の終止形", "cd": ["打消「ず」の連体形", "打消「ず」の終止形", "過去の助動詞「き」"]},
  {"id": "kk15", "subj": "kobun", "cat": "kb_keigo", "w": "〜[[なむ]]（3種の識別）", "r": "なむ", "m": "未然＋なむ(文末)＝願望 / 連用＋な＋む＝強意推量 / 文中＝係助詞", "tip": "位置（文中か文末か）と直前の活用形（未然か連用か）で完全識別。", "ex": "早く帰り[[なむ]]（文末・連用形接続）。", "tr": "早く帰ってしまおう（きっと帰るだろう）。", "cq": "強意「ぬ」＋推量「む」", "cd": ["他への願望の終助詞", "強調の係助詞", "ナ変動詞「死ぬ」"]},
  {"id": "kk16", "subj": "kobun", "cat": "kb_keigo", "w": "〜[[ばや]]／[[てしか]]", "r": "ばや／てしか（願望終助詞）", "m": "ばや：自分が〜たい（未然形接続） / てしか：〜たいものだ（連用形接続）", "tip": "「ばや＝自己の願望」「なむ＝他への願望」の対比は共通テスト定番。", "ex": "いかで都へ帰り[[ばや]]。", "tr": "なんとかして都へ帰りたいものだ。", "cq": "自己の願望（〜たい）", "cd": ["他への願望（〜てほしい）", "反語（どうして〜か）", "仮定条件（〜ならば）"]},
  {"id": "kk17", "subj": "kobun", "cat": "kb_keigo", "w": "〜[[ましかば]]〜[[まし]]", "r": "まし（反実仮想）", "m": "もし〜だったなら、〜だっただろうに", "tip": "「ましかば〜まし」「せば〜まし」＝事実に反する仮想。", "ex": "世の中に絶えて桜のなか[[らましかば]]。", "tr": "もし世の中に桜がまったくなかったならば。", "cq": "反実仮想「〜だったなら」", "cd": ["単なる推量「〜だろう」", "強い意志「〜しよう」", "過去回想「〜たそうだ」"]},
  {"id": "kk18", "subj": "kobun", "cat": "kb_keigo", "w": "〜[[らむ]]（現在推量）", "r": "らむ（終止形接続）", "m": "今ごろ〜ているだろう（現在推量・原因推量）", "tip": "目に見えない現在の状況を推量。疑問語と一緒なら「どうして〜ているのか」。", "ex": "故郷の母は今ごろ寝[[らむ]]。", "tr": "故郷の母は今ごろ寝ているだろう。", "cq": "今ごろ〜ているだろう", "cd": ["過去の原因推量「〜たのだろう」", "未来の推量「〜だろう」", "伝聞「〜そうだ」"]},
  {"id": "kk19", "subj": "kobun", "cat": "kb_keigo", "w": "〜[[けむ]]（過去推量）", "r": "けむ（連用形接続）", "m": "昔〜ただろう・〜たのだろうか（過去推量）", "tip": "「らむ」の過去版。「なぜ〜たのだろう」と過去の原因推量も多い。", "ex": "昔の人いかに思ひ[[けむ]]。", "tr": "昔の人はどのように思ったのだろうか。", "cq": "〜たのだろうか（過去推量）", "cd": ["今ごろ〜ているだろう", "〜てしまった", "〜にちがいない"]},
  {"id": "kk20", "subj": "kobun", "cat": "kb_keigo", "w": "〜[[めり]]／[[らし]]", "r": "めり／らし（終止形接続）", "m": "めり：〜ようだ（視覚的推定・婉曲） / らし：〜らしい（根拠ある推定）", "tip": "「めり」は目で見た婉曲、「らし」は確かな根拠に基づく推定（和歌に多い）。", "ex": "春過ぐ[[らし]]。", "tr": "春が過ぎたらしい（根拠ある推定）。", "cq": "根拠ある推定（〜らしい）", "cd": ["単なる伝聞", "打消の推量", "強い命令"]},
  {"id": "nh1", "subj": "kanbun", "cat": "kn_hango", "w": "豈〜乎 / 哉", "r": "あに〜んや", "m": "どうして〜だろうか（いや、〜ない）", "tip": "反語の王道。「豈」を見たら文末の推量＋「や」を補って反語訳。", "ex": "[[豈]]図らん[[や]]、今日此に遇はんとは。", "tr": "どうして思っただろうか、今日ここで出会おうとは。", "cq": "どうして〜だろうか", "cd": ["なんと〜ではないか", "〜するのがよい", "まだ〜しない"]},
  {"id": "nh2", "subj": "kanbun", "cat": "kn_hango", "w": "不亦〜乎", "r": "また〜ずや", "m": "なんと〜ではないか（詠嘆）", "tip": "「否定＋疑問（乎）」は詠嘆になりやすい。『論語』冒頭が典型。", "ex": "学而時習之、[[不亦]]説[[乎]]。", "tr": "学んで時に之を習ふ、またよろこばしからずや。", "cq": "なんと嬉しいことではないか", "cd": ["また嬉しくないだろうか", "嬉しくもない", "決して嬉しくない"]},
  {"id": "nh3", "subj": "kanbun", "cat": "kn_hango", "w": "無乃〜乎", "r": "むしろ〜ならずや", "m": "ひょっとして〜ではないだろうか（強い推測）", "tip": "「無」と「乎」が呼応して婉曲な断定・推測を作る超頻出句形。", "ex": "[[無乃]]不可[[乎]]。", "tr": "ひょっとしていけないのではないだろうか。", "cq": "〜ではないだろうか", "cd": ["〜してはいけない", "決して〜ない", "〜するよりほかない"]},
  {"id": "nh4", "subj": "kanbun", "cat": "kn_hango", "w": "何〜為 / 何以〜為", "r": "なんぞ〜をなさん", "m": "どうして〜しようか・何の役に立とうか（反語）", "tip": "文末の「為」が「をなさん」と読まれるときは反語になる。", "ex": "[[何]]以文[[為]]。", "tr": "何の文を以て為さん（文など何になろうか）。", "cq": "何になろうか（反語）", "cd": ["なぜ文を作るのか", "文を作るために", "文をもって〜させる"]},
  {"id": "nh5", "subj": "kanbun", "cat": "kn_hango", "w": "敢不〜乎", "r": "あへて〜ざらんや", "m": "どうして〜しないだろうか（いや、必ず〜する）", "tip": "「不敢〜（あへて〜ず）」との語順違いに注意！", "ex": "[[敢不]]尽力[[乎]]。", "tr": "どうして力を尽くさないだろうか（必ず尽くす）。", "cq": "どうして〜しないだろうか", "cd": ["決して力を尽くさない", "力を尽くすべきではない", "まだ力を尽くさない"]},
  {"id": "nh6", "subj": "kanbun", "cat": "kn_hango", "w": "誰〜者 / 孰〜", "r": "たれか〜ものぞ", "m": "いったい誰が〜だろうか（いや、誰も〜ない）", "tip": "疑問詞＋反語文脈。誰が〜できようか、誰もできない。", "ex": "[[誰]]能出不由戸[[者]]。", "tr": "誰か能く出づるに戸に由らざる者ぞ。", "cq": "誰が〜しないだろうか", "cd": ["誰かが出る", "誰にもわからない", "誰もが出た"]},
  {"id": "nh7", "subj": "kanbun", "cat": "kn_hango", "w": "安〜乎 / 焉〜哉", "r": "いづくんぞ〜んや", "m": "どうして〜だろうか（いや、〜ない）", "tip": "「安・悪・焉・寧」が文頭で反語を作るときは「いづくんぞ」と読む！", "ex": "燕雀[[安]]知鴻鵠之志[[哉]]。", "tr": "燕雀いづくんぞ鴻鵠の志を知らんや。", "cq": "どうして知ろうか", "cd": ["どこで知るのか", "安らかに知る", "知るのがよい"]},
  {"id": "nh8", "subj": "kanbun", "cat": "kn_hango", "w": "何如 / 如何", "r": "いかん", "m": "どうであるか・どうしたらよいか（疑問）", "tip": "「奈何」も同じ。「Aをいかんせん（Aをどうしようか）」も頻出。", "ex": "子以て[[何如]]と為す。", "tr": "あなたはこれをどうお思いになりますか。", "cq": "どう思うか", "cd": ["どうして〜ないのか", "なんと素晴らしい", "それゆえに"]},
  {"id": "nh9", "subj": "kanbun", "cat": "kn_hango", "w": "如〜何", "r": "〜をいかんせん", "m": "〜をどうしようか（どうにもならない）", "tip": "「如A何」はAを間に挟んで「Aをいかんせん」と読む重要形。", "ex": "[[如]]蒼生[[何]]。", "tr": "蒼生（人民）をいかんせん（どうしようか）。", "cq": "人民をどうしようか", "cd": ["人民のようだ", "人民に及ばない", "人民のためになる"]},
  {"id": "nh10", "subj": "kanbun", "cat": "kn_hango", "w": "盍〜", "r": "なんぞ〜ざる", "m": "どうして〜しないのか（疑問・反語・勧誘）", "tip": "「盍（なんぞ〜ざる）」は1文字で「何不」の意味。", "ex": "[[盍]]各言爾志。", "tr": "なんぞおのおの爾の志を言はざる。", "cq": "どうして言わないのか", "cd": ["どうして言うのか", "決して言うな", "言わないほうがよい"]},
  {"id": "nh11", "subj": "kanbun", "cat": "kn_hango", "w": "豈独〜乎", "r": "あにただ〜のみならんや", "m": "どうしてただ〜だけだろうか（いや、それだけではない）", "tip": "「豈＋独・唯・特・徒〜乎」＝反語＋限定の組み合わせ。", "ex": "[[豈]]独此のみならん[[や]]。", "tr": "どうしてただこれだけだろうか。", "cq": "ただこれだけだろうか", "cd": ["これだけに限る", "これさえもできない", "これほどではない"]},
  {"id": "nh12", "subj": "kanbun", "cat": "kn_hango", "w": "独〜乎 / 唯〜哉", "r": "ひとり〜んや", "m": "どうして〜だけだろうか（いや、〜だけではない）", "tip": "「独」を「ひとり〜んや」と反語で読むパターン。", "ex": "[[独]]君のみならん[[や]]。", "tr": "どうしてあなただけだろうか。", "cq": "あなただけだろうか", "cd": ["あなた一人だけだ", "一人でいる", "孤独である"]},
  {"id": "nh13", "subj": "kanbun", "cat": "kn_hango", "w": "況〜乎", "r": "いはんや〜をや", "m": "まして〜はなおさらだ（抑揚）", "tip": "「Aでさえそうだ、ましてBはなおさら」の「況」は反語的強調から派生。", "ex": "[[況]]於人[[乎]]。", "tr": "いはんや人に於いてをや。", "cq": "まして人においてはなおさらだ", "cd": ["人と同じだ", "人とは限らない", "人より劣る"]},
  {"id": "nh14", "subj": "kanbun", "cat": "kn_hango", "w": "非〜乎", "r": "〜にあらずや", "m": "〜ではないか（詠嘆・確認）", "tip": "「非〜乎（〜にあらずや）」は詠嘆・強い確認。", "ex": "此[[非]]君子[[乎]]。", "tr": "これ君子にあらずや（なんと立派な君子ではないか）。", "cq": "君子ではないか", "cd": ["君子ではない", "君子になれない", "君子であるはずがない"]},
  {"id": "nh15", "subj": "kanbun", "cat": "kn_hango", "w": "哉 / 乎 / 夫", "r": "かな", "m": "なんと〜であることよ（詠嘆）", "tip": "文末の「哉・乎・夫」が「〜かな」と訓読されるときは詠嘆。", "ex": "快[[哉]]。", "tr": "快なるかな（なんと愉快なことよ）。", "cq": "なんと愉快なことよ", "cd": ["愉快だろうか", "愉快ではない", "愉快にせよ"]},
  {"id": "nh16", "subj": "kanbun", "cat": "kn_hango", "w": "善哉", "r": "よしかな / ぜんかな", "m": "なんと立派なことよ（感嘆・賛美）", "tip": "「善哉」は「よしかな」または「ぜんかな」と読み相手を褒める。", "ex": "[[善哉]]、子之言。", "tr": "よきかな、子の言（なんと見事なあなたの言葉よ）。", "cq": "なんと見事な", "cd": ["良いだろうか", "良くない", "よく言え"]},
  {"id": "nh17", "subj": "kanbun", "cat": "kn_hango", "w": "孰与 A B", "r": "AとBといづれぞ", "m": "AとBとどちらが〜か（疑問比較）", "tip": "「A孰与B」の語順もある。「いづれ」で比較疑問。", "ex": "我[[孰与]]城北徐公美。", "tr": "我と城北の徐公といづれか美なる。", "cq": "どちらが美しいか", "cd": ["私に及ばない", "私と同じだ", "私より美しい"]},
  {"id": "nh18", "subj": "kanbun", "cat": "kn_hango", "w": "何為 / 何故", "r": "なんすれぞ / なにゆゑに", "m": "どうして・なぜ〜するのか（疑問）", "tip": "「何為」は「なんすれぞ（どうして）」と読むのが漢文の約束。", "ex": "子[[何為]]来此。", "tr": "子なんすれぞ此に来れる。", "cq": "どうして来たのか", "cd": ["何をするために", "誰が来たのか", "いつ来たのか"]},
  {"id": "nh19", "subj": "kanbun", "cat": "kn_hango", "w": "得無〜乎", "r": "〜なきを得んや", "m": "ひょっとして〜ではないだろうか（推測）", "tip": "「無乃〜乎」と並ぶ推測句形。「〜ないことがあろうか→きっと〜だ」。", "ex": "[[得無]]病[[乎]]。", "tr": "病むなきを得んや（ひょっとして病気ではないか）。", "cq": "病気ではないだろうか", "cd": ["病気が治った", "病気になってはいけない", "病気にならない"]},
  {"id": "nh20", "subj": "kanbun", "cat": "kn_hango", "w": "悲夫 / 惜哉", "r": "かなしいかな / をしいかな", "m": "ああ悲しいことよ / ああ惜しいことよ（詠嘆）", "tip": "2字の詠嘆定型句。「悲夫」の「夫」は「かな」と読む。", "ex": "[[悲夫]]、此の人にして此の疾有り。", "tr": "悲しいかな、この人にしてこの病あり。", "cq": "ああ悲しいことよ", "cd": ["悲しむ夫", "悲しいだろうか", "悲しむべきだ"]},
  {"id": "ni1", "subj": "kanbun", "cat": "kn_hitei", "w": "未〜（再読）", "r": "いまだ〜ず", "m": "まだ〜ない", "tip": "1度目は「いまだ」、2度目は文末で「ず」と再読する。", "ex": "[[未]]だ之を聞か[[ず]]。", "tr": "まだこれを聞いていない。", "cq": "まだ聞いていない", "cd": ["もはや聞かない", "決して聞かない", "すでに聞いた"]},
  {"id": "ni2", "subj": "kanbun", "cat": "kn_hitei", "w": "不敢〜", "r": "あへて〜ず", "m": "どうしても〜しようとしない・思い切って〜しない", "tip": "「敢不〜」との語順違いに注意！", "ex": "民[[不敢]]言。", "tr": "民は思い切って口に出そうとしない。", "cq": "思い切って言おうとしない", "cd": ["どうして言わないだろうか", "いつも言うわけではない", "言うに及ばない"]},
  {"id": "ni3", "subj": "kanbun", "cat": "kn_hitei", "w": "不常 / 不必", "r": "つねには〜ず / かならずしも〜ず", "m": "いつも〜とは限らない / 必ず〜とは限らない（部分否定）", "tip": "「否定語＋全部語（常・必・皆・尽）」の語順なら【部分否定】。", "ex": "勝敗は[[不必]]ずしも兵の多きに在ら[[ず]]。", "tr": "勝敗は必ずしも兵の多さにあるとは限らない。", "cq": "必ずしも〜とは限らない", "cd": ["決して〜ない（全否定）", "いつも〜する", "まったく〜しない"]},
  {"id": "ni4", "subj": "kanbun", "cat": "kn_hitei", "w": "常不 / 必不", "r": "つねに〜ず / かならず〜ず", "m": "いつも〜ない / 決して〜ない（全否定）", "tip": "「全部語＋否定語」の語順なら【全否定】。「不常」と真逆！", "ex": "君子は[[必不]]欺人。", "tr": "君子は決して人を欺かない。", "cq": "決して〜ない", "cd": ["必ずしも〜とは限らない", "たまに〜する", "〜したいと思う"]},
  {"id": "ni5", "subj": "kanbun", "cat": "kn_hitei", "w": "無不〜", "r": "〜ざるはなし", "m": "すべて〜する・〜ないものはない（二重否定）", "tip": "「無（なし）＋不（ず）」で強い肯定になる最重要二重否定。", "ex": "人[[無不]]愛其親者。", "tr": "人として其の親を愛せざる者無し。", "cq": "愛さないものはない", "cd": ["誰も愛さない", "愛するとは限らない", "愛してはいけない"]},
  {"id": "ni6", "subj": "kanbun", "cat": "kn_hitei", "w": "莫不〜", "r": "〜ざるはなし", "m": "すべて〜する・〜ないものはない（二重否定）", "tip": "「莫」は「なし（否定）」なので「無不」と同じ二重否定。", "ex": "聞者[[莫不]]流涕。", "tr": "聞く者涕を流さざるは無し。", "cq": "涙を流さない者はなかった", "cd": ["誰も涙を流さなかった", "涙を流すな", "まだ涙を流さない"]},
  {"id": "ni7", "subj": "kanbun", "cat": "kn_hitei", "w": "非不〜", "r": "〜ざるにあらず", "m": "〜ないわけではない（二重否定・譲歩）", "tip": "「非（あらず）＋不（ず）」＝「〜ないわけではない（が、〜）」。", "ex": "[[非不]]悦子之道、力不足也。", "tr": "子の道を悦ばざるにあらず。", "cq": "喜ばないわけではない", "cd": ["まったく喜ばない", "必ず喜ぶ", "喜んでしまう"]},
  {"id": "ni8", "subj": "kanbun", "cat": "kn_hitei", "w": "不得不〜", "r": "〜ざるをえず", "m": "〜せざるを得ない・〜しなければならない（二重否定）", "tip": "「不＋得＋不」＝やむを得ず〜する。", "ex": "事此に至る、[[不得不]]行。", "tr": "事此に至る、行かざるを得ず。", "cq": "行かざるを得ない", "cd": ["行ってはいけない", "行く必要がない", "行こうとしない"]},
  {"id": "ni9", "subj": "kanbun", "cat": "kn_hitei", "w": "不能不〜", "r": "〜ざるあたはず", "m": "〜しないわけにはいかない（二重否定）", "tip": "「不＋能＋不」も「〜せざるを得ない」に近い強い必然。", "ex": "[[不能不]]疑。", "tr": "疑はざる能はず（疑わないわけにはいかない）。", "cq": "疑わないわけにはいかない", "cd": ["疑うことができない", "決して疑わない", "疑わなくてよい"]},
  {"id": "ni10", "subj": "kanbun", "cat": "kn_hitei", "w": "不可不〜", "r": "〜ざるべからず", "m": "〜しなければならない（当然・義務の二重否定）", "tip": "「不可＋不」＝〜してはいけないことはない→必ず〜せよ。", "ex": "人[[不可不]]学。", "tr": "人は学ばざるべからず。", "cq": "学ばなければならない", "cd": ["学んではいけない", "学ぶことができない", "まだ学んでいない"]},
  {"id": "ni11", "subj": "kanbun", "cat": "kn_hitei", "w": "不尽〜 / 不皆〜", "r": "ことごとくは〜ず / みなは〜ず", "m": "すべて〜とは限らない（部分否定）", "tip": "「不＋全部語」の法則通り部分否定。", "ex": "書を信ずるは[[不尽]]信ずるに如かず。", "tr": "書をことごとく信じるのは信じないのに及ばない。", "cq": "すべてが〜とは限らない", "cd": ["まったく〜ない", "すべて〜する", "〜すべきでない"]},
  {"id": "ni12", "subj": "kanbun", "cat": "kn_hitei", "w": "勿〜 / 毋〜", "r": "〜なかれ", "m": "〜するな（禁止）", "tip": "「無・莫」も文頭＋動詞で禁止「〜なかれ」になることがある。", "ex": "己所不欲、[[勿]]施於人。", "tr": "己の欲せざる所は、人に施すこと勿かれ。", "cq": "施してはならない", "cd": ["施さないだろう", "まだ施していない", "施すことがない"]},
  {"id": "ni13", "subj": "kanbun", "cat": "kn_hitei", "w": "莫〜（禁止・否定）", "r": "〜なかれ / 〜なし", "m": "〜するな（禁止） / 〜するものはない", "tip": "文脈で「莫（なかれ：禁止）」と「莫（なし：誰も〜ない）」を見分ける。", "ex": "[[莫]]以善小而不為。", "tr": "善の小なるを以て為さざること莫かれ。", "cq": "しないことがあってはならない", "cd": ["誰も善をしない", "善をしないわけではない", "まだ善をしていない"]},
  {"id": "ni14", "subj": "kanbun", "cat": "kn_hitei", "w": "未嘗〜", "r": "いまだかつて〜ず", "m": "今まで一度も〜したことがない", "tip": "「未（再読）」＋「嘗（かつて）」の鉄板結合表現。", "ex": "[[未嘗]]見如此人。", "tr": "未だ嘗て此の如き人を見ず。", "cq": "今まで一度も見たことがない", "cd": ["かつて見たことがある", "これから見るだろう", "必ずしも見ない"]},
  {"id": "ni15", "subj": "kanbun", "cat": "kn_hitei", "w": "不復〜", "r": "また〜ず", "m": "二度と〜しない・もはや〜しない", "tip": "「復（また）」が否定の後ろにあると「もう二度と〜ない」。", "ex": "[[不復]]出山。", "tr": "復た山を出でず。", "cq": "二度と山を出なかった", "cd": ["再び山を出た", "必ずしも出ない", "まだ出ていない"]},
  {"id": "ni16", "subj": "kanbun", "cat": "kn_hitei", "w": "無所〜", "r": "〜するところなし", "m": "〜するところがない（何も〜しない）", "tip": "「所」を伴う否定。例：「無所不知（知らないことはない）」。", "ex": "[[無所]]帰。", "tr": "帰る所無し（帰る場所がない）。", "cq": "帰る場所がない", "cd": ["帰らないわけではない", "帰るべきだ", "帰らせてしまう"]},
  {"id": "ni17", "subj": "kanbun", "cat": "kn_hitei", "w": "無以〜", "r": "もって〜なし", "m": "〜するための手段（方法）がない", "tip": "「有以〜（〜する手段がある）」の否定形。", "ex": "[[無以]]報之。", "tr": "以て之に報ゆる無し。", "cq": "お礼をする方法がない", "cd": ["これによってお礼した", "お礼をしないわけではない", "お礼させる"]},
  {"id": "ni18", "subj": "kanbun", "cat": "kn_hitei", "w": "非〜也", "r": "〜にあらざるなり", "m": "〜ではない（名詞・文の否定）", "tip": "「不」は動詞・形容詞を否定し、「非」は名詞や判断を否定する。", "ex": "子[[非]]我。", "tr": "子は我に非ず（あなたは私ではない）。", "cq": "私ではない", "cd": ["私にさせない", "私にされる", "私と同じだ"]},
  {"id": "ni19", "subj": "kanbun", "cat": "kn_hitei", "w": "不亦〜（詠嘆）", "r": "また〜からずや", "m": "なんと〜ではないか", "tip": "否定語と疑問語が結びついて肯定的な詠嘆になる代表。", "ex": "[[不亦]]楽[[乎]]。", "tr": "また楽しからずや。", "cq": "なんと楽しいではないか", "cd": ["まったく楽しくない", "楽しくなるはずがない", "楽しくないとは限らない"]},
  {"id": "ni20", "subj": "kanbun", "cat": "kn_hitei", "w": "莫若〜 / 不如〜", "r": "〜にしかず", "m": "〜に及ばない・〜するのが一番だ（比較否定）", "tip": "「不如〜」「莫如〜」も同義。「AはBにしかず（AよりBがよい）」。", "ex": "百聞[[不如]]一見。", "tr": "百聞は一見に如かず。", "cq": "一見に及ばない", "cd": ["一見と同じだ", "一見に勝る", "一見とは限らない"]},
  {"id": "ns1", "subj": "kanbun", "cat": "kn_shieki", "w": "使 A B", "r": "AをしてBせしむ", "m": "AにBさせる（使役）", "tip": "使役動詞（使・令・教・遣）の後ろ「A」に「をして」を添えて「せしむ」。", "ex": "王[[使]]将軍[[撃]]之。", "tr": "王、将軍をして之を撃たしむ。", "cq": "将軍にこれを討たせる", "cd": ["将軍に討たれる", "将軍のために討つ", "もし将軍が討つなら"]},
  {"id": "ns2", "subj": "kanbun", "cat": "kn_shieki", "w": "為 A 所 B", "r": "AのBする所と為る", "m": "AにBされる（受身）", "tip": "「為」を文末から「〜と為る」と返り、「所」で受ける最重要受身句形。", "ex": "[[為]]人[[所]]欺。", "tr": "人の欺く所と為る（人に騙される）。", "cq": "人に騙される", "cd": ["人を騙させる", "人のために騙す", "人を騙すようだ"]},
  {"id": "ns3", "subj": "kanbun", "cat": "kn_shieki", "w": "微 A", "r": "Aなかりせば", "m": "もしAがいなかったならば（反実仮想）", "tip": "「微」は文頭＋名詞で「〜がなかったら」の仮定を作る！", "ex": "[[微]]管仲、吾其被髪左衽矣。", "tr": "管仲なかりせば、吾それ被髪左衽せん。", "cq": "もし管仲がいなかったら", "cd": ["管仲が小さければ", "管仲だけでなく", "管仲がいたからこそ"]},
  {"id": "ns4", "subj": "kanbun", "cat": "kn_shieki", "w": "令 A B", "r": "AをしてBせしむ", "m": "AにBさせる（命令・使役）", "tip": "「使・令・教・遣」はすべて「AをしてBせしむ」と読む。", "ex": "[[令]]人[[読]]書。", "tr": "人をして書を読ましむ。", "cq": "人に本を読ませる", "cd": ["人が本を読む", "人に本を読まれる", "本を読むのがよい"]},
  {"id": "ns5", "subj": "kanbun", "cat": "kn_shieki", "w": "見 B 於 A", "r": "AにBらる", "m": "AにBされる（受身）", "tip": "「見」は「みる」ではなく受身の助字「〜らる」！「於」は「に」。", "ex": "[[見]]笑[[於]]大方之家。", "tr": "大方之家に笑はる（識者に笑われる）。", "cq": "識者に笑われる", "cd": ["識者を見る", "識者に笑わせる", "識者のために笑う"]},
  {"id": "ns6", "subj": "kanbun", "cat": "kn_shieki", "w": "被〜（受身）", "r": "〜をかうむる / 〜らる", "m": "〜される・〜を受ける（受身）", "tip": "「見」「被」「為〜所〜」の3大受身をセットで覚える。", "ex": "信而[[見]]疑、忠而[[被]]謗。", "tr": "信にして疑はれ、忠にして謗らる。", "cq": "そしられる（受身）", "cd": ["そしらせる", "そしる", "そしらない"]},
  {"id": "ns7", "subj": "kanbun", "cat": "kn_shieki", "w": "為 A B（受身）", "r": "AのBする所と為る", "m": "AにBされる（所省略）", "tip": "「為人笑」のように「所」が省かれることも。", "ex": "[[為]]天下[[笑]]。", "tr": "天下の笑ふ所と為る（世間に笑われる）。", "cq": "世間に笑われる", "cd": ["世間のために笑う", "世間を笑わせる", "世間が笑う"]},
  {"id": "ns8", "subj": "kanbun", "cat": "kn_shieki", "w": "非 A 則 B", "r": "AにあらざればすなはちB", "m": "AでなければBだ（仮定条件）", "tip": "「もしAでなければ、すぐBだ」。選択・必要条件にも使う。", "ex": "[[非]]義[[則]]不取。", "tr": "義に非ざれば則ち取らず。", "cq": "正義でなければ取らない", "cd": ["正義なので取る", "正義であるとは限らない", "正義を取らせる"]},
  {"id": "ns9", "subj": "kanbun", "cat": "kn_shieki", "w": "苟〜則〜", "r": "いやしくも〜ばすなはち〜", "m": "もし仮に〜ならば（仮定）", "tip": "「苟（いやしくも）」は副詞で「仮にも・もしも」という強い仮定を作る。", "ex": "[[苟]]志於仁矣、無悪也。", "tr": "苟しくも仁に志せば、悪しきこと無きなり。", "cq": "もし仮に仁を志すならば", "cd": ["いい加減に志す", "すでに志している", "志さないわけではない"]},
  {"id": "ns10", "subj": "kanbun", "cat": "kn_shieki", "w": "誠〜 / 使〜（仮定）", "r": "まことに〜ば / もし〜しめば", "m": "もし本当に〜ならば（仮定）", "tip": "「使・令」が文頭で節を受けると「もし〜と仮定したら」。", "ex": "[[使]]予有恒産、豈如是乎。", "tr": "使し予をして恒産有らしめば、豈是の如くならんや。", "cq": "もし私に財産があったなら", "cd": ["私に財産を作らせる", "私に財産を取られる", "私に財産だけがある"]},
  {"id": "ns11", "subj": "kanbun", "cat": "kn_shieki", "w": "縦〜 / 雖〜", "r": "たとひ〜とも / いへども", "m": "たとえ〜であっても（仮定逆接・譲歩）", "tip": "「縦」は未実現の仮定、「雖」は既定・仮定の譲歩。", "ex": "[[縦]]令我死、不可屈。", "tr": "縦令我死すとも、屈すべからず。", "cq": "たとえ私が死んでも", "cd": ["私が死んだので", "私が死なないように", "私が死ぬだけだ"]},
  {"id": "ns12", "subj": "kanbun", "cat": "kn_shieki", "w": "但〜 / 唯〜耳", "r": "ただ〜のみ", "m": "ただ〜だけだ（限定）", "tip": "文末の「耳・而已・矣」が「のみ」と呼応して限定を強める。", "ex": "[[唯]]見長江天際流[[耳]]。", "tr": "唯だ長江の天際に流るるを見るのみ。", "cq": "ただ〜を見るだけだ", "cd": ["〜を見るだけではない", "〜を見させる", "〜が見られる"]},
  {"id": "ns13", "subj": "kanbun", "cat": "kn_shieki", "w": "独〜耳", "r": "ただ〜のみ", "m": "ただ〜だけだ（限定）", "tip": "「独」が文末の「のみ」と組むと限定、「乎・哉」と組むと反語。", "ex": "[[独]]君知之[[耳]]。", "tr": "独り君のみ之を知るのみ。", "cq": "ただあなただけが知っている", "cd": ["どうしてあなただけだろうか", "誰も知らない", "あなたに知らせる"]},
  {"id": "ns14", "subj": "kanbun", "cat": "kn_shieki", "w": "不唯 A 亦 B", "r": "ただAのみならず、またB", "m": "AだけでなくBもまた（累加）", "tip": "「非独・不特・不啻」も同じ。「否定＋限定」で「〜だけでなく」。", "ex": "[[不唯]]利己、[[亦]]利人。", "tr": "唯だ己を利するのみならず、亦た人を利す。", "cq": "自分だけでなく人も", "cd": ["自分だけに限る", "人も自分も利さない", "自分より人の方が"]},
  {"id": "ns15", "subj": "kanbun", "cat": "kn_shieki", "w": "教 A B（使役）", "r": "AをしてBせしむ", "m": "AにBさせる（使役）", "tip": "「教」は「をしふ」だけでなく使役の助字「〜せしむ」になる。", "ex": "[[教]]人[[為]]善。", "tr": "人をして善を為さしむ。", "cq": "人に善をさせる", "cd": ["人に善を教わる", "人に善をされる", "もし人が善なら"]},
  {"id": "ns16", "subj": "kanbun", "cat": "kn_shieki", "w": "遣 A B（使役）", "r": "AをしてBせしむ", "m": "Aを行かせてBさせる（使役）", "tip": "使者を派遣して何かをさせるときに頻出。", "ex": "[[遣]]使[[問]]安否。", "tr": "使ひをして安否を問はしむ。", "cq": "使いに安否を尋ねさせる", "cd": ["使いに尋ねられる", "使いを追い返す", "もし使いがいなければ"]},
  {"id": "ns17", "subj": "kanbun", "cat": "kn_shieki", "w": "則（すなはち）", "r": "〜ばすなはち", "m": "〜すればすぐに・〜ならば（順接・仮定）", "tip": "漢文の「則」は「もし〜すれば、そのときは」という条件の結び。", "ex": "過[[則]]勿憚改。", "tr": "過ちては則ち改むるに憚ること勿かれ。", "cq": "過ったならばすぐに", "cd": ["過ったけれども", "過るだけだ", "過ったと仮定して"]},
  {"id": "ns18", "subj": "kanbun", "cat": "kn_shieki", "w": "無〜則〜", "r": "〜なくんばすなはち〜", "m": "もし〜がなければ（仮定）", "tip": "「微」「非」「無」の否定仮定3兄弟を押さえる。", "ex": "[[無]]信[[則]]不立。", "tr": "信無くば則ち立たず。", "cq": "信頼がなければ成り立たない", "cd": ["信頼がなくてよい", "信頼させる", "信頼されるだけだ"]},
  {"id": "ns19", "subj": "kanbun", "cat": "kn_shieki", "w": "若〜 / 如〜（仮定）", "r": "もし〜ば", "m": "もし〜ならば（仮定）", "tip": "「若・如」は「ごとく（比況）」だけでなく文頭で「もし（仮定）」になる。", "ex": "[[若]]有不服者、討之。", "tr": "若し服せざる者有らば、之を討て。", "cq": "もし従わない者がいれば", "cd": ["従わない者のようだ", "従わない者だけ", "従わない者に討たれる"]},
  {"id": "ns20", "subj": "kanbun", "cat": "kn_shieki", "w": "耳 / 而已", "r": "のみ", "m": "〜だけだ・〜にすぎない（文末限定）", "tip": "「而已矣（のみ）」と3文字になることもあるが意味は同じ「〜だけだ」。", "ex": "吾道一以貫之[[而已]]。", "tr": "吾が道は一以て之を貫くのみ。", "cq": "貫くだけだ", "cd": ["貫くべきだ", "貫かれる", "貫かない"]},
  {"id": "na1", "subj": "kanbun", "cat": "kn_adv", "w": "須（再読）", "r": "すべからく〜べし", "m": "ぜひ〜すべきだ・〜する必要がある", "tip": "「すべからず（〜してはいけない）」と混同しないこと。", "ex": "[[須]]らく勉む[[べし]]。", "tr": "ぜひ努力すべきである。", "cq": "ぜひ〜すべきだ", "cd": ["〜してはいけない", "今にも〜しようとする", "まるで〜のようだ"]},
  {"id": "na2", "subj": "kanbun", "cat": "kn_adv", "w": "猶 / 由（再読）", "r": "なほ〜ごとし", "m": "まるで〜のようだ", "tip": "「猶」は1度読み「なほ（やはり・まだ）」もあるので文末「ごとし」の有無を見る。", "ex": "過[[猶]]不及が[[ごとし]]。", "tr": "過ぎたるは猶ほ及ばざるがごとし。", "cq": "まるで〜のようだ", "cd": ["やはり〜しない", "当然〜すべきだ", "すでに〜した"]},
  {"id": "na3", "subj": "kanbun", "cat": "kn_adv", "w": "是以", "r": "ここを以て", "m": "それゆえに・だから", "tip": "因果関係をつなぐ超頻出接続表現。「以是」ではない語順に注意。", "ex": "[[是以]]君子遠庖厨也。", "tr": "ここを以て君子は庖厨を遠ざくるなり。", "cq": "それゆえに・だから", "cd": ["このようにして", "その一方で", "もしそうならば"]},
  {"id": "na4", "subj": "kanbun", "cat": "kn_adv", "w": "将 / 且（再読）", "r": "まさに〜す", "m": "今にも〜しようとする・これから〜しようとしている", "tip": "「まさに〜す（未来・直前）」と「まさに〜べし（当然：当・応）」を区別！", "ex": "日[[将]]に暮れんと[[す]]。", "tr": "日が今にも暮れようとしている。", "cq": "今にも〜しようとしている", "cd": ["当然〜すべきだ", "まだ〜しない", "まるで〜のようだ"]},
  {"id": "na5", "subj": "kanbun", "cat": "kn_adv", "w": "当 / 応（再読）", "r": "まさに〜べし", "m": "当然〜すべきだ・〜するはずだ", "tip": "「当・応」＝当然、「宜」＝〜するのがよい、「須」＝ぜひ〜すべき。", "ex": "[[当]]に其の罪を問ふ[[べし]]。", "tr": "当然その罪を問うべきだ。", "cq": "当然〜すべきだ", "cd": ["今にも〜しようとする", "まだ〜しない", "まるで〜のようだ"]},
  {"id": "na6", "subj": "kanbun", "cat": "kn_adv", "w": "宜（再読）", "r": "よろしく〜べし", "m": "〜するのがよい（適当・勧誘）", "tip": "相手への助言や望ましい行動を示すときに使われる再読文字。", "ex": "[[宜]]しく早く帰る[[べし]]。", "tr": "早く帰るのがよい。", "cq": "〜するのがよい", "cd": ["決して〜するな", "今にも〜しようとする", "まだ〜しない"]},
  {"id": "na7", "subj": "kanbun", "cat": "kn_adv", "w": "蓋", "r": "けだし", "m": "思うに・おそらく / だいたい・およそ", "tip": "文頭で推量・理由説明を導く重要副詞。「ふた」ではない。", "ex": "[[蓋]]し其の故有らん。", "tr": "思うにその理由があるのだろう。", "cq": "思うに・おそらく", "cd": ["決して〜ない", "ついに", "たまたま"]},
  {"id": "na8", "subj": "kanbun", "cat": "kn_adv", "w": "嘗 / 曾", "r": "かつて", "m": "以前に・かつて〜した（過去）", "tip": "「未嘗（いまだかつて〜ず）」で「一度も〜ない」にもなる。", "ex": "吾[[嘗]]聞之。", "tr": "吾嘗て之を聞く。", "cq": "以前に〜した", "cd": ["ちょうど今", "これから", "いつも"]},
  {"id": "na9", "subj": "kanbun", "cat": "kn_adv", "w": "遂 / 終", "r": "つひに", "m": "とうとう・結局・そのまま", "tip": "「とうとう（結果）」だけでなく「そのまま（引き続き）」の意もある。", "ex": "[[遂]]以成名。", "tr": "遂に以て名を成す。", "cq": "とうとう・結局", "cd": ["すぐに", "かつて", "おそらく"]},
  {"id": "na10", "subj": "kanbun", "cat": "kn_adv", "w": "既 / 已", "r": "すでに", "m": "もう・とっくに（完了）", "tip": "「既而（すでにして＝まもなく・しばらくして）」も超頻出！", "ex": "日[[既]]暮。", "tr": "日既に暮る（日はもう暮れてしまった）。", "cq": "もう・とっくに", "cd": ["まだ〜ない", "これから", "ようやく"]},
  {"id": "na11", "subj": "kanbun", "cat": "kn_adv", "w": "既而", "r": "すでにして", "m": "そうこうするうちに・まもなく", "tip": "「すでに」ではなく「しばらくして・やがて」という時間経過の接続語。", "ex": "[[既而]]雨が降る。", "tr": "そうこうするうちに雨が降ってきた。", "cq": "まもなく・そうこうするうちに", "cd": ["すでに昔から", "決して〜ない", "それゆえに"]},
  {"id": "na12", "subj": "kanbun", "cat": "kn_adv", "w": "方", "r": "まさに", "m": "ちょうど今〜している（現在進行）", "tip": "「将（これから）」に対し、「方」は「ちょうど今」で再読しない！", "ex": "子[[方]]読書。", "tr": "子方に書を読む。", "cq": "ちょうど今", "cd": ["これから〜しようとする", "昔かつて", "まだ〜ない"]},
  {"id": "na13", "subj": "kanbun", "cat": "kn_adv", "w": "固 / 素", "r": "もとより", "m": "もともと・もちろん（当然）", "tip": "「固より」＝「もともと・いうまでもなく当然」。", "ex": "[[固]]其所也。", "tr": "固より其の所なり。", "cq": "もともと・当然", "cd": ["わざと", "ようやく", "たまたま"]},
  {"id": "na14", "subj": "kanbun", "cat": "kn_adv", "w": "窃 / 陰", "r": "ひそかに", "m": "こっそりと・内心ひそかに", "tip": "謙遜して「私見を申し上げれば（ひそかに思ふに）」と使うことも多い。", "ex": "[[窃]]に之を憂ふ。", "tr": "ひそかにこれを心配している。", "cq": "こっそり・内心ひそかに", "cd": ["堂々と", "わざと", "突然に"]},
  {"id": "na15", "subj": "kanbun", "cat": "kn_adv", "w": "卒 / 遽", "r": "にはかに", "m": "急に・突然に", "tip": "「卒（そつ）」は「兵卒」「をはる（死ぬ）」の他に副詞で「にはかに」。", "ex": "[[卒]]遇大風。", "tr": "俄かに大風に遇ふ（突然大風に遭った）。", "cq": "急に・突然に", "cd": ["ついに", "しだいに", "もともと"]},
  {"id": "na16", "subj": "kanbun", "cat": "kn_adv", "w": "徐", "r": "おもむろに", "m": "ゆっくりと・落ち着いて", "tip": "「徐々に」の元。慌てずゆっくり行動する様子。", "ex": "[[徐]]起身而去。", "tr": "徐ろに身を起して去る。", "cq": "ゆっくりと", "cd": ["急に", "こっそりと", "無理に"]},
  {"id": "na17", "subj": "kanbun", "cat": "kn_adv", "w": "姑 / 暫", "r": "しばらく", "m": "とりあえず・しばらくの間", "tip": "「姑（しばらく）」は「当面・とりあえず」のニュアンスが強い。", "ex": "[[姑]]待之。", "tr": "姑く之を待て。", "cq": "とりあえず・しばらく", "cd": ["すでに", "二度と", "ついに"]},
  {"id": "na18", "subj": "kanbun", "cat": "kn_adv", "w": "以為", "r": "おもへらく", "m": "思うことには〜（思考の引用）", "tip": "「以A為B（AをBとみなす）」と区別！2字連続で「おもへらく」。", "ex": "人皆[[以為]]然。", "tr": "人皆以為へらく然り。", "cq": "思うことには", "cd": ["それゆえに", "〜とみなす", "〜のために"]},
  {"id": "na19", "subj": "kanbun", "cat": "kn_adv", "w": "所以", "r": "ゆゑん", "m": "理由・原因 / 手段・方法", "tip": "「A所以B＝AがBする理由（方法）」。超重要連語！", "ex": "此其[[所以]]敗也。", "tr": "此れ其の敗るる所以なり。", "cq": "〜する理由", "cd": ["それゆえに", "〜するところ", "〜にかかわらず"]},
  {"id": "na20", "subj": "kanbun", "cat": "kn_adv", "w": "雖則 / 然而", "r": "しかりといへども / しかうして", "m": "そうではあるけれども / しかしながら", "tip": "文頭で逆接を展開する指示接続詞。話の転換点を見抜く鍵。", "ex": "[[然而]]未之信也。", "tr": "然り而うして未だ之を信じざるなり。", "cq": "しかしながら", "cd": ["それゆえに", "そうこうするうちに", "たとえば"]}
];

// === 5. 識別フロー＆すべて選べ問題（ChemMaster応用） ===
const EXTRA_FLOW = [
  {
    id:'fl_nari', subj:'kobun', cat:'kb_keigo', w:'「なり」の識別フロー',
    steps:[
      { prompt:'「男もすなる日記」：直前の「す（サ変）」は何形？', opts:['終止形（ラ変なら連体形）','体言・連体形','未然形'], ans:0, note:'終止形接続の「なり」は伝聞・推定！' },
      { prompt:'終止形（ラ変連体形）に接続する「なり」の訳は？', opts:['〜そうだ・〜という（伝聞・推定）','〜である（断定）','〜にある（存在）'], ans:0, note:'『土佐日記』では「男も書くという日記」と訳す。' }
    ],
    tip:'接続（体言・連体形＝断定 / 終止形・ラ変連体＝伝聞推定）で9割見抜ける。', ex:'男もす[[なる]]日記といふものを', tr:'男も書くという日記というものを'
  },
  {
    id:'fl_nu', subj:'kobun', cat:'kb_keigo', w:'「ぬ・ね」の識別フロー',
    steps:[
      { prompt:'「花咲かぬ」「月やあらぬ」：直前の「咲か・あら」は何形？', opts:['未然形','連用形','終止形'], ans:0, note:'未然形＋「ぬ・ね」＝打消の助動詞「ず」の連体形・已然形。' },
      { prompt:'では「花咲きぬ」のように連用形に付く「ぬ」は？', opts:['完了「ぬ」の終止形（〜てしまった）','打消「ず」の連体形','ナ変動詞の一部'], ans:0, note:'未然形＝打消、連用形＝完了、と直前の活用形で完全分離！' }
    ],
    tip:'「ぬ」の終止形＝完了、連体形＝打消。「ね」の命令形＝完了、已然形＝打消。', ex:'花咲か[[ぬ]]春はなし', tr:'花が咲かない春はない'
  },
  {
    id:'fl_i_tame', subj:'kanbun', cat:'kn_adv', w:'「以」「為」の識別フロー',
    steps:[
      { prompt:'「以 A 為 B」の形を見たら、どう読む？', opts:['Aを以てBと為す（AをBと思う・みなす）','Aの為にBす','AのBする所と為る'], ans:0, note:'「以A為B」＝「AをBとみなす・思う／AをBにする」。' },
      { prompt:'「為」が文頭で「為 A 所 B」と続いていたら？', opts:['受身（AにBされる）','使役（AにBさせる）','反語（どうしてBだろうか）'], ans:0, note:'「為A所B」＝「AのBする所と為る」の受身句形！' }
    ],
    tip:'「以為＝おもへらく」「是以＝ここを以て」もセットで暗記。', ex:'[[以]]之[[為]]宝', tr:'これを以て宝と為す（これを宝とみなす）'
  }
];

const EXTRA_MULTI = [
  {
    id:'mu_ruraru', subj:'kobun', cat:'kb_keigo', w:'「る・らる」の4つの意味',
    q:'助動詞「る・らる」が持つ4つの意味を【すべて】選べ。',
    opts:['受身','尊敬','自発','可能','使役'], ansIndices:[0,1,2,3],
    tip:'「じ・か・う・そ（自発・可能・受身・尊敬）」。使役は「す・さす・しむ」。',
    ex:'故郷のことぞ思ひ出で[[らるる]]。', tr:'故郷のことが自然と懐かしく思い出される（自発）。'
  },
  {
    id:'mu_aware', subj:'kobun', cat:'kb_adj', w:'「あはれなり」の多義性',
    q:'古語「あはれなり」が文脈で表しうる意味を【すべて】選べ。',
    opts:['しみじみと趣深い','かわいそうだ・不憫だ','いとしい・かわいい','滑稽で笑える'], ansIndices:[0,1,2],
    tip:'心が深く揺さぶられる感情全般。「滑稽・知的興味」は「をかし」。',
    ex:'いと[[あはれなり]]ける御仲なり。', tr:'たいへん深く愛し合っておられたご関係だ。'
  },
  {
    id:'mu_saidoku', subj:'kanbun', cat:'kn_adv', w:'漢文の再読文字',
    q:'次の漢字のうち「再読文字」に該当するものを【すべて】選べ。',
    opts:['未','須','猶','将','豈'], ansIndices:[0,1,2,3],
    tip:'未・将・且・当・応・宜・須・猶・由の9字。「豈」は反語の副詞（再読しない）。',
    ex:'[[未]]だ其の可なるを見[[ず]]。', tr:'まだそれがよいことだとは見ていない。'
  }
];

// === 6. 状態管理 ===
let prog = lsGet(KEY_PROG, {}); // { id: { st:'none'|'learning'|'mastered', ok:0, ng:0, pin:false } }
let customItems = lsGet(KEY_CUSTOM, []);
let settings = lsGet(KEY_SET, {
  subj: 'kobun', mode: 'card', filter: 'all', count: '10',
  weakPrio: false, hint: false, dir: 'w2m', sound: true,
  mask: false, refTab: 'list', guideTab: 'jd', selJd: 'ru'
});

let sess = null;
let prevScr = 'home';

function allItems() { return [...BASE_ITEMS, ...customItems]; }
function getSt(id) { return prog[id]?.st || 'none'; }
function isPin(id) { return Boolean(prog[id]?.pin); }

// === 7. トースト & 画面切替 ===
let toastT = null;
function toast(msg) {
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.style.display = 'block';
  clearTimeout(toastT);
  toastT = setTimeout(() => { el.style.display = 'none'; }, 2400);
}
function go(scr) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById('scr-' + scr).classList.add('active');
  window.scrollTo(0, 0);
  if (scr === 'home') renderHome();
}

// === 8. ホーム画面操作 ===
function setSubj(s) {
  settings.subj = s;
  document.body.setAttribute('data-subj', s);
  lsSet(KEY_SET, settings);
  renderHome();
}
function setMode(m) { settings.mode = m; lsSet(KEY_SET, settings); renderHome(); }
function setFilter(f) { settings.filter = f; lsSet(KEY_SET, settings); renderHome(); }
function setCountLimit(c) { settings.count = c; lsSet(KEY_SET, settings); }
function toggleWeakPrio() { settings.weakPrio = !settings.weakPrio; lsSet(KEY_SET, settings); renderHome(); }
function toggleHint() {
  settings.hint = !settings.hint;
  lsSet(KEY_SET, settings);
  if (document.getElementById('scr-ex').classList.contains('active')) renderExercise();
  else renderHome();
}
function toggleDir() {
  settings.dir = settings.dir === 'w2m' ? 'm2w' : 'w2m';
  lsSet(KEY_SET, settings);
  renderHome();
}
function toggleSound() {
  settings.sound = !settings.sound;
  lsSet(KEY_SET, settings);
  renderHome();
  toast(settings.sound ? '🔊 音声ON' : '🔇 音声OFF');
}

function getPoolFor(subj, catId, mode) {
  if (mode === 'flow') return EXTRA_FLOW.filter(x => x.subj === subj && (catId === 'ALL' || x.cat === catId));
  if (mode === 'multi') return EXTRA_MULTI.filter(x => x.subj === subj && (catId === 'ALL' || x.cat === catId));
  return allItems().filter(x => {
    if (x.subj !== subj) return false;
    if (catId !== 'ALL' && x.cat !== catId) return false;
    if (mode === 'context' && !x.ex) return false;
    return true;
  });
}

function applyFilter(list) {
  return list.filter(x => {
    const st = getSt(x.id);
    if (settings.filter === 'unmastered') return st !== 'mastered';
    if (settings.filter === 'none') return st === 'none';
    if (settings.filter === 'pin') return isPin(x.id);
    return true;
  });
}

function renderHome() {
  document.body.setAttribute('data-subj', settings.subj);
  document.getElementById('sub-kobun').classList.toggle('active', settings.subj === 'kobun');
  document.getElementById('sub-kanbun').classList.toggle('active', settings.subj === 'kanbun');
  document.getElementById('btn-sound-home').textContent = settings.sound ? '🔊' : '🔇';

  document.querySelectorAll('#mode-tabs .tab').forEach(b => b.classList.toggle('active', b.dataset.m === settings.mode));
  document.getElementById('sel-filter').value = settings.filter;
  document.getElementById('sel-count').value = settings.count;
  document.getElementById('btn-weak-prio').classList.toggle('active', settings.weakPrio);
  const hBtn = document.getElementById('btn-hint-home');
  hBtn.classList.toggle('active', settings.hint);
  hBtn.textContent = settings.hint ? '💡 ヒントON' : '💡 ヒントOFF';
  const dirBtn = document.getElementById('btn-dir');
  dirBtn.style.display = settings.mode === 'quiz' ? 'inline-block' : 'none';
  dirBtn.textContent = settings.dir === 'w2m' ? '見出し → 意味' : '意味 → 見出し';

  // 定着率バー（現在教科の収録語句ベース）
  const subjItems = allItems().filter(x => x.subj === settings.subj);
  let okC = 0, lrC = 0, noC = 0;
  subjItems.forEach(x => {
    const st = getSt(x.id);
    if (st === 'mastered') okC++;
    else if (st === 'learning') lrC++;
    else noC++;
  });
  const tot = subjItems.length || 1;
  const pct = Math.round((okC / tot) * 100);
  document.getElementById('prog-label').textContent = `${settings.subj === 'kobun' ? '古文' : '漢文'} 定着率`;
  document.getElementById('prog-pct').textContent = `${pct}%`;
  document.getElementById('bar-ok').style.width = `${(okC / tot) * 100}%`;
  document.getElementById('bar-lr').style.width = `${(lrC / tot) * 100}%`;
  document.getElementById('bar-no').style.width = `${(noC / tot) * 100}%`;
  document.getElementById('prog-legend').innerHTML = `
    <span><i class="dot" style="background:var(--ok)"></i>習得 ${okC}</span>
    <span><i class="dot" style="background:var(--wn)"></i>学習中 ${lrC}</span>
    <span><i class="dot" style="background:#cbd5e1"></i>未習得 ${noC}</span>
  `;

  // 単元ロードマップ
  const cats = CATS[settings.subj];
  document.getElementById('roadmap-title').textContent = `${settings.subj === 'kobun' ? '🟣 古文' : '🔴 漢文'} 分野を選んで演習スタート`;
  document.getElementById('unit-list').innerHTML = cats.map(c => {
    const basePool = getPoolFor(settings.subj, c.id, settings.mode);
    const filtered = applyFilter(basePool);
    const mast = basePool.filter(x => getSt(x.id) === 'mastered').length;
    const uPct = basePool.length ? Math.round((mast / basePool.length) * 100) : 0;
    return `
      <button class="unit-btn ${filtered.length === 0 ? 'empty' : ''}" onclick="startUnit('${c.id}')">
        <div class="unit-info">
          <span class="unit-tag">${esc(settings.subj === 'kobun' ? '古文' : '漢文')}</span>
          <div class="unit-name">${esc(c.name)}</div>
          <div class="unit-sub">${esc(c.sub)}（対象 ${filtered.length}問）</div>
        </div>
        <div class="pbar-wrap">
          <div style="font-size:.76rem;font-weight:800;color:${uPct === 100 ? 'var(--ok)' : 'var(--ac)'}">${uPct}%</div>
          <div class="pbar"><div class="pbar-fill" style="width:${uPct}%"></div></div>
        </div>
      </button>`;
  }).join('');
}

// === 9. 全画面集中・演習セッション ===
function shuffle(a) {
  const arr = [...a];
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  return arr;
}

function startUnit(catId, explicitList) {
  let list = explicitList || applyFilter(getPoolFor(settings.subj, catId, settings.mode));
  if (!list.length) {
    toast('該当する問題がありません。フィルターやモードを変更してください。');
    return;
  }
  list = shuffle(list);
  if (settings.weakPrio && !explicitList) {
    const rank = { none: 0, learning: 1, mastered: 2 };
    list.sort((a, b) => rank[getSt(a.id)] - rank[getSt(b.id)]);
  }
  if (!explicitList && settings.count !== 'ALL') {
    list = list.slice(0, Number(settings.count));
  }
  const catObj = CATS[settings.subj].find(c => c.id === catId);
  sess = {
    catId,
    title: catId === 'ALL' ? `${settings.subj === 'kobun' ? '古文' : '漢文'} 全範囲` : (catObj ? catObj.name : '演習'),
    list, idx: 0, flipped: false, answered: false, selIdx: -1,
    shuffledOpts: null, selMulti: new Set(), score: 0, misses: [],
    flowStep: 0, flowMiss: false
  };
  go('ex');
  renderExercise();
}

function updateStatus(id, outcome) {
  if (!prog[id]) prog[id] = { st: 'none', ok: 0, ng: 0, pin: false };
  if (outcome === 'mastered' || outcome === 'learning' || outcome === 'none') {
    prog[id].st = outcome;
    if (outcome === 'none') prog[id].ng++; else prog[id].ok++;
  } else if (outcome === true) {
    prog[id].ok++;
    prog[id].st = prog[id].st === 'none' ? 'learning' : 'mastered';
  } else {
    prog[id].ng++;
    if (prog[id].st === 'mastered') prog[id].st = 'learning';
  }
  lsSet(KEY_PROG, prog);
}

function togglePin() {
  if (!sess) return;
  const q = sess.list[sess.idx];
  if (!prog[q.id]) prog[q.id] = { st: 'none', ok: 0, ng: 0, pin: false };
  prog[q.id].pin = !prog[q.id].pin;
  lsSet(KEY_PROG, prog);
  document.getElementById('btn-pin').classList.toggle('on', prog[q.id].pin);
  toast(prog[q.id].pin ? '📌 ピン留めしました' : 'ピン留め解除');
}

function stBadgeHtml(id) {
  const st = getSt(id);
  const lbl = st === 'mastered' ? '習得済' : (st === 'learning' ? '学習中' : '未習得');
  return `<span class="st-badge st-${st}">${lbl}</span>`;
}

function buildQuizOpts(item) {
  const isContext = settings.mode === 'context';
  const isM2W = settings.mode === 'quiz' && settings.dir === 'm2w';
  if (isContext) {
    const corr = item.cq || item.m;
    const pool = shuffle(allItems().filter(x => x.id !== item.id && x.subj === item.subj).map(x => x.cq || x.m).filter(t => t && t !== corr));
    const dums = (item.cd && item.cd.length >= 3) ? item.cd : pool.slice(0, 3);
    return shuffle([{ txt: corr, isOk: true }, ...dums.slice(0, 3).map(t => ({ txt: t, isOk: false }))]);
  }
  if (isM2W) {
    const corr = item.w;
    const pool = shuffle(allItems().filter(x => x.id !== item.id && x.subj === item.subj).map(x => x.w).filter(t => t && t !== corr)).slice(0, 3);
    while (pool.length < 3) pool.push('該当語なし' + (pool.length + 1));
    return shuffle([{ txt: corr, isOk: true }, ...pool.map(t => ({ txt: t, isOk: false }))]);
  }
  const corr = item.m;
  const pool = shuffle(allItems().filter(x => x.id !== item.id && x.subj === item.subj).map(x => x.m).filter(t => t && t !== corr)).slice(0, 3);
  while (pool.length < 3) pool.push('該当なし' + (pool.length + 1));
  return shuffle([{ txt: corr, isOk: true }, ...pool.map(t => ({ txt: t, isOk: false }))]);
}

function renderExpBlock(q) {
  return `
    <div class="exp-box">
      <div class="exp-step"><span class="exp-lbl">✅ 意味・正解</span>${esc(q.m || q.w)}</div>
      ${q.tip ? `<div class="exp-step s2"><span class="exp-lbl">🎯 共通テスト攻略ポイント</span>${esc(q.tip)}</div>` : ''}
      ${q.ex ? `<div class="exp-step s3"><span class="exp-lbl">📖 例文・現代語訳</span>${fmtTxt(q.ex)}<br><span style="color:var(--tx2)">${esc(q.tr || '')}</span></div>` : ''}
      <button class="jump-ref-btn" onclick="openRef('guide', true)">🗺️ 関連資料（識別フロー・一覧）で確認</button>
    </div>`;
}

function renderExercise() {
  if (!sess) return;
  const q = sess.list[sess.idx];
  const tot = sess.list.length;
  const catObj = CATS[settings.subj].find(c => c.id === q.cat);
  const catName = catObj ? catObj.name : q.cat;

  document.getElementById('ex-title').textContent = `${sess.title} (${sess.idx + 1}/${tot})`;
  document.getElementById('ex-prog').style.width = `${Math.round((sess.idx / tot) * 100)}%`;
  document.getElementById('btn-pin').classList.toggle('on', isPin(q.id));
  document.getElementById('btn-hint-ex').classList.toggle('ac-on', settings.hint);

  const body = document.getElementById('ex-body');
  const bot = document.getElementById('ex-bot');

  // --- CARD ---
  if (settings.mode === 'card') {
    const hintHtml = settings.hint ? `<div class="hint-box">💡 ${settings.subj === 'kobun' ? '読み・分類' : '訓読'}: ${esc(q.r)}</div>` : '';
    body.innerHTML = `
      <div class="q-meta"><div class="q-badges"><span class="q-badge">${esc(catName)}</span>${stBadgeHtml(q.id)}</div><span>${sess.idx + 1} / ${tot}</span></div>
      <div class="fc-card ${sess.flipped ? 'flipped' : ''}" onclick="flipCard()">
        ${hintHtml}
        <div class="q-text" style="font-size:1.35rem">${esc(q.w)}</div>
        ${sess.flipped ? `
          <button class="icon-btn ac-on" onclick="event.stopPropagation();speak('${esc(q.r || q.w)}')">🔊 読み上げ</button>
          <div class="fc-ans">${esc(q.m)}</div>
        ` : `<div class="fc-hint">👆 タップして意味・攻略ポイントを表示</div>`}
      </div>
      ${sess.flipped ? renderExpBlock(q) : ''}
    `;
    bot.innerHTML = !sess.flipped
      ? `<button class="btn btn-pri" onclick="flipCard()">👁️ 答えを見る</button>`
      : `<button class="btn btn-ng" onclick="rateCard('none')">✖ まだ</button>
         <button class="btn btn-wn" onclick="rateCard('learning')">▲ あやふや</button>
         <button class="btn btn-ok" onclick="rateCard('mastered')">⭕ 覚えた</button>`;
    return;
  }

  // --- QUIZ / CONTEXT ---
  if (settings.mode === 'quiz' || settings.mode === 'context') {
    if (!sess.shuffledOpts) sess.shuffledOpts = buildQuizOpts(q);
    const isCtx = settings.mode === 'context';
    const isM2W = settings.mode === 'quiz' && settings.dir === 'm2w';
    const promptTxt = isCtx ? fmtTxt(q.ex) : (isM2W ? `意味：「${esc(q.m)}」に当てはまる語句は？` : esc(q.w));
    const hintTxt = isCtx ? `読み・訓読: ${q.r}` : (isM2W ? `分類: ${catName}` : `読み: ${q.r}`);
    const keys = ['A', 'B', 'C', 'D'];
    const optsHtml = sess.shuffledOpts.map((o, i) => {
      let cls = '';
      if (sess.answered) {
        if (o.isOk) cls = 'ok';
        else if (i === sess.selIdx) cls = 'ng';
      }
      return `<button class="opt-btn ${cls}" ${sess.answered ? 'disabled' : ''} onclick="answerQuiz(${i})">
        <span class="opt-k">${keys[i]}</span><span>${esc(o.txt)}</span></button>`;
    }).join('');
    body.innerHTML = `
      <div class="q-meta"><div class="q-badges"><span class="q-badge">${esc(catName)}</span>${stBadgeHtml(q.id)}</div><span>${isCtx ? '短文文脈識別' : (isM2W ? '意味→見出し' : '見出し→意味')}</span></div>
      <div class="q-card">
        ${settings.hint ? `<div class="hint-box">💡 ${esc(hintTxt)}</div>` : ''}
        <div class="q-text">${promptTxt}</div>
      </div>
      <div class="opts">${optsHtml}</div>
      ${sess.answered ? renderExpBlock(q) : ''}
    `;
    bot.innerHTML = sess.answered
      ? `<button class="btn btn-pri" onclick="nextEx()">${sess.idx + 1 < tot ? '次の問題へ →' : '結果を見る 📊'}</button>`
      : `<button class="btn btn-sec" onclick="answerQuiz(-1)">わからない（解説を見る）</button>`;
    return;
  }

  // --- FLOW ---
  if (settings.mode === 'flow') {
    const step = q.steps[sess.flowStep];
    const nodes = q.steps.map((st, idx) => {
      const cls = idx < sess.flowStep || sess.answered ? 'done' : (idx === sess.flowStep ? 'cur' : '');
      const lbl = idx < sess.flowStep || sess.answered ? `✅ ${esc(st.opts[st.ans])}` : `ステップ ${idx + 1}`;
      return (idx > 0 ? '<div class="flow-arrow">↓</div>' : '') + `<div class="flow-node ${cls}">${lbl}</div>`;
    }).join('');
    if (!sess.answered) {
      if (!sess.shuffledOpts) sess.shuffledOpts = shuffle(step.opts.map((t, i) => ({ txt: t, isOk: i === step.ans })));
      body.innerHTML = `
        <div class="q-meta"><div class="q-badges"><span class="q-badge">${esc(catName)}</span>${stBadgeHtml(q.id)}</div><span>ステップ ${sess.flowStep + 1}/${q.steps.length}</span></div>
        <div class="q-card">
          <div class="q-text">${esc(q.w)}</div>
          <div class="flow-wrap">${nodes}</div>
          <div style="font-size:.86rem;color:var(--ac);font-weight:700">${esc(step.prompt)}</div>
        </div>
        <div class="opts">${sess.shuffledOpts.map((o, i) => `<button class="opt-btn" onclick="answerFlow(${i})"><span class="opt-k">${i + 1}</span><span>${esc(o.txt)}</span></button>`).join('')}</div>
      `;
      bot.innerHTML = `<button class="btn btn-sec" onclick="endSession(true)">中断して戻る</button>`;
    } else {
      body.innerHTML = `
        <div class="q-meta"><div class="q-badges"><span class="q-badge">${esc(catName)}</span>${stBadgeHtml(q.id)}</div><span>${sess.flowMiss ? '⚠️ ミスあり' : '🎉 全問正解'}</span></div>
        <div class="q-card"><div class="q-text">${esc(q.w)}</div><div class="flow-wrap">${nodes}</div></div>
        ${renderExpBlock(q)}
      `;
      bot.innerHTML = `<button class="btn btn-pri" onclick="nextEx()">${sess.idx + 1 < tot ? '次の問題へ →' : '結果を見る 📊'}</button>`;
    }
    return;
  }

  // --- MULTI ---
  if (settings.mode === 'multi') {
    if (!sess.shuffledOpts) {
      const set = new Set(q.ansIndices);
      sess.shuffledOpts = shuffle(q.opts.map((t, i) => ({ txt: t, isOk: set.has(i) })));
    }
    const optsHtml = sess.shuffledOpts.map((o, i) => {
      const sel = sess.selMulti.has(i);
      let cls = sel ? 'sel' : '';
      if (sess.answered) {
        if (o.isOk && sel) cls = 'ok';
        else if (!o.isOk && sel) cls = 'ng';
        else if (o.isOk && !sel) cls = 'miss';
        else cls = '';
      }
      return `<button class="opt-btn ${cls}" ${sess.answered ? 'disabled' : ''} onclick="toggleMultiOpt(${i})">
        <span class="opt-k">${sel ? '✓' : i + 1}</span><span>${esc(o.txt)}</span></button>`;
    }).join('');
    body.innerHTML = `
      <div class="q-meta"><div class="q-badges"><span class="q-badge">${esc(catName)}</span>${stBadgeHtml(q.id)}</div><span>すべて選べ</span></div>
      <div class="q-card"><div class="q-text">${esc(q.q)}</div></div>
      <div class="opts">${optsHtml}</div>
      ${sess.answered ? renderExpBlock(q) : ''}
    `;
    bot.innerHTML = sess.answered
      ? `<button class="btn btn-pri" onclick="nextEx()">${sess.idx + 1 < tot ? '次の問題へ →' : '結果を見る 📊'}</button>`
      : `<button class="btn btn-pri" onclick="submitMulti()" ${sess.selMulti.size === 0 ? 'disabled' : ''}>判定する (${sess.selMulti.size}個)</button>`;
  }
}

function flipCard() {
  if (!sess || sess.flipped) return;
  sess.flipped = true;
  const q = sess.list[sess.idx];
  speak(q.r || q.w);
  renderExercise();
}
function rateCard(st) {
  const q = sess.list[sess.idx];
  updateStatus(q.id, st);
  if (st === 'mastered') sess.score++;
  else sess.misses.push(q);
  nextEx();
}
function answerQuiz(i) {
  if (!sess || sess.answered) return;
  const q = sess.list[sess.idx];
  sess.answered = true;
  sess.selIdx = i;
  const ok = i >= 0 && sess.shuffledOpts[i]?.isOk;
  updateStatus(q.id, ok);
  if (ok) sess.score++;
  else sess.misses.push(q);
  speak(q.r || q.w);
  renderExercise();
}
function answerFlow(i) {
  if (!sess || sess.answered) return;
  const q = sess.list[sess.idx];
  const step = q.steps[sess.flowStep];
  if (!sess.shuffledOpts[i].isOk) {
    sess.flowMiss = true;
    toast(`ヒント: ${step.note}`);
    return;
  }
  toast('⭕ ' + step.note);
  sess.flowStep++;
  sess.shuffledOpts = null;
  if (sess.flowStep >= q.steps.length) {
    sess.answered = true;
    const ok = !sess.flowMiss;
    updateStatus(q.id, ok);
    if (ok) sess.score++; else sess.misses.push(q);
  }
  renderExercise();
}
function toggleMultiOpt(i) {
  if (!sess || sess.answered) return;
  if (sess.selMulti.has(i)) sess.selMulti.delete(i); else sess.selMulti.add(i);
  renderExercise();
}
function submitMulti() {
  if (!sess || sess.answered) return;
  const q = sess.list[sess.idx];
  sess.answered = true;
  const ok = sess.shuffledOpts.every((o, i) => o.isOk === sess.selMulti.has(i));
  updateStatus(q.id, ok);
  if (ok) sess.score++; else sess.misses.push(q);
  renderExercise();
}
function nextEx() {
  if (!sess) return;
  if (sess.idx + 1 < sess.list.length) {
    sess.idx++; sess.flipped = false; sess.answered = false; sess.selIdx = -1;
    sess.shuffledOpts = null; sess.selMulti = new Set(); sess.flowStep = 0; sess.flowMiss = false;
    renderExercise();
    document.getElementById('ex-body').scrollTop = 0;
  } else {
    endSession(false);
  }
}
function endSession(aborted) {
  if (aborted) { sess = null; go('home'); return; }
  const tot = sess.list.length;
  const pct = tot ? Math.round((sess.score / tot) * 100) : 0;
  document.getElementById('res-body').innerHTML = `
    <div class="res-hero">
      <div style="font-size:.86rem;color:var(--tx2)">${esc(sess.title)}</div>
      <div class="res-score">${pct}%</div>
      <div style="font-weight:700;margin-top:4px">${sess.score} / ${tot} 問クリア</div>
    </div>
    ${sess.misses.length ? `<div class="card" style="display:flex;flex-direction:column;gap:8px">
      <div style="font-weight:800;color:var(--wn)">🔥 要復習（${sess.misses.length}問）</div>
      ${sess.misses.map(m => `<div style="font-size:.84rem;padding:6px 0;border-bottom:1px solid var(--bd)"><b>${esc(m.w)}</b>：${esc(m.m || m.tip || '')}</div>`).join('')}
    </div>` : `<div class="card" style="text-align:center;color:var(--ok);font-weight:800">🎉 全問クリア！定着度が上がりました。</div>`}
  `;
  document.getElementById('res-retry').disabled = sess.misses.length === 0;
  go('res');
}
function retryMiss() {
  if (!sess || !sess.misses.length) return;
  startUnit(sess.catId, [...sess.misses]);
}

// === 10. 一覧・図録＆赤シート画面 ===
const JODOSHI = [
  { id:'ru', n:'る・らる', g:'mizen', gl:'未然', c:'四・ナ・ラに「る」／他は「らる」', m:'受身・尊敬・自発・可能', t:'心情語→自発、打消→可能。' },
  { id:'su', n:'す・さす・しむ', g:'mizen', gl:'未然', c:'四・ナ・ラに「す」／他は「さす」', m:'使役・尊敬', t:'直後に尊敬語があれば最高敬意の尊敬。' },
  { id:'zu', n:'ず', g:'mizen', gl:'未然', c:'未然形接続', m:'打消（〜ない）', t:'連体「ぬ」已然「ね」は完了「ぬ」と識別。' },
  { id:'mu', n:'む・むず', g:'mizen', gl:'未然', c:'未然形接続', m:'推量・意志・適当・勧誘・仮定・婉曲', t:'連体形＋体言は「婉曲（〜ような）」。' },
  { id:'ki', n:'き', g:'renyo', gl:'連用', c:'連用形接続（カ変・サ変特殊）', m:'過去（直接経験）', t:'せ・○・き・し・しか・○。' },
  { id:'keri', n:'けり', g:'renyo', gl:'連用', c:'連用形接続', m:'過去（伝聞）・詠嘆', t:'和歌・会話文の「けり」は詠嘆になりやすい。' },
  { id:'nu', n:'つ・ぬ', g:'renyo', gl:'連用', c:'連用形接続', m:'完了・強意（確述）・並列', t:'「てむ・なむ」＝きっと〜だろう。' },
  { id:'beshi', n:'べし', g:'shushi', gl:'終止', c:'終止形（ラ変は連体形）', m:'推量・意志・可能・当然・命令・適当', t:'頭文字「スイカトメヨ」。' }
];
const SVG_GUIDES = {
  nari: `<svg width="280" height="125" viewBox="0 0 280 125">
    <rect x="65" y="6" width="150" height="28" rx="6" fill="#ffffff" stroke="#0284c7"/>
    <text x="140" y="24" text-anchor="middle" fill="#0f172a" font-size="11" font-weight="bold">「なり」の直前をチェック</text>
    <rect x="8" y="52" width="124" height="38" rx="6" fill="#e0f2fe" stroke="#0284c7"/>
    <text x="70" y="68" text-anchor="middle" fill="#0369a1" font-size="10" font-weight="bold">体言・連体形＋なり</text>
    <text x="70" y="82" text-anchor="middle" fill="#0f172a" font-size="10">→ 断定「〜である」</text>
    <rect x="148" y="52" width="124" height="38" rx="6" fill="#ffe4e6" stroke="#e11d48"/>
    <text x="210" y="68" text-anchor="middle" fill="#be123c" font-size="10" font-weight="bold">終止形(ラ変連体)＋なり</text>
    <text x="210" y="82" text-anchor="middle" fill="#0f172a" font-size="10">→ 伝聞推定「〜そうだ」</text>
    <text x="140" y="114" text-anchor="middle" fill="#b45309" font-size="9.5">※四段「咲く＋なり」同形時は音・声の有無で判断</text>
  </svg>`
};

let refStatusFilter = 'all';
function openRef(tab, fromEx = false) {
  prevScr = fromEx ? 'ex' : 'home';
  if (tab) settings.refTab = tab;
  lsSet(KEY_SET, settings);
  go('ref');
  renderRef();
}
function backFromRef() { go(prevScr === 'ex' && sess ? 'ex' : 'home'); }
function setRefMode(m) { settings.refTab = m; lsSet(KEY_SET, settings); renderRef(); }
function toggleMask() { settings.mask = !settings.mask; lsSet(KEY_SET, settings); renderRef(); }
function resetMasks() { document.querySelectorAll('#ref-content .mk.open').forEach(e => e.classList.remove('open')); toast('赤シートを再隠蔽しました'); }
function onRefSearch() {
  const v = document.getElementById('ref-search').value;
  document.getElementById('ref-search-clr').style.display = v ? 'inline-flex' : 'none';
  renderRef();
}
function clearRefSearch() {
  document.getElementById('ref-search').value = '';
  document.getElementById('ref-search-clr').style.display = 'none';
  renderRef();
}
function setRefStatusFilter(v) { refStatusFilter = v; renderRef(); }
function selectJd(id) { settings.selJd = id; lsSet(KEY_SET, settings); renderRef(); }
function setGuideTab(t) { settings.guideTab = t; lsSet(KEY_SET, settings); renderRef(); }
function startFromRef() { startUnit('ALL'); }

function renderRef() {
  document.getElementById('btn-mask').classList.toggle('red-on', settings.mask);
  document.getElementById('rtab-list').classList.toggle('active', settings.refTab === 'list');
  document.getElementById('rtab-guide').classList.toggle('active', settings.refTab === 'guide');
  const content = document.getElementById('ref-content');
  content.classList.toggle('mask-on', settings.mask);
  const subbar = document.getElementById('ref-subbar');
  const q = document.getElementById('ref-search').value.trim().toLowerCase();

  if (settings.refTab === 'list') {
    subbar.innerHTML = `<div class="ctrl-grid">
      <select class="sel-inp" onchange="setRefStatusFilter(this.value)">
        <option value="all" ${refStatusFilter === 'all' ? 'selected' : ''}>すべて表示</option>
        <option value="none" ${refStatusFilter === 'none' ? 'selected' : ''}>未習得のみ</option>
        <option value="learning" ${refStatusFilter === 'learning' ? 'selected' : ''}>学習中のみ</option>
        <option value="mastered" ${refStatusFilter === 'mastered' ? 'selected' : ''}>習得済のみ</option>
      </select>
      <span style="font-size:.76rem;color:var(--tx2)">教科: ${settings.subj === 'kobun' ? '古文' : '漢文'}</span>
    </div>`;
    const items = allItems().filter(x => {
      if (x.subj !== settings.subj) return false;
      if (refStatusFilter !== 'all' && getSt(x.id) !== refStatusFilter) return false;
      if (q && !(x.w + x.r + x.m + (x.tip || '')).toLowerCase().includes(q)) return false;
      return true;
    });
    content.innerHTML = items.length ? items.map(x => `
      <div class="word-row">
        <div class="word-head">
          <div><span class="word-title">${esc(x.w)}</span><span class="word-read">${esc(x.r)}</span></div>
          ${stBadgeHtml(x.id)}
        </div>
        <div>${fmtMask('{{' + x.m + '}}')}</div>
        <div style="font-size:.76rem;color:var(--tx2)">🎯 ${esc(x.tip || '')}</div>
      </div>`).join('') : `<div class="card" style="text-align:center;color:var(--tx2)">該当する語句がありません。</div>`;
    return;
  }

  // 図録・識別フロービュー
  subbar.innerHTML = `<div class="ref-pills">
    <button class="ref-pill ${settings.guideTab === 'jd' ? 'active' : ''}" onclick="setGuideTab('jd')">助動詞マトリクス</button>
    <button class="ref-pill ${settings.guideTab === 'flow' ? 'active' : ''}" onclick="setGuideTab('flow')">識別SVG</button>
    <button class="ref-pill ${settings.guideTab === 'kn' ? 'active' : ''}" onclick="setGuideTab('kn')">漢文句形まとめ</button>
  </div>`;

  if (settings.guideTab === 'jd') {
    const sel = JODOSHI.find(j => j.id === settings.selJd) || JODOSHI[0];
    content.innerHTML = `<div class="card" style="display:flex;flex-direction:column;gap:10px">
      <div style="font-weight:800;font-size:.9rem;color:var(--ac)">タップ式・重要助動詞マトリクス</div>
      <div class="jd-grid">${JODOSHI.map(j => `
        <button class="jd-cell jd-${j.g} ${j.id === sel.id ? 'sel' : ''}" onclick="selectJd('${j.id}')">
          <span>${esc(j.n)}</span><span style="font-size:.62rem;opacity:.85">${esc(j.gl)}</span>
        </button>`).join('')}</div>
      <div style="background:#f8fafc;border:1px solid var(--ac);border-radius:10px;padding:10px;font-size:.82rem;line-height:1.6">
        <div style="font-weight:800;color:var(--ac)">${esc(sel.n)}</div>
        <div><b>接続：</b>${fmtMask('{{' + sel.c + '}}')}</div>
        <div><b>意味：</b>${fmtMask('{{' + sel.m + '}}')}</div>
        <div style="color:var(--tx2);margin-top:4px">💡 ${esc(sel.t)}</div>
      </div>
    </div>`;
  } else if (settings.guideTab === 'flow') {
    content.innerHTML = `<div class="card" style="display:flex;flex-direction:column;gap:8px">
      <div style="font-weight:800;font-size:.9rem;color:var(--ac)">「なり」の識別SVG</div>
      <div class="svg-box">${SVG_GUIDES.nari}</div>
    </div>`;
  } else {
    content.innerHTML = `<div class="card" style="display:flex;flex-direction:column;gap:8px;font-size:.82rem">
      <div style="font-weight:800;font-size:.9rem;color:var(--ac)">漢文・頻出句形（赤シート対応）</div>
      <div>• <b>未〜</b>：${fmtMask('{{いまだ〜ず}}')}（まだ〜ない）</div>
      <div>• <b>須〜</b>：${fmtMask('{{すべからく〜べし}}')}（ぜひ〜すべきだ）</div>
      <div>• <b>豈〜乎</b>：${fmtMask('{{あに〜んや}}')}（どうして〜だろうか・反語）</div>
      <div>• <b>不亦〜乎</b>：${fmtMask('{{また〜ずや}}')}（なんと〜ではないか・詠嘆）</div>
      <div>• <b>為A所B</b>：${fmtMask('{{AのBする所と為る}}')}（AにBされる・受身）</div>
    </div>`;
  }
}

// === 11. CSV追加 & JSONバックアップ ===
function parseCSVLine(line) {
  const res = []; let cur = '', inQ = false;
  for (let i = 0; i < line.length; i++) {
    const c = line[i];
    if (c === '"') { if (inQ && line[i + 1] === '"') { cur += '"'; i++; } else inQ = !inQ; }
    else if (c === ',' && !inQ) { res.push(cur.trim()); cur = ''; }
    else cur += c;
  }
  res.push(cur.trim());
  return res;
}
function fillSampleCSV() {
  document.getElementById('csv-inp').value = '古文,多義語・重要動詞,ゆかし,ゆかし（シク）,見たい・知りたい・聞きたい,「行く」が語源で対象へ心が引かれる知的欲求,[[ゆかし]]き御文かな。,見たいお手紙だなあ。,見たい・知りたい,奥ゆかしく上品だ,不安で心細い,懐かしく恋しい';
}
function importCSV() {
  const raw = document.getElementById('csv-inp').value.trim();
  if (!raw) { toast('CSVを入力してください'); return; }
  const lines = raw.split(/\r?\n/).map(l => l.trim()).filter(Boolean);
  let added = 0;
  lines.forEach((line, idx) => {
    const c = parseCSVLine(line);
    if (c.length < 5) return;
    if (idx === 0 && c[0].includes('教科')) return;
    const subj = c[0].includes('漢') ? 'kanbun' : 'kobun';
    const catMatch = CATS[subj].find(x => x.name === c[1] || x.id === c[1]);
    const cat = catMatch ? catMatch.id : CATS[subj][0].id;
    customItems.push({
      id: 'cu_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
      subj, cat, w: c[2], r: c[3] || c[2], m: c[4], tip: c[5] || '',
      ex: c[6] || '', tr: c[7] || '', cq: c[8] || c[4],
      cd: [c[9], c[10], c[11]].filter(Boolean)
    });
    added++;
  });
  if (!added) { toast('有効な行が見つかりませんでした'); return; }
  lsSet(KEY_CUSTOM, customItems);
  document.getElementById('csv-inp').value = '';
  toast(`${added}問を追加しました！`);
}
function exportJSON() {
  document.getElementById('json-box').value = JSON.stringify({ version: 'pro-1', progress: prog, custom: customItems, settings }, null, 2);
  toast('JSONを書き出しました');
}
function copyJSON() {
  const box = document.getElementById('json-box');
  if (!box.value.trim()) exportJSON();
  if (navigator.clipboard?.writeText) navigator.clipboard.writeText(box.value).then(() => toast('コピーしました')).catch(() => { box.select(); try { document.execCommand('copy'); toast('コピーしました'); } catch (e) {} });
  else { box.select(); try { document.execCommand('copy'); toast('コピーしました'); } catch (e) {} }
}
function importJSON() {
  try {
    const d = JSON.parse(document.getElementById('json-box').value.trim());
    if (d.progress) prog = d.progress;
    if (Array.isArray(d.custom)) customItems = d.custom;
    if (d.settings) settings = { ...settings, ...d.settings };
    lsSet(KEY_PROG, prog); lsSet(KEY_CUSTOM, customItems); lsSet(KEY_SET, settings);
    toast('バックアップを復元しました！');
  } catch (e) { toast('JSON形式が不正です'); }
}
let rstArmed = false, rstTimer = null;
function resetProgress() {
  const btn = document.getElementById('btn-reset-prog');
  if (!rstArmed) {
    rstArmed = true; btn.textContent = '⚠️ 本当にリセット？（再タップ）';
    clearTimeout(rstTimer); rstTimer = setTimeout(() => { rstArmed = false; btn.textContent = '🗑️ 進捗リセット'; }, 3000);
    return;
  }
  rstArmed = false; btn.textContent = '🗑️ 進捗リセット';
  prog = {}; lsSet(KEY_PROG, prog);
  toast('進捗をリセットしました');
}

renderHome();
</script>
</body>
</html>
```
