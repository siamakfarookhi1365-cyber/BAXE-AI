<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#071426"><link rel="manifest" href="/manifest.json">
<title>BAXE AI | اتاق جلسه</title><link rel="stylesheet" href="/style.css">
</head>
<body>
<header>
 <div class="brand"><div class="logo">B</div><div><b>BAXE AI</b><small>اتاق جلسه هوشمند</small></div></div>
 <div class="live"><i></i><span id="status">آماده جلسه</span></div>
</header>
<main>
 <section class="meeting-head"><div class="eyebrow">SMART VIRTUAL BOARDROOM</div><h1>اتاق جلسه مدیرعامل</h1><p>شما رئیس جلسه هستید؛ مشاوران به‌ترتیب صحبت می‌کنند.</p></section>
 <section class="room">
  <div class="screen"><div class="screen-logo">BAXE AI</div><small>SMART VIRTUAL OFFICE</small><div class="screen-wave"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div></div>
  <div class="table-wrap">
   <div class="agent-seat seat-kore" id="seat-kore"><div class="bot blue">K</div><b>Kore</b><small>مشاور و برنامه‌ریز</small><span class="seat-state">آماده</span></div>
   <div class="agent-seat seat-charon" id="seat-charon"><div class="bot gold">C</div><b>Charon</b><small>منتقد واقع‌بین</small><span class="seat-state">آماده</span></div>
   <div class="agent-seat seat-puck" id="seat-puck"><div class="bot green">P</div><b>Puck</b><small>مربی ایده و راهکار</small><span class="seat-state">آماده</span></div>
   <div class="roundtable"><div class="table-glow"></div><div class="table-center"><strong>جلسه آنلاین</strong><small>رئیس جلسه + ۳ دستیار</small></div></div>
   <div class="chairman"><div class="person">♙</div><b>شما</b><small>رئیس جلسه</small></div>
  </div>
 </section>
 <section class="meeting-tools">
  <div class="topic"><label for="topic">موضوع جلسه</label><textarea id="topic" rows="2" placeholder="مثلاً: بررسی ایده راه‌اندازی کسب‌وکار در آلمان..."></textarea></div>
  <div class="actions">
   <button id="mic" class="mic"><span>🎙️</span><b>شروع صحبت</b><small>ضبط صدای شما</small></button>
   <button id="send" class="send"><span>▶</span><b>شروع جلسه</b><small>ارسال موضوع</small></button>
   <button id="stop" class="stop" disabled>■ توقف صدا</button>
  </div>
  <div id="notice" class="notice">برای شروع، موضوع را بنویسید یا روی «شروع صحبت» بزنید.</div>
 </section>
 <section class="minutes">
  <div class="minutes-head"><b>صورت‌جلسه زنده</b><button id="clear" class="quiet">پاک‌کردن</button></div>
  <div id="transcript" class="transcript"><div class="empty">هنوز جلسه‌ای شروع نشده است.</div></div>
  <div class="minutes-foot"><button id="save">ذخیره صورت‌جلسه</button><button id="notesToggle">یادداشت مدیر</button></div>
  <textarea id="notes" class="notes" hidden placeholder="یادداشت خصوصی رئیس جلسه..."></textarea>
 </section>
</main>
<footer>BAXE AI · جلسه صوتی فارسی</footer>
<script src="/app.js"></script>
</body></html>
