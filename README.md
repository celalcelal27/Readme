<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>CSM Stok Takibi</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#1c1a17;
    --surface:#252220;
    --surface-2:#2f2b27;
    --line:#3a352f;
    --cream:#f2ead9;
    --cream-dim:#c9bfab;
    --amber:#d9a441;
    --amber-dim:#9c7830;
    --teal:#3e8e7e;
    --danger:#c1553d;
    --radius:14px;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:
      radial-gradient(circle at 15% 0%, #2a251f 0%, transparent 45%),
      radial-gradient(circle at 90% 10%, #241f1a 0%, transparent 40%),
      var(--bg);
    color:var(--cream);
    font-family:'Inter', system-ui, sans-serif;
    min-height:100vh;
    padding-bottom:100px;
  }
  ::selection{background:var(--amber); color:#1c1a17;}

  header.top{
    padding:28px 20px 18px;
    border-bottom:1px solid var(--line);
    position:relative;
  }
  header.top .eyebrow{
    font-family:'JetBrains Mono', monospace;
    font-size:11px;
    letter-spacing:.14em;
    text-transform:uppercase;
    color:var(--amber);
    display:flex;
    align-items:center;
    gap:8px;
  }
  header.top .eyebrow::before{
    content:"";
    width:6px;height:6px;border-radius:50%;
    background:var(--teal);
    display:inline-block;
  }
  header.top h1{
    font-family:'Fraunces', serif;
    font-weight:600;
    font-size:clamp(28px,7vw,38px);
    margin:6px 0 2px;
    letter-spacing:-.01em;
  }
  header.top p{
    margin:0;
    color:var(--cream-dim);
    font-size:14px;
  }

  .summary-row{
    display:flex;
    gap:10px;
    padding:16px 20px 4px;
    overflow-x:auto;
  }
  .summary-card{
    background:var(--surface);
    border:1px solid var(--line);
    border-radius:var(--radius);
    padding:12px 16px;
    min-width:118px;
    flex:1;
  }
  .summary-card .num{
    font-family:'JetBrains Mono', monospace;
    font-size:22px;
    font-weight:600;
    color:var(--amber);
    line-height:1;
  }
  .summary-card .lbl{
    font-size:11px;
    color:var(--cream-dim);
    margin-top:6px;
    text-transform:uppercase;
    letter-spacing:.05em;
  }
  .summary-card.warn .num{color:var(--danger);}

  .filters{
    display:flex;
    gap:8px;
    padding:14px 20px;
    flex-wrap:wrap;
  }
  .filters select, .filters input{
    background:var(--surface);
    border:1px solid var(--line);
    color:var(--cream);
    border-radius:10px;
    padding:9px 12px;
    font-size:13px;
    font-family:'Inter', sans-serif;
    flex:1;
    min-width:120px;
  }
  .filters select:focus, .filters input:focus{
    outline:2px solid var(--amber-dim);
    outline-offset:1px;
  }

  .search-row{padding:14px 20px 0;}
  .search-row input{
    width:100%;
    background:var(--surface);
    border:1px solid var(--line);
    color:var(--cream);
    border-radius:12px;
    padding:12px 14px;
    font-size:14px;
    font-family:'Inter', sans-serif;
  }
  .search-row input:focus{
    outline:2px solid var(--amber-dim);
    outline-offset:1px;
  }

  .admin-toolbar{
    display:none;
    gap:8px;
    padding:2px 20px 14px;
  }
  body.admin .admin-toolbar{display:flex;}
  .toolbar-btn{
    flex:1;
    background:var(--surface);
    border:1px solid var(--line);
    color:var(--cream-dim);
    border-radius:10px;
    padding:9px;
    font-size:11px;
    font-family:'JetBrains Mono', monospace;
    letter-spacing:.03em;
  }

  .grid{
    display:grid;
    grid-template-columns:repeat(auto-fill, minmax(160px,1fr));
    gap:14px;
    padding:6px 20px 20px;
  }
  .card{
    background:var(--surface);
    border:1px solid var(--line);
    border-radius:var(--radius);
    overflow:hidden;
    display:flex;
    flex-direction:column;
    position:relative;
    cursor:pointer;
    transition:transform .15s ease, border-color .15s ease;
  }
  .card:hover{border-color:var(--amber-dim); transform:translateY(-2px);}
  .card .photo{
    width:100%;
    aspect-ratio:1/1;
    background:var(--surface-2) center/cover no-repeat;
    display:flex;
    align-items:center;
    justify-content:center;
    color:var(--cream-dim);
    font-size:11px;
  }
  .card .body{
    padding:10px 12px 12px;
    display:flex;
    flex-direction:column;
    gap:6px;
  }
  .card .type{
    font-family:'Fraunces', serif;
    font-weight:600;
    font-size:15px;
  }
  .card .model{
    font-family:'JetBrains Mono', monospace;
    font-size:11px;
    color:var(--cream-dim);
    margin-top:-3px;
  }
  .card .meta-row{
    display:flex;
    align-items:center;
    gap:6px;
    font-size:12px;
    color:var(--cream-dim);
  }
  .swatch{
    width:13px;height:13px;border-radius:50%;
    border:1px solid rgba(255,255,255,.25);
    flex-shrink:0;
  }
  .card .stock-line{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-top:2px;
  }
  .card .stock-num{
    font-family:'JetBrains Mono', monospace;
    font-weight:600;
    font-size:16px;
  }
  .badge-low{
    font-family:'JetBrains Mono', monospace;
    font-size:10px;
    background:rgba(193,85,61,.18);
    color:var(--danger);
    border:1px solid rgba(193,85,61,.4);
    padding:2px 6px;
    border-radius:6px;
  }
  .card-actions{
    display:none;
    gap:6px;
    margin-top:6px;
  }
  body.admin .card-actions{display:flex;}
  .card-actions button{
    flex:1;
    font-size:11px;
    padding:6px;
    border-radius:8px;
    border:1px solid var(--line);
    background:var(--surface-2);
    color:var(--cream);
  }
  .card-actions button.del{color:var(--danger); border-color:rgba(193,85,61,.4);}
  .tap-hint{
    font-size:11px;
    color:var(--amber-dim);
    text-align:right;
    margin-top:2px;
  }

  .empty-state{
    grid-column:1/-1;
    text-align:center;
    padding:60px 20px;
    color:var(--cream-dim);
  }
  .empty-state .big{
    font-family:'Fraunces', serif;
    font-size:20px;
    color:var(--cream);
    margin-bottom:6px;
  }

  /* Admin FAB */
  .admin-fab{
    position:fixed;
    bottom:20px;
    right:20px;
    width:52px;height:52px;
    border-radius:50%;
    background:var(--surface);
    border:1px solid var(--line);
    display:flex;
    align-items:center;
    justify-content:center;
    box-shadow:0 6px 18px rgba(0,0,0,.4);
    z-index:40;
    color:var(--cream-dim);
  }
  body.admin .admin-fab{
    background:var(--amber);
    color:#1c1a17;
    border-color:var(--amber);
  }
  .add-fab{
    position:fixed;
    bottom:20px;
    right:82px;
    height:52px;
    border-radius:26px;
    background:var(--teal);
    color:#0f1e1a;
    border:none;
    padding:0 18px;
    font-weight:600;
    font-size:14px;
    display:none;
    align-items:center;
    gap:6px;
    box-shadow:0 6px 18px rgba(0,0,0,.4);
    z-index:40;
  }
  body.admin .add-fab{display:flex;}

  /* Modal */
  .overlay{
    position:fixed; inset:0;
    background:rgba(10,9,8,.72);
    display:none;
    align-items:flex-end;
    justify-content:center;
    z-index:100;
  }
  .overlay.show{display:flex;}
  .sheet{
    background:var(--surface);
    border:1px solid var(--line);
    border-radius:20px 20px 0 0;
    width:100%;
    max-width:480px;
    max-height:88vh;
    overflow-y:auto;
    padding:22px 20px 26px;
  }
  .sheet h2{
    font-family:'Fraunces', serif;
    margin:0 0 16px;
    font-size:21px;
  }
  .field{margin-bottom:14px;}
  .field label{
    display:block;
    font-size:12px;
    color:var(--cream-dim);
    margin-bottom:6px;
    text-transform:uppercase;
    letter-spacing:.04em;
  }
  .field input, .field select{
    width:100%;
    background:var(--surface-2);
    border:1px solid var(--line);
    color:var(--cream);
    border-radius:10px;
    padding:11px 12px;
    font-size:14px;
    font-family:'Inter', sans-serif;
  }
  .field input:focus, .field select:focus{
    outline:2px solid var(--amber-dim);
  }
  .photo-pick{
    display:flex;
    align-items:center;
    gap:12px;
  }
  .photo-pick .preview{
    width:64px;height:64px;
    border-radius:10px;
    background:var(--surface-2) center/cover no-repeat;
    border:1px dashed var(--line);
    flex-shrink:0;
  }
  .photo-pick label.btn{
    background:var(--surface-2);
    border:1px solid var(--line);
    padding:9px 14px;
    border-radius:10px;
    font-size:13px;
    cursor:pointer;
  }
  .photo-pick input[type=file]{display:none;}
  .color-grid{
    display:grid;
    grid-template-columns:repeat(6, 1fr);
    gap:9px;
    margin-bottom:10px;
  }
  .color-grid button{
    width:100%;
    aspect-ratio:1;
    border-radius:50%;
    border:2px solid rgba(255,255,255,.15);
    padding:0;
    cursor:pointer;
    -webkit-tap-highlight-color:transparent;
  }
  .color-grid button.selected{
    border-color:var(--amber);
    box-shadow:0 0 0 3px var(--surface), 0 0 0 5px var(--amber);
  }
  .color-selected-label{
    font-size:13px;
    color:var(--cream-dim);
  }
  .color-selected-label strong{
    color:var(--cream);
    font-weight:600;
  }
  .chip-input-row{
    display:flex;
    gap:8px;
    margin-bottom:10px;
  }
  .chip-input-row input{
    flex:1;
    background:var(--surface-2);
    border:1px solid var(--line);
    color:var(--cream);
    border-radius:10px;
    padding:10px 12px;
    font-size:14px;
    font-family:'Inter', sans-serif;
  }
  .chip-add-btn{
    flex:none !important;
    padding:0 16px !important;
  }
  .chip-list{display:flex; flex-wrap:wrap; gap:8px;}
  .chip{
    display:inline-flex;
    align-items:center;
    gap:6px;
    background:var(--surface-2);
    border:1px solid var(--line);
    padding:7px 12px;
    border-radius:20px;
    font-size:13px;
  }
  .chip .chip-x{
    cursor:pointer;
    color:var(--cream-dim);
    font-weight:700;
    line-height:1;
  }
  .detail-photo{
    width:100%;
    aspect-ratio:1/1;
    border-radius:12px;
    background:var(--surface-2) center/cover no-repeat;
    margin-bottom:16px;
  }
  .detail-section{margin-bottom:18px;}
  .detail-section h3{
    font-family:'Fraunces', serif;
    font-size:13px;
    margin:0 0 9px;
    color:var(--cream-dim);
    text-transform:uppercase;
    letter-spacing:.06em;
    font-weight:600;
  }
  .detail-empty{color:var(--cream-dim); font-size:13px;}
  .detail-model{
    font-family:'JetBrains Mono', monospace;
    font-size:13px;
    color:var(--amber);
    margin:-10px 0 16px;
  }
  .sheet-actions{
    display:flex;
    gap:10px;
    margin-top:18px;
  }
  .sheet-actions button{
    flex:1;
    padding:13px;
    border-radius:12px;
    border:none;
    font-weight:600;
    font-size:14px;
  }
  .btn-primary{background:var(--amber); color:#1c1a17;}
  .btn-ghost{background:var(--surface-2); color:var(--cream); border:1px solid var(--line) !important;}

  .lock-sheet{max-width:320px;}
  .lock-sheet input{text-align:center; letter-spacing:.3em; font-size:20px; font-family:'JetBrains Mono', monospace;}

  .toast{
    position:fixed;
    top:16px; left:50%;
    transform:translateX(-50%) translateY(-140%);
    background:var(--surface);
    border:1px solid var(--line);
    color:var(--cream);
    padding:11px 18px;
    border-radius:10px;
    font-size:13px;
    z-index:200;
    transition:transform .25s ease;
    box-shadow:0 8px 20px rgba(0,0,0,.4);
  }
  .toast.show{transform:translateX(-50%) translateY(0);}
  .toast.err{border-color:rgba(193,85,61,.5); color:#f0b8a9;}

  @media (prefers-reduced-motion: reduce){
    .card, .toast{transition:none;}
  }
</style>
</head>
<body>

<header class="top">
  <div class="eyebrow">stoklar · canlı</div>
  <h1>CSM Stok Takibi</h1>
</header>

<div class="summary-row">
  <div class="summary-card">
    <div class="num" id="sumCesit">0</div>
    <div class="lbl">Ürün Çeşidi</div>
  </div>
  <div class="summary-card">
    <div class="num" id="sumAdet">0</div>
    <div class="lbl">Toplam Adet</div>
  </div>
  <div class="summary-card warn">
    <div class="num" id="sumAz">0</div>
    <div class="lbl">Az Stok</div>
  </div>
</div>

<div class="search-row">
  <input id="searchBox" type="text" placeholder="Model adı, renk veya ürün tipi ara...">
</div>

<div class="filters">
  <select id="filterType">
    <option value="">Tüm Ürünler</option>
    <option value="Bebe">Bebe</option>
    <option value="Patik">Patik</option>
    <option value="Filet">Filet</option>
    <option value="Zenne">Zenne</option>
    <option value="Merdane">Merdane</option>
  </select>
  <select id="filterColor"><option value="">Tüm Renkler</option></select>
  <select id="sortBy">
    <option value="yeni">Son Eklenen</option>
    <option value="model">Model Adına Göre</option>
    <option value="stokAzalan">Stok: Çoktan Aza</option>
    <option value="stokArtan">Stok: Azdan Çoka</option>
  </select>
</div>

<div class="admin-toolbar" id="adminToolbar">
  <button class="toolbar-btn" id="exportBtn">⭳ Yedek İndir</button>
  <button class="toolbar-btn" id="importBtn">⭱ Yedek Yükle</button>
  <input type="file" id="restoreInput" accept="application/json" style="display:none;">
</div>

<div class="grid" id="grid">
  <div class="empty-state" id="emptyState">
    <div class="big">Yükleniyor…</div>
    <div>Stoklar getiriliyor</div>
  </div>
</div>

<button class="add-fab" id="addFab">+ Yeni Ürün</button>
<button class="admin-fab" id="adminFab" title="Yönetici Girişi">
  <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="5" y="11" width="14" height="9" rx="2"></rect><path d="M8 11V7a4 4 0 0 1 8 0v4"></path></svg>
</button>

<!-- LOGIN MODAL -->
<div class="overlay" id="loginOverlay">
  <div class="sheet lock-sheet">
    <h2>Yönetici Girişi</h2>
    <div class="field">
      <label>Şifre</label>
      <input id="loginPass" type="password" inputmode="numeric" maxlength="10" placeholder="••••">
    </div>
    <div class="sheet-actions">
      <button class="btn-ghost" id="loginCancel">Vazgeç</button>
      <button class="btn-primary" id="loginSubmit">Giriş Yap</button>
    </div>
  </div>
</div>

<!-- ADD/EDIT MODAL -->
<div class="overlay" id="formOverlay">
  <div class="sheet">
    <h2 id="formTitle">Yeni Ürün</h2>
    <div class="field photo-pick">
      <div class="preview" id="photoPreview"></div>
      <label class="btn" for="photoInput">Fotoğraf Seç</label>
      <input type="file" id="photoInput" accept="image/*">
    </div>
    <div class="field">
      <label>Ürün Tipi</label>
      <select id="fType">
        <option value="Bebe">Bebe</option>
        <option value="Patik">Patik</option>
        <option value="Filet">Filet</option>
        <option value="Zenne">Zenne</option>
        <option value="Merdane">Merdane</option>
      </select>
    </div>
    <div class="field">
      <label>Model Adı</label>
      <input id="fModel" type="text" placeholder="ör. ZN-014, Klasik Terlik">
    </div>
    <div class="field">
      <label>Renk</label>
      <div class="color-grid" id="fColorGrid"></div>
      <div class="color-selected-label">Seçili: <strong id="fColorLabel">—</strong></div>
    </div>
    <div class="field">
      <label>Stok Adedi</label>
      <input id="fCount" type="number" min="0" step="1" placeholder="0">
    </div>
    <div class="field">
      <label>Boyut Seçenekleri</label>
      <div class="chip-input-row">
        <input id="fSizeInput" type="text" placeholder="ör. 38, 0-3 ay">
        <button type="button" class="btn-ghost chip-add-btn" id="fSizeAdd">Ekle</button>
      </div>
      <div class="chip-list" id="fSizeChips"></div>
    </div>
    <div class="sheet-actions">
      <button class="btn-ghost" id="formCancel">Vazgeç</button>
      <button class="btn-primary" id="formSubmit">Kaydet</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<!-- ÜRÜN DETAY (personel görünümü) -->
<div class="overlay" id="detailOverlay">
  <div class="sheet">
    <h2 id="detailTitle">Ürün</h2>
    <div class="detail-model" id="detailModel"></div>
    <div class="detail-photo" id="detailPhoto"></div>
    <div class="detail-section">
      <h3>Renk</h3>
      <div class="chip-list" id="detailColor"></div>
    </div>
    <div class="detail-section">
      <h3>Boyut Seçenekleri</h3>
      <div class="chip-list" id="detailSizes"></div>
    </div>
    <div class="detail-section">
      <h3>Stok Adedi</h3>
      <div class="stock-num" id="detailStock"></div>
    </div>
    <div class="sheet-actions" id="detailActions"></div>
  </div>
</div>

<script>
/* ---------- AYARLAR ---------- */
const ADMIN_PASS = "1234";
const USE_SUPABASE = false; // localStorage kullanıyoruz (true yaparsan Supabase kullan)

/* Supabase bağlantısı (isteğe bağlı) */
const SUPABASE = {
  URL: "https://opzgathdurhnadljsvyk.supabase.co/rest/v1/stoklar",
  KEY: "sb_publishable_FJT6EVK4XbWpMxJaNx5xdA_c8dDjf-y"
};
const HEADERS = {
  "apikey": SUPABASE.KEY,
  "Authorization": "Bearer " + SUPABASE.KEY,
  "Content-Type": "application/json"
};

/* ---------- RENK KODLARI ---------- */
const RENKLER = [
  ["000","BEYAZ","#FFFFFF"],["001","KIRIK BEYAZ","#F5F0E6"],["002","SİYAH","#161616"],
  ["003","GÜMÜŞ GRİ","#C0C0C0"],["004","GRİ","#808080"],["005","MAVİ","#1E5AA8"],
  ["006","PUDRA","#E7C6C0"],["007","MOR","#6A3FA0"],["008","NAR ÇİÇEĞİ","#E2432B"],
  ["009","LACİVERT","#16215B"],["010","PASTEL YEŞİL","#A8D5AA"],["011","KIRMIZI","#D0201E"],
  ["012","ŞEKER PEMBE","#F7A8C4"],["013","TURKUAZ","#30C1B6"],["014","SAKS MAVİ","#1C7FD6"],
  ["015","SARI","#F5D020"],["016","TURUNCU","#F07C1D"],["017","FUŞYA","#E4127A"],
  ["018","LİLA","#C9A8E0"],["019","ANTRASİT","#3B3F45"],["020","HAKİ","#7A7D4C"],
  ["021","TAŞ GRİ","#A79E94"],["022","AÇIK ANTRASİT","#565B62"],["023","AÇIK PEMBE","#F4C6D0"],
  ["024","EKRU","#E9E1CE"],["025","MİNT","#A0E7D4"],["026","KREM","#F3E9D2"],
  ["027","SU YEŞİLİ","#8FD9C4"],["028","VİZON","#A78E7B"],["029","FÜME","#4B4B4B"],
  ["030","AÇIK GRİ","#D3D3D3"],["031","PEMBE","#F49AC2"],["050","BEJ","#E4D5B7"],
  ["051","CAMEL","#C19A6B"],["090","SOMON","#FA8072"]
];
const renkHex  = kod => (RENKLER.find(r=>r[0]===kod)||[])[2] || "#888";
const renkAd   = kod => (RENKLER.find(r=>r[0]===kod)||[])[1] || kod;

/* ---------- DURUM ---------- */
let stoklar = [];
let isAdmin = false;
let editingId = null;
let pendingPhoto = null; // base64
let pendingSizes = []; // formdaki boyut çipleri

/* ---------- YARDIMCI ---------- */
const $ = id => document.getElementById(id);
function toast(msg, isErr){
  const t = $("toast");
  t.textContent = msg;
  t.className = "toast show" + (isErr ? " err":"");
  setTimeout(()=>t.classList.remove("show"), 2600);
}

/* renk filtresini ve renk paletini oluştur */
let selectedColorKod = RENKLER[0][0];

function setupColorPickers(){
  const filterSel = $("filterColor");
  RENKLER.forEach(([kod, ad]) => {
    const opt = document.createElement("option");
    opt.value = kod; opt.textContent = ad;
    filterSel.appendChild(opt);
  });

  const grid = $("fColorGrid");
  RENKLER.forEach(([kod, ad, hex]) => {
    const btn = document.createElement("button");
    btn.type = "button";
    btn.style.background = hex;
    btn.title = ad;
    btn.dataset.kod = kod;
    btn.addEventListener("click", ()=>selectColor(kod));
    grid.appendChild(btn);
  });
}

function selectColor(kod){
  selectedColorKod = kod;
  $("fColorGrid").querySelectorAll("button").forEach(b=>{
    b.classList.toggle("selected", b.dataset.kod === kod);
  });
  $("fColorLabel").textContent = renkAd(kod);
}

/* ---------- VERİ ÇEKME ---------- */
async function fetchStok(){
  try{
    if(USE_SUPABASE){
      const res = await fetch(SUPABASE.URL + "?select=*&order=created_at.desc", { headers: HEADERS });
      if(!res.ok) throw new Error("Sunucu hatası: " + res.status);
      stoklar = await res.json();
    }else{
      const saved = localStorage.getItem("stoklar_data");
      stoklar = saved ? JSON.parse(saved) : [];
    }
    render();
  }catch(err){
    console.error(err);
    $("grid").innerHTML = '<div class="empty-state"><div class="big">Bağlantı sorunu</div><div>Stoklar yüklenemedi. İnternetinizi kontrol edin.</div></div>';
    toast("Stoklar yüklenirken hata oluştu", true);
  }
}

/* ---------- RENDER ---------- */
function render(){
  const grid = $("grid");
  const typeF = $("filterType").value;
  const colorF = $("filterColor").value;
  const searchF = $("searchBox").value.trim().toLowerCase();
  const sortV = $("sortBy").value;

  let list = stoklar.filter(s=>{
    if(typeF && s.urun_tipi !== typeF) return false;
    if(colorF && s.renk_kod !== colorF) return false;
    if(searchF){
      const hay = ((s.model_adi||"") + " " + (s.urun_tipi||"") + " " + renkAd(s.renk_kod)).toLowerCase();
      if(!hay.includes(searchF)) return false;
    }
    return true;
  });

  list.sort((a,b)=>{
    if(sortV === "model") return (a.model_adi||"").localeCompare(b.model_adi||"", "tr");
    if(sortV === "stokAzalan") return (b.adet||0) - (a.adet||0);
    if(sortV === "stokArtan") return (a.adet||0) - (b.adet||0);
    return new Date(b.created_at||0) - new Date(a.created_at||0);
  });

  // özet (filtre uygulanmamış tam liste üzerinden)
  $("sumCesit").textContent = stoklar.length;
  $("sumAdet").textContent = stoklar.reduce((a,s)=>a+(s.adet||0),0);
  $("sumAz").textContent = stoklar.filter(s=>(s.adet||0) <= 3).length;

  if(list.length === 0){
    grid.innerHTML = '<div class="empty-state"><div class="big">Kayıt bulunamadı</div><div>Filtreleri temizleyin veya yeni ürün ekleyin.</div></div>';
    return;
  }

  grid.innerHTML = list.map(s=>{
    const low = (s.adet||0) <= 3;
    const photoStyle = s.fotograf ? `background-image:url('${s.fotograf}')` : "";
    return `
    <div class="card" data-id="${s.id}">
      <div class="photo" style="${photoStyle}">${s.fotograf ? "" : "fotoğraf yok"}</div>
      <div class="body">
        <div class="type">${escapeHtml(s.urun_tipi||"")}</div>
        ${s.model_adi ? `<div class="model">${escapeHtml(s.model_adi)}</div>` : ""}
        <div class="meta-row">
          <span class="swatch" style="background:${renkHex(s.renk_kod)}"></span>
          <span>${escapeHtml(renkAd(s.renk_kod))}</span>
        </div>
        <div class="stock-line">
          <span class="stock-num">${s.adet ?? 0} adet</span>
          ${low ? '<span class="badge-low">AZ STOK</span>' : ""}
        </div>
        <div class="tap-hint">Detay →</div>
        <div class="card-actions">
          <button class="edit" data-id="${s.id}">Düzenle</button>
          <button class="del" data-id="${s.id}">Sil</button>
        </div>
      </div>
    </div>`;
  }).join("");

  grid.querySelectorAll(".card").forEach(c=>c.addEventListener("click", e=>{
    if(e.target.closest(".card-actions")) return;
    openDetail(c.dataset.id);
  }));
  grid.querySelectorAll(".edit").forEach(b=>b.addEventListener("click", e=>{
    e.stopPropagation();
    openForm(b.dataset.id);
  }));
  grid.querySelectorAll(".del").forEach(b=>b.addEventListener("click", e=>{
    e.stopPropagation();
    deleteStok(b.dataset.id);
  }));
}

function escapeHtml(str){
  return String(str).replace(/[&<>"']/g, c=>({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c]));
}

/* ---------- ÜRÜN DETAY (personel görünümü) ---------- */
function openDetail(id){
  const item = stoklar.find(s=>String(s.id)===String(id));
  if(!item) return;

  $("detailTitle").textContent = item.urun_tipi || "Ürün";
  $("detailModel").textContent = item.model_adi || "";
  $("detailModel").style.display = item.model_adi ? "block" : "none";
  $("detailPhoto").style.backgroundImage = item.fotograf ? `url('${item.fotograf}')` : "";
  $("detailColor").innerHTML = `<span class="chip"><span class="swatch" style="background:${renkHex(item.renk_kod)}"></span>${escapeHtml(renkAd(item.renk_kod))}</span>`;

  const sizes = item.boyutlar || [];
  $("detailSizes").innerHTML = sizes.length
    ? sizes.map(sz=>`<span class="chip">${escapeHtml(sz)}</span>`).join("")
    : `<span class="detail-empty">Boyut seçeneği tanımlanmamış</span>`;

  $("detailStock").textContent = (item.adet ?? 0) + " adet";

  const actions = $("detailActions");
  actions.innerHTML = '<button class="btn-ghost" id="detailClose">Kapat</button>' +
    (isAdmin ? '<button class="btn-primary" id="detailEdit">Düzenle</button>' : "");

  $("detailOverlay").classList.add("show");
  $("detailClose").addEventListener("click", closeDetail);
  if(isAdmin){
    $("detailEdit").addEventListener("click", ()=>{ closeDetail(); openForm(item.id); });
  }
}
function closeDetail(){
  $("detailOverlay").classList.remove("show");
}

/* ---------- ADMIN GİRİŞ ---------- */
$("adminFab").addEventListener("click", ()=>{
  if(isAdmin){
    isAdmin = false;
    document.body.classList.remove("admin");
    toast("Yönetici modundan çıkıldı");
    render();
  }else{
    $("loginOverlay").classList.add("show");
    $("loginPass").value = "";
    $("loginPass").focus();
  }
});
$("loginCancel").addEventListener("click", ()=> $("loginOverlay").classList.remove("show"));
$("loginSubmit").addEventListener("click", tryLogin);
$("loginPass").addEventListener("keydown", e=>{ if(e.key==="Enter") tryLogin(); });
function tryLogin(){
  if($("loginPass").value === ADMIN_PASS){
    isAdmin = true;
    document.body.classList.add("admin");
    $("loginOverlay").classList.remove("show");
    toast("Yönetici modu açık");
    render();
  }else{
    toast("Şifre hatalı", true);
  }
}

/* ---------- FORM (EKLE/DÜZENLE) ---------- */
$("addFab").addEventListener("click", ()=>openForm(null));
$("formCancel").addEventListener("click", closeForm);
function closeForm(){
  $("formOverlay").classList.remove("show");
  editingId = null;
  pendingPhoto = null;
}
function openForm(id){
  editingId = id;
  pendingPhoto = null;
  const existing = id ? stoklar.find(s=>String(s.id)===String(id)) : null;
  $("formTitle").textContent = existing ? "Ürünü Düzenle" : "Yeni Ürün";
  $("fType").value = existing ? existing.urun_tipi : "Bebe";
  $("fModel").value = existing ? (existing.model_adi||"") : "";
  selectColor(existing ? existing.renk_kod : RENKLER[0][0]);
  $("fCount").value = existing ? (existing.adet||0) : "";
  pendingSizes = existing && existing.boyutlar ? [...existing.boyutlar] : [];
  renderSizeChips();
  $("fSizeInput").value = "";
  $("photoPreview").style.backgroundImage = existing && existing.fotograf ? `url('${existing.fotograf}')` : "";
  $("photoInput").value = "";
  $("formOverlay").classList.add("show");
}

function renderSizeChips(){
  const box = $("fSizeChips");
  box.innerHTML = pendingSizes.map((sz,i)=>
    `<span class="chip">${escapeHtml(sz)} <span class="chip-x" data-i="${i}">×</span></span>`
  ).join("");
  box.querySelectorAll(".chip-x").forEach(x=>x.addEventListener("click", ()=>{
    pendingSizes.splice(Number(x.dataset.i), 1);
    renderSizeChips();
  }));
}
function addSizeChip(){
  const v = $("fSizeInput").value.trim();
  if(!v) return;
  if(!pendingSizes.includes(v)) pendingSizes.push(v);
  $("fSizeInput").value = "";
  renderSizeChips();
  $("fSizeInput").focus();
}
$("fSizeAdd").addEventListener("click", addSizeChip);
$("fSizeInput").addEventListener("keydown", e=>{
  if(e.key === "Enter"){ e.preventDefault(); addSizeChip(); }
});

$("photoInput").addEventListener("change", e=>{
  const file = e.target.files[0];
  if(!file) return;
  const reader = new FileReader();
  reader.onload = ev=>{
    const img = new Image();
    img.onload = ()=>{
      const maxW = 800;
      const scale = Math.min(1, maxW / img.width);
      const canvas = document.createElement("canvas");
      canvas.width = img.width * scale;
      canvas.height = img.height * scale;
      const ctx = canvas.getContext("2d");
      ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
      pendingPhoto = canvas.toDataURL("image/jpeg", 0.72);
      $("photoPreview").style.backgroundImage = `url('${pendingPhoto}')`;
    };
    img.src = ev.target.result;
  };
  reader.readAsDataURL(file);
});

$("formSubmit").addEventListener("click", saveStok);
async function saveStok(){
  const payload = {
    urun_tipi: $("fType").value,
    model_adi: $("fModel").value.trim(),
    renk_kod: selectedColorKod,
    renk_isim: renkAd(selectedColorKod),
    adet: parseInt($("fCount").value || "0", 10),
    boyutlar: [...pendingSizes]
  };
  if(!editingId) payload.created_at = new Date().toISOString();
  if(pendingPhoto) payload.fotograf = pendingPhoto;

  try{
    if(USE_SUPABASE){
      let res;
      if(editingId){
        res = await fetch(SUPABASE.URL + "?id=eq." + editingId, {
          method: "PATCH", headers: { ...HEADERS, "Prefer":"return=representation" },
          body: JSON.stringify(payload)
        });
      }else{
        res = await fetch(SUPABASE.URL, {
          method: "POST", headers: { ...HEADERS, "Prefer":"return=representation" },
          body: JSON.stringify(payload)
        });
      }
      if(!res.ok) throw new Error(await res.text());
    }else{
      // localStorage
      if(editingId){
        const idx = stoklar.findIndex(s=>String(s.id)===String(editingId));
        if(idx>=0) stoklar[idx] = { ...stoklar[idx], ...payload };
      }else{
        payload.id = "local_" + Date.now() + "_" + Math.random().toString(36).substr(2,9);
        stoklar.unshift(payload);
      }
      localStorage.setItem("stoklar_data", JSON.stringify(stoklar));
    }
    toast(editingId ? "Ürün güncellendi" : "Ürün eklendi");
    closeForm();
    fetchStok();
  }catch(err){
    console.error(err);
    toast("Kaydedilemedi, tekrar deneyin", true);
  }
}

async function deleteStok(id){
  if(!confirm("Bu ürünü silmek istediğinize emin misiniz?")) return;
  try{
    if(USE_SUPABASE){
      const res = await fetch(SUPABASE.URL + "?id=eq." + id, { method:"DELETE", headers: HEADERS });
      if(!res.ok) throw new Error(await res.text());
    }else{
      stoklar = stoklar.filter(s=>String(s.id)!==String(id));
      localStorage.setItem("stoklar_data", JSON.stringify(stoklar));
    }
    toast("Ürün silindi");
    fetchStok();
  }catch(err){
    console.error(err);
    toast("Silinemedi, tekrar deneyin", true);
  }
}

/* ---------- YEDEKLE / GERİ YÜKLE ---------- */
$("exportBtn").addEventListener("click", exportBackup);
$("importBtn").addEventListener("click", ()=>$("restoreInput").click());
$("restoreInput").addEventListener("change", handleRestoreFile);

function exportBackup(){
  const blob = new Blob([JSON.stringify(stoklar, null, 2)], { type:"application/json" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "csm-stok-yedek-" + new Date().toISOString().slice(0,10) + ".json";
  document.body.appendChild(a);
  a.click();
  a.remove();
  URL.revokeObjectURL(url);
  toast("Yedek indirildi");
}

function handleRestoreFile(e){
  const file = e.target.files[0];
  if(!file) return;
  if(USE_SUPABASE){
    toast("Bulut modunda geri yükleme desteklenmiyor", true);
    e.target.value = "";
    return;
  }
  const reader = new FileReader();
  reader.onload = ev=>{
    try{
      const data = JSON.parse(ev.target.result);
      if(!Array.isArray(data)) throw new Error("Geçersiz format");
      if(!confirm("Bu işlem mevcut " + stoklar.length + " kaydın üzerine yazacak. Devam edilsin mi?")) return;
      stoklar = data;
      localStorage.setItem("stoklar_data", JSON.stringify(stoklar));
      toast("Yedek geri yüklendi");
      render();
    }catch(err){
      console.error(err);
      toast("Dosya okunamadı, geçerli bir yedek dosyası seçin", true);
    }
  };
  reader.readAsText(file);
  e.target.value = "";
}

/* ---------- FİLTRELER ---------- */
$("filterType").addEventListener("change", render);
$("filterColor").addEventListener("change", render);
$("sortBy").addEventListener("change", render);
$("searchBox").addEventListener("input", render);

/* ---------- BAŞLAT ---------- */
setupColorPickers();
selectColor(RENKLER[0][0]);
fetchStok();
</script>
</body>
</html>
