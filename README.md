
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hama - Instagram Security</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root {
  --bg: #0b0b14;
  --panel: #13131f;
  --purple: #8b5cf6;
  --light: #c4b5fd;
  --muted: #94a3b8;
  --white: #ffffff;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  background: var(--bg);
  color: var(--white);
  font-family: 'Cairo', sans-serif;
  overflow-x: hidden;
}

a {
  text-decoration: none;
  color: inherit;
}

button {
  font-family: inherit;
}

/* LOADING */

.loader {
  position: fixed;
  inset: 0;
  background: #090912;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 38px;
  font-weight: 800;
  color: #a78bfa;
  animation: loaderOut .8s ease 1.1s forwards;
  pointer-events: none;
}

.loader span {
  animation: pulse 1s infinite alternate;
}

@keyframes loaderOut {
  to {
    opacity: 0;
    visibility: hidden;
  }
}

@keyframes pulse {
  from { opacity: .3; }
  to { opacity: 1; }
}

/* NAVIGATION */

nav {
  height: 80px;
  padding: 0 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #ffffff12;
  background: #0b0b14cc;
  backdrop-filter: blur(15px);
  position: sticky;
  top: 0;
  z-index: 100;
}

.logo {
  font-size: 30px;
  font-weight: 800;
  letter-spacing: 2px;
  color: white;
  text-shadow: 0 0 25px #a78bfa;
}

.nav-link {
  color: #c4b5fd;
  font-size: 14px;
  transition: .3s;
}

.nav-link:hover {
  color: white;
}

/* PAGES */

.page {
  display: none;
  min-height: 100vh;
  animation: pageEnter .65s ease;
}

.page.active {
  display: block;
}

@keyframes pageEnter {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* HOME */

.home {
  min-height: 100vh;
  background:
    radial-gradient(
      circle at 50% 10%,
      rgba(139,92,246,.28),
      transparent 60%
    );
}

.hero {
  min-height: 650px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 90px 20px;
  gap: 25px;
}

.hero-logo {
  font-size: clamp(65px, 12vw, 100px);
  font-weight: 800;
  letter-spacing: 3px;
  color: white;
  text-shadow: 0 0 35px rgba(167,139,250,.8);
  animation: glow 3s infinite alternate;
}

@keyframes glow {
  from {
    text-shadow: 0 0 15px #8b5cf6;
  }
  to {
    text-shadow: 0 0 50px #a78bfa;
  }
}

.hero-description {
  color: #cbd5e1;
  font-size: 19px;
  max-width: 600px;
  line-height: 2;
}

.button {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  padding: 16px 45px;
  border-radius: 50px;
  background: linear-gradient(135deg,#8b5cf6,#6366f1);
  color: white;
  font-size: 19px;
  font-weight: 700;
  border: none;
  cursor: pointer;
  box-shadow: 0 0 35px #8b5cf655;
  transition: .3s;
}

.button:hover {
  transform: translateY(-5px) scale(1.03);
  box-shadow: 0 0 50px #8b5cf688;
}

.stats {
  display: flex;
  justify-content: center;
  gap: 65px;
  flex-wrap: wrap;
  margin-top: 25px;
}

.stat {
  text-align: center;
  color: var(--muted);
  font-size: 14px;
}

.stat strong {
  display: block;
  color: white;
  font-size: 27px;
}

/* NOTICE */

.notice {
  max-width: 700px;
  margin: 25px auto;
  padding: 18px;
  background: #191329;
  border: 1px solid #51417a;
  border-radius: 15px;
  color: #d7cafa;
  font-size: 13px;
  line-height: 2;
}

/* SCROLL SECTIONS */

.section {
  padding: 90px 8%;
  text-align: center;
}

.section-title {
  font-size: 36px;
  margin-bottom: 15px;
}

.section-subtitle {
  color: var(--muted);
  margin-bottom: 45px;
}

/* REVEAL EFFECT */

.reveal {
  opacity: 0;
  transform: translateY(45px);
  transition: opacity .8s ease, transform .8s ease;
}

.reveal.show {
  opacity: 1;
  transform: translateY(0);
}

/* SERVICES */

.services-page {
  background:
    radial-gradient(circle at 50% 0%,#34205e55,transparent 55%);
}

.services-heading {
  text-align: center;
  padding: 75px 20px 35px;
}

.services-heading h1 {
  font-size: 36px;
  margin-bottom: 10px;
}

.services-heading p {
  color: var(--muted);
}

.cards {
  max-width: 1150px;
  margin: auto;
  padding: 20px 25px 70px;
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(210px,1fr));
  gap: 24px;
}

.card {
  background: #13131f;
  border: 1px solid #2a2a3d;
  border-radius: 20px;
  padding: 30px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 12px;
  min-height: 220px;
  cursor: pointer;
  transition: .35s;
}

.card:hover {
  transform: translateY(-9px);
  border-color: #8b5cf6;
  box-shadow: 0 15px 40px #8b5cf622;
}

.card-icon {
  font-size: 38px;
}

.card h3 {
  font-size: 17px;
}

.card p {
  color: var(--muted);
  font-size: 13px;
  line-height: 1.9;
}

.card button {
  background: transparent;
  border: 1px solid #8b5cf6;
  border-radius: 30px;
  color: #c4b5fd;
  padding: 8px 20px;
  margin-top: auto;
  cursor: pointer;
  transition: .3s;
}

.card button:hover {
  background: #8b5cf6;
  color: white;
}

/* CONTACT */

.contact-page {
  background:
    radial-gradient(circle at 50% 0%,#34205e55,transparent 55%);
}

.contact-heading {
  text-align: center;
  padding: 75px 20px 35px;
}

.contact-heading h1 {
  font-size: 35px;
}

.contact-heading p {
  color: var(--muted);
  margin-top: 12px;
}

.contact-content {
  max-width: 650px;
  margin: auto;
  padding: 20px;
}

textarea {
  width: 100%;
  background: #13131f;
  border: 1px solid #2a2a3d;
  border-radius: 15px;
  padding: 18px;
  color: white;
  font-family: Cairo;
  font-size: 15px;
  resize: vertical;
  outline: none;
  margin: 15px 0 25px;
}

textarea:focus {
  border-color: #8b5cf6;
}

label {
  color: #cbd5e1;
  font-size: 14px;
}

.contact-links {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.contact-row {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 20px;
  background: #13131f;
  border: 1px solid #333;
  border-radius: 16px;
  transition: .3s;
}

.contact-row:hover {
  transform: translateX(-5px);
  border-color: #8b5cf6;
}

.contact-row span {
  font-size: 16px;
  font-weight: 700;
}

.contact-row .emoji {
  font-size: 27px;
}

.whatsapp {
  border-color: #25D366;
}

.instagram {
  border-color: #d6409f;
}

.email {
  border-color: #60a5fa;
}

/* BACK BUTTON */

.back-link {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  margin: 35px auto 70px;
  padding: 12px 25px;
  width: fit-content;
  border-radius: 30px;
  color: #c4b5fd;
  border: 1px solid #38304e;
  transition: .3s;
  cursor: pointer;
  background: transparent;
}

.back-link:hover {
  background: #1c1c2a;
  transform: translateX(-5px);
}

/* FOOTER */

footer {
  text-align: center;
  padding: 30px 15px;
  color: #77778b;
  border-top: 1px solid #ffffff12;
  font-size: 13px;
}

/* MOBILE */

@media(max-width:600px) {
  nav {
    padding: 0 6%;
  }

  .hero {
    padding: 75px 20px;
  }

  .hero-description {
    font-size: 16px;
  }

  .stats {
    gap: 25px;
  }

  .section {
    padding: 65px 6%;
  }

  .section-title,
  .services-heading h1,
  .contact-heading h1 {
    font-size: 28px;
  }

  .cards {
    grid-template-columns: 1fr;
  }
}

@media(prefers-reduced-motion:reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    transition-duration: .01ms !important;
    scroll-behavior: auto !important;
  }

  .reveal {
    opacity: 1;
    transform: none;
  }
}
</style>
</head>

<body>

<div class="loader">
  <span>HAMA</span>
</div>

<!-- ================= HOME PAGE ================= -->

<div id="home" class="page active home">

<nav>
  <div class="logo">Hama</div>
  <a class="nav-link" href="#home" onclick="showPage('home');return false;">الرئيسية</a>
</nav>

<div class="hero">

  <div class="hero-logo">Hama</div>

  <div class="hero-description">
    احمِ حسابك على انستغرام بثقة
    <br>
    فحص، استرجاع، ومتابعة مستمرة
  </div>

  <button class="button" onclick="showPage('services')">
    ابدأ الآن ←
  </button>

  <div class="stats reveal">
    <div class="stat">
      <strong>24/7</strong>
      دعم وإرشادات
    </div>

    <div class="stat">
      <strong>100%</strong>
      احترام الخصوصية
    </div>

    <div class="stat">
      <strong>HAMA</strong>
      حماية ووعي
    </div>
  </div>

</div>

<section class="section reveal">
  <h2 class="section-title">مرحبا بك في Hama</h2>
  <p class="section-subtitle">
    نساعدك على فهم خيارات الأمان وحماية حسابك.
  </p>

  <button class="button" onclick="showPage('services')">
    اكتشف الخدمات
  </button>
</section>

<div class="notice reveal">
  Hama خدمة مستقلة وغير تابعة لشركة Instagram أو Meta.
  لا نطلب كلمات السر أو رموز التحقق.
  استرجاع الحساب يتم عبر القنوات الرسمية.
</div>

<footer>
  © 2026 HAMA — ALL RIGHTS RESERVED
</footer>

</div>


<!-- ================= SERVICES PAGE ================= -->

<div id="services" class="page services-page">

<nav>
  <div class="logo">Hama</div>
  <a class="nav-link" href="#" onclick="showPage('home');return false;">
    الرئيسية
  </a>
</nav>

<div class="services-heading reveal">
  <h1>اختر الخدمة المناسبة</h1>
  <p>اضغط على الخدمة اللي تحتاجها باش نكملو الخطوات</p>
</div>

<div class="cards">

  <div class="card reveal">
    <div class="card-icon" style="color:#60a5fa">🛡️</div>
    <h3>فحص حالة الحساب</h3>
    <p>تحقق من إعدادات الحماية الحالية.</p>
    <button onclick="selectService('فحص حالة الحساب')">اختيار الخدمة</button>
  </div>

  <div class="card reveal">
    <div class="card-icon" style="color:#f472b6">↻</div>
    <h3>استرجاع الحساب</h3>
    <p>إرشادات للحسابات المحظورة أو المعلّقة.</p>
    <button onclick="selectService('إرشادات استرجاع الحساب')">اختيار الخدمة</button>
  </div>

  <div class="card reveal">
    <div class="card-icon" style="color:#34d399">◷</div>
    <h3>مراقبة الأمان</h3>
    <p>مراجعة الجلسات والأجهزة المتصلة بحسابك.</p>
    <button onclick="selectService('مراجعة أمان الحساب')">اختيار الخدمة</button>
  </div>

  <div class="card reveal">
    <div class="card-icon" style="color:#fbbf24">✦</div>
    <h3>نمو الحساب</h3>
    <p>نصائح لتحسين المحتوى والوصول للجمهور.</p>
    <button onclick="selectService('نصائح نمو الحساب')">اختيار الخدمة</button>
  </div>

  <div class="card reveal">
    <div class="card-icon" style="color:#a78bfa">◎</div>
    <h3>تحسين الملف الشخصي</h3>
    <p>بايو، صورة، وهايلايتس وإعدادات الخصوصية.</p>
    <button onclick="selectService('تحسين الملف الشخصي')">اختيار الخدمة</button>
  </div>

</div>

<div class="notice reveal">
  جميع الخدمات هنا للإرشاد والمساعدة.
  لا يمكننا تجاوز أنظمة Instagram أو الدخول إلى حسابك نيابة عنك.
</div>

<button class="back-link" onclick="showPage('home')">
  → الرجوع للرئيسية
</button>

<footer>
  © 2026 HAMA — ALL RIGHTS RESERVED
</footer>

</div>


<!-- ================= CONTACT PAGE ================= -->

<div id="contact" class="page contact-page">

<nav>
  <div class="logo">Hama</div>
  <a class="nav-link" href="#" onclick="showPage('services');return false;">
    الخدمات
  </a>
</nav>

<div class="contact-heading reveal">
  <h1>اشرح حالتك</h1>
  <p>
    اكتب تفاصيل المشكلة، وبعدها اختار الطريقة
    اللي تحب تتواصل بيها معانا.
  </p>
</div>

<div class="contact-content reveal">

  <label for="serviceName">الخدمة المختارة</label>

  <input id="serviceName"
    type="text"
    readonly
    style="width:100%;margin-top:10px;padding:14px;background:#13131f;border:1px solid #2a2a3d;border-radius:12px;color:#c4b5fd;font-family:Cairo"
    value="مساعدة عامة">

  <label for="problem">تفاصيل المشكلة</label>

  <textarea
    id="problem"
    rows="5"
    placeholder="مثلا: حسابي تعطل من يومين..."
  ></textarea>

  <div class="contact-links">

    <a class="contact-row whatsapp"
       href="#"
       onclick="sendWhatsApp();return false;">
      <span class="emoji">🟢</span>
      <span>واتساب</span>
    </a>

    <a class="contact-row instagram"
       href="https://instagram.com/mohamed_belm7rm2"
       target="_blank"
       rel="noopener noreferrer">
      <span class="emoji">📷</span>
      <span>انستغرام</span>
    </a>

    <a class="contact-row email"
       href="mailto:mohamedtunis3331@gmail.com">
      <span class="emoji">✉️</span>
      <span>البريد الإلكتروني</span>
    </a>

  </div>

  <div class="notice">
    تنبيه أمني: لا تكتب كلمة السر أو رموز SMS
    أو رموز المصادقة الثنائية في وصف المشكلة.
  </div>

</div>

<button class="back-link" onclick="showPage('services')">
  → رجوع للخدمات
</button>

<footer>
  © 2026 HAMA — ALL RIGHTS RESERVED
</footer>

</div>


<!-- ================= JAVASCRIPT ================= -->

<script>

/* PAGE NAVIGATION */

function showPage(pageId) {

  document.querySelectorAll('.page').forEach(page => {
    page.classList.remove('active');
  });

  const selected = document.getElementById(pageId);

  selected.classList.add('active');

  window.scrollTo({
    top: 0,
    behavior: 'smooth'
  });

  setTimeout(() => {
    revealElements();
  }, 100);

  history.replaceState(null, '', '#' + pageId);
}


/* SELECT SERVICE */

function selectService(service) {

  document.getElementById('serviceName').value = service;

  showPage('contact');
}


/* WHATSAPP MESSAGE */

function sendWhatsApp() {

  const problem = document.getElementById('problem').value.trim();

  const service = document.getElementById('serviceName').value;

  if (!problem) {
    alert('اكتب تفاصيل المشكلة أولا');
    return;
  }

  const message =
    'مرحبا Hama\n' +
    'الخدمة: ' + service + '\n' +
    'تفاصيل المشكلة: ' + problem;

  const url =
    'https://wa.me/21629293250?text=' +
    encodeURIComponent(message);

  window.open(url, '_blank', 'noopener,noreferrer');
}


/* SCROLL REVEAL */

function revealElements() {

  const elements = document.querySelectorAll('.page.active .reveal');

  const observer = new IntersectionObserver((entries, obs) => {

    entries.forEach(entry => {

      if (entry.isIntersecting) {

        entry.target.classList.add('show');

        obs.unobserve(entry.target);
      }

    });

  }, {
    threshold: 0.12
  });

  elements.forEach(element => {

    if (!element.classList.contains('show')) {
      observer.observe(element);
    }

  });

}


/* INITIALIZE */

window.addEventListener('load', () => {

  setTimeout(() => {
    revealElements();
  }, 300);

});


/* SUPPORT BROWSER BACK */

window.addEventListener('popstate', () => {

  const page = location.hash.replace('#', '') || 'home';

  if (document.getElementById(page)) {
    showPage(page);
  }

});

</script>

<!-- CONTACT FORM -->

<div class="contact-content reveal">

  <h2 style="margin-bottom:15px">أرسل رسالتك</h2>

  <label for="serviceName">الخدمة المختارة</label>

  <input id="serviceName" type="text" readonly
  value="مساعدة عامة"
  style="width:100%;margin:10px 0;padding:14px;background:#13131f;border:1px solid #2a2a3d;border-radius:12px;color:#c4b5fd;font-family:Cairo">

  <label for="problem">اكتب رسالتك هنا</label>

  <textarea id="problem" rows="6"
  placeholder="اكتب رسالتك بالتفصيل..."></textarea>

  <div class="contact-links">

    <button class="contact-row whatsapp"
    onclick="sendMessage('whatsapp')">
      🟢 إرسال عبر WhatsApp
    </button>

    <button class="contact-row instagram"
    onclick="sendMessage('instagram')">
      📷 إرسال عبر Instagram
    </button>

    <button class="contact-row email"
    onclick="sendMessage('email')">
      ✉️ إرسال عبر Gmail
    </button>

  </div>

</div>

<script>
function sendMessage(platform) {

  const message = document.getElementById('problem').value.trim();
  const service = document.getElementById('serviceName').value;

  if (!message) {
    alert('اكتب رسالتك أولا');
    return;
  }

  const fullMessage =
    'مرحبا Hama\n' +
    'الخدمة: ' + service + '\n' +
    'الرسالة: ' + message;

  const encoded = encodeURIComponent(fullMessage);

  if (platform === 'whatsapp') {

    window.open(
      'https://wa.me/21629293250?text=' + encoded,
      '_blank'
    );

  }

  else if (platform === 'email') {

    window.location.href =
      'mailto:mohamedtunis3331@gmail.com' +
      '?subject=' + encodeURIComponent('رسالة من موقع Hama') +
      '&body=' + encoded;

  }

  else if (platform === 'instagram') {

    // نسخ الرسالة وفتح حساب Instagram
    if (navigator.clipboard && window.isSecureContext) {
      navigator.clipboard.writeText(fullMessage);
    }

    window.open(
      'https://instagram.com/mohamed_belm7rm2',
      '_blank'
    );

    alert('تم نسخ رسالتك. الصقها في محادثة Instagram.');
  }

}
</script>
