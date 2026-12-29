<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>مفاجأة لولي 2027 🎀</title>
<style>
  :root {
    --pink-bg: #fff5f8;
    --pink-soft: #ffe3ec;
    --pink-main: #ff7aa8;
    --pink-deep: #e04f82;
    --gold: #d9a441;
    --text: #4a2335;
    --card: rgba(255, 255, 255, 0.94);
  }
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  body {
    margin: 0;
    min-height: 100vh;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Tahoma, Arial, sans-serif;
    background: radial-gradient(circle at top, #fff9fb 0%, var(--pink-soft) 55%, #ffd4e5 100%);
    color: var(--text);
    overflow-x: hidden;
  }
  .topbar {
    position: sticky;
    top: 0;
    z-index: 30;
    background: rgba(255, 245, 248, 0.92);
    backdrop-filter: blur(10px);
    padding: 10px 14px;
    border-bottom: 1px solid rgba(255, 122, 168, 0.22);
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .progress-wrap { flex: 1; }
  .progress-label { font-size: 12px; font-weight: 700; margin-bottom: 4px; color: var(--pink-deep); }
  .progress-bar { height: 8px; background: #ffd8e6; border-radius: 999px; overflow: hidden; }
  .progress-fill { height: 100%; width: 5%; background: linear-gradient(90deg, var(--pink-main), var(--gold)); transition: width .35s ease; }
  .mini-btn {
    border: 1px solid rgba(217, 164, 65, 0.55);
    background: #fff;
    color: var(--pink-deep);
    border-radius: 12px;
    padding: 7px 10px;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
  }
  .app { max-width: 520px; margin: 0 auto; padding: 18px 14px 56px; position: relative; z-index: 5; }
  .stage {
    display: none;
    background: var(--card);
    border: 1.5px solid rgba(217, 164, 65, 0.42);
    border-radius: 28px;
    padding: 22px 18px;
    box-shadow: 0 16px 38px rgba(224, 79, 130, 0.16);
    animation: fadeIn .35s ease;
  }
  .stage.active { display: block; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
  h1, h2 { margin: 8px 0; text-align: center; color: var(--pink-deep); }
  p.lead { text-align: center; line-height: 1.8; margin: 8px 0 16px; font-size: 15px; }
  .kitty-box { display: flex; justify-content: center; margin: 6px 0 12px; }
  .btn {
    display: block;
    width: 100%;
    border: 0;
    border-radius: 16px;
    padding: 14px 18px;
    font-size: 16px;
    font-weight: 800;
    cursor: pointer;
    background: linear-gradient(135deg, var(--pink-main), var(--pink-deep));
    color: #fff;
    box-shadow: 0 8px 20px rgba(224, 79, 130, 0.28);
    margin-top: 14px;
  }
  .btn:disabled { opacity: .45; cursor: not-allowed; box-shadow: none; }
  .nav-row { display: flex; gap: 10px; margin-top: 12px; }
  .nav-row .btn { margin-top: 0; }
  .btn-ghost { background: #fff; color: var(--pink-deep); border: 1.5px solid var(--pink-main); box-shadow: none; }

  .ticket {
    background: linear-gradient(135deg, #fff, #ffeaf1);
    border: 2px dashed var(--gold);
    border-radius: 20px;
    padding: 16px;
    text-align: center;
  }
  .stamp {
    display: inline-block;
    margin-top: 10px;
    padding: 6px 14px;
    border: 2px solid var(--pink-deep);
    color: var(--pink-deep);
    border-radius: 999px;
    font-weight: 800;
    font-size: 13px;
    transform: rotate(-6deg);
    opacity: .4;
  }
  .stamp.done { opacity: 1; background: #ffe3ec; }

  .room-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .room-item {
    background: #fff7fa;
    border: 1.5px solid #ffc7da;
    border-radius: 18px;
    padding: 14px 10px;
    text-align: center;
    cursor: pointer;
    font-weight: 700;
  }
  .room-item.lit { background: #ffe3ec; border-color: var(--gold); }
  .room-note { margin-top: 12px; padding: 12px; border-radius: 14px; background: #fff; border: 1px solid #ffd1e1; text-align: center; font-size: 14px; min-height: 48px; }

  .balloons { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
  .balloon {
    height: 78px;
    border-radius: 50% 50% 45% 45%;
    background: linear-gradient(145deg, #ff9ec0, var(--pink-deep));
    color: #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    font-size: 12px;
    font-weight: 800;
    padding: 6px;
    cursor: pointer;
    box-shadow: inset -6px -8px 14px rgba(0,0,0,.12);
  }
  .balloon.popped { background: #fff; color: var(--pink-deep); border: 1.5px dashed var(--pink-main); box-shadow: none; }

  .scratch-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .scratch-card {
    position: relative;
    height: 108px;
    border-radius: 16px;
    overflow: hidden;
    border: 1.5px solid var(--gold);
    background: #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 10px;
    text-align: center;
    font-weight: 700;
    font-size: 13px;
  }
  .scratch-card canvas { position: absolute; inset: 0; width: 100%; height: 100%; touch-action: none; }

  .mem-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
  .mem-card {
    height: 68px;
    border-radius: 14px;
    border: 1.5px solid var(--pink-main);
    background: #ffd9e7;
    font-size: 24px;
    font-weight: 800;
    cursor: pointer;
  }
  .mem-card.open, .mem-card.matched { background: #fff; border-color: var(--gold); }

  .arena {
    position: relative;
    height: 235px;
    border-radius: 20px;
    background: linear-gradient(180deg, #2d1438, #6d2c63);
    overflow: hidden;
    border: 2px solid var(--gold);
  }
  .target { position: absolute; font-size: 30px; cursor: pointer; user-select: none; }

  .polaroid {
    background: #fff;
    border-radius: 14px;
    padding: 12px;
    box-shadow: 0 8px 20px rgba(0,0,0,.08);
    text-align: center;
    margin-bottom: 10px;
  }
  .polaroid .photo {
    height: 112px;
    border-radius: 10px;
    background: linear-gradient(135deg, #ffe2ec, #fff4d6);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 40px;
    margin-bottom: 8px;
  }

  .choice-list { display: grid; gap: 8px; }
  .choice-btn {
    padding: 12px;
    border-radius: 14px;
    border: 1.5px solid var(--pink-main);
    background: #fff;
    color: var(--text);
    font-weight: 700;
    cursor: pointer;
    text-align: right;
  }
  .choice-btn.picked { background: #ffe3ec; border-color: var(--gold); }

  .wheel-box { text-align: center; padding: 14px; border-radius: 18px; background: #fff7fa; border: 1.5px solid var(--gold); }
  .letters { display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; }
  .letter-btn { width: 52px; height: 52px; border-radius: 14px; border: 1.5px solid var(--pink-main); background: #fff; font-size: 20px; font-weight: 800; cursor: pointer; }
  .letter-btn.used { background: var(--pink-main); color: #fff; }

  .meter-bar { height: 20px; border-radius: 999px; background: #ffe0eb; overflow: hidden; border: 1px solid var(--gold); }
  .meter-fill { height: 100%; width: 0%; background: linear-gradient(90deg, #ff7aa8, #d9a441); transition: width .2s; }

  .envelopes { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .env { background: #fff7fa; border: 1.5px solid var(--pink-main); border-radius: 16px; padding: 12px; text-align: center; cursor: pointer; font-weight: 700; }
  .env.open { background: #fff; border-color: var(--gold); }

  .bottle-box {
    text-align: center;
    padding: 14px;
    border-radius: 20px;
    background: linear-gradient(180deg, #271738, #4d2859);
    color: #fff;
    margin-bottom: 12px;
  }

  .letter-box {
    background: #fff9fb;
    border: 1.5px solid rgba(217, 164, 65, 0.55);
    border-radius: 20px;
    padding: 18px;
    line-height: 2.05;
    font-size: 15.5px;
    white-space: pre-line;
    max-height: 460px;
    overflow-y: auto;
  }

  .cert {
    border: 2px solid var(--gold);
    border-radius: 20px;
    padding: 16px;
    background: linear-gradient(180deg, #fff, #fff4f8);
    text-align: center;
    margin-top: 12px;
  }
  .year-big { font-size: 46px; font-weight: 900; color: var(--pink-deep); text-align: center; letter-spacing: 2px; }
  #fireworks { position: fixed; inset: 0; pointer-events: none; z-index: 1; }
  .sparkle { position: fixed; pointer-events: none; font-size: 16px; z-index: 40; animation: floatUp .8s ease forwards; }
  @keyframes floatUp { to { opacity: 0; transform: translateY(-28px) scale(1.3); } }
</style>
</head>
<body>
<canvas id="fireworks"></canvas>

<svg id="kittyTemplate" style="display:none" viewBox="0 0 120 120" width="96" height="96">
  <circle cx="60" cy="62" r="36" fill="#fff" stroke="#222" stroke-width="3.5"/>
  <polygon points="28,45 22,18 48,30" fill="#fff" stroke="#222" stroke-width="3.5" stroke-linejoin="round"/>
  <polygon points="92,45 98,18 72,30" fill="#fff" stroke="#222" stroke-width="3.5" stroke-linejoin="round"/>
  <circle cx="84" cy="28" r="10" fill="#ff7aa8" stroke="#222" stroke-width="3"/>
  <circle cx="101" cy="28" r="9" fill="#ff7aa8" stroke="#222" stroke-width="3"/>
  <circle cx="92.5" cy="28" r="5" fill="#ffd4e5" stroke="#222" stroke-width="2.5"/>
  <ellipse cx="45" cy="66" rx="4.5" ry="6.5" fill="#222"/>
  <ellipse cx="75" cy="66" rx="4.5" ry="6.5" fill="#222"/>
  <ellipse cx="60" cy="74" rx="6" ry="4.5" fill="#f5b700" stroke="#222" stroke-width="2"/>
  <rect x="38" y="92" width="44" height="22" rx="10" fill="#ff8fb6" stroke="#222" stroke-width="3"/>
  <circle cx="48" cy="100" r="3.5" fill="#fff"/>
  <circle cx="72" cy="100" r="3.5" fill="#fff"/>
</svg>

<div class="topbar">
  <div class="progress-wrap">
    <div class="progress-label" id="progressText">المرحلة 1 من 20</div>
    <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
  </div>
  <button class="mini-btn" id="rainBtn" type="button">قلوب ✨</button>
  <button class="mini-btn" id="resetBtn" type="button">إعادة</button>
</div>

<main class="app">
  <!-- 1 -->
  <section class="stage" data-stage="1">
    <div class="kitty-box" data-kitty></div>
    <h1>مفاجأة لولي 2027 🎀</h1>
    <p class="lead">يا لولي، عندك شيء صغير مخبّى لك، بس هالمرة ما راح أعطيك إياه بسهولة، لازم تكتشفينه بنفسك! 🥹🎀</p>
    <div class="ticket">
      <div><strong>BOARDING PASS • 2027</strong></div>
      <div>المسافرة: <strong>لولي</strong> • الوجهة: <strong>قلب أختك وخويتك</strong></div>
      <div class="stamp" id="ticketStamp">اضغطي لختم التذكرة</div>
    </div>
    <button class="btn" id="stampBtn" type="button">يلا نبدأ المفاجأة</button>
  </section>

  <!-- 2 -->
  <section class="stage" data-stage="2">
    <div class="kitty-box" data-kitty></div>
    <h2>غرفة هيلو كيتي التفاعلية</h2>
    <p class="lead">أهلًا بالشخص اللي يستاهل كل الأشياء الحلوة، اليوم كل شيء هنا معمول عشانك أنتِ يا لولي. المسّي الأركان الأربعة.</p>
    <div class="room-grid">
      <div class="room-item" data-note="المصباح نوره دافي مثل قلبك اللي يطيب الخاطر.">💡 المصباح</div>
      <div class="room-item" data-note="المذياع يشغّل ضحكاتنا وسوالفنا اللي ما تنمل.">📻 المذياع</div>
      <div class="room-item" data-note="الشباك يطل على سماء 2027 وأحلامك الكبيرة.">🌙 الشباك</div>
      <div class="room-item" data-note="الدرج السري يفتح لك باقي الرحلة مرحلة ورا مرحلة.">🗄️ الدرج</div>
    </div>
    <div class="room-note" id="roomNote">اختاري أي ركن…</div>
    <button class="btn next-btn" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 3 -->
  <section class="stage" data-stage="3">
    <h2>مطابقة القلوب</h2>
    <p class="lead">طلّعي كل زوج متطابق عشان تفتحين المرحلة اللي بعدها.</p>
    <div class="mem-grid" id="memGrid"></div>
    <button class="btn next-btn" id="memNext" disabled>المرحلة التالية</button>
  </section>

  <!-- 4 -->
  <section class="stage" data-stage="4">
    <div class="kitty-box" data-kitty></div>
    <h2>بالونات الصفات</h2>
    <p class="lead">فرقعي الـ 8 بالونات وشوفي وش يطلع داخل كل وحدة.</p>
    <div class="balloons" id="balloonsBox"></div>
    <p class="lead" id="balloonMsg"></p>
    <button class="btn next-btn" id="balloonNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 5 -->
  <section class="stage" data-stage="5">
    <h2>بطاقات الخربشة الذهبية</h2>
    <p class="lead">امسحي بإصبعك على البطاقات الأربع عشان يبان الكلام اللي تحتها.</p>
    <div class="scratch-grid" id="scratchGrid"></div>
    <button class="btn next-btn" id="scratchNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 6 -->
  <section class="stage" data-stage="6">
    <h2>امسكي قلوب هيلو كيتي</h2>
    <p class="lead">اضغطي على القلوب قبل تختفي (<span id="catchCount">0</span>/5).</p>
    <div class="arena" id="catchArena"></div>
    <button class="btn next-btn" id="catchNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 7 -->
  <section class="stage" data-stage="7">
    <h2>كاميرا بولارويد الفورية</h2>
    <p class="lead">التقطي 6 لقطات لأجمل تفاصيلنا في 2027.</p>
    <div class="polaroid" id="polaroidBox">
      <div class="photo">🎀</div>
      <div id="polaroidCaption">اضغطي زر التصوير</div>
    </div>
    <button class="btn" id="snapBtn" type="button">التقطي صورة (<span id="snapCount">0</span>/6)</button>
    <button class="btn next-btn" id="snapNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 8 -->
  <section class="stage" data-stage="8">
    <h2>كويز لولي</h2>
    <p class="lead">وش أكثر شيء يميزك في عيوني؟</p>
    <div class="choice-list" id="quizBox">
      <button class="choice-btn" type="button">سوالفي اللي ما تخلص وتفصلني ضحك</button>
      <button class="choice-btn" type="button">قلبي الطيب ونيتي الصافية</button>
      <button class="choice-btn" type="button">حضوري اللي يغيّر الجو من أول ثانية</button>
    </div>
    <p class="lead" id="quizMsg"></p>
    <button class="btn next-btn" id="quizNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 9 -->
  <section class="stage" data-stage="9">
    <h2>عجلة حظ 2027</h2>
    <div class="wheel-box">
      <div id="wheelResult" style="font-size:18px;font-weight:800;color:var(--pink-deep)">جاهزة للفّة؟</div>
      <button class="btn" id="spinBtn" type="button">لفي العجلة 🎡</button>
    </div>
    <button class="btn next-btn" id="spinNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 10 -->
  <section class="stage" data-stage="10">
    <h2>كلمة السر</h2>
    <p class="lead">رتبي الحروف لتكوين اسم الغالية (4 حروف).</p>
    <div class="letters" id="lettersBox"></div>
    <p class="lead" id="wordStatus"></p>
    <button class="btn next-btn" id="wordNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 11 -->
  <section class="stage" data-stage="11">
    <h2>برطمان السعادة</h2>
    <p class="lead">اسحبي 3 دعوات على الأقل من البرطمان.</p>
    <button class="btn" id="jarBtn" type="button">اسحبي دعوة 🫙</button>
    <p class="lead" id="jarText"></p>
    <button class="btn next-btn" id="jarNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 12 -->
  <section class="stage" data-stage="12">
    <h2>مقياس المحبة</h2>
    <p class="lead">اضغطي حتى يمتلئ المقياس بالكامل.</p>
    <div class="meter-bar"><div class="meter-fill" id="meterFill"></div></div>
    <p class="lead" id="meterText">0%</p>
    <button class="btn" id="meterBtn" type="button">ارفعيه 💗</button>
    <button class="btn next-btn" id="meterNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 13 -->
  <section class="stage" data-stage="13">
    <div class="kitty-box" data-kitty></div>
    <h2>نجوم السماء</h2>
    <p class="lead">جمعتِ خمس نجوم؟ يلا اجمعيها عشان تشوفين اللي بعدها (<span id="starCount">0</span>/5).</p>
    <div class="arena" id="starArena"></div>
    <button class="btn next-btn" id="starNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 14 -->
  <section class="stage" data-stage="14">
    <h2>سماء أمنيات 2027</h2>
    <p class="lead">قبل ما نكمل، أبيك تتمنين أمنية من قلبك لسنة 2027.</p>
    <div class="nav-row">
      <button class="btn wish-btn" type="button">⭐ 1</button>
      <button class="btn wish-btn" type="button">🌟 2</button>
      <button class="btn wish-btn" type="button">✨ 3</button>
    </div>
    <p class="lead" id="wishText"></p>
    <button class="btn next-btn" id="wishNext" disabled>أمنياتي لك بعد</button>
  </section>

  <!-- 15 -->
  <section class="stage" data-stage="15">
    <h2>مزاج لولي اليوم</h2>
    <div class="choice-list" id="moodBox">
      <button class="choice-btn" type="button">رايقة ومبسوطة</button>
      <button class="choice-btn" type="button">تعبانة ومحتاجة حضن</button>
      <button class="choice-btn" type="button">متحمسة للسنة الجديدة</button>
    </div>
    <p class="lead" id="moodMsg"></p>
    <button class="btn next-btn" id="moodNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 16 -->
  <section class="stage" data-stage="16">
    <h2>افتحي لما…</h2>
    <div class="envelopes" id="envBox">
      <div class="env" data-m="لو زعلتي: ابتسامتك أحق بالدنيا، وأنا هنا دايماً أطيّب خاطرك.">💌 لو زعلتي</div>
      <div class="env" data-m="لو اشتقتي لسوالفنا: أنا جاهزة بأي وقت نضحك وننسى الدنيا.">💌 لو اشتقتي</div>
      <div class="env" data-m="لو حسيتي إنك لحالك: مستحيل أخليك لحالك وأنا أختك وخويتك.">💌 لو لحالك</div>
      <div class="env" data-m="لو احتجتي طاقة: قدها وقدود يا لولي، وكل خير قدامك.">💌 لو تبين طاقة</div>
    </div>
    <p class="lead" id="envMsg"></p>
    <button class="btn next-btn" id="envNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 17 -->
  <section class="stage" data-stage="17">
    <h2>الصندوق الصح</h2>
    <p class="lead">اختاري الصندوق اللي فيه مفاجأة هيلو كيتي.</p>
    <div class="nav-row">
      <button class="btn box-pick" type="button">🎁 1</button>
      <button class="btn box-pick" type="button">🎀 2</button>
      <button class="btn box-pick" type="button">💝 3</button>
    </div>
    <p class="lead" id="boxMsg"></p>
    <button class="btn next-btn" id="boxNext" disabled>كمّلي يا لولي</button>
  </section>

  <!-- 18 -->
  <section class="stage" data-stage="18">
    <h2>عهد الأخوّة 2027</h2>
    <p class="lead">أوعدك أبقى سندك وأختك اللي ما تتغير مهما مرت السنوات ولا تغيرت الأيام.</p>
    <button class="btn" id="pledgeBtn" type="button">بصمة قلب 💗</button>
    <p class="lead" id="pledgeMsg"></p>
    <button class="btn next-btn" id="pledgeNext" disabled>افتحي رسالتك</button>
  </section>

  <!-- 19 -->
  <section class="stage" data-stage="19">
    <div class="kitty-box" data-kitty></div>
    <div class="bottle-box">
      <div style="font-size:34px">🫙🎀</div>
      <div>بقي شيء واحد… شيء كنت أبي أقوله لك من زمان.</div>
    </div>
    <h2>الرسالة النهائية</h2>
    <div class="letter-box" id="finalLetter"></div>
    <button class="btn btn-ghost" id="skipTypeBtn" type="button">إظهار الرسالة كاملة</button>
    <button class="btn next-btn" type="button">إلى احتفال 2027</button>
  </section>

  <!-- 20 -->
  <section class="stage" data-stage="20">
    <div class="kitty-box" data-kitty></div>
    <div class="year-big">2027</div>
    <h2>كل عام وأنتِ بخير يا لولي</h2>
    <p class="lead">كل عام وأنتِ بخير يا لولي، ويا رب كل سنواتك القادمة تكون أجمل من اللي تتمنينها.<br>أحبك يا أجمل هدية في أيامي 💗</p>
    <div class="cert">
      <div><strong>شهادة تقدير خاصة</strong></div>
      <div style="font-size:20px;font-weight:800;margin:6px 0;color:var(--pink-deep)">لولي</div>
      <div>أخت وخوية ما أحد قد وصل مكانها في حياتي • 2027</div>
    </div>
    <button class="btn" id="replayBtn" type="button">أعيدي المفاجأة من البداية</button>
  </section>
</main>

<script>
const kittySvg = document.getElementById("kittyTemplate").innerHTML;
document.querySelectorAll("[data-kitty]").forEach(el => {
  el.innerHTML = `<svg viewBox="0 0 120 120" width="96" height="96" aria-label="Hello Kitty">${kittySvg}</svg>`;
});

const TOTAL = 20;
const KEY = "loli_2027_stage";
let currentStage = Number(localStorage.getItem(KEY)) || 1;
if (currentStage < 1 || currentStage > TOTAL) currentStage = 1;

const stages = [...document.querySelectorAll(".stage")];
const progressText = document.getElementById("progressText");
const progressFill = document.getElementById("progressFill");
let typeTimer = null;

function showStage(n) {
  currentStage = n;
  localStorage.setItem(KEY, String(n));
  stages.forEach(s => s.classList.toggle("active", Number(s.dataset.stage) === n));
  progressText.textContent = `المرحلة ${n} من ${TOTAL}`;
  progressFill.style.width = `${(n / TOTAL) * 100}%`;
  clearInterval(typeTimer);
  if (n === 6) spawnCatch();
  if (n === 13) spawnStars();
  if (n === 19) startLetter();
  window.scrollTo({ top: 0, behavior: "smooth" });
}

document.querySelectorAll(".next-btn").forEach(btn => {
  btn.addEventListener("click", () => {
    if (currentStage < TOTAL) showStage(currentStage + 1);
  });
});

function resetProgress() {
  localStorage.removeItem(KEY);
  location.reload();
}
document.getElementById("resetBtn").addEventListener("click", resetProgress);
document.getElementById("replayBtn").addEventListener("click", resetProgress);

document.addEventListener("pointerdown", e => {
  const el = document.createElement("div");
  el.className = "sparkle";
  el.textContent = ["✨","💗","🎀"][Math.floor(Math.random()*3)];
  el.style.left = e.clientX + "px";
  el.style.top = e.clientY + "px";
  document.body.appendChild(el);
  setTimeout(() => el.remove(), 800);
});

document.getElementById("rainBtn").addEventListener("click", () => {
  for (let i = 0; i < 18; i++) {
    setTimeout(() => {
      const el = document.createElement("div");
      el.className = "sparkle";
      el.textContent = ["💗","🎀","🌸","✨"][i%4];
      el.style.left = (Math.random() * 90 + 5) + "vw";
      el.style.top = (Math.random() * 60 + 10) + "vh";
      document.body.appendChild(el);
      setTimeout(() => el.remove(), 800);
    }, i * 45);
  }
});

// 1
document.getElementById("stampBtn").addEventListener("click", () => {
  document.getElementById("ticketStamp").textContent = "مختومة لـ 2027 ✓";
  document.getElementById("ticketStamp").classList.add("done");
  setTimeout(() => showStage(2), 500);
});

// 2
const litSet = new Set();
document.querySelectorAll(".room-item").forEach((item, idx) => {
  item.addEventListener("click", () => {
    item.classList.add("lit");
    litSet.add(idx);
    document.getElementById("roomNote").textContent = item.dataset.note;
    if (litSet.size === 4) stages[1].querySelector(".next-btn").disabled = false;
  });
});

// 3
const memEmojis = ["🎀","💗","🌸","⭐","🎀","💗","🌸","⭐"];
let memFirst = null, memMatched = 0, memLock = false;
const memGrid = document.getElementById("memGrid");
memEmojis.sort(() => Math.random() - .5).forEach(sym => {
  const b = document.createElement("button");
  b.type = "button";
  b.className = "mem-card";
  b.textContent = "؟";
  b.addEventListener("click", () => {
    if (memLock || b.classList.contains("open") || b.classList.contains("matched")) return;
    b.textContent = sym;
    b.classList.add("open");
    if (!memFirst) { memFirst = { b, sym }; return; }
    if (memFirst.sym === sym) {
      b.classList.add("matched");
      memFirst.b.classList.add("matched");
      memMatched += 2;
      memFirst = null;
      if (memMatched === memEmojis.length) document.getElementById("memNext").disabled = false;
    } else {
      memLock = true;
      const prev = memFirst.b;
      setTimeout(() => {
        prev.textContent = "؟"; b.textContent = "؟";
        prev.classList.remove("open"); b.classList.remove("open");
        memFirst = null; memLock = false;
      }, 550);
    }
  });
  memGrid.appendChild(b);
});

// 4
const traits = ["ضحكتك","قلبك","روحك","طيبتك","سوالفك","عفويتك","وجودك","تفاصيلك"];
let popped = 0;
const balloonsBox = document.getElementById("balloonsBox");
traits.forEach(t => {
  const b = document.createElement("div");
  b.className = "balloon";
  b.textContent = "🎀";
  b.addEventListener("click", () => {
    if (b.classList.contains("popped")) return;
    b.classList.add("popped");
    b.textContent = t;
    popped++;
    if (popped === traits.length) {
      document.getElementById("balloonMsg").textContent = "شفتي؟ حتى الأشياء الصغيرة فيك لها مكان كبير عندي.";
      document.getElementById("balloonNext").disabled = false;
    }
  });
  balloonsBox.appendChild(b);
});

// 5
const scratchTexts = ["أحلى خوية","سند حقيقي","ضحكة ترد الروح","أخت ما تتعوض"];
let scratched = 0;
const scratchGrid = document.getElementById("scratchGrid");
scratchTexts.forEach(txt => {
  const card = document.createElement("div");
  card.className = "scratch-card";
  card.textContent = txt;
  const cv = document.createElement("canvas");
  cv.width = 220; cv.height = 120;
  const ctx = cv.getContext("2d");
  ctx.fillStyle = "#d9a441";
  ctx.fillRect(0,0,220,120);
  ctx.fillStyle = "#fff";
  ctx.font = "bold 18px sans-serif";
  ctx.textAlign = "center";
  ctx.fillText("امسحي هنا", 110, 66);
  let done = false, isDown = false;
  const wipe = e => {
    if (done) return;
    const r = cv.getBoundingClientRect();
    const p = e.touches ? e.touches[0] : e;
    const x = (p.clientX - r.left) * (cv.width / r.width);
    const y = (p.clientY - r.top) * (cv.height / r.height);
    ctx.globalCompositeOperation = "destination-out";
    ctx.beginPath(); ctx.arc(x, y, 24, 0, Math.PI*2); ctx.fill();
    const data = ctx.getImageData(0,0,cv.width,cv.height).data;
    let clear = 0;
    for (let i = 3; i < data.length; i += 16) if (data[i] === 0) clear++;
    if (clear > (data.length / 16) * 0.45) {
      done = true; cv.remove(); scratched++;
      if (scratched === scratchTexts.length) document.getElementById("scratchNext").disabled = false;
    }
  };
  cv.addEventListener("pointerdown", e => { isDown = true; wipe(e); });
  window.addEventListener("pointerup", () => { isDown = false; });
  cv.addEventListener("pointermove", e => { if (isDown) wipe(e); });
  cv.addEventListener("touchstart", e => { isDown = true; wipe(e); }, { passive: true });
  cv.addEventListener("touchend", () => { isDown = false; });
  cv.addEventListener("touchmove", e => { if (isDown) wipe(e); }, { passive: true });
  card.appendChild(cv);
  scratchGrid.appendChild(card);
});

// 6
let caught = 0;
function spawnCatch() {
  caught = 0;
  document.getElementById("catchCount").textContent = "0";
  const arena = document.getElementById("catchArena");
  arena.innerHTML = "";
  for (let i = 0; i < 10; i++) {
    const t = document.createElement("div");
    t.className = "target";
    t.textContent = "💗";
    t.style.left = (Math.random()*78 + 5) + "%";
    t.style.top = (Math.random()*72 + 5) + "%";
    t.addEventListener("click", () => {
      if (t.dataset.hit) return;
      t.dataset.hit = "1";
      t.textContent = "✨";
      caught++;
      document.getElementById("catchCount").textContent = Math.min(caught, 5);
      if (caught >= 5) document.getElementById("catchNext").disabled = false;
    });
    arena.appendChild(t);
  }
}

// 7
const snaps = [
  ["☕","قهوة الصباح وسوالفنا اللي ما تخلص"],
  ["😂","ضحكة ما تنمسك من قلب"],
  ["🎀","طقم وردي يليق فيك يا هيلو كيتي"],
  ["🌙","سهر آخر الليل وفضفضتنا"],
  ["🌸","وردة ما تذبل مهما طال الوقت"],
  ["✨","بداية 2027 سوا وأجمل"]
];
let snapIdx = 0;
document.getElementById("snapBtn").addEventListener("click", () => {
  if (snapIdx >= snaps.length) return;
  const [em, cap] = snaps[snapIdx++];
  document.querySelector("#polaroidBox .photo").textContent = em;
  document.getElementById("polaroidCaption").textContent = cap;
  document.getElementById("snapCount").textContent = snapIdx;
  if (snapIdx === snaps.length) document.getElementById("snapNext").disabled = false;
});

// 8
document.querySelectorAll("#quizBox .choice-btn").forEach(b => {
  b.addEventListener("click", () => {
    document.querySelectorAll("#quizBox .choice-btn").forEach(x => x.classList.remove("picked"));
    b.classList.add("picked");
    document.getElementById("quizMsg").textContent = "صح 100%، وكلها فيك يا لولي بدون استثناء.";
    document.getElementById("quizNext").disabled = false;
  });
});

// 9
const fortunes = ["سنة مليانة أخبار تفرحك","راحة بال ما تنقطع","أيام حلوة وناس صادقة","نجاحات ترفع راسك"];
document.getElementById("spinBtn").addEventListener("click", () => {
  document.getElementById("wheelResult").textContent = fortunes[Math.floor(Math.random()*fortunes.length)];
  document.getElementById("spinNext").disabled = false;
});

// 10
const targetWord = "لولي";
let pickedLetters = "";
const lettersBox = document.getElementById("lettersBox");
["ي","ل","و","ل"].forEach(ch => {
  const b = document.createElement("button");
  b.type = "button"; b.className = "letter-btn"; b.textContent = ch;
  b.addEventListener("click", () => {
    if (b.classList.contains("used")) return;
    b.classList.add("used");
    pickedLetters += ch;
    document.getElementById("wordStatus").textContent = pickedLetters;
    if (pickedLetters === targetWord) {
      document.getElementById("wordStatus").textContent = "يا سلام! لولي 🎀";
      document.getElementById("wordNext").disabled = false;
    } else if (pickedLetters.length === 4) {
      pickedLetters = "";
      document.querySelectorAll(".letter-btn").forEach(x => x.classList.remove("used"));
      document.getElementById("wordStatus").textContent = "جرّبي مرة ثانية";
    }
  });
  lettersBox.appendChild(b);
});

// 11
const jars = ["يا رب تتحقق أمانيك","الله يحفظك من كل شر","سنة خير ورزق وبركة","يا رب دايم مبسوطة"];
let jarClicks = 0;
document.getElementById("jarBtn").addEventListener("click", () => {
  jarClicks++;
  document.getElementById("jarText").textContent = jars[jarClicks % jars.length];
  if (jarClicks >= 3) document.getElementById("jarNext").disabled = false;
});

// 12
let meter = 0;
document.getElementById("meterBtn").addEventListener("click", () => {
  meter = Math.min(100, meter + 20);
  document.getElementById("meterFill").style.width = meter + "%";
  document.getElementById("meterText").textContent = meter + "%";
  if (meter === 100) document.getElementById("meterNext").disabled = false;
});

// 13
let stars = 0;
function spawnStars() {
  stars = 0;
  document.getElementById("starCount").textContent = "0";
  const arena = document.getElementById("starArena");
  arena.innerHTML = "";
  for (let i = 0; i < 9; i++) {
    const s = document.createElement("div");
    s.className = "target";
    s.textContent = "⭐";
    s.style.left = (Math.random()*78 + 5) + "%";
    s.style.top = (Math.random()*72 + 5) + "%";
    s.addEventListener("click", () => {
      if (s.dataset.hit) return;
      s.dataset.hit = "1"; s.textContent = "🌟"; stars++;
      document.getElementById("starCount").textContent = Math.min(stars, 5);
      if (stars >= 5) document.getElementById("starNext").disabled = false;
    });
    arena.appendChild(s);
  }
}

// 14
const wishes = ["يا رب تتحقق أمنيتك.","يا رب تكون سنتك مليانة فرح.","تستاهلين كل شيء جميل."];
let wishDone = 0;
document.querySelectorAll(".wish-btn").forEach((b, i) => {
  b.addEventListener("click", () => {
    document.getElementById("wishText").textContent = wishes[i];
    wishDone++;
    if (wishDone >= 1) document.getElementById("wishNext").disabled = false;
  });
});

// 15
document.querySelectorAll("#moodBox .choice-btn").forEach(b => {
  b.addEventListener("click", () => {
    document.querySelectorAll("#moodBox .choice-btn").forEach(x => x.classList.remove("picked"));
    b.classList.add("picked");
    document.getElementById("moodMsg").textContent = "مهما كان مزاجك، أنا معك وأفهمك بدون ما تتكلمين.";
    document.getElementById("moodNext").disabled = false;
  });
});

// 16
let envOpen = 0;
document.querySelectorAll(".env").forEach(e => {
  e.addEventListener("click", () => {
    if (!e.classList.contains("open")) { e.classList.add("open"); envOpen++; }
    document.getElementById("envMsg").textContent = e.dataset.m;
    if (envOpen >= 2) document.getElementById("envNext").disabled = false;
  });
});

// 17
document.querySelectorAll(".box-pick").forEach(b => {
  b.addEventListener("click", () => {
    document.getElementById("boxMsg").textContent = "هيلو كيتي تقول لك: أنتِ المفاجأة الحقيقية 🎀";
    document.getElementById("boxNext").disabled = false;
  });
});

// 18
document.getElementById("pledgeBtn").addEventListener("click", () => {
  document.getElementById("pledgeMsg").textContent = "تم ختم العهد بيننا لـ 2027 💗";
  document.getElementById("pledgeNext").disabled = false;
});

// 19
const letterContent = `يا لولي،
لو تدرين وش كثر يفرق وجودك في أيامي ما كان كفتني كل الحروف ولا كل الصفحات. أنتِ بالنسبة لي مو مجرد صديقة عادية تمر وتروح أو اسم ينذكر في المناسبات، أنتِ أختي وخويتي واللي ما أحد قد وصل مكانها في حياتي ولا راح يوصل.

أحب ضحكتك اللي تفتح النفس وترد الروح حتى في أثقل الأيام، وأحب سوالفك اللي تطير الوقت بدون ما نحس، وأحب عفويتك وتفاصيلك الصغيرة اللي حتى لو حاولت أتجاهلها ألقاها دايم تسبقني وتفرّحني.

وجودك يفرق معي في كل شيء؛ في فرحي، في تعبي، في صمتي، وفي اللحظات اللي ما أحتاج فيها أشرح نفسي لأنك تفهميني من نظرة أو كلمة.

مهما تغيرت الأيام، ومهما كبرت المشاغل، ومهما مرت السنوات، مكانتك في قلبي ثابتة ما تهزها الظروف. أتمنى لك سنة 2027 مليانة فرح من القلب، وراحة بال ما تنقطع، ونجاحات ترفع راسك، وتحقيق لكل شيء تمنيتيه، وأنا دايم جنبك وسندك زي أختك.

ممتنة لوجودك في حياتي، وممتنة لكل لحظة جمعتنا، يا أجمل أخت وخوية في الدنيا.`;

function startLetter() {
  const box = document.getElementById("finalLetter");
  box.textContent = "";
  let i = 0;
  typeTimer = setInterval(() => {
    box.textContent += letterContent[i++];
    if (i >= letterContent.length) clearInterval(typeTimer);
  }, 18);
}
document.getElementById("skipTypeBtn").addEventListener("click", () => {
  clearInterval(typeTimer);
  document.getElementById("finalLetter").textContent = letterContent;
});

// Fireworks
const canvas = document.getElementById("fireworks");
const ctx = canvas.getContext("2d");
let particles = [];
function resizeCanvas() { canvas.width = innerWidth; canvas.height = innerHeight; }
resizeCanvas(); addEventListener("resize", resizeCanvas);
function burst() {
  const x = Math.random() * canvas.width;
  const y = Math.random() * canvas.height * 0.55;
  const colors = ["#ff7aa8","#ffd4e5","#d9a441","#ffffff"];
  for (let i = 0; i < 24; i++) {
    const a = (Math.PI * 2 * i) / 24;
    const sp = 1.5 + Math.random() * 3.5;
    particles.push({ x, y, vx: Math.cos(a)*sp, vy: Math.sin(a)*sp, life: 55, color: colors[i%colors.length] });
  }
}
setInterval(() => { if (currentStage === 20) burst(); }, 850);
(function loop() {
  ctx.clearRect(0,0,canvas.width,canvas.height);
  particles = particles.filter(p => p.life > 0);
  for (const p of particles) {
    p.x += p.vx; p.y += p.vy; p.vy += 0.04; p.life--;
    ctx.globalAlpha = Math.max(0, p.life / 55);
    ctx.fillStyle = p.color;
    ctx.beginPath(); ctx.arc(p.x, p.y, 3, 0, Math.PI*2); ctx.fill();
  }
  requestAnimationFrame(loop);
})();

showStage(currentStage);
</script>
</body>
</html>
