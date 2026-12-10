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

<img src="/images/DSC07909.jpg" alt="Nova at night" style="width:100%;border-radius:12px;">

<div class="chips"><span class="chip">Designed</span><span class="chip">Machined</span><span class="chip">Built</span><span class="chip">Driven</span><span class="chip">H-pattern only</span></div>

<div class="section-label">The garage</div>

<div class="tcard"><div class="photo swipe"><div class="slides"><img src="/images/cars/physical-graffiti/pg-exterior-garage.jpg" alt="Physical Graffiti Nova in the shop" loading="lazy"><img src="/images/cars/physical-graffiti/pg-engine-overall.jpg" alt="Twin-turbo LS7 engine bay" loading="lazy"><img src="/images/cars/physical-graffiti/pg-cockpit-pov.jpg" alt="Driver's view with digital dash" loading="lazy"></div><div class="dots"><i class="on"></i><i></i><i></i></div><div class="name"><b>Physical Graffiti</b><span>1970 Chevy Nova</span></div></div><div class="stats"><div class="stat "><small>Class</small><div>Street Stick</div></div><div class="stat "><small>Trans</small><div>4-speed dog box</div></div><div class="stat wide"><small>Engine</small><div>Twin-turbo LS7</div></div><div class="stat wide"><small>Chassis</small><div>Stock-style suspension</div></div><div class="stat wide fact"><div>8-second street car.</div></div></div><div class="foot"><a href="https://youtu.be/A46h7Ks5IqY" target="_blank">Watch the build →</a></div></div>
<div class="tcard"><div class="photo swipe"><div class="slides"><img src="/images/cars/crush/crush-exterior.jpg" alt="CRUSH Nova" loading="lazy"><img src="/images/cars/crush/crush-front-shop.jpg" alt="CRUSH front view, engine exposed" loading="lazy"><img src="/images/cars/crush/crush-cockpit.jpg" alt="CRUSH cockpit and shifter" loading="lazy"></div><div class="dots"><i class="on"></i><i></i><i></i></div><div class="name"><b>CRUSH</b><span>1969 Chevy Nova</span></div></div><div class="stats"><div class="stat "><small>Class</small><div>Outlaw Stick</div></div><div class="stat "><small>Trans</small><div><span class="tbd">TBD</span></div></div><div class="stat wide"><small>Engine</small><div>Billet nitrous SBC</div></div><div class="stat wide"><small>Chassis</small><div>SFI 25.2 tube chassis</div></div><div class="stat wide fact"><div><span class="tbd">to come</span></div></div></div><div class="foot"><a href="https://youtu.be/311_VU5GYP0" target="_blank">Watch →</a></div></div>
<div class="tcard"><div class="photo swipe"><div class="slides"><img src="/images/cars/volvo/volvo-rendering.jpg" alt="Volvo XC70 build rendering" loading="lazy"></div><div class="name"><b>Volvo XC70</b><span>Initial rendering</span></div></div><div class="stats"><div class="stat"><small>Class</small><div>Touring car</div></div><div class="stat"><small>Trans</small><div>8HP automatic</div></div><div class="stat wide"><small>Engine</small><div>Twin-turbo V8</div></div><div class="stat wide"><small>Chassis</small><div><span class="tbd">to come</span></div></div><div class="stat wide fact"><div><span class="tbd">to come</span></div></div></div></div>
<div class="tcard"><div class="photo" style="background-image:url('/images/nova_cutaway.png')"><span class="badge">R&amp;D</span><div class="name"><b>Parts &amp; R&amp;D</b><span>Designed and machined in my shop</span></div></div><div class="stats"><div class="stat "><small>Shift-cut handle</small><div>Force-sensing</div></div><div class="stat "><small>Trigger collar</small><div>Driveshaft speed</div></div><div class="stat wide"><small>Built with</small><div>CAD · CNC · test data</div></div></div><div class="foot">More soon</div></div>

<div class="cta-row">
  <a class="cta-button" href="https://www.youtube.com/@brandonbaldassi6381" target="_blank">Watch on YouTube →</a>
  <a class="cta-button" href="https://www.instagram.com/brandonbaldassi/" target="_blank">Follow on Instagram →</a>
</div>

<details class="more">
<summary>The story</summary>

I do all of it myself: the analysis, the design and engineering, the fabrication and machining, the wiring and tuning, and the driving. I do it because I love to learn, to measure, and to make things better one experiment at a time — and every car I build is shifted by hand.

I document the whole process honestly, the experiments that work and the ones that don't, so anyone curious can learn along with me.

</details>

<div class="cta-row"><a class="cta-button secondary" href="/contact/">Let's work together</a></div>

<script>
document.querySelectorAll('.tcard .slides').forEach(function(sl){
  var dots=sl.parentNode.querySelectorAll('.dots i');
  sl.addEventListener('scroll',function(){
    var k=Math.round(sl.scrollLeft/sl.clientWidth);
    dots.forEach(function(d,j){d.classList.toggle('on',j===k);});
  },{passive:true});
});
</script>
