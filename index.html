<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width,initial-scale=1">  
<meta name="apple-mobile-web-app-capable" content="yes">  
<meta name="apple-mobile-web-app-title" content="English Daily">  
<title>English Daily</title>  
<style>  
  *{box-sizing:border-box}  
  body{margin:0;font-family:-apple-system,system-ui,sans-serif;background:#f4f6f8;color:#1c1c1e}  
  header{background:#0f766e;color:#fff;padding:16px;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0}  
  header h1{font-size:17px;margin:0}  
  .badge{background:rgba(255,255,255,.2);padding:5px 12px;border-radius:20px;font-size:13px}  
  main{padding:16px;max-width:600px;margin:auto}  
  .card{background:#fff;border-radius:14px;padding:16px;margin-bottom:16px;box-shadow:0 1px 3px rgba(0,0,0,.08)}  
  h2{font-size:15px;margin:0 0 10px;color:#0f766e}  
  .rule{font-size:14px;color:#555;line-height:1.8}  
  .sentence{font-size:19px;font-weight:600;line-height:1.6;padding:14px;background:#f0fdfa;border-radius:10px;text-align:left;direction:ltr;margin-top:10px}  
  button{background:#0f766e;color:#fff;border:0;border-radius:10px;padding:13px;font-size:15px;font-weight:600;width:100%;margin-top:10px;cursor:pointer;font-family:inherit}  
  button:disabled{opacity:.5}  
  .secondary{background:#e2e8f0;color:#1c1c1e}  
  .score{font-size:30px;font-weight:800;color:#0f766e;text-align:center;margin:6px 0}  
  .said{color:#333;text-align:left;direction:ltr;font-size:14px;background:#f8f8f8;padding:10px;border-radius:8px}  
  textarea{width:100%;min-height:80px;padding:10px;border-radius:10px;border:1px solid #ccc;font-size:15px;direction:ltr;text-align:left;font-family:inherit}  
  .dots{display:flex;justify-content:center;gap:6px;margin-top:12px}  
  .dots span{width:8px;height:8px;border-radius:50%;background:#cbd5e1}  
  .dots span.on{background:#0f766e}  
  .err{background:#fff7ed;padding:10px;border-radius:8px;margin-bottom:8px;font-size:14px}  
</style>  
</head>  
<body>  
<header>  
  <h1>🗣️ English Daily</h1>  
  <div class="badge" id="streak">🔥 0</div>  
</header>  
<main>  
  
  <div class="card">  
    <h2 id="lessonTitle">—</h2>  
    <div class="rule" id="lessonRule"></div>  
  </div>  
  
  <div class="card">  
    <h2>🎤 تدريب النطق</h2>  
    <div class="sentence" id="target">—</div>  
    <button id="speakBtn">🎤 تحدث الآن</button>  
    <button class="secondary" id="nextBtn">الجملة التالية ←</button>  
    <div class="dots" id="dots"></div>  
    <div id="result" style="margin-top:10px"></div>  
  </div>  
  
  <div class="card">  
    <h2>✍️ تصحيح القواعد</h2>  
    <textarea id="gInput" placeholder="Write an English sentence here..."></textarea>  
    <button id="checkBtn">صحّح لي</button>  
    <div id="gResult" style="margin-top:10px;font-size:14px"></div>  
  </div>  
  
</main>  
<script>  
const lessons = [  
 {title:"المضارع البسيط", rule:"نستخدمه للعادات والحقائق. مع he/she/it نضيف s للفعل.", sentences:["I drink coffee every morning.","She works at a bank.","They play football on Fridays."]},  
 {title:"الماضي البسيط", rule:"للأحداث المنتهية. الأفعال المنتظمة +ed، والشاذة تُحفظ (go → went).", sentences:["Yesterday I studied English for one hour.","He went to the market last night.","We watched a movie together."]},  
 {title:"أدوات التعريف", rule:"a/an للنكرة، the للمعرفة. لا نستخدم the مع الأسماء العامة.", sentences:["She is a teacher.","I saw a cat in the garden.","The sun rises in the east."]},  
 {title:"المضارع المستمر", rule:"am/is/are + verb-ing للأحداث الجارية الآن.", sentences:["I am learning English now.","She is cooking dinner.","They are playing outside."]},  
 {title:"حروف الجر", rule:"in للشهور والسنوات، on للأيام، at للساعات.", sentences:["I go to the gym on Monday.","We meet at seven o'clock.","My birthday is in May."]},  
 {title:"الأسئلة", rule:"في الماضي: did + المصدر. في المضارع: do/does + المصدر.", sentences:["What did you do last weekend?","Do you like coffee?","Where does she live?"]},  
 {title:"المقارنة", rule:"الصفات القصيرة +er وthan، والطويلة more + than.", sentences:["This book is easier than that one.","My car is faster than yours.","English is more useful than I thought."]}  
];  
  
const $ = id => document.getElementById(id);  
const todayKey = new Date().toISOString().slice(0,10);  
  
// 🔥 Streak  
(function(){  
  const last = localStorage.getItem('lastDay');  
  let n = parseInt(localStorage.getItem('streak')||'0');  
  if(last !== todayKey){  
    const y = new Date(Date.now()-86400000).toISOString().slice(0,10);  
    n = (last === y) ? n+1 : 1;  
    localStorage.setItem('lastDay', todayKey);  
    localStorage.setItem('streak', n);  
  }  
  $('streak').textContent = '🔥 ' + n;  
})();  
  
// 📘 الدرس اليومي (يتغير كل يوم)  
function getLesson(){  
  let idx = parseInt(localStorage.getItem('lessonIdx')||'0');  
  if(localStorage.getItem('lessonDate') !== todayKey){  
    idx = (idx + 1) % lessons.length;  
    localStorage.setItem('lessonDate', todayKey);  
    localStorage.setItem('lessonIdx', idx);  
  }  
  return lessons[idx];  
}  
const lesson = getLesson();  
$('lessonTitle').textContent = '📘 ' + lesson.title;  
$('lessonRule').textContent = lesson.rule;  
  
// 🎤 النطق  
let sIdx = parseInt(localStorage.getItem('sIdx')||'0') % lesson.sentences.length;  
function render(){  
  $('target').textContent = lesson.sentences[sIdx];  
  $('result').innerHTML = '';  
  $('dots').innerHTML = lesson.sentences.map((_,i)=>`<span class="${i===sIdx?'on':''}"></span>`).join('');  
}  
$('nextBtn').onclick = ()=>{ sIdx = (sIdx+1)%lesson.sentences.length; localStorage.setItem('sIdx', sIdx); render(); };  
render();  
  
const SR = window.SpeechRecognition || window.webkitSpeechRecognition;  
const norm = s => s.toLowerCase().replace(/[.,!?;:'"]/g,'').trim();  
  
$('speakBtn').onclick = ()=>{  
  if(!SR){ $('result').innerHTML = '⚠️ المتصفح ما بيدعم التعرف على الصوت. استخدم Safari على iOS 14.5+.'; return; }  
  const r = new SR();  
  r.lang = 'en-US'; r.interimResults = false; r.maxAlternatives = 1;  
  $('speakBtn').disabled = true; $('speakBtn').textContent = '... استمع';  
  r.onresult = e=>{  
    const said = e.results[0][0].transcript;  
    const target = lesson.sentences[sIdx];  
    const t = norm(target).split(/\s+/);  
    const s = norm(said).split(/\s+/);  
    let m=0; t.forEach((w,i)=>{ if(s[i]===w) m++; });  
    const pct = Math.round(m/t.length*100);  
    $('result').innerHTML = `  
      <div class="score">${pct}%</div>  
      <div class="said">${said}</div>  
      <div style="margin-top:8px;text-align:center">${pct>=80?'🎉 ممتاز!':pct>=50?'👍 جيد، حاول مرة ثانية':'💪 كرر الجملة ببطء'}</div>`;  
  };  
  r.onerror = e=>{ $('result').innerHTML = '⚠️ خطأ: '+e.error; };  
  r.onend = ()=>{ $('speakBtn').disabled = false; $('speakBtn').textContent = '🎤 تحدث الآن'; };  
  r.start();  
};  
  
// ✍️ تصحيح القواعد  
$('checkBtn').onclick = async ()=>{  
  const text = $('gInput').value.trim();  
  if(!text) return;  
  $('gResult').textContent = '... جاري التحقق';  
  try{  
    const res = await fetch('https://api.languagetool.org/v2/check',{  
      method:'POST',  
      headers:{'Content-Type':'application/x-www-form-urlencoded'},  
      body:new URLSearchParams({text, language:'en-US'})  
    });  
    const data = await res.json();  
    if(!data.matches || !data.matches.length){  
      $('gResult').innerHTML = '✅ ما في أخطاء واضحة.';  
      return;  
    }  
    $('gResult').innerHTML = data.matches.map(m=>{  
      const better = (m.replacements||[]).slice(0,3).map(r=>r.value).join(' / ');  
      return `<div class="err">  
        <div style="color:#c2410c">${m.message}</div>  
        ${better?`<div style="margin-top:4px">اقتراح: <b>${better}</b></div>`:''}  
      </div>`;  
    }).join('');  
  }catch(e){  
    $('gResult').textContent = '⚠️ تعذر الاتصال بخدمة التصحيح.';  
  }  
};  
</script>  
</body>  
</html>  
