---
title: "Motorsports"
layout: "single"
summary: "Scientist by day. Stick-shift racer by night."
showDate: false
showReadingTime: false
showAuthor: false
hideMeta: true
_build:
  render: always
  list: always
cascade:
  _build:
    render: never
    list: never
---

<div class="tcard hero wide"><div class="photo" style="background-image:url('/images/hero-pg-night.jpg')"><div class="name"><b>Physics and engineering mapped onto motorsports.</b></div></div></div>

<div class="section-label">The garage</div>

<div class="tcard"><div class="photo swipe"><div class="slides"><img style="object-position:50% 100%" src="/images/cars/physical-graffiti/pg-exterior-garage.jpg" alt="Physical Graffiti Nova in the shop" loading="lazy"><img src="/images/cars/physical-graffiti/pg-engine-overall.jpg" alt="Twin-turbo LS7 engine bay" loading="lazy"><img src="/images/cars/physical-graffiti/pg-cockpit-pov.jpg" alt="Driver's view with digital dash" loading="lazy"></div><div class="dots"><i class="on"></i><i></i><i></i></div><div class="name"><b>Physical Graffiti</b><span>1970 Chevy Nova</span></div></div><div class="stats"><div class="stat "><small>Class</small><div>Street Stick</div></div><div class="stat "><small>Trans</small><div>4-speed dog box</div></div><div class="stat wide"><small>Engine</small><div>Twin-turbo LS7</div></div><div class="stat wide"><small>Chassis</small><div>Stock-style suspension</div></div><div class="stat wide fact tight"><div>Three pedals, two turbos.<br>An analytical approach to speed.</div></div></div><div class="foot"><a href="/motorsports/physical-graffiti/">Read the story →</a> &nbsp;·&nbsp; <a href="https://youtu.be/A46h7Ks5IqY" target="_blank">Watch the build →</a></div></div>
<div class="tcard"><div class="photo swipe"><div class="slides"><img src="/images/cars/crush/crush-exterior.jpg" alt="CRUSH Nova" loading="lazy"><img src="/images/cars/crush/crush-front-shop.jpg" alt="CRUSH front view, engine exposed" loading="lazy"><img src="/images/cars/crush/crush-cockpit.jpg" alt="CRUSH cockpit and shifter" loading="lazy"></div><div class="dots"><i class="on"></i><i></i><i></i></div><div class="name"><b>CRUSH</b><span>1969 Chevy Nova</span></div></div><div class="stats"><div class="stat "><small>Class</small><div>Outlaw Stick</div></div><div class="stat "><small>Trans</small><div><span class="tbd">TBD</span></div></div><div class="stat wide"><small>Engine</small><div>Billet nitrous SBC</div></div><div class="stat wide"><small>Chassis</small><div>SFI 25.2</div></div></div><div class="foot"><a href="https://youtu.be/311_VU5GYP0" target="_blank">Watch →</a></div></div>
<div class="tcard"><div class="photo swipe"><div class="slides"><img src="/images/cars/volvo/volvo-rendering.jpg" alt="Volvo XC70 build rendering" loading="lazy"></div><div class="name"><b>TT70</b><span>Volvo XC70 · Initial rendering</span></div></div><div class="stats"><div class="stat"><small>Class</small><div>Touring car</div></div><div class="stat"><small>Trans</small><div>8HP automatic</div></div><div class="stat wide"><small>Engine</small><div>Twin-turbo V8</div></div></div></div>
<div class="tcard"><div class="photo swipe"><div class="slides"><img src="/images/L1005525.png" alt="Working on an engine in the shop" loading="lazy"></div><div class="name"><b>R&amp;D</b><span>Design · Prototype · Test · Analyze</span></div></div></div>

<details class="more">
<summary>My story</summary>

<blockquote class="quote">"I have no special talents. I am only passionately curious."<br><cite>— Albert Einstein</cite></blockquote>

I never had a lightning-bolt moment — my interest in motorsports seeped in over time. Like many of us, it came from our parents' generation: my uncle's 1974 Vega, a pro-street weapon from the era of big tires, hood scoops and NOS, and my dad's 1968 Chevelle, a big-block four-speed street machine. Looking back, my cars today are rooted in those early examples.

I love stick-shift racing for its unique challenges — leaving with your left leg and shifting with your right arm — and for how differently people solve the problems it poses, from tuning and driving to keeping parts alive and putting power down. What keeps me committed is the process: continued improvement, learning, and new experiences. My uncle taught me that life is for living, however you wish to do it. For me, that means following my passions — racing is one of them.

</details>

<div class="cta-row">
  <a class="cta-button" href="https://www.youtube.com/@brandonbaldassi" target="_blank">Watch on YouTube →</a>
  <a class="cta-button" href="https://www.instagram.com/brandonbaldassi/" target="_blank">Follow on Instagram →</a>
</div>

<div class="cta-row"><a class="cta-button secondary" href="/contact/">Let's work together</a></div>

<script>
document.querySelectorAll('.tcard .slides').forEach(function(sl){
  var n=sl.children.length; if(n<2) return;
  var ph=sl.parentNode, dots=ph.querySelectorAll('.dots i');
  var cnt=document.createElement('span'); cnt.className='count'; cnt.textContent='1 / '+n; ph.appendChild(cnt);
  function mk(cls,dir,lab){var b=document.createElement('button');b.className='nav '+cls;b.setAttribute('aria-label',lab);b.innerHTML=dir>0?'&#8250;':'&#8249;';
    b.addEventListener('click',function(e){e.preventDefault();sl.scrollBy({left:dir*sl.clientWidth,behavior:'smooth'});});ph.appendChild(b);return b;}
  var prev=mk('prev',-1,'Previous photo'), next=mk('next',1,'Next photo');
  function upd(){var k=Math.round(sl.scrollLeft/sl.clientWidth);
    dots.forEach(function(d,j){d.classList.toggle('on',j===k);});
    cnt.textContent=(k+1)+' / '+n; prev.classList.toggle('off',k===0); next.classList.toggle('off',k===n-1);}
  sl.addEventListener('scroll',upd,{passive:true}); upd();
  if(!window.matchMedia('(prefers-reduced-motion: reduce)').matches && 'IntersectionObserver' in window){
    var io=new IntersectionObserver(function(es){es.forEach(function(e){if(e.isIntersecting){io.disconnect();
      setTimeout(function(){sl.classList.add('nudge');},400);}});},{threshold:0.5});
    io.observe(sl);}
});
</script>
