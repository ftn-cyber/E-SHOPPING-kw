<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>e-shopping — 100% Produk Palsu Bersertifikat</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,600;0,9..144,900;1,9..144,500&family=Inter:wght@400;500;600;700;800&display=swap');

  :root{
    --ink:#1B1035;
    --cream:#FFF8ED;
    --amber:#FFB020;
    --danger:#E8483A;
    --teal:#2AA198;
    --line: rgba(27,16,53,0.12);
  }
  *{box-sizing:border-box;}
  body{margin:0;font-family:'Inter',sans-serif;background:var(--cream);color:var(--ink);}
  h1,h2,h3{font-family:'Fraunces',serif;margin:0;}
  a{text-decoration:none;color:inherit;}

  /* ---------- HEADER ---------- */
  header{
    position:sticky; top:0; z-index:50;
    background:var(--ink); color:var(--cream);
    padding:14px 24px; display:flex; align-items:center; justify-content:space-between;
    border-bottom:3px solid var(--amber);
  }
  .logo{font-family:'Fraunces',serif; font-weight:900; font-size:22px; letter-spacing:-0.5px;}
  .logo span{color:var(--amber);}
  .badge-fake{
    font-size:11px; background:var(--danger); color:#fff; padding:3px 8px; border-radius:20px;
    margin-left:8px; font-family:'Inter'; font-weight:700; vertical-align:middle;
  }
  nav{display:flex; gap:10px;}
  nav button{
    background:transparent; border:1.5px solid var(--amber); color:var(--cream);
    padding:8px 16px; border-radius:8px; font-weight:600; cursor:pointer; font-family:'Inter';
    transition:.15s;
  }
  nav button:hover{background:var(--amber); color:var(--ink);}

  /* ---------- HERO ---------- */
  .hero{
    background:
      repeating-linear-gradient(135deg, rgba(255,176,32,0.08) 0 12px, transparent 12px 26px),
      var(--ink);
    color:var(--cream); padding:64px 24px 48px; text-align:center; position:relative; overflow:hidden;
  }
  .hero h1{font-size:clamp(32px,6vw,58px); line-height:1.05; font-weight:900;}
  .hero h1 em{color:var(--amber); font-style:italic;}
  .hero p{max-width:560px; margin:18px auto 0; font-size:16px; opacity:.85;}
  .disclaimer-ribbon{
    display:inline-block; margin-top:22px; background:var(--danger); color:#fff;
    padding:8px 18px; border-radius:999px; font-weight:700; font-size:13px;
    box-shadow:0 6px 18px rgba(232,72,58,.3);
  }

  /* ---------- PRODUCT GRID ---------- */
  .container{max-width:1180px; margin:0 auto; padding:40px 24px;}
  .section-title{display:flex; align-items:baseline; gap:12px; margin-bottom:22px;}
  .section-title h2{font-size:28px;}
  .section-title span{font-size:13px; color:var(--ink); opacity:.5;}

  .grid{display:grid; grid-template-columns:repeat(auto-fill, minmax(250px,1fr)); gap:20px;}
  .card{
    background:#fff; border:1px solid var(--line); border-radius:14px; overflow:hidden;
    display:flex; flex-direction:column; transition:.2s;
  }
  .card:hover{transform:translateY(-4px); box-shadow:0 14px 30px rgba(27,16,53,0.1);}
  .thumb{
    height:150px; display:flex; align-items:center; justify-content:center; font-size:52px;
    background:linear-gradient(135deg,#FFE8C2,#FFD1A9);
  }
  .card-body{padding:14px 16px 16px; display:flex; flex-direction:column; gap:6px; flex:1;}
  .card-body h3{font-size:16px; font-weight:600; font-family:'Inter';}
  .price{font-family:'Fraunces',serif; font-weight:700; font-size:19px; color:var(--danger);}
  .price del{font-family:'Inter'; font-size:13px; color:#999; font-weight:400; margin-left:6px;}
  .meta{font-size:12px; color:#8a8194; display:flex; justify-content:space-between;}
  .stars{color:var(--amber); font-size:13px;}
  .btn-review{
    margin-top:8px; background:var(--ink); color:var(--cream); border:none; padding:9px 0;
    border-radius:8px; font-weight:600; cursor:pointer; font-family:'Inter'; font-size:13px;
  }
  .btn-review:hover{background:var(--teal);}

  /* review panel */
  .review-panel{
    display:none; margin-top:10px; border-top:1px dashed var(--line); padding-top:10px;
  }
  .review-panel.open{display:block;}
  .review-item{font-size:12.5px; background:#FBF6EC; border-radius:8px; padding:8px 10px; margin-bottom:6px;}
  .review-item b{display:block; font-size:11.5px; color:var(--teal);}
  .comment-form{display:flex; gap:6px; margin-top:8px;}
  .comment-form input{
    flex:1; padding:8px 10px; border-radius:8px; border:1px solid var(--line); font-size:12.5px; font-family:'Inter';
  }
  .comment-form button{
    background:var(--amber); border:none; padding:0 12px; border-radius:8px; font-weight:700; cursor:pointer;
  }

  /* ---------- MODAL ---------- */
  .overlay{
    position:fixed; inset:0; background:rgba(27,16,53,.55); display:none;
    align-items:center; justify-content:center; z-index:100; padding:20px;
  }
  .overlay.open{display:flex;}
  .modal{
    background:var(--cream); border-radius:16px; padding:32px; width:100%; max-width:380px;
    box-shadow:0 30px 60px rgba(0,0,0,.3); position:relative;
  }
  .modal h2{font-size:24px; margin-bottom:4px;}
  .modal p.sub{font-size:13px; color:#8a8194; margin-bottom:18px;}
  .modal label{font-size:12px; font-weight:600; display:block; margin-bottom:5px; margin-top:12px;}
  .modal input{
    width:100%; padding:10px 12px; border-radius:8px; border:1px solid var(--line); font-family:'Inter'; font-size:14px;
  }
  .modal .submit{
    width:100%; margin-top:20px; padding:11px 0; background:var(--ink); color:var(--cream);
    border:none; border-radius:8px; font-weight:700; cursor:pointer; font-size:14px;
  }
  .modal .submit:hover{background:var(--teal);}
  .close-x{
    position:absolute; top:14px; right:16px; background:none; border:none; font-size:18px; cursor:pointer; color:#8a8194;
  }
  .switch-line{font-size:12.5px; text-align:center; margin-top:14px; color:#8a8194;}
  .switch-line a{color:var(--danger); font-weight:700; cursor:pointer;}
  .hint{
    margin-top:14px; font-size:11px; background:#FBF0E8; border:1px dashed var(--danger); color:var(--danger);
    padding:8px 10px; border-radius:8px; line-height:1.4;
  }

  /* ---------- ADMIN PANEL ---------- */
  .admin-wrap{display:none;}
  .admin-wrap.open{display:block;}
  .admin-header{
    background:var(--ink); color:var(--cream); padding:20px 24px; display:flex; justify-content:space-between; align-items:center;
    border-bottom:3px solid var(--danger);
  }
  .admin-header h1{font-size:20px;}
  .admin-header button{
    background:var(--danger); color:#fff; border:none; padding:8px 14px; border-radius:8px; font-weight:700; cursor:pointer;
  }
  table{width:100%; border-collapse:collapse; margin-top:20px; font-size:13px; background:#fff; border-radius:10px; overflow:hidden;}
  th,td{padding:10px 12px; text-align:left; border-bottom:1px solid var(--line);}
  th{background:#F1EBDD; font-weight:700;}
  tr.flagged{background:#FFF3E9;}
  .flag-code{
    font-family:monospace; background:var(--ink); color:var(--amber); padding:2px 6px; border-radius:5px; font-size:11.5px;
  }
  .copy-btn{
    margin-left:8px; background:var(--teal); color:#fff; border:none; padding:3px 10px; border-radius:6px;
    font-size:11px; font-weight:700; cursor:pointer; font-family:'Inter';
  }
  .copy-btn:hover{background:#238b84;}
  .copy-status{margin-left:6px; font-size:11px; color:var(--teal); font-weight:600;}
  .warn-box{
    background:#FBF0E8; border:1px solid var(--danger); color:var(--danger); padding:14px 16px; border-radius:10px;
    font-size:13px; margin-top:20px; line-height:1.5;
  }

  footer{text-align:center; padding:30px; font-size:12px; color:#8a8194;}
</style>
</head>
<body>

<!-- ================= STORE VIEW ================= -->
<div id="storeView">
  <header>
    <div class="logo">e-<span>shopping</span><span class="badge-fake">SEMUA PALSU</span></div>
    <nav>
      <button onclick="openModal('login')">Masuk</button>
      <button onclick="openModal('signup')">Daftar</button>
    </nav>
  </header>

  <section class="hero">
    <h1>Belanja <em>tanpa</em> rasa aman.</h1>
    <p>e-shopping adalah marketplace simulasi untuk belajar keamanan web. Semua produk, ulasan, dan transaksi di sini sepenuhnya fiktif.</p>
    <div class="disclaimer-ribbon">⚠️ Ini situs demo edukasi — jangan masukkan data asli</div>
  </section>

  <div class="container">
    <div class="section-title"><h2>Produk Pilihan</h2><span id="prodCount"></span></div>
    <div class="grid" id="productGrid"></div>
  </div>

  <footer>e-shopping © 2026 — Proyek demo edukasi keamanan siber. Tidak ada transaksi nyata di sini.</footer>
</div>

<!-- ================= ADMIN VIEW ================= -->
<div class="admin-wrap" id="adminView">
  <div class="admin-header">
    <h1>🚩 Panel Admin — Akses Tidak Sah Terdeteksi</h1>
    <button onclick="logoutAdmin()">Keluar</button>
  </div>
  <div class="container">
    <div class="warn-box">
      <b>Kamu baru saja "berhasil" login</b> dengan memasukkan payload SQL Injection ke kolom username
      (<code>' or 1=1 --</code>). Di aplikasi nyata yang rentan, trik ini membuat query login selalu
      bernilai benar — sehingga sistem salah mengira kamu adalah admin. Panel di bawah ini murni simulasi
      lokal untuk menunjukkan <i>kenapa</i> validasi input & prepared statement itu penting.
    </div>
    <div class="section-title" style="margin-top:24px;"><h2>30 Transaksi Terbaru</h2></div>
    <table>
      <thead><tr><th>ID</th><th>Produk</th><th>Total</th><th>Status</th></tr></thead>
      <tbody id="txBody"></tbody>
    </table>
  </div>
  <footer>Simulasi selesai. Tidak ada data yang benar-benar bocor — semua nomor di atas dihasilkan secara acak.</footer>
</div>

<!-- ================= AUTH MODAL ================= -->
<div class="overlay" id="overlay">
  <div class="modal" id="modalBox"></div>
</div>

<script>
/* ---------------- DATA PRODUK ---------------- */
const emojis = ['👟','🎧','⌚','👜','📱','🧴','🕶️','🧸','🖥️','🚲','🪑','📷','🧺','🔦','🎮','🧵'];
const namaProduk = [
  "Sepatu Lari 'Anti Gravitasi'","Headphone Peredam Realita","Jam Tangan Waktu Mundur",
  "Tas Kulit Sintetis 'Kulit Asli'","Ponsel Baterai 100 Hari","Sabun Cuci Muka Ajaib",
  "Kacamata Anti Sinar Kosmik","Boneka Beruang Bersuara Alarm","Laptop Ultra Ringan Fiktif",
  "Sepeda Lipat Jarak Jauh","Kursi Kerja Ergonomis Palsu","Kamera Instan Retro-Futuristik",
  "Keranjang Belanja Multifungsi","Senter Selam 5000 Lumen","Konsol Game Edisi Terbatas",
  "Benang Jahit Anti Putus","Blender Portable USB","Speaker Bluetooth Tahan Air",
  "Router WiFi Jangkauan Galaksi","Rice Cooker Pintar AI"
];
function rnd(min,max){return Math.floor(Math.random()*(max-min+1))+min;}
function genReviews(n){
  const templ = [
    "Barangnya cepat sampai, {adj}!","Kualitas {adj}, sesuai harga.","Packing rapi, {adj} banget.",
    "Sudah dipakai sebulan, {adj}.","Pengiriman {adj}, respon seller ramah.","Produk {adj}, akan beli lagi."
  ];
  const adj = ["mantap","lumayan","oke","bagus","standar","cukup memuaskan"];
  const names = ["Budi_92","Sari.K","dewi_shop","AndiTravel","Nia_official","RizkyM","fitriaaa","Tono99"];
  let arr=[];
  for(let i=0;i<n;i++){
    let t = templ[rnd(0,templ.length-1)].replace("{adj}", adj[rnd(0,adj.length-1)]);
    arr.push({name:names[rnd(0,names.length-1)], text:t});
  }
  return arr;
}

const products = namaProduk.map((n,i)=>({
  id:i, name:n, emoji:emojis[i%emojis.length],
  price: rnd(29,899)*1000,
  original: rnd(900,1500)*1000,
  sold: rnd(12,4300),
  rating: (rnd(38,50)/10).toFixed(1),
  reviews: genReviews(rnd(2,4))
}));

function rupiah(n){return "Rp"+n.toLocaleString('id-ID');}

function renderProducts(){
  const grid = document.getElementById('productGrid');
  document.getElementById('prodCount').textContent = products.length + " produk";
  grid.innerHTML = products.map(p=>`
    <div class="card">
      <div class="thumb">${p.emoji}</div>
      <div class="card-body">
        <h3>${p.name}</h3>
        <div class="price">${rupiah(p.price)} <del>${rupiah(p.original)}</del></div>
        <div class="meta"><span class="stars">★ ${p.rating}</span><span>Terjual ${p.sold.toLocaleString('id-ID')}</span></div>
        <button class="btn-review" onclick="toggleReview(${p.id})">Lihat ulasan & komentar</button>
        <div class="review-panel" id="rev-${p.id}">
          <div id="revlist-${p.id}">
            ${p.reviews.map(r=>`<div class="review-item"><b>${r.name}</b>${r.text}</div>`).join('')}
          </div>
          <div class="comment-form">
            <input type="text" id="input-${p.id}" placeholder="Tulis komentar...">
            <button onclick="submitComment(${p.id})">Kirim</button>
          </div>
        </div>
      </div>
    </div>
  `).join('');
}
renderProducts();

function toggleReview(id){
  document.getElementById('rev-'+id).classList.toggle('open');
}

/* XSS teaching demo: render comment as HTML so an <img onerror> payload actually fires,
   but everything stays local — no external navigation, no real cookies of value. */
function submitComment(id){
  const input = document.getElementById('input-'+id);
  const text = input.value.trim();
  if(!text) return;
  const list = document.getElementById('revlist-'+id);
  const wrapper = document.createElement('div');
  wrapper.className = 'review-item';
  wrapper.innerHTML = `<b>Kamu</b><span></span>`;
  // Detect the classic XSS teaching payload pattern (img onerror) vs plain text.
  const looksLikeMarkup = /<[a-z][\s\S]*>/i.test(text);
  const span = wrapper.querySelector('span');
  if(looksLikeMarkup){
    span.innerHTML = text; // deliberately rendered unescaped — this IS the vulnerability demo
    list.prepend(wrapper);
    setTimeout(()=>{
      showXssExplainer();
    }, 300);
  } else {
    span.textContent = text;
    list.prepend(wrapper);
  }
  input.value = '';
}

function showXssExplainer(){
  openModal('xss');
}

/* ---------------- MODALS ---------------- */
function openModal(type){
  document.getElementById('overlay').classList.add('open');
  const box = document.getElementById('modalBox');
  if(type==='signup'){
    box.innerHTML = `
      <button class="close-x" onclick="closeModal()">✕</button>
      <h2>Daftar Akun</h2>
      <p class="sub">Buat akun PasarPura kamu (data ini tidak dikirim kemana pun).</p>
      <label>Nama</label><input id="su-name" placeholder="Nama lengkap">
      <label>Email</label><input id="su-email" placeholder="nama@email.com">
      <label>Kata sandi</label><input id="su-pass" type="password" placeholder="••••••••">
      <button class="submit" onclick="doSignup()">Daftar sekarang</button>
      <div class="switch-line">Sudah punya akun? <a onclick="openModal('login')">Masuk di sini</a></div>
    `;
  } else if(type==='login'){
    box.innerHTML = `
      <button class="close-x" onclick="closeModal()">✕</button>
      <h2>Masuk</h2>
      <p class="sub">Masuk ke akun PasarPura kamu.</p>
      <label>Username / Email</label><input id="li-user" placeholder="user@e-shopping.com">
      <label>Kata sandi</label><input id="li-pass" type="password" placeholder="••••••••">
      <button class="submit" onclick="doLogin()">Masuk</button>
      <div class="switch-line">Belum punya akun? <a onclick="openModal('signup')">Daftar di sini</a></div>
      <div class="hint">💡 Ini demo edukasi: coba masukkan payload SQL Injection klasik di kolom username, mis. <code>' or 1=1 --</code>, untuk melihat simulasi bypass login.</div>
    `;
  } else if(type==='xss'){
    box.innerHTML = `
      <button class="close-x" onclick="closeModal()">✕</button>
      <h2>⚠️ Simulasi XSS Terdeteksi</h2>
      <p class="sub">Kolom komentar ini merender HTML tanpa sanitasi — sehingga tag seperti
      <code>&lt;img onerror=...&gt;</code> bisa menjalankan skrip milik penyerang.</p>
      <div class="hint" style="border-color:var(--teal); color:var(--teal); background:#EAF7F5;">
        Cara mencegahnya di aplikasi nyata: selalu escape/encode input pengguna sebelum ditampilkan
        sebagai HTML (output encoding), gunakan Content-Security-Policy, dan jangan pernah percaya
        input dari pengguna secara mentah.
      </div>
      <button class="submit" onclick="closeModal()">Mengerti</button>
    `;
  }
}
function closeModal(){document.getElementById('overlay').classList.remove('open');}

function doSignup(){
  const name = document.getElementById('su-name').value || "(kosong)";
  const email = document.getElementById('su-email').value || "(kosong)";
  const pass = document.getElementById('su-pass').value || "(kosong)";
  alert(
    "Data pendaftaran diterima:\n\n"+
    "Nama: "+name+"\nEmail: "+email+"\nSandi: "+pass+"\n\n"+
    "...emang siapa lo kok mau daftar wkwkwk 😹"
  );
  closeModal();
}

/* SQLi teaching demo: pattern-match classic tautology payloads in the username field.
   No real database, no real bypass — purely illustrative. */
function doLogin(){
  const user = document.getElementById('li-user').value;
  const sqliPattern = /('|--|\bor\b\s+1\s*=\s*1|\bor\b\s+'.*'=.*')/i;
  if(sqliPattern.test(user)){
    closeModal();
    enterAdmin();
  } else {
    alert("Login gagal. Username atau kata sandi salah.\n(Ini demo — coba baca hint di form login 😉)");
  }
}

function enterAdmin(){
  document.getElementById('storeView').style.display='none';
  document.getElementById('adminView').classList.add('open');
  renderTransactions();
}
function logoutAdmin(){
  document.getElementById('adminView').classList.remove('open');
  document.getElementById('storeView').style.display='block';
}

function copyFlag(){
  const text = document.getElementById('flag-text').textContent;
  const status = document.getElementById('copy-status');
  navigator.clipboard.writeText(text).then(()=>{
    status.textContent = "Tersalin ✓";
    setTimeout(()=>{ status.textContent = ""; }, 2000);
  }).catch(()=>{
    status.textContent = "Gagal menyalin";
  });
}

function renderTransactions(){
  const body = document.getElementById('txBody');
  let rows = "";
  for(let i=1;i<=30;i++){
    if(i===13){
      rows += `<tr class="flagged">
        <td>#TX-0013</td>
        <td>
          biner decode
          <span class="flag-code" id="flag-text">FLAG{sql1_ju5t_th3_b3g1nn1ng}</span>
          <button class="copy-btn" onclick="copyFlag()">Salin</button>
          <span id="copy-status" class="copy-status"></span>
        </td>
        <td>${rupiah(rnd(50,500)*1000)}</td>
        <td>⚠️ Ditandai</td>
      </tr>`;
    } else {
      const p = products[rnd(0,products.length-1)];
      rows += `<tr><td>#TX-${String(i).padStart(4,'0')}</td><td>${p.name}</td><td>${rupiah(p.price)}</td><td>Selesai</td></tr>`;
    }
  }
  body.innerHTML = rows;
}
</script>
</body>
</html>
