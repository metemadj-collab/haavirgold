# haavirgold
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>محاسبه‌گر قیمت طلا</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#f7f3ea;--card:#fffdf8;--text:#2a2417;--muted:#7a6f58;--line:#e8dfca;--acc:#c9951c;--acc-soft:#f6e9c4;--on-acc:#fff;
 box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
:root[data-accent="emerald"]{--acc:#1f9d74;--acc-soft:#d6f1e6}
:root[data-accent="rose"]{--acc:#d6456b;--acc-soft:#fadde5}
:root[data-accent="sapphire"]{--acc:#2f6fd6;--acc-soft:#dbe7fb}
:root[data-accent="violet"]{--acc:#7c4ddb;--acc-soft:#e6dcfa}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14120d;--card:#1e1b14;--text:#f3ecda;--muted:#a59c85;--line:#332e22;--acc-soft:#2e2a1c}
:root:not([data-theme="light"])[data-accent="emerald"]{--acc-soft:#17302a}
:root:not([data-theme="light"])[data-accent="rose"]{--acc-soft:#3a1d27}
:root:not([data-theme="light"])[data-accent="sapphire"]{--acc-soft:#1b2a45}
:root:not([data-theme="light"])[data-accent="violet"]{--acc-soft:#2a2045}}
:root[data-theme="dark"]{--bg:#14120d;--card:#1e1b14;--text:#f3ecda;--muted:#a59c85;--line:#332e22;--acc-soft:#2e2a1c}
:root[data-theme="dark"][data-accent="emerald"]{--acc-soft:#17302a}
:root[data-theme="dark"][data-accent="rose"]{--acc-soft:#3a1d27}
:root[data-theme="dark"][data-accent="sapphire"]{--acc-soft:#1b2a45}
:root[data-theme="dark"][data-accent="violet"]{--acc-soft:#2a2045}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
.bg,.veil{position:fixed;inset:0;z-index:-1;pointer-events:none}
.bg svg{width:100%;height:100%;display:block}
.veil{background:var(--bg);opacity:.5;transition:background .3s}
.wrap{position:relative}
body{margin:0;background:var(--bg);color:var(--text);font-family:Vazirmatn,Tahoma,"Segoe UI",sans-serif;line-height:1.7;transition:background .3s,color .3s}
.wrap{max-width:560px;margin:0 auto;padding:16px}
header{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:14px}
h1{font-size:1.25rem;margin:0;font-weight:800}
h1 span{color:var(--acc)}
.card{background:var(--card);background:color-mix(in srgb,var(--card) 86%,transparent);-webkit-backdrop-filter:blur(6px);backdrop-filter:blur(6px);border:1px solid var(--line);border-radius:18px;padding:16px;margin-bottom:14px;max-width:100%}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.full{grid-column:1/-1}
label{display:block;font-size:.82rem;color:var(--muted);margin-bottom:4px}
.field{display:flex;align-items:center;background:var(--bg);border:1.5px solid var(--line);border-radius:12px;padding:0 12px;transition:border-color .2s}
.field:focus-within{border-color:var(--acc)}
input{flex:1;min-width:0;border:0;background:transparent;color:var(--text);font:inherit;font-size:1.05rem;padding:10px 0;outline:0;direction:ltr;text-align:right}
.unit{color:var(--muted);font-size:.8rem;margin-right:8px;white-space:nowrap}
.total{background:var(--acc);color:var(--on-acc);border-radius:18px;padding:18px;text-align:center;margin-bottom:14px}
.total small{opacity:.9;display:block}
.total b{font-size:1.9rem;font-weight:800;display:block}
.row{display:flex;justify-content:space-between;gap:10px;padding:9px 0;border-bottom:1px dashed var(--line);font-size:.95rem}
.row:last-child{border:0}
.row .k{color:var(--muted)}
.row .k i{font-style:normal;background:var(--acc-soft);color:var(--acc);border-radius:8px;padding:1px 8px;font-size:.78rem;margin-right:6px}
.row.sum{font-weight:800;border-top:2px solid var(--line);margin-top:4px}
h2{font-size:.95rem;margin:0 0 6px}
.sw{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.dot{width:30px;height:30px;border-radius:50%;border:3px solid var(--card);outline:2px solid transparent;cursor:pointer;padding:0}
.dot.on{outline-color:var(--text)}
.seg{display:flex;background:var(--bg);border:1px solid var(--line);border-radius:10px;overflow:hidden}
.seg button{border:0;background:transparent;color:var(--muted);font:inherit;font-size:.8rem;padding:6px 12px;cursor:pointer}
.seg button.on{background:var(--acc);color:var(--on-acc)}
.tbtn{border:1px solid var(--line);background:var(--card);color:var(--text);border-radius:10px;font:inherit;font-size:.8rem;padding:6px 12px;cursor:pointer}
#theme{display:none}
#theme.open{display:block}
</style>
</head>
<body>
<div class="bg" aria-hidden="true"><svg viewBox="0 0 400 800" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg"><defs><linearGradient id="sky" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#0c2a2a"/><stop offset="1" stop-color="#123b36"/></linearGradient><radialGradient id="glow" cx="0.45" cy="0.5" r="0.7"><stop offset="0" stop-color="#f3ea8a"/><stop offset="1" stop-color="#cfc25a"/></radialGradient><linearGradient id="spill" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#e8e07a" stop-opacity=".55"/><stop offset="1" stop-color="#e8e07a" stop-opacity="0"/></linearGradient></defs><rect width="400" height="800" fill="url(#sky)"/><rect x="300" y="150" width="120" height="460" fill="#1b2d27"/><rect x="318" y="190" width="30" height="40" fill="#0b1816"/><rect x="360" y="190" width="30" height="40" fill="#0b1816"/><rect x="318" y="270" width="30" height="40" fill="#0b1816"/><rect x="360" y="270" width="30" height="40" fill="#0b1816"/><rect x="300" y="430" width="120" height="180" fill="#7a2a1c"/><rect x="318" y="460" width="70" height="110" fill="#0b1816"/><rect x="-10" y="250" width="290" height="34" fill="#17403a"/><rect x="-10" y="284" width="290" height="10" fill="#08130f"/><path d="M-10 294 H210 Q280 294 280 360 V560 H-10 Z" fill="url(#glow)"/><rect x="-10" y="482" width="290" height="16" fill="#c9531f"/><rect x="-10" y="498" width="290" height="62" fill="#b7a63e"/><rect x="60" y="395" width="26" height="87" fill="#8c2f1d"/><rect x="98" y="405" width="22" height="77" fill="#2a3d52"/><rect x="132" y="400" width="24" height="82" fill="#1d2a33"/><circle cx="73" cy="380" r="11" fill="#d9b08c"/><circle cx="109" cy="392" r="10" fill="#3a2a22"/><rect x="200" y="330" width="60" height="152" fill="#e9e29a" opacity=".55"/><rect x="-10" y="560" width="300" height="12" fill="#071412"/><polygon points="-10,572 290,572 400,800 -140,800" fill="url(#spill)"/><rect x="-10" y="572" width="420" height="230" fill="#0a1d1b" opacity=".6"/><rect x="-10" y="600" width="420" height="3" fill="#0e2b27"/></svg></div><div class="veil"></div>
<div class="wrap">
<header>
 <h1>محاسبه‌گر <span>قیمت طلا</span></h1>
 <button class="tbtn" id="tg" type="button">🎨 ظاهر</button>
</header>

<div class="card" id="theme">
 <h2>رنگ اصلی</h2>
 <div class="sw" id="sw"></div>
 <h2 style="margin-top:12px">حالت نمایش</h2>
 <div class="seg" id="mode"><button data-m="auto">خودکار</button><button data-m="light">روشن</button><button data-m="dark">تیره</button></div>
 <h2 style="margin-top:12px">واحد پول</h2>
 <div class="seg" id="cur"><button data-c="تومان">تومان</button><button data-c="ریال">ریال</button></div>
</div>

<div class="card">
 <div class="grid">
  <div class="full"><label for="price">قیمت هر گرم طلا</label><div class="field"><input id="price" inputmode="decimal" placeholder="مثلاً 4,500,000"><span class="unit cu">تومان</span></div></div>
  <div class="full"><label for="wt">وزن طلا</label><div class="field"><input id="wt" inputmode="decimal" placeholder="مثلاً 5.25"><span class="unit">گرم</span></div></div>
  <div><label for="wage">درصد اجرت</label><div class="field"><input id="wage" inputmode="decimal" placeholder="0"><span class="unit">٪</span></div></div>
  <div><label for="profit">درصد سود</label><div class="field"><input id="profit" inputmode="decimal" placeholder="0"><span class="unit">٪</span></div></div>
  <div class="full"><label for="tax">درصد مالیات</label><div class="field"><input id="tax" inputmode="decimal" placeholder="0"><span class="unit">٪</span></div></div>
 </div>
</div>

<div class="total"><small>مبلغ قابل پرداخت مشتری</small><b id="tot">۰</b><small class="cu">تومان</small></div>

<div class="card">
 <h2>ریز محاسبه</h2>
 <div id="rows"></div>
</div>
</div>

<script>
var $=function(i){return document.getElementById(i)};
var root=document.documentElement,S={accent:"gold",mode:"auto",cur:"تومان"};
var ACC={gold:"#c9951c",emerald:"#1f9d74",rose:"#d6456b",sapphire:"#2f6fd6",violet:"#7c4ddb"};
try{var s=JSON.parse(localStorage.getItem("gc")||"null");if(s)S=Object.assign(S,s)}catch(e){}
function save(){try{localStorage.setItem("gc",JSON.stringify(S))}catch(e){}}
function num(v){
 v=String(v||"").replace(/[۰-۹]/g,function(d){return "۰۱۲۳۴۵۶۷۸۹".indexOf(d)}).replace(/[٠-٩]/g,function(d){return "٠١٢٣٤٥٦٧٨٩".indexOf(d)}).replace(/[,٬،\s]/g,"").replace(/٫/g,".");
 var n=parseFloat(v);return isFinite(n)?n:0}
var fmt=new Intl.NumberFormat("fa-IR",{maximumFractionDigits:0});
var fmt2=new Intl.NumberFormat("fa-IR",{maximumFractionDigits:3});
function money(n){return fmt.format(Math.round(n))+" "+S.cur}
function calc(){
 var p=num($("price").value),w=num($("wt").value),a=num($("wage").value),b=num($("profit").value),t=num($("tax").value);
 var base=p*w,wa=base*a/100,pr=base*b/100,tx=base*t/100,sum=a+b+t,total=base+wa+pr+tx;
 $("tot").textContent=fmt.format(Math.round(total));
 var r=[["قیمت پایه","<i>"+fmt2.format(p)+" × "+fmt2.format(w)+" گرم</i>",base],
  ["اجرت","<i>"+fmt2.format(a)+"٪</i>",wa],
  ["سود","<i>"+fmt2.format(b)+"٪</i>",pr],
  ["مالیات","<i>"+fmt2.format(t)+"٪</i>",tx]];
 var h=r.map(function(x){return '<div class="row"><span class="k">'+x[0]+x[1]+'</span><span>'+money(x[2])+'</span></div>'}).join("");
 h+='<div class="row"><span class="k">مجموع درصدها<i>'+fmt2.format(sum)+'٪</i></span><span>'+money(wa+pr+tx)+'</span></div>';
 h+='<div class="row sum"><span>مبلغ نهایی</span><span>'+money(total)+'</span></div>';
 $("rows").innerHTML=h}
function comma(el){
 if(el.id==="wt"||["wage","profit","tax"].indexOf(el.id)>-1)return;
 var raw=el.value.replace(/[^0-9۰-۹.]/g,"");var n=num(raw);
 if(raw==="")return;el.value=new Intl.NumberFormat("en-US",{maximumFractionDigits:0}).format(n)}
["price","wt","wage","profit","tax"].forEach(function(i){
 $(i).addEventListener("input",function(){comma(this);calc()})});
function apply(){
 root.setAttribute("data-accent",S.accent);
 if(S.mode==="auto")root.removeAttribute("data-theme");else root.setAttribute("data-theme",S.mode);
 document.querySelectorAll(".cu").forEach(function(e){e.textContent=S.cur});
 document.querySelectorAll("#sw .dot").forEach(function(d){d.classList.toggle("on",d.dataset.a===S.accent)});
 document.querySelectorAll("#mode button").forEach(function(d){d.classList.toggle("on",d.dataset.m===S.mode)});
 document.querySelectorAll("#cur button").forEach(function(d){d.classList.toggle("on",d.dataset.c===S.cur)});
 calc()}
Object.keys(ACC).forEach(function(k){
 var b=document.createElement("button");b.className="dot";b.type="button";b.dataset.a=k;b.style.background=ACC[k];b.setAttribute("aria-label",k);
 b.onclick=function(){S.accent=k;save();apply()};$("sw").appendChild(b)});
document.querySelectorAll("#mode button").forEach(function(b){b.onclick=function(){S.mode=b.dataset.m;save();apply()}});
document.querySelectorAll("#cur button").forEach(function(b){b.onclick=function(){S.cur=b.dataset.c;save();apply()}});
$("tg").onclick=function(){$("theme").classList.toggle("open")};
apply();
</script>
</body>
</html>