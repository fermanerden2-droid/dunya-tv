# dunya-tv 
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>DÜNYA TV</title>
<script src="https://cdn.jsdelivr.net/npm/hls.js@1"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#061126;color:white;font-family:Arial,sans-serif}
header{background:#10264a;padding:18px;text-align:center;border-bottom:2px solid #42dce9}
.logo{font-size:27px;font-weight:bold;color:#50e5ed}
.logo span{color:white}
header p{font-size:11px;letter-spacing:3px;color:#a9c7e8}
main{max-width:1000px;margin:auto;padding:18px}
.hero{text-align:center;padding:24px 5px}
.hero h1{font-size:34px;margin:5px}
.hero p{color:#a9bedb}
.live{color:#ff526c;font-weight:bold;font-size:12px}
.player{background:#102344;border:1px solid #29466d;border-radius:14px;overflow:hidden}
.player h3{padding:12px;margin:0}
video{width:100%;background:black;aspect-ratio:16/9;display:block}
#message{padding:12px;color:#a9bedb;font-size:13px}
.filters{display:flex;gap:9px;margin:22px 0;flex-wrap:wrap}
input,select{padding:13px;border-radius:9px;border:1px solid #29466d;background:#102344;color:white;flex:1;min-width:130px}
h2{margin-top:30px}
#status{color:#8fa9c9;font-size:13px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(145px,1fr));gap:10px}
.channel{background:#102344;border:1px solid #29466d;color:white;border-radius:10px;padding:12px;cursor:pointer;text-align:left;min-width:0}
.channel:hover{border-color:#50e5ed}
.channel img{width:38px;height:38px;object-fit:contain;background:white;border-radius:6px;display:block;margin-bottom:9px}
.channel b{font-size:13px;display:block;overflow-wrap:anywhere}
.channel small{color:#a9bedb}
button{padding:12px;border:0;border-radius:9px;background:#1b5474;color:white;cursor:pointer}
footer{text-align:center;padding:25px;color:#8298b8;font-size:12px}
.info{margin-top:30px;padding:16px;background:#102344;border-radius:10px;color:#a9bedb;font-size:12px;line-height:1.6}
</style>
</head>
<body>
<header>
<div class="logo">🌍 DÜNYA <span>TV</span></div>
<p>DÜNYANIN TELEVİZYON EKRANI</p>
</header>
<main>
<section class="hero">
<div class="live">● CANLI YAYIN</div>
<h1>Dünya TV'ye Hoş Geldin</h1>
<p>Kanallarını keşfet ve canlı izlemeyi dene.</p>
</section>

<section class="player">
<h3 id="playing">📺 Bir kanal seç</h3>
<video id="video" controls playsinline></video>
<div id="message">İzlemek için aşağıdan kanal seç.</div>
</section>

<h2>📡 TV Kanalları</h2>
<div class="filters">
<input id="search" placeholder="Kanal ara...">
<select id="country"><option value="">Bütün ülkeler</option></select>
<select id="category"><option value="">Bütün kategoriler</option></select>
</div>
<p id="status">Kanallar yükleniyor...</p>
<div class="grid" id="channels"></div>
<button id="more" style="display:none;margin:20px auto">Daha fazla kanal</button>

<div class="info">
<b>ℹ️ Dünya TV hakkında</b><br>
Kanal listesi açık topluluk API'sinden otomatik alınır. Her kanalın çalışması garanti değildir. Yayınların telif ve yeniden yayınlama hakları yayıncılarına aittir. Dünya TV yayınları barındırmaz; üçüncü taraf yayın adreslerini oynatmayı dener.
<br><br>
Veri kaynağı:
<a href="https://github.com/iptv-org/iptv" target="_blank">IPTV-ORG</a>
</div>
</main>
<footer>© 2026 DÜNYA TV · İnternet Televizyonu</footer>

<script>
const API="https://iptv-org.github.io/api/";
let all=[],filtered=[],shown=0;
const video=document.getElementById("video");
let hls=null;

async function get(url){
 const r=await fetch(url);
 if(!r.ok) throw Error("Yükleme hatası");
 return r.json();
}

async function load(){
 const status=document.getElementById("status");
 status.textContent="Kanallar otomatik yükleniyor...";
 try{
  const [channels,streams]=await Promise.all([
   get(API+"channels.json"),
   get(API+"streams.json")
  ]);
  const map=new Map();
  channels.forEach(c=>{
   if(c.id && c.name && !c.is_nsfw && !c.closed) map.set(c.id,c);
  });
  const grouped=new Map();
  streams.forEach(s=>{
   if(!s.channel || !s.url || !/^https?:\/\//i.test(s.url))return;
   const c=map.get(s.channel);
   if(!c)return;
   if(!grouped.has(c.id))grouped.set(c.id,{...c,streams:[]});
   grouped.get(c.id).streams.push(s);
  });
  all=[...grouped.values()].sort((a,b)=>a.name.localeCompare(b.name));
  fillFilters();
  filter();
 }catch(e){
  status.textContent="Kanal listesi alınamadı. İnternet bağlantısını kontrol et.";
 }
}

function fillFilters(){
 const countries=[...new Set(all.map(c=>c.country).filter(Boolean))].sort();
 const cats=[...new Set(all.flatMap(c=>c.categories||[]))].sort();
 document.getElementById("country").innerHTML=
 '<option value="">Bütün ülkeler</option>'+
 countries.map(c=>`<option value="${c}">${c}</option>`).join("");
 document.getElementById("category").innerHTML=
 '<option value="">Bütün kategoriler</option>'+
 cats.map(c=>`<option value="${c}">${c}</option>`).join("");
}

function filter(){
 const q=document.getElementById("search").value.toLowerCase();
 const co=document.getElementById("country").value;
 const cat=document.getElementById("category").value;
 filtered=all.filter(c=>
  c.name.toLowerCase().includes(q)&&
  (!co||c.country===co)&&
  (!cat||(c.categories||[]).includes(cat))
 );
 shown=0;
 document.getElementById("channels").innerHTML="";
 more();
 document.getElementById("status").textContent=
 filtered.length+" kanal bulundu.";
}

function more(){
 const part=filtered.slice(shown,shown+40);
 part.forEach(c=>{
  const b=document.createElement("button");
  b.className="channel";
  const img=document.createElement("img");
  img.src=c.logo||"";
  img.onerror=()=>img.style.display="none";
  img.alt="";
  const name=document.createElement("b");
  name.textContent=c.name;
  const small=document.createElement("small");
  small.textContent=(c.country||"")+
   " · "+(c.categories||[]).slice(0,2).join(", ");
  b.append(img,name,small);
  b.onclick=()=>play(c);
  document.getElementById("channels").appendChild(b);
 });
 shown+=part.length;
 document.getElementById("more").style.display=
 shown<filtered.length?"block":"none";
}

function play(c){
 const url=c.streams[0].url;
 document.getElementById("playing").textContent="🔴 "+c.name;
 document.getElementById("message").textContent="Yayın açılıyor...";
 if(hls){hls.destroy();hls=null}
 video.pause();
 video.removeAttribute("src");
 video.load();

 if(video.canPlayType("application/vnd.apple.mpegurl")){
  video.src=url;
  video.play().catch(()=>{});
 }else if(window.Hls&&Hls.isSupported()){
  hls=new Hls();
  hls.loadSource(url);
  hls.attachMedia(video);
  hls.on(Hls.Events.MANIFEST_PARSED,()=>{
   video.play().catch(()=>{});
  });
  hls.on(Hls.Events.ERROR,(_,data)=>{
   if(data.fatal)
    document.getElementById("message").textContent=
    "Yayın açılamadı. Başka kanal deneyin.";
  });
 }else{
  video.src=url;
  video.play().catch(()=>{});
 }
}

document.getElementById("search").oninput=filter;
document.getElementById("country").onchange=filter;
document.getElementById("category").onchange=filter;
document.getElementById("more").onclick=more;
load();
</script>
</body>
</html>
