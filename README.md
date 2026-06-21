# Loi-Oasis-Lodge-Lolyangalani-
This is a project I passionately developed given my desire to popularise tourism in the Northern Kenya areas- Lolyangalani. The website is a work in progress.



<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Oasis Lodge — Loiyangalani, Lake Turkana</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,300;9..144,500;9..144,600;9..144,700&family=Jost:wght@300;400;500&display=swap');

:root{
  --basalt:#1a1815;
  --basalt-2:#26221d;
  --bone:#ece4d3;
  --bone-dim:#cfc4ac;
  --spring:#2fb8ad;
  --spring-deep:#1c6e6a;
  --ochre:#c97d33;
  --ochre-soft:#e0a05c;
}
*{box-sizing:border-box;margin:0;padding:0;}
html{scroll-behavior:smooth;}
body{
  background:var(--basalt);
  color:var(--bone);
  font-family:'Jost',sans-serif;
  font-weight:300;
  overflow-x:hidden;
}
h1,h2,h3,.display{
  font-family:'Fraunces',serif;
  font-weight:600;
  letter-spacing:-0.01em;
}
a{color:inherit;text-decoration:none;}
img{display:block;width:100%;height:100%;object-fit:cover;}
.wrap{max-width:1180px;margin:0 auto;padding:0 32px;}
@media(max-width:700px){.wrap{padding:0 20px;}}

/* ---- NAV ---- */
header{
  position:fixed;top:0;left:0;right:0;z-index:100;
  padding:22px 0;
  transition:background .4s ease, padding .4s ease;
}
header.scrolled{
  background:rgba(20,18,15,0.88);
  backdrop-filter:blur(8px);
  padding:14px 0;
  border-bottom:1px solid rgba(236,228,211,0.08);
}
nav{display:flex;justify-content:space-between;align-items:center;}
.logo{
  font-family:'Fraunces',serif;
  font-size:1.3rem;
  font-weight:600;
  letter-spacing:0.02em;
}
.logo span{color:var(--spring);font-style:italic;font-weight:500;}
.navlinks{display:flex;gap:34px;font-size:0.86rem;letter-spacing:0.08em;text-transform:uppercase;}
.navlinks a{opacity:0.78;transition:opacity .25s;position:relative;}
.navlinks a:hover{opacity:1;}
.navlinks a::after{
  content:"";position:absolute;left:0;bottom:-6px;width:0;height:1px;background:var(--ochre-soft);
  transition:width .25s;
}
.navlinks a:hover::after{width:100%;}
.navtoggle{display:none;font-size:1.6rem;background:none;border:none;color:var(--bone);cursor:pointer;}
@media(max-width:760px){
  .navlinks{position:fixed;top:0;right:0;height:100vh;width:72%;max-width:320px;
    background:var(--basalt-2);flex-direction:column;justify-content:center;align-items:flex-start;
    padding:0 40px;gap:28px;transform:translateX(100%);transition:transform .4s ease;}
  .navlinks.open{transform:translateX(0);}
  .navtoggle{display:block;z-index:101;}
}

/* ---- HERO ---- */
.hero{
  position:relative;height:100vh;min-height:640px;
  display:flex;align-items:flex-end;
}
.hero-img{position:absolute;inset:0;}
.hero-img img{filter:saturate(1.05);}
.hero-img::after{
  content:"";position:absolute;inset:0;
  background:linear-gradient(180deg, rgba(15,13,11,0.15) 0%, rgba(15,13,11,0.15) 40%, rgba(15,13,11,0.85) 100%);
}
.hero-content{position:relative;z-index:2;padding-bottom:88px;width:100%;}
.eyebrow{
  font-size:0.78rem;letter-spacing:0.32em;text-transform:uppercase;
  color:var(--ochre-soft);margin-bottom:18px;display:flex;align-items:center;gap:14px;
}
.eyebrow::before{content:"";width:34px;height:1px;background:var(--ochre-soft);}
.hero h1{
  font-size:clamp(2.6rem,7vw,5.6rem);
  line-height:0.98;
  max-width:880px;
  color:var(--bone);
}
.hero h1 em{color:var(--spring);font-style:italic;font-weight:500;}
.hero-sub{
  margin-top:22px;font-size:1.08rem;font-weight:300;color:var(--bone-dim);max-width:480px;line-height:1.6;
}
.hero-scroll{
  position:absolute;bottom:28px;right:32px;z-index:2;
  font-size:0.72rem;letter-spacing:0.2em;text-transform:uppercase;color:var(--bone-dim);
  writing-mode:vertical-rl;display:flex;align-items:center;gap:10px;
}
.hero-scroll::after{content:"";width:1px;height:40px;background:var(--bone-dim);opacity:0.5;}
@media(max-width:700px){.hero-scroll{display:none;}}

/* ---- INTRO / STATEMENT ---- */
.statement{
  padding:140px 0 100px;
  position:relative;
}
.statement .wrap{display:grid;grid-template-columns:1fr 1.1fr;gap:80px;align-items:start;}
@media(max-width:820px){.statement .wrap{grid-template-columns:1fr;gap:34px;}}
.statement .label{
  font-size:0.78rem;letter-spacing:0.28em;text-transform:uppercase;color:var(--spring);
}
.statement h2{
  font-size:clamp(1.9rem,3.4vw,2.7rem);
  line-height:1.18;margin-top:18px;
  color:var(--bone);
}
.statement p{
  font-size:1.05rem;line-height:1.85;color:var(--bone-dim);font-weight:300;
}
.statement p + p{margin-top:20px;}

/* ---- NUMBERS STRIP ---- */
.stats{
  border-top:1px solid rgba(236,228,211,0.1);
  border-bottom:1px solid rgba(236,228,211,0.1);
  padding:46px 0;
}
.stats .wrap{display:flex;justify-content:space-between;flex-wrap:wrap;gap:30px;}
.stat{flex:1;min-width:130px;}
.stat .num{font-family:'Fraunces',serif;font-size:2.6rem;color:var(--ochre-soft);font-weight:600;}
.stat .lbl{font-size:0.78rem;letter-spacing:0.12em;text-transform:uppercase;color:var(--bone-dim);margin-top:6px;}

/* ---- GALLERY / WATERS ---- */
.section-head{padding:120px 0 50px;text-align:center;}
.section-head .label{font-size:0.78rem;letter-spacing:0.28em;text-transform:uppercase;color:var(--spring);}
.section-head h2{font-size:clamp(2rem,4vw,3rem);margin-top:16px;}
.section-head p{max-width:560px;margin:18px auto 0;color:var(--bone-dim);line-height:1.7;}

.waters{padding:0 0 60px;}
.water-grid{
  display:grid;grid-template-columns:repeat(6,1fr);grid-auto-rows:230px;gap:14px;
}
.water-grid .cell{position:relative;overflow:hidden;border-radius:4px;}
.water-grid .cell img{transition:transform 1.1s cubic-bezier(.2,.7,.2,1);}
.water-grid .cell:hover img{transform:scale(1.07);}
.water-grid .cell .cap{
  position:absolute;left:0;right:0;bottom:0;padding:16px 18px;
  background:linear-gradient(0deg, rgba(10,9,8,0.78), transparent 80%);
  font-size:0.82rem;letter-spacing:0.04em;color:var(--bone);
  opacity:0;transform:translateY(8px);transition:.35s;
}
.water-grid .cell:hover .cap{opacity:1;transform:translateY(0);}
.c1{grid-column:span 3;grid-row:span 2;}
.c2{grid-column:span 3;}
.c3{grid-column:span 3;}
.c4{grid-column:span 2;}
.c5{grid-column:span 2;}
.c6{grid-column:span 2;}
@media(max-width:820px){
  .water-grid{grid-template-columns:repeat(2,1fr);grid-auto-rows:200px;}
  .c1,.c2,.c3,.c4,.c5,.c6{grid-column:span 2;grid-row:span 1;}
  .c1{grid-row:span 2;}
}

/* signature goat strip */
.goat-strip{
  position:relative;margin-top:10px;
  display:grid;grid-template-columns:1fr 1.4fr;
  min-height:480px;
  background:var(--basalt-2);
}
@media(max-width:820px){.goat-strip{grid-template-columns:1fr;min-height:auto;}}
.goat-img{position:relative;overflow:hidden;}
.goat-img img{object-position:center 30%;}
.goat-text{
  padding:70px 60px;display:flex;flex-direction:column;justify-content:center;
}
@media(max-width:820px){.goat-text{padding:50px 28px;}}
.goat-text .label{font-size:0.78rem;letter-spacing:0.28em;text-transform:uppercase;color:var(--ochre-soft);}
.goat-text h3{font-size:clamp(1.7rem,3vw,2.3rem);margin-top:14px;line-height:1.2;}
.goat-text p{margin-top:18px;color:var(--bone-dim);line-height:1.8;font-size:1.02rem;max-width:480px;}

/* ---- ROOMS ---- */
.rooms{padding:0 0 120px;}
.room-layout{display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;}
@media(max-width:820px){.room-layout{grid-template-columns:1fr;gap:30px;}}
.room-photo{position:relative;aspect-ratio:4/5;overflow:hidden;border-radius:4px;}
.room-info .label{font-size:0.78rem;letter-spacing:0.28em;text-transform:uppercase;color:var(--spring);}
.room-info h2{font-size:clamp(1.9rem,3.2vw,2.6rem);margin-top:16px;line-height:1.2;}
.room-info p{margin-top:18px;color:var(--bone-dim);line-height:1.8;font-size:1.02rem;}
.facility-list{margin-top:34px;display:grid;grid-template-columns:1fr 1fr;gap:16px 24px;}
.facility-list div{
  font-size:0.92rem;color:var(--bone);
  padding-bottom:12px;border-bottom:1px solid rgba(236,228,211,0.12);
  display:flex;align-items:center;gap:10px;
}
.facility-list div::before{content:"";width:6px;height:6px;border-radius:50%;background:var(--ochre-soft);flex-shrink:0;}

/* ---- EXCURSIONS ---- */
.excursions{
  background:var(--basalt-2);
  padding:110px 0 120px;
  position:relative;
}
.exc-layout{display:grid;grid-template-columns:1.05fr 0.95fr;gap:70px;align-items:center;}
@media(max-width:820px){.exc-layout{grid-template-columns:1fr;gap:34px;}.exc-layout.rev{direction:initial;}}
.exc-photo{position:relative;aspect-ratio:4/3;overflow:hidden;border-radius:4px;}
.exc-text .label{font-size:0.78rem;letter-spacing:0.28em;text-transform:uppercase;color:var(--ochre-soft);}
.exc-text h2{font-size:clamp(1.9rem,3.2vw,2.6rem);margin-top:16px;line-height:1.2;}
.exc-text p{margin-top:18px;color:var(--bone-dim);line-height:1.85;font-size:1.02rem;}

/* ---- CTA / BOOK ---- */
.cta{
  position:relative;padding:160px 0;text-align:center;overflow:hidden;
}
.cta-bg{position:absolute;inset:0;}
.cta-bg::after{content:"";position:absolute;inset:0;background:rgba(12,10,9,0.74);}
.cta .wrap{position:relative;z-index:2;}
.cta .label{font-size:0.78rem;letter-spacing:0.28em;text-transform:uppercase;color:var(--spring);}
.cta h2{font-size:clamp(2.2rem,5vw,3.8rem);margin-top:18px;max-width:740px;margin-left:auto;margin-right:auto;line-height:1.15;}
.cta p{margin-top:20px;color:var(--bone-dim);max-width:520px;margin-left:auto;margin-right:auto;line-height:1.7;}
.btn{
  display:inline-block;margin-top:38px;padding:17px 42px;
  background:var(--spring);color:var(--basalt);
  font-size:0.86rem;letter-spacing:0.12em;text-transform:uppercase;font-weight:500;
  border-radius:2px;transition:background .25s, transform .25s;
}
.btn:hover{background:var(--ochre-soft);transform:translateY(-2px);}

/* ---- FOOTER ---- */
footer{padding:60px 0 40px;border-top:1px solid rgba(236,228,211,0.1);}
.foot-grid{display:flex;justify-content:space-between;flex-wrap:wrap;gap:30px;}
.foot-col h4{font-size:0.78rem;letter-spacing:0.16em;text-transform:uppercase;color:var(--bone-dim);margin-bottom:14px;}
.foot-col p,.foot-col a{font-size:0.92rem;color:var(--bone-dim);line-height:1.9;display:block;}
.foot-col a:hover{color:var(--spring);}
.foot-bottom{margin-top:50px;font-size:0.78rem;color:var(--bone-dim);opacity:0.6;text-align:center;}

/* reveal animation */
.reveal{opacity:0;transform:translateY(26px);transition:opacity .9s ease, transform .9s ease;}
.reveal.show{opacity:1;transform:translateY(0);}

@media (prefers-reduced-motion: reduce){
  .reveal{opacity:1;transform:none;transition:none;}
  html{scroll-behavior:auto;}
}
</style>
</head>
<body>

<header id="header">
  <div class="wrap">
    <nav>
      <div class="logo">OASIS <span>Lodge</span></div>
      <button class="navtoggle" id="navToggle" aria-label="Menu">&#9776;</button>
      <div class="navlinks" id="navLinks">
        <a href="#about">About</a>
        <a href="#waters">The Springs</a>
        <a href="#rooms">Rooms</a>
        <a href="#excursions">Excursions</a>
        <a href="#book">Book</a>
      </div>
    </nav>
  </div>
</header>

<section class="hero">
  <div class="hero-img"><img src="images/769367.jpg" alt="Wind-sculpted doum palms standing in the waters of Lake Turkana"></div>
  <div class="hero-content wrap">
    <div class="eyebrow">Loiyangalani · Lake Turkana · Northern Kenya</div>
    <h1>Where the desert<br>meets <em>warm water</em>.</h1>
    <p class="hero-sub">A palm-shaded sanctuary on the shores of the Jade Sea, built around two natural hot springs, for travellers who've come a long way to find quiet.</p>
  </div>
  <div class="hero-scroll">Scroll</div>
</section>

<section class="statement" id="about">
  <div class="wrap">
    <div>
      <div class="label">The Lodge</div>
    </div>
    <div>
      <h2 class="reveal">A hidden gem in one of the harshest, most beautiful landscapes on earth.</h2>
      <p class="reveal">Oasis Lodge sits in the captivating semi-desert of Loiyangalani, a short walk from the awe-inspiring shores of Lake Turkana. Twenty en-suite rooms are tucked beneath a grove of doum palms — each one looking out onto the wild country that surrounds it.</p>
      <p class="reveal">It's a haven built for backpackers passing through and large groups settling in: a dining area for scrumptious daily meals, a well-stocked bar for unwinding, and two pools fed by natural hot springs at the centre of it all. Beyond the gate, we curate day trips into the wonders of Loiyangalani — including a picnic lunch packed for you to enjoy beside the lake itself.</p>
    </div>
  </div>
</section>

<section class="stats">
  <div class="wrap">
    <div class="stat"><div class="num">20</div><div class="lbl">En-suite rooms</div></div>
    <div class="stat"><div class="num">02</div><div class="lbl">Natural hot-spring pools</div></div>
    <div class="stat"><div class="num">1°N</div><div class="lbl">On the Equator's edge</div></div>
    <div class="stat"><div class="num">∞</div><div class="lbl">View of the Jade Sea</div></div>
  </div>
</section>

<section class="waters" id="waters">
  <div class="section-head wrap">
    <div class="label">The Springs</div>
    <h2 class="reveal">Two pools, warmed from below the desert floor</h2>
    <p class="reveal">Loiyangalani means "place of many trees" — and nowhere is that truer than around our springs, where palm shade and warm, mineral-rich water meet in the middle of volcanic country.</p>
  </div>
  <div class="wrap">
    <div class="water-grid">
      <div class="cell c1 reveal"><img src="images/769362.jpg" alt="Turquoise spring-fed pool ringed by doum palms"><div class="cap">The main pool, fed by natural hot springs</div></div>
      <div class="cell c2 reveal"><img src="images/769364.jpg" alt="Guests relaxing poolside under palm shade"><div class="cap">Loungers beneath the palms</div></div>
      <div class="cell c3 reveal"><img src="images/769363.jpg" alt="Guests reading and swimming by the pool with thatched bandas"><div class="cap">Afternoons spent doing nothing at all</div></div>
      <div class="cell c4 reveal"><img src="images/769360.jpg" alt="View across the pool from a lounger"><div class="cap">Feet up, water in front of you</div></div>
      <div class="cell c5 reveal"><img src="images/769366.jpg" alt="Lake Turkana shoreline under a bright sun"><div class="cap">Ten minutes on, the Jade Sea</div></div>
      <div class="cell c6 reveal"><img src="images/769365.jpg" alt="Travellers beachcombing on the volcanic shore of Lake Turkana"><div class="cap">Beachcombing on black volcanic shingle</div></div>
    </div>
  </div>

  <div class="goat-strip reveal">
    <div class="goat-img"><img src="images/769361.jpg" alt="A local goat peering into the pool"></div>
    <div class="goat-text">
      <div class="label">A Note on Wildlife</div>
      <h3>The pool has its own opinions about who belongs here.</h3>
      <p>Loiyangalani's resident goats wander freely through the lodge grounds, and they've taken a particular liking to the poolside shade. Consider it confirmation: if the water's good enough for the locals, it's good enough for you.</p>
    </div>
  </div>
</section>

<section class="rooms" id="rooms">
  <div class="wrap">
    <div class="room-layout">
      <div class="room-photo reveal"><img src="images/769363.jpg" alt="Palm-shaded grounds at Oasis Lodge"></div>
      <div class="room-info reveal">
        <div class="label">Where You'll Sleep</div>
        <h2>Twenty rooms, each with a view worth waking up for</h2>
        <p>Every room is comfortably furnished with single or double beds and its own en-suite bathroom. Garden views look straight out into the palms — nature's masterpiece, right outside the window.</p>
        <div class="facility-list">
          <div>En-suite bathroom</div>
          <div>Single or double beds</div>
          <div>No smoking in rooms</div>
          <div>Garden views</div>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="excursions" id="excursions">
  <div class="wrap">
    <div class="exc-layout">
      <div class="exc-photo reveal"><img src="images/769367.jpg" alt="Doum palms standing in the rising waters of Lake Turkana"></div>
      <div class="exc-text reveal">
        <div class="label">Day Trips</div>
        <h2>Out into the wonders of Loiyangalani</h2>
        <p>We curate exhilarating excursions out of the lodge and into the landscape that makes this corner of Kenya so unforgettable — windswept palms standing in the lake's blue-green water, volcanic shingle beaches, and horizons that run for miles.</p>
        <p>For something special, take a picnic lunch packed by our kitchen and eat it beside the glistening lake itself — a memory that tends to outlast the trip.</p>
      </div>
    </div>
  </div>
</section>

<section class="cta" id="book">
  <div class="cta-bg"><img src="images/769366.jpg" alt="Lake Turkana shoreline at midday"></div>
  <div class="wrap">
    <div class="label">Plan Your Stay</div>
    <h2>Tranquility meets adventure. Come find your room beneath the palms.</h2>
    <p>Oasis Lodge welcomes backpackers and large groups alike. Get in touch to check availability and arrange your day trips to Lake Turkana.</p>
    <a href="mailto:info@oasislodgeturkana.com" class="btn">Enquire &amp; Book</a>
  </div>
</section>

<footer>
  <div class="wrap">
    <div class="foot-grid">
      <div class="foot-col">
        <h4>Oasis Lodge</h4>
        <p>Loiyangalani, Lake Turkana<br>Marsabit County, Northern Kenya</p>
      </div>
      <div class="foot-col">
        <h4>Contact</h4>
        <a href="mailto:info@oasislodgeturkana.com">info@oasislodgeturkana.com</a>
        <a href="tel:+254700000000">+254 700 000 000</a>
      </div>
      <div class="foot-col">
        <h4>Explore</h4>
        <a href="#about">About</a>
        <a href="#waters">The Springs</a>
        <a href="#rooms">Rooms</a>
        <a href="#excursions">Excursions</a>
      </div>
    </div>
    <div class="foot-bottom">© Oasis Lodge, Loiyangalani. All rights reserved.</div>
  </div>
</footer>

<script>
const header=document.getElementById('header');
window.addEventListener('scroll',()=>{
  header.classList.toggle('scrolled', window.scrollY>40);
});
const toggle=document.getElementById('navToggle');
const links=document.getElementById('navLinks');
toggle.addEventListener('click',()=>links.classList.toggle('open'));
links.querySelectorAll('a').forEach(a=>a.addEventListener('click',()=>links.classList.remove('open')));

const obs=new IntersectionObserver((entries)=>{
  entries.forEach(e=>{ if(e.isIntersecting){ e.target.classList.add('show'); obs.unobserve(e.target);} });
},{threshold:0.15});
document.querySelectorAll('.reveal').forEach(el=>obs.observe(el));
</script>

</body>
</html>
