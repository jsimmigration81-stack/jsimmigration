<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>JS Immigration | Visa & Travel</title>

<style>
*{
  box-sizing:border-box;
  margin:0;
  padding:0;
}

html{
  scroll-behavior:smooth;
}

body{
  font-family:Arial,Helvetica,sans-serif;
  background:#f7f9fc;
  color:#172033;
  line-height:1.6;
}

a{
  text-decoration:none;
  color:inherit;
}

header{
  position:sticky;
  top:0;
  z-index:1000;
  background:#fff;
  border-bottom:1px solid #e8ecf2;
}

.navbar{
  max-width:1200px;
  margin:auto;
  height:76px;
  padding:0 20px;
  display:flex;
  align-items:center;
  justify-content:space-between;
}

.logo-box{
  display:flex;
  align-items:center;
  gap:10px;
  font-weight:800;
  font-size:19px;
}

.logo{
  width:42px;
  height:42px;
  border-radius:12px;
  background:#155eef;
  color:white;
  display:flex;
  justify-content:center;
  align-items:center;
  font-size:14px;
  box-shadow:0 8px 22px rgba(21,94,239,.25);
}

nav{
  display:flex;
  gap:25px;
  color:#667085;
  font-size:14px;
  font-weight:600;
}

nav a:hover{
  color:#155eef;
}

.btn{
  display:inline-block;
  background:#155eef;
  color:#fff;
  border-radius:10px;
  padding:13px 20px;
  font-weight:700;
  border:0;
  cursor:pointer;
}

.btn:hover{
  background:#0d4dcc;
}

.btn-light{
  background:#fff;
  color:#172033;
  border:1px solid #dce2ea;
}

.hero{
  max-width:1200px;
  margin:auto;
  min-height:650px;
  padding:80px 20px;
  display:grid;
  grid-template-columns:1.2fr .8fr;
  gap:70px;
  align-items:center;
}

.hero-left small{
  color:#155eef;
  font-weight:800;
  letter-spacing:1.5px;
}

.hero h1{
  font-size:64px;
  line-height:1.05;
  letter-spacing:-3px;
  margin:18px 0;
}

.hero h1 span{
  color:#155eef;
}

.hero p{
  max-width:650px;
  font-size:18px;
  color:#667085;
}

.hero-buttons{
  display:flex;
  gap:12px;
  margin-top:30px;
  flex-wrap:wrap;
}

.trust{
  margin-top:25px;
  display:flex;
  gap:20px;
  flex-wrap:wrap;
  color:#667085;
  font-size:13px;
}

.search-card{
  background:white;
  border:1px solid #e3e8ef;
  padding:30px;
  border-radius:22px;
  box-shadow:0 25px 60px rgba(20,40,80,.12);
}

.search-card h2{
  margin:20px 0 5px;
  font-size:28px;
}

.search-card p{
  font-size:14px;
  margin-bottom:18px;
}

.search-card input{
  width:100%;
  padding:16px;
  border:1px solid #d8dee8;
  border-radius:11px;
  font-size:15px;
  outline:none;
}

.search-card input:focus{
  border-color:#155eef;
}

.suggestions a{
  display:block;
  padding:10px;
  margin-top:4px;
  border-radius:8px;
  font-size:14px;
}

.suggestions a:hover{
  background:#f1f4f8;
}

.stats{
  background:white;
  border-top:1px solid #e8ecf2;
  border-bottom:1px solid #e8ecf2;
  display:grid;
  grid-template-columns:repeat(4,1fr);
}

.stat{
  text-align:center;
  padding:30px 15px;
  border-right:1px solid #e8ecf2;
}

.stat strong{
  display:block;
  font-size:24px;
}

.stat span{
  color:#667085;
  font-size:13px;
}

.section{
  max-width:1200px;
  margin:auto;
  padding:90px 20px;
}

.section-title{
  margin-bottom:40px;
}

.section-title small{
  color:#155eef;
  font-weight:800;
  letter-spacing:1.4px;
}

.section-title h2{
  font-size:42px;
  letter-spacing:-2px;
  margin-top:8px;
}

.section-title p{
  max-width:600px;
  color:#667085;
  margin-top:10px;
}

.visa-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:16px;
}

.visa-card{
  background:#fff;
  border:1px solid #e2e7ee;
  border-radius:18px;
  padding:20px;
  transition:.2s;
}

.visa-card:hover{
  transform:translateY(-4px);
  box-shadow:0 15px 35px rgba(20,40,80,.09);
}

.flag{
  font-size:34px;
}

.visa-card h3{
  margin-top:8px;
  font-size:18px;
}

.visa-type{
  color:#667085;
  font-size:13px;
}

.price{
  color:#155eef;
  font-weight:800;
  margin-top:13px;
}

.note{
  color:#98a2b3;
  font-size:10px;
  display:block;
  margin-top:4px;
}

.apply-link{
  display:inline-block;
  color:#155eef;
  font-size:13px;
  font-weight:800;
  margin-top:13px;
}

.services{
  background:#fff;
}

.service-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:20px;
}

.service{
  border:1px solid #e1e6ed;
  border-radius:18px;
  padding:30px;
}

.service-icon{
  font-size:32px;
}

.service h3{
  margin:15px 0 7px;
  font-size:22px;
}

.service p{
  color:#667085;
  font-size:14px;
}

.service a{
  display:inline-block;
  margin-top:15px;
  color:#155eef;
  font-weight:700;
  font-size:13px;
}

.steps{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:20px;
}

.step{
  border-top:3px solid #155eef;
  padding-top:18px;
}

.step-number{
  color:#155eef;
  font-weight:800;
}

.step h3{
  margin-top:8px;
}

.step p{
  color:#667085;
  font-size:14px;
}

.track-section{
  background:#101828;
  color:#fff;
}

.track-inner{
  max-width:1200px;
  margin:auto;
  padding:80px 20px;
}

.track-inner h2{
  font-size:42px;
  letter-spacing:-2px;
}

.track-inner p{
  color:#aab4c4;
}

.track-form{
  display:flex;
  gap:10px;
  margin-top:25px;
  max-width:650px;
}

.track-form input{
  flex:1;
  padding:15px;
  border-radius:10px;
  border:0;
  font-size:15px;
}

.track-result{
  margin-top:20px;
  color:#d8e2f0;
}

.status{
  background:#dcfae6;
  color:#067647;
  padding:5px 10px;
  border-radius:20px;
  font-weight:700;
}

.apply-box{
  background:#eaf1ff;
  border:1px solid #d7e4ff;
  border-radius:25px;
  padding:45px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:30px;
}

.apply-box h2{
  font-size:40px;
  letter-spacing:-2px;
}

.apply-box p{
  color:#667085;
  max-width:650px;
  margin-top:10px;
}

.apply-buttons{
  display:flex;
  gap:10px;
  flex-wrap:wrap;
}

.faq{
  max-width:900px;
}

details{
  background:#fff;
  border-bottom:1px solid #e4e7ec;
  padding:20px 5px;
}

summary{
  cursor:pointer;
  font-weight:700;
}

details p{
  color:#667085;
  margin-top:12px;
}

footer{
  background:#0b1220;
  color:#fff;
  padding:60px 20px 25px;
}

.footer-inner{
  max-width:1200px;
  margin:auto;
  display:grid;
  grid-template-columns:2fr 1fr 1fr 1fr;
  gap:40px;
}

footer h3{
  margin-bottom:12px;
}

footer p,
footer a{
  color:#98a2b3;
  font-size:13px;
  display:block;
  margin:7px 0;
}

.copyright{
  max-width:1200px;
  margin:40px auto 0;
  padding-top:20px;
  border-top:1px solid #273244;
  text-align:center;
  color:#7f8b9e;
  font-size:11px;
}

/* MOBILE */

@media(max-width:900px){

  nav{
    display:none;
  }

  .hero{
    grid-template-columns:1fr;
    padding-top:55px;
  }

  .hero h1{
    font-size:48px;
  }

  .visa-grid{
    grid-template-columns:repeat(2,1fr);
  }

  .service-grid,
  .steps{
    grid-template-columns:repeat(2,1fr);
  }

  .footer-inner{
    grid-template-columns:1fr 1fr;
  }
}

@media(max-width:600px){

  .hero h1{
    font-size:40px;
    letter-spacing:-2px;
  }

  .stats{
    grid-template-columns:repeat(2,1fr);
  }

  .stat{
    border-bottom:1px solid #e8ecf2;
  }

  .visa-grid,
  .service-grid,
  .steps{
    grid-template-columns:1fr;
  }

  .section-title h2,
  .track-inner h2,
  .apply-box h2{
    font-size:34px;
  }

  .track-form{
    display:block;
  }

  .track-form input{
    width:100%;
  }

  .track-form .btn{
    width:100%;
    margin-top:10px;
  }

  .apply-box{
    display:block;
    padding:30px;
  }

  .apply-buttons{
    margin-top:20px;
  }

  .footer-inner{
    grid-template-columns:1fr;
  }
}
</style>
</head>

<body>

<!-- HEADER -->

<header>
<div class="navbar">

<a href="#" class="logo-box">
<span class="logo">JS</span>
<span>JS Immigration</span>
</a>

<nav>
<a href="#visas">Visas</a>
<a href="#services">Travel</a>
<a href="#track">Track</a>
<a href="#faq">FAQ</a>
</nav>

<a href="#apply" class="btn">Apply Now</a>

</div>
</header>


<!-- HERO -->

<section class="hero">

<div class="hero-left">

<small>✈ VISA & TRAVEL ASSISTANCE</small>

<h1>
Travel abroad.<br>
<span>Visa made simple.</span>
</h1>

<p>
Explore visa options, understand your costs in INR,
prepare your documents and get application assistance
from JS Immigration.
</p>

<div class="hero-buttons">

<a href="#visas" class="btn">
Explore Visas
</a>

<a href="#track" class="btn btn-light">
Track Application
</a>

</div>

<div class="trust">
<span>✓ 50 Destinations</span>
<span>✓ INR Pricing</span>
<span>✓ Application Support</span>
</div>

</div>


<div class="search-card">

<small>VISA FINDER</small>

<h2>Where are you travelling?</h2>

<p>
Search a destination to explore visa information.
</p>

<input
id="countrySearch"
type="search"
placeholder="Search country e.g. UAE, France..."
>

<div id="suggestions" class="suggestions"></div>

<a href="#visas">
Browse all destinations →
</a>

</div>

</section>


<!-- STATS -->

<div class="stats">

<div class="stat">
<strong>50+</strong>
<span>Destinations</span>
</div>

<div class="stat">
<strong>₹ INR</strong>
<span>Pricing format</span>
</div>

<div class="stat">
<strong>24/7</strong>
<span>Application access</span>
</div>

<div class="stat">
<strong>1</strong>
<span>Travel hub</span>
</div>

</div>


<!-- VISAS -->

<section id="visas" class="section">

<div class="section-title">

<small>DESTINATIONS</small>

<h2>Popular visa destinations</h2>

<p>
Select a destination to view visa type and pricing information.
Verify current official fees before payment.
</p>

</div>

<div id="visaGrid" class="visa-grid"></div>

</section>


<!-- SERVICES -->

<section id="services" class="services">

<div class="section">

<div class="section-title">

<small>TRAVEL SERVICES</small>

<h2>Everything for your journey</h2>

</div>


<div class="service-grid">

<div class="service">

<div class="service-icon">✈️</div>

<h3>Flights</h3>

<p>
Flight search and booking assistance
for your international trip.
</p>

<a href="#apply">
Request Flight →
</a>

</div>


<div class="service">

<div class="service-icon">🏨</div>

<h3>Hotels</h3>

<p>
Hotel search and booking assistance
for your destination.
</p>

<a href="#apply">
Request Hotel →
</a>

</div>


<div class="service">

<div class="service-icon">🛡️</div>

<h3>Travel Insurance</h3>

<p>
Travel insurance assistance for
eligible journeys.
</p>

<a href="#apply">
Get Insurance →
</a>

</div>

</div>

</div>

</section>


<!-- PROCESS -->

<section class="section">

<div class="section-title">

<small>HOW IT WORKS</small>

<h2>A simple visa journey</h2>

</div>


<div class="steps">

<div class="step">

<div class="step-number">01</div>

<h3>Choose</h3>

<p>
Select your destination and visa type.
</p>

</div>


<div class="step">

<div class="step-number">02</div>

<h3>Prepare</h3>

<p>
Review the applicable document checklist.
</p>

</div>


<div class="step">

<div class="step-number">03</div>

<h3>Submit</h3>

<p>
Send your application request and
complete applicable payment.
</p>

</div>


<div class="step">

<div class="step-number">04</div>

<h3>Track</h3>

<p>
Use your reference ID for status updates.
</p>

</div>

</div>

</section>


<!-- TRACK -->

<section id="track" class="track-section">

<div class="track-inner">

<small>APPLICATION STATUS</small>

<h2>Track your application</h2>

<p>
Enter your JS Immigration reference number.
</p>

<div class="track-form">

<input
id="applicationId"
placeholder="Example: JS-2026-00125"
>

<button class="btn" onclick="trackApplication()">
Check Status
</button>

</div>

<div id="trackResult" class="track-result"></div>

</div>

</section>


<!-- APPLY -->

<section id="apply" class="section">

<div class="apply-box">

<div>

<small>START YOUR JOURNEY</small>

<h2>Ready to apply?</h2>

<p>
Send your destination, visa type and basic travel
details to JS Immigration.
</p>

</div>


<div class="apply-buttons">

<!-- CHANGE NUMBER -->

<a
class="btn"
href="https://wa.me/91XXXXXXXXXX"
target="_blank"
>
WhatsApp Us
</a>

<!-- CHANGE EMAIL -->

<a
class="btn btn-light"
href="mailto:YOUR-EMAIL@example.com"
>
Email Us
</a>

</div>

</div>

</section>


<!-- FAQ -->

<section id="faq" class="section faq">

<div class="section-title">

<small>FAQ</small>

<h2>Questions, answered.</h2>

</div>


<details>

<summary>
Are the visa prices final?
</summary>

<p>
Government fees, taxes, exchange rates and service
fees can change. Confirm the complete INR
breakdown before payment.
</p>

</details>


<details>

<summary>
Is visa approval guaranteed?
</summary>

<p>
No. The final decision is made by the relevant
government, embassy, consulate or immigration authority.
</p>

</details>


<details>

<summary>
Can I track my application?
</summary>

<p>
Yes, this website contains a tracking interface.
For live tracking, connect it to your real application
database or backend.
</p>

</details>


<details>

<summary>
Can JS Immigration help with flights and hotels?
</summary>

<p>
Yes. Customers can request flight and hotel
booking assistance.
</p>

</details>

</section>


<!-- FOOTER -->

<footer>

<div class="footer-inner">

<div>

<div class="logo-box">

<span class="logo">JS</span>

<span>JS Immigration</span>

</div>

<p>
Visa and travel assistance for international journeys.
</p>

</div>


<div>

<h3>Services</h3>

<a href="#visas">Visa Services</a>

<a href="#services">Flights</a>

<a href="#services">Hotels</a>

<a href="#services">Insurance</a>

</div>


<div>

<h3>Support</h3>

<a href="#track">Track Application</a>

<a href="#faq">FAQ</a>

<a href="#apply">Contact</a>

</div>


<div>

<h3>Legal</h3>

<a href="#">Privacy Policy</a>

<a href="#">Terms</a>

<a href="#">Refund Policy</a>

</div>

</div>


<div class="copyright">

© 2026 JS Immigration.
Private visa & travel assistance service.
Not a government or embassy website.

</div>

</footer>


<script>

const visas = [

["United Arab Emirates","🇦🇪","Tourist / Visit","₹XX,XXX"],
["United Kingdom","🇬🇧","Visitor Visa","₹XX,XXX"],
["United States","🇺🇸","Visitor Visa","₹XX,XXX"],
["Canada","🇨🇦","Visitor Visa","₹XX,XXX"],
["Australia","🇦🇺","Visitor Visa","₹XX,XXX"],
["New Zealand","🇳🇿","Visitor Visa","₹XX,XXX"],

["France","🇫🇷","Schengen Tourist","₹XX,XXX"],
["Germany","🇩🇪","Schengen Tourist","₹XX,XXX"],
["Italy","🇮🇹","Schengen Tourist","₹XX,XXX"],
["Spain","🇪🇸","Schengen Tourist","₹XX,XXX"],
["Netherlands","🇳🇱","Schengen Tourist","₹XX,XXX"],
["Switzerland","🇨🇭","Schengen Tourist","₹XX,XXX"],
["Austria","🇦🇹","Schengen Tourist","₹XX,XXX"],
["Belgium","🇧🇪","Schengen Tourist","₹XX,XXX"],
["Portugal","🇵🇹","Schengen Tourist","₹XX,XXX"],
["Greece","🇬🇷","Schengen Tourist","₹XX,XXX"],
["Norway","🇳🇴","Schengen Tourist","₹XX,XXX"],
["Sweden","🇸🇪","Schengen Tourist","₹XX,XXX"],
["Denmark","🇩🇰","Schengen Tourist","₹XX,XXX"],
["Finland","🇫🇮","Schengen Tourist","₹XX,XXX"],

["Ireland","🇮🇪","Visitor Visa","₹XX,XXX"],
["Poland","🇵🇱","Schengen Tourist","₹XX,XXX"],
["Czech Republic","🇨🇿","Schengen Tourist","₹XX,XXX"],
["Hungary","🇭🇺","Schengen Tourist","₹XX,XXX"],
["Iceland","🇮🇸","Schengen Tourist","₹XX,XXX"],

["Japan","🇯🇵","Tourist Visa","₹XX,XXX"],
["South Korea","🇰🇷","Tourist Visa","₹XX,XXX"],
["Singapore","🇸🇬","Tourist Visa","₹XX,XXX"],
["Malaysia","🇲🇾","Tourist / eVisa","₹XX,XXX"],
["Thailand","🇹🇭","Tourist / eVisa","₹XX,XXX"],
["Vietnam","🇻🇳","Tourist eVisa","₹XX,XXX"],
["Indonesia","🇮🇩","Tourist / eVisa","₹XX,XXX"],
["Philippines","🇵🇭","Tourist Visa","₹XX,XXX"],
["Sri Lanka","🇱🇰","ETA / Tourist","₹XX,XXX"],
["Maldives","🇲🇻","Tourist Entry","Check Requirements"],
["Nepal","🇳🇵","Tourist Entry","Check Requirements"],
["Cambodia","🇰🇭","Tourist eVisa","₹XX,XXX"],
["Turkey","🇹🇷","Tourist / eVisa","₹XX,XXX"],
["Egypt","🇪🇬","Tourist / eVisa","₹XX,XXX"],
["South Africa","🇿🇦","Visitor Visa","₹XX,XXX"],
["Mauritius","🇲🇺","Tourist Entry","Check Requirements"],
["Seychelles","🇸🇨","Travel Authorization","Check Requirements"],
["Kenya","🇰🇪","eTA","Check Requirements"],
["Tanzania","🇹🇿","Tourist / eVisa","₹XX,XXX"],
["Saudi Arabia","🇸🇦","Tourist / eVisa","₹XX,XXX"],
["Qatar","🇶🇦","Tourist / Visit","₹XX,XXX"],
["Oman","🇴🇲","Tourist / eVisa","₹XX,XXX"],
["Bahrain","🇧🇭","Tourist / eVisa","₹XX,XXX"],
["Kuwait","🇰🇼","Visit / Tourist","₹XX,XXX"],
["Israel","🇮🇱","Visitor / Tourist","₹XX,XXX"]

];


const grid = document.getElementById("visaGrid");

function showVisas(list){

grid.innerHTML = "";

list.forEach((visa,index)=>{

const card = document.createElement("div");

card.className = "visa-card";

card.innerHTML = `

<div class="flag">${visa[1]}</div>

<h3>${visa[0]}</h3>

<div class="visa-type">
${visa[2]}
</div>

<div class="price">
${visa[3]}
</div>

<span class="note">
Verify current government and service fees before payment.
</span>

<a class="apply-link" href="#apply">
Apply for ${visa[0]} →
</a>

`;

grid.appendChild(card);

});

}

showVisas(visas);


/* SEARCH */

const search =
document.getElementById("countrySearch");

const suggestions =
document.getElementById("suggestions");


search.addEventListener("input",function(){

const query =
this.value.toLowerCase().trim();

if(!query){

suggestions.innerHTML = "";

showVisas(visas);

return;

}

const results =
visas.filter(function(v){

return (
v[0].toLowerCase().includes(query) ||
v[2].toLowerCase().includes(query)
);

}).slice(0,7);


suggestions.innerHTML = "";

results.forEach(function(v){

const link =
document.createElement("a");

link.href = "#visas";

link.textContent =
v[1] + " " + v[0];

link.onclick = function(){

search.value = v[0];

suggestions.innerHTML = "";

showVisas([v]);

};

suggestions.appendChild(link);

});

showVisas(results);

});


/* TRACKING DEMO */

function trackApplication(){

const id =
document.getElementById("applicationId").value.trim();

const result =
document.getElementById("trackResult");

if(!id){

result.innerHTML =
"Please enter your application reference ID.";

return;

}

result.innerHTML = `

<strong>${id}</strong>

&nbsp;

<span class="status">
Application Received
</span>

<br>

<small>
Demo status only. Connect this page to your real
application database for live tracking.
</small>

`;

}

</script>

</body>
</html>
