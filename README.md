# Zamie-Jonkers-Building-Webistes-for-Businesses
Markup Project for Building Websites For Businesses
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>zamiejonkers-art | I Build Websites For Businesses</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#f8fafc;color:#0f172a}
header{max-width:1150px;margin:auto;display:flex;justify-content:space-between;align-items:center;padding:20px}
.logo{font-weight:900;font-size:24px}
.logo span{color:#0d9488}
nav{display:flex;gap:14px;align-items:center;font-size:14px}
nav a{color:#0f172a;text-decoration:none;font-weight:600}
.hire{border:1.5px solid #0d9488;color:#0d9488;padding:7px 16px;border-radius:8px;text-decoration:none;font-weight:bold}
select{background:#fff;border:1.5px solid #0d9488;padding:6px 8px;border-radius:20px;font-weight:bold;cursor:pointer}
.hero{max-width:1150px;margin:auto;display:grid;grid-template-columns:1.1fr 1fr;gap:30px;align-items:center;padding:40px 20px}
.hero h1{font-size:52px;line-height:1.05;letter-spacing:-2px}
.hero p{color:#475569;margin:16px 0 22px;line-height:1.6}
.btn{background:#14b8a6;color:#fff;padding:13px 26px;border-radius:8px;text-decoration:none;font-weight:bold;display:inline-block}
.btn-outline{border:1.5px solid #0f172a;color:#0f172a;background:#fff;padding:12px 24px;border-radius:8px;text-decoration:none;font-weight:bold;display:inline-block;margin-left:10px}
.mock{background:#ccfbf1;border-radius:20px;padding:20px;text-align:center}
.mock-box{background:#fff;border-radius:12px;padding:25px;box-shadow:0 10px 30px rgba(0,0,0,.1)}
.section{max-width:1150px;margin:auto;padding:40px 20px}
.label{text-align:center;color:#0d9488;font-weight:900;letter-spacing:2px;font-size:13px}
.section h2{text-align:center;font-size:30px;margin:6px 0 25px}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.card{background:#fff;border-radius:14px;padding:26px;text-align:center;box-shadow:0 4px 20px rgba(0,0,0,.05)}
.card p{color:#64748b;font-size:14px;line-height:1.6}
.price{font-size:24px;font-weight:900;color:#0d9488;margin:14px 0}
.port{background:#fff;border-radius:14px;overflow:hidden;box-shadow:0 4px 20px rgba(0,0,0,.06);text-align:center;padding-bottom:18px}
.port-img{height:150px;display:flex;align-items:center;justify-content:center;font-size:30px}
.port p{color:#64748b;font-size:13px}
.contact-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:20px}
.contact-card{background:#0f172a;color:#fff;border-radius:12px;padding:18px;text-align:center}
.contact-card small{color:#cbd5e1}
.contact-card a{color:#fff;text-decoration:none;font-weight:bold}
footer{background:#0f172a;color:#94a3b8;padding:18px 20px;display:flex;justify-content:space-between;max-width:1150px;margin:20px auto 0;font-size:13px}
@media(max-width:750px){.hero{grid-template-columns:1fr}.hero h1{font-size:36px}.grid3,.contact-grid{grid-template-columns:1fr}nav{display:none}}
</style>
</head>
<body>

<header>
  <div class="logo">◉ zamiejonkers<span>-art</span></div>
  <nav>
    <a href="#work">Work</a>
    <a href="#services">Services</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
    <select id="currency" onchange="changeCurrency()">
      <option value="ZAR">ZAR R ▼</option>
      <option value="USD">USD $</option>
      <option value="EUR">EUR €</option>
      <option value="GBP">GBP £</option>
      <option value="AUD">AUD A$</option>
      <option value="CAD">CAD C$</option>
      <option value="NZD">NZD NZ$</option>
      <option value="CHF">CHF CHF</option>
      <option value="JPY">JPY ¥</option>
      <option value="CNY">CNY ¥</option>
      <option value="INR">INR ₹</option>
      <option value="BRL">BRL R$</option>
      <option value="MXN">MXN MX$</option>
      <option value="AED">AED د.إ</option>
      <option value="SAR">SAR ﷼</option>
      <option value="QAR">QAR QR</option>
      <option value="KWD">KWD KD</option>
      <option value="NGN">NGN ₦</option>
      <option value="KES">KES KSh</option>
      <option value="GHS">GHS ₵</option>
      <option value="EGP">EGP E£</option>
      <option value="MAD">MAD DH</option>
      <option value="BWP">BWP P</option>
      <option value="NAD">NAD N$</option>
      <option value="ZMW">ZMW ZK</option>
      <option value="ZWL">ZWL Z$</option>
      <option value="MZN">MZN MT</option>
      <option value="AOA">AOA Kz</option>
      <option value="ETB">ETB Br</option>
      <option value="UGX">UGX USh</option>
      <option value="TZS">TZS TSh</option>
      <option value="RWF">RWF RWF</option>
      <option value="XOF">XOF CFA</option>
      <option value="XAF">XAF FCFA</option>
      <option value="KRW">KRW ₩</option>
      <option value="SGD">SGD S$</option>
      <option value="HKD">HKD HK$</option>
      <option value="THB">THB ฿</option>
      <option value="MYR">MYR RM</option>
      <option value="IDR">IDR Rp</option>
      <option value="PHP">PHP ₱</option>
      <option value="VND">VND ₫</option>
      <option value="PKR">PKR ₨</option>
      <option value="BDT">BDT ৳</option>
      <option value="LKR">LKR Rs</option>
      <option value="NPR">NPR ₨</option>
      <option value="TRY">TRY ₺</option>
      <option value="ILS">ILS ₪</option>
      <option value="RUB">RUB ₽</option>
      <option value="PLN">PLN zł</option>
      <option value="SEK">SEK kr</option>
      <option value="NOK">NOK kr</option>
      <option value="DKK">DKK kr</option>
      <option value="CZK">CZK Kč</option>
      <option value="HUF">HUF Ft</option>
      <option value="RON">RON lei</option>
      <option value="UAH">UAH ₴</option>
      <option value="ISK">ISK kr</option>
      <option value="HRK">HRK kn</option>
    </select>
    <a class="hire" href="#contact">Hire Me</a>
  </nav>
</header>

<div class="hero" id="about">
  <div>
    <h1>I Build Websites<br>For Businesses</h1>
    <p>New designer. Clean, fast, affordable websites for small businesses.</p>
    <a class="btn" href="#work">See My Work</a>
    <a class="btn-outline" href="#contact">Contact Me</a>
  </div>
  <div class="mock"><div class="mock-box"><p style="font-size:14px;text-align:left">◉ zamiejonkers-art</p><div style="background:#14b8a6;color:#fff;border-radius:10px;padding:30px;margin-top:15px;font-size:28px">🚀<br><span style="font-size:14px">Your Business Online</span></div><p style="font-size:13px;color:#64748b;margin-top:12px">Laptop + Mobile Preview</p></div></div>
</div>

<div class="section" id="services">
  <div class="label">SERVICES</div>
  <h2>What I Offer</h2>
  <div class="grid3">
    <div class="card"><div style="font-size:26px">🌐</div><h3>Business Websites</h3><p>Professional sites built to attract customers & grow your business.</p><div class="price"><span class="price-val" data-zar="2500">R2,500</span></div><p>5 Pages • Mobile • WhatsApp • Google Ready</p></div>
    <div class="card"><div style="font-size:26px">📄</div><h3>Landing Pages</h3><p>High-converting landing pages designed to capture leads fast.</p><div class="price"><span class="price-val" data-zar="1200">R1,200</span></div><p>1 Page • Fast • Call CTA • Delivered in 3 Days</p></div>
    <div class="card"><div style="font-size:26px">🔄</div><h3>Website Redesign</h3><p>Modernize your existing site for speed, clarity, and results.</p><div class="price"><span class="price-val" data-zar="1500">R1,500</span></div><p>New Look • Faster • Mobile Fix • Better for Google</p></div>
  </div>
</div>

<div class="section" id="work">
  <div class="label">PORTFOLIO</div>
  <h2>Recent Work</h2>
  <div class="grid3">
    <div class="port"><div class="port-img" style="background:#fef3c7">☕</div><h3>Café Local</h3><p>Café Website</p></div>
    <div class="port"><div class="port-img" style="background:#2563eb;color:#fff">24/7 Emergency<br>Plumbing</div><h3>Peak Plumbing</h3><p>Service Business</p></div>
    <div class="port"><div class="port-img" style="background:#f1f5f9">👗👔</div><h3>Bloom Boutique</h3><p>Online Store</p></div>
  </div>
</div>

<div class="section" id="contact">
  <div class="label">CONTACT</div>
  <h2>Let's Work Together</h2>
  <p style="text-align:center;color:#64748b">Ready to build your website? Get in touch through WhatsApp, Instagram, or Email.</p>
  <div class="contact-grid">
    <div class="contact-card"><a href="https://wa.me/YOURNUMBER">💬 WhatsApp</a><br><small>YOUR NUMBER HERE</small></div>
    <div class="contact-card"><a href="https://instagram.com/YOURHANDLE">📸 Instagram</a><br><small>@zamiejonkers-art</small></div>
    <div class="contact-card"><a href="mailto:YOUREMAIL">✉️ Email</a><br><small>hello@zamiejonkers-art.com</small></div>
  </div>
</div>

<footer><span>© 2026 zamiejonkers-art — All rights reserved.</span><span>Privacy • Terms</span></footer>

<script>
const rates={ZAR:{s:'R',r:1},USD:{s:'$',r:0.054},EUR:{s:'€',r:0.05},GBP:{s:'£',r:0.042},AUD:{s:'A$',r:0.082},CAD:{s:'C$',r:0.075},NZD:{s:'NZ$',r:0.09},CHF:{s:'CHF ',r:0.044},JPY:{s:'¥',r:8.2},CNY:{s:'¥',r:0.39},INR:{s:'₹',r:4.9},BRL:{s:'R$',r:0.30},MXN:{s:'MX$',r:0.92},AED:{s:'د.إ ',r:0.20},SAR:{s:'﷼ ',r:0.20},QAR:{s:'QR ',r:0.20},KWD:{s:'KD ',r:0.017},NGN:{s:'₦',r:82},KES:{s:'KSh ',r:7.1},GHS:{s:'₵',r:0.62},EGP:{s:'E£ ',r:2.6},MAD:{s:'DH ',r:0.49},BWP:{s:'P ',r:0.73},NAD:{s:'N$',r:1},ZMW:{s:'ZK ',r:1.26},ZWL:{s:'Z$ ',r:1.45},MZN:{s:'MT ',r:3.5},AOA:{s:'Kz ',r:50},ETB:{s:'Br ',r:7.5},UGX:{s:'USh ',r:190},TZS:{s:'TSh ',r:135},RWF:{s:'RWF ',r:75},XOF:{s:'CFA ',r:31},XAF:{s:'FCFA ',r:31},KRW:{s:'₩',r:76},SGD:{s:'S$',r:0.07},HKD:{s:'HK$',r:0.42},THB:{s:'฿',r:1.8},MYR:{s:'RM ',r:0.24},IDR:{s:'Rp ',r:880},PHP:{s:'₱',r:3.1},VND:{s:'₫',r:1400},PKR:{s:'₨ ',r:15},BDT:{s:'৳ ',r:6.6},LKR:{s:'Rs ',r:16},NPR:{s:'₨ ',r:7.8},TRY:{s:'₺',r:2.3},ILS:{s:'₪',r:0.19},RUB:{s:'₽',r:4.5},PLN:{s:'zł ',r:0.21},SEK:{s:'kr ',r:0.55},NOK:{s:'kr ',r:0.58},DKK:{s:'kr ',r:0.37},CZK:{s:'Kč ',r:1.2},HUF:{s:'Ft ',r:19},RON:{s:'lei ',r:0.25},UAH:{s:'₴',r:2.2},ISK:{s:'kr ',r:7.8},HRK:{s:'kn ',r:0.38}};
function changeCurrency(){
  const cur=document.getElementById('currency').value;
  const info=rates[cur];
  document.querySelectorAll('.price-val').forEach(el=>{
    const zar=parseFloat(el.dataset.zar);
    el.textContent=info.s+Math.round(zar*info.r).toLocaleString();
  });
}
</script>
</body>
</html>
