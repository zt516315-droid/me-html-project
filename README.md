<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>أنماط التصميم البرمجي — العرض التفاعلي والمحاكي الأكاديمي</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <style>
    :root {
      --bg-navy: #0b1120;
      --card-slate: #111827;
      --border-slate: #1e293b;
      --accent-cyan: #14b8a6;
      --accent-gold: #f59e0b;
    }
    body {
      font-family: 'IBM Plex Sans Arabic', 'Cairo', sans-serif;
      background-color: var(--bg-navy);
      color: #f8fafc;
      overflow-x: hidden;
    }
    h1, h2, h3, .font-heading {
      font-family: 'Cairo', sans-serif;
    }
    .en-term {
      font-family: 'JetBrains Mono', monospace;
      direction: ltr;
      display: inline-block;
      unicode-bidi: isolate;
    }
    .code-block {
      font-family: 'JetBrains Mono', monospace;
      direction: ltr;
      text-align: left;
      unicode-bidi: isolate;
    }
    /* Custom scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0f172a;
    }
    ::-webkit-scrollbar-thumb {
      background: #334155;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #14b8a6;
    }
    @keyframes pulseGlow {
      0%, 100% { box-shadow: 0 0 0 0 rgba(20, 184, 166, 0.45); }
      50% { box-shadow: 0 0 0 10px rgba(20, 184, 166, 0); }
    }
    @keyframes bugShake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-4px); }
      40% { transform: translateX(4px); }
      60% { transform: translateX(-3px); }
      80% { transform: translateX(3px); }
    }
    .pulse-active {
      animation: pulseGlow 1.6s infinite;
    }
    .bug-shake {
      animation: bugShake 0.45s ease-in-out;
    }
    .slide-fade {
      animation: fadeInSlide 0.3s ease-out;
    }
    @keyframes fadeInSlide {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-teal-500/30 selection:text-teal-200">

  <!-- Top Navigation & Academic Control Bar -->
  <header class="sticky top-0 z-40 bg-slate-950/90 backdrop-blur-md border-b border-slate-800 px-4 py-3">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
      <!-- Brand / Course Title -->
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-teal-500/15 border border-teal-500/40 flex items-center justify-center text-teal-400">
          <i class="fa-solid fa-layer-group text-lg"></i>
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-bold text-slate-100 leading-tight">أنماط التصميم البرمجي</h1>
          <p class="text-xs text-slate-400"><span class="en-term text-teal-400">Software Design Patterns</span> • محاضرة جامعية ومختبر تفاعلي</p>
        </div>
      </div>

      <!-- Mode Switcher Tabs -->
      <nav class="flex flex-wrap items-center gap-1.5 bg-slate-900 p-1.5 rounded-xl border border-slate-800" aria-label="أوضاع العرض">
        <button onclick="switchMode('slides')" id="tab-slides" class="mode-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-2 bg-teal-600 text-white">
          <i class="fa-solid fa-person-chalkboard"></i>
          <span>الشرائح (12)</span>
        </button>
        <button onclick="switchMode('lab-strategy')" id="tab-lab-strategy" class="mode-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-2 text-slate-300 hover:bg-slate-800">
          <i class="fa-solid fa-diagram-project text-teal-400"></i>
          <span>مختبر <span class="en-term">Strategy</span></span>
        </button>
        <button onclick="switchMode('lab-coupling')" id="tab-lab-coupling" class="mode-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-2 text-slate-300 hover:bg-slate-800">
          <i class="fa-solid fa-link-slash text-amber-400"></i>
          <span>محاكي الاقتران</span>
        </button>
        <button onclick="switchMode('lab-explorer')" id="tab-lab-explorer" class="mode-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-2 text-slate-300 hover:bg-slate-800">
          <i class="fa-solid fa-compass-drafting text-sky-400"></i>
          <span>مستكشف الأنماط والاختبار</span>
        </button>
      </nav>

      <!-- 15-Minute Academic Lecture Timer & Speaker Notes Toggle -->
      <div class="flex items-center gap-2">
        <div class="flex items-center gap-2 bg-slate-900 border border-slate-800 rounded-xl px-3 py-1.5">
          <i class="fa-regular fa-clock text-amber-400 text-sm"></i>
          <span id="timer-display" class="en-term text-sm font-semibold text-slate-200">15:00</span>
          <button onclick="toggleTimer()" id="timer-btn" class="text-xs px-2 py-1 rounded bg-slate-800 hover:bg-teal-600 text-slate-200 transition" title="تشغيل/إيقاف مؤقت المحاضرة">
            <i class="fa-solid fa-play"></i>
          </button>
          <button onclick="resetTimer()" class="text-xs px-2 py-1 rounded bg-slate-800 hover:bg-slate-700 text-slate-400 transition" title="إعادة ضبط 15 دقيقة">
            <i class="fa-solid fa-rotate-right"></i>
          </button>
        </div>

        <button onclick="toggleSpeakerNotes()" id="notes-toggle-btn" class="px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-amber-500/15 text-amber-300 border border-amber-500/30 hover:bg-amber-500/25 transition flex items-center gap-1.5">
          <i class="fa-solid fa-note-sticky"></i>
          <span class="hidden md:inline">ملاحظات المحاضر</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Workspace -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 py-6 flex flex-col gap-6">

    <!-- ===================================================================== -->
    <!-- MODE 1: INTERACTIVE SLIDE PRESENTATION (12 ACADEMIC SLIDES)            -->
    <!-- ===================================================================== -->
    <section id="view-slides" class="flex flex-col gap-4">
      <!-- Progress Bar & Slide Quick Selector -->
      <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-3 flex flex-col gap-2">
        <div class="flex items-center justify-between text-xs text-slate-400 px-1">
          <span id="slide-part-label" class="text-teal-400 font-semibold">الجزء الأول: المقدمة والأسس النظريّة</span>
          <span id="slide-counter" class="font-semibold text-slate-200">الشريحة 1 من 12</span>
        </div>
        <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden">
          <div id="slide-progress-bar" class="h-full bg-gradient-to-l from-teal-400 to-amber-400 transition-all duration-300" style="width: 8.33%;"></div>
        </div>
        <!-- Slide Pills -->
        <div id="slide-pills" class="flex items-center gap-1.5 overflow-x-auto pt-1 pb-0.5"></div>
      </div>

      <!-- Main Slide Canvas + Optional Speaker Notes Drawer -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
        <!-- Slide Display Stage -->
        <div id="slide-stage-wrapper" class="lg:col-span-12 bg-slate-900 border border-slate-800 rounded-2xl shadow-2xl overflow-hidden flex flex-col justify-between min-h-[520px] sm:min-h-[560px]">
          <div id="slide-content" class="p-6 sm:p-10 flex-1 flex flex-col justify-center slide-fade"></div>

          <!-- Slide Bottom Navigation Controls -->
          <div class="bg-slate-950/80 border-t border-slate-800 px-6 py-3 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-2">
              <button onclick="prevSlide()" id="btn-prev-slide" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 disabled:opacity-40 text-sm font-semibold text-slate-200 transition flex items-center gap-2">
                <i class="fa-solid fa-arrow-right"></i>
                <span>السابقة</span>
              </button>
              <button onclick="nextSlide()" id="btn-next-slide" class="px-4 py-2 rounded-xl bg-teal-600 hover:bg-teal-500 disabled:opacity-40 text-sm font-semibold text-white transition flex items-center gap-2">
                <span>التالية</span>
                <i class="fa-solid fa-arrow-left"></i>
              </button>
            </div>

            <div class="flex items-center gap-3 text-xs text-slate-400">
              <span id="slide-est-time" class="bg-slate-900 border border-slate-800 px-3 py-1.5 rounded-lg text-amber-300 font-semibold">
                <i class="fa-solid fa-stopwatch ml-1"></i> الزمن المقدر: 1:00 دقيقة
              </span>
              <span class="hidden sm:inline">استخدم الأسهم <kbd class="px-1.5 py-0.5 bg-slate-800 rounded text-slate-300">←</kbd> <kbd class="px-1.5 py-0.5 bg-slate-800 rounded text-slate-300">→</kbd> للتنقل</span>
            </div>
          </div>
        </div>

        <!-- Speaker Notes Panel (Toggleable) -->
        <aside id="speaker-notes-panel" class="hidden lg:col-span-4 bg-slate-900 border border-amber-500/30 rounded-2xl p-6 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between border-b border-slate-800 pb-3 mb-4">
              <h3 class="text-base font-bold text-amber-400 flex items-center gap-2">
                <i class="fa-solid fa-microphone-lines"></i>
                <span>نص الإلقاء وملاحظات المحاضر</span>
              </h3>
              <button onclick="toggleSpeakerNotes()" class="text-slate-400 hover:text-white text-sm">
                <i class="fa-solid fa-xmark"></i>
              </button>
            </div>
            <div id="speaker-notes-text" class="text-sm sm:text-base text-slate-200 leading-relaxed space-y-3"></div>
          </div>
          <div class="mt-6 pt-3 border-t border-slate-800 text-xs text-slate-400 flex items-center justify-between">
            <span>الانتقال المنطقي للشريحة التالية:</span>
            <span id="speaker-transition-hint" class="text-teal-400 font-semibold"></span>
          </div>
        </aside>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- MODE 2: INTERACTIVE STRATEGY PATTERN LAB (مختبر نمط الاستراتيجية)    -->
    <!-- ===================================================================== -->
    <section id="view-lab-strategy" class="hidden flex-col gap-6 slide-fade">
      <div class="bg-slate-900 border border-slate-800 rounded-2xl p-6">
        <div class="flex flex-wrap items-center justify-between gap-4 border-b border-slate-800 pb-4 mb-6">
          <div>
            <span class="text-xs font-bold text-teal-400 uppercase tracking-wider">مختبر المحاكاة التفاعلية • <span class="en-term">Interactive Strategy Lab</span></span>
            <h2 class="text-2xl font-extrabold text-white mt-1">مقارنة البنية الصلبة (<span class="en-term text-amber-400">If/Else</span>) مقابل نمط الاستراتيجية (<span class="en-term text-teal-400">Strategy Pattern</span>)</h2>
          </div>

          <!-- Architecture Mode Toggle -->
          <div class="flex items-center bg-slate-950 p-1.5 rounded-xl border border-slate-800">
            <button onclick="setStrategyArch('before')" id="btn-arch-before" class="px-4 py-2 rounded-lg text-sm font-bold transition text-slate-400 hover:text-white">
              قبل النمط (<span class="en-term">Tight Coupling</span>)
            </button>
            <button onclick="setStrategyArch('after')" id="btn-arch-after" class="px-4 py-2 rounded-lg text-sm font-bold transition bg-teal-600 text-white">
              بعد النمط (<span class="en-term">Strategy Pattern</span>)
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Left Controls: Order & Strategy Selection -->
          <div class="lg:col-span-4 bg-slate-950/70 border border-slate-800 rounded-xl p-5 flex flex-col gap-4">
            <h3 class="text-base font-bold text-slate-100 flex items-center gap-2">
              <i class="fa-solid fa-sliders text-teal-400"></i>
              <span>إعدادات عملية الدفع والتسعير</span>
            </h3>

            <div>
              <label class="block text-xs text-slate-400 mb-1.5">المبلغ الأساسي للطلب (بالدولار <span class="en-term">USD</span>):</label>
              <input type="number" id="strategy-amount" value="250" min="10" max="10000" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-4 py-2.5 text-slate-100 en-term focus:outline-none focus:border-teal-500" />
            </div>

            <div>
              <label class="block text-xs text-slate-400 mb-1.5">اختر الخوارزمية / وسيلة الدفع (<span class="en-term">ConcreteStrategy</span>):</label>
              <div class="grid grid-cols-1 gap-2" id="strategy-options">
                <button onclick="selectStrategy('credit')" id="strat-opt-credit" class="strat-opt-btn flex items-center justify-between p-3 rounded-xl border border-teal-500 bg-teal-500/15 text-right transition">
                  <div>
                    <p class="text-sm font-bold text-white">البطاقة الائتمانية (<span class="en-term text-xs text-teal-300">CreditCardStrategy</span>)</p>
                    <p class="text-xs text-slate-400">رسوم معالجة 2.5% + توثيق فوري</p>
                  </div>
                  <i class="fa-regular fa-credit-card text-teal-400 text-lg"></i>
                </button>

                <button onclick="selectStrategy('paypal')" id="strat-opt-paypal" class="strat-opt-btn flex items-center justify-between p-3 rounded-xl border border-slate-800 bg-slate-900 hover:border-slate-700 text-right transition">
                  <div>
                    <p class="text-sm font-bold text-white">محفظة باي بال (<span class="en-term text-xs text-sky-300">PayPalStrategy</span>)</p>
                    <p class="text-xs text-slate-400">رسوم ثابتة $1.50 + 1.8%</p>
                  </div>
                  <i class="fa-brands fa-paypal text-sky-400 text-lg"></i>
                </button>

                <button onclick="selectStrategy('crypto')" id="strat-opt-crypto" class="strat-opt-btn flex items-center justify-between p-3 rounded-xl border border-slate-800 bg-slate-900 hover:border-slate-700 text-right transition">
                  <div>
                    <p class="text-sm font-bold text-white">العملات الرقمية (<span class="en-term text-xs text-amber-300">CryptoStrategy</span>)</p>
                    <p class="text-xs text-slate-400">رسوم شبكة ثابتة $0.80 بدون نسبة مئوية</p>
                  </div>
                  <i class="fa-brands fa-bitcoin text-amber-400 text-lg"></i>
                </button>

                <button onclick="selectStrategy('express')" id="strat-opt-express" class="strat-opt-btn flex items-center justify-between p-3 rounded-xl border border-slate-800 bg-slate-900 hover:border-slate-700 text-right transition">
                  <div>
                    <p class="text-sm font-bold text-white">الدفع عند الاستلام السريع (<span class="en-term text-xs text-emerald-300">ExpressCODStrategy</span>)</p>
                    <p class="text-xs text-slate-400">ميزة مضافة حديثاً (+5$ رسوم تحصيل)</p>
                  </div>
                  <i class="fa-solid fa-truck-fast text-emerald-400 text-lg"></i>
                </button>
              </div>
            </div>

            <button onclick="runStrategySimulation()" class="w-full py-3 rounded-xl bg-teal-600 hover:bg-teal-500 text-white font-bold text-sm shadow-lg transition flex items-center justify-center gap-2">
              <i class="fa-solid fa-play"></i>
              <span>تنفيذ المحاكاة وتتبع تدفق الرسائل</span>
            </button>

            <!-- Execution Output Log -->
            <div id="strategy-sim-log" class="bg-slate-900 border border-slate-800 rounded-xl p-3.5 text-xs space-y-1.5 text-slate-300">
              <p class="text-teal-400 font-bold"><i class="fa-solid fa-terminal ml-1"></i> سجل التنفيذ المعماري:</p>
              <p id="sim-log-text">اضغط على "تنفيذ المحاكاة" لمشاهدة تفويض المهام بين الكائنات.</p>
            </div>
          </div>

          <!-- Right Area: Animated UML & Code Comparison -->
          <div class="lg:col-span-8 flex flex-col gap-5">
            <!-- Animated UML Diagram Box -->
            <div class="bg-slate-950/70 border border-slate-800 rounded-xl p-5">
              <div class="flex items-center justify-between mb-4">
                <h3 class="text-sm font-bold text-slate-200">
                  <i class="fa-solid fa-sitemap text-amber-400 ml-1.5"></i>
                  المخطط التفاعلي للعلاقات (<span class="en-term text-xs text-teal-400">Live UML Execution Trace</span>)
                </h3>
                <span id="arch-ocp-badge" class="text-xs px-3 py-1 rounded-full bg-teal-500/15 text-teal-300 border border-teal-500/30 font-semibold">
                  ممتثل لمبدأ OCP: صنف Context مغلق أمام التعديل
                </span>
              </div>

              <!-- Dynamic UML Visual -->
              <div id="uml-interactive-canvas" class="min-h-[250px] flex flex-col justify-center items-center p-4 bg-slate-900/60 rounded-xl border border-slate-800/80"></div>
            </div>

            <!-- Conceptual Code Comparison (Java/C++ vs Python) -->
            <div class="bg-slate-950/70 border border-slate-800 rounded-xl p-5">
              <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                <h3 class="text-sm font-bold text-slate-200">
                  <i class="fa-solid fa-code text-teal-400 ml-1.5"></i>
                  التحليل المفاهيمي للشيفرة عبر اللغات (<span class="en-term text-xs">Language Independence</span>)
                </h3>
                <div class="flex gap-1.5 bg-slate-900 p-1 rounded-lg border border-slate-800">
                  <button onclick="setCodeLang('java')" id="code-lang-java" class="px-3 py-1 rounded text-xs font-semibold bg-teal-600 text-white en-term">Java / C++</button>
                  <button onclick="setCodeLang('python')" id="code-lang-python" class="px-3 py-1 rounded text-xs font-semibold text-slate-400 hover:text-white en-term">Python</button>
                </div>
              </div>
              <pre id="strategy-code-viewer" class="code-block bg-slate-900 border border-slate-800 rounded-xl p-4 text-xs sm:text-sm text-slate-200 overflow-x-auto leading-relaxed"></pre>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- MODE 3: INTERACTIVE COUPLING VISUALIZER (محاكي الاقتران المرن والصلب) -->
    <!-- ===================================================================== -->
    <section id="view-lab-coupling" class="hidden flex-col gap-6 slide-fade">
      <div class="bg-slate-900 border border-slate-800 rounded-2xl p-6">
        <div class="flex flex-wrap items-center justify-between gap-4 border-b border-slate-800 pb-4 mb-6">
          <div>
            <span class="text-xs font-bold text-amber-400">مختبر هندسة الاعتماديات • <span class="en-term">Dependency & Coupling Simulator</span></span>
            <h2 class="text-2xl font-extrabold text-white mt-1">محاكي انتشار التعديل والأخطاء (<span class="en-term text-teal-400">Ripple Effect Simulation</span>)</h2>
          </div>

          <div class="flex items-center gap-2">
            <button onclick="triggerChangePropagation()" class="px-4 py-2.5 rounded-xl bg-amber-600 hover:bg-amber-500 text-white font-bold text-sm transition flex items-center gap-2 shadow-lg">
              <i class="fa-solid fa-bolt"></i>
              <span>محاكاة تعديل جذري في وحدة الدفع</span>
            </button>
            <button onclick="resetCouplingSim()" class="px-3 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 text-sm font-semibold transition">
              إعادة ضبط
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <!-- System 1: Tightly Coupled -->
          <div class="bg-slate-950/80 border border-amber-500/30 rounded-2xl p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-amber-400">1. بنية متشابكة (<span class="en-term text-sm">Tightly Coupled</span>)</h3>
                <span id="tight-status-badge" class="text-xs px-2.5 py-1 rounded-full bg-slate-800 text-slate-300">الحالة: مستقر مبدئياً</span>
              </div>
              <p class="text-sm text-slate-400 mb-6">
                يعتمد <span class="en-term text-slate-200">OrderService</span> و<span class="en-term text-slate-200">InvoiceGenerator</span> مباشرة على الصنف المحسوس <span class="en-term text-amber-300">LegacyBankAPI</span>.
              </p>

              <!-- Visual Nodes -->
              <div class="flex flex-col items-center gap-5 my-4">
                <div id="tight-source" class="w-64 p-3.5 rounded-xl bg-slate-900 border-2 border-amber-500/60 text-center transition-all">
                  <p class="en-term font-bold text-amber-300 text-sm">LegacyBankAPI (Concrete)</p>
                  <p class="text-xs text-slate-400 mt-1">تغيير توقيع الدالة <span class="en-term">process()</span></p>
                </div>

                <div class="flex items-center gap-16 text-amber-500 text-lg">
                  <i class="fa-solid fa-arrow-down"></i>
                  <i class="fa-solid fa-arrow-down"></i>
                </div>

                <div class="grid grid-cols-2 gap-4 w-full">
                  <div id="tight-dep-1" class="p-3.5 rounded-xl bg-slate-900 border border-slate-700 text-center transition-all">
                    <p class="en-term font-bold text-slate-200 text-sm">OrderService</p>
                    <p class="text-xs text-slate-400 mt-1" id="tight-dep-1-msg">مرتبط مباشرة بالتنفيذ</p>
                  </div>
                  <div id="tight-dep-2" class="p-3.5 rounded-xl bg-slate-900 border border-slate-700 text-center transition-all">
                    <p class="en-term font-bold text-slate-200 text-sm">InvoiceGenerator</p>
                    <p class="text-xs text-slate-400 mt-1" id="tight-dep-2-msg">مرتبط مباشرة بالتنفيذ</p>
                  </div>
                </div>
              </div>
            </div>

            <div id="tight-summary" class="mt-4 p-3.5 rounded-xl bg-slate-900 border border-slate-800 text-xs text-slate-300 leading-relaxed">
              انقر على زر "محاكاة تعديل جذري" لقياس تأثير التغيير على بقية وحدات النظام.
            </div>
          </div>

          <!-- System 2: Loosely Coupled via Interface / Adapter -->
          <div class="bg-slate-950/80 border border-teal-500/30 rounded-2xl p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-teal-400">2. بنية مفصولة بالتجريد (<span class="en-term text-sm">Decoupled Abstraction</span>)</h3>
                <span id="loose-status-badge" class="text-xs px-2.5 py-1 rounded-full bg-slate-800 text-slate-300">الحالة: مستقر ومعزول</span>
              </div>
              <p class="text-sm text-slate-400 mb-6">
                تتعامل الخدمات مع الواجهة <span class="en-term text-teal-300">«interface» PaymentGateway</span> بينما يتم عزل التغيير داخل <span class="en-term text-slate-200">BankAdapter</span>.
              </p>

              <!-- Visual Nodes -->
              <div class="flex flex-col items-center gap-3 my-2">
                <div id="loose-source" class="w-64 p-3 rounded-xl bg-slate-900 border-2 border-slate-700 text-center transition-all">
                  <p class="en-term font-bold text-slate-200 text-sm">NewBankAPI / Adapter</p>
                  <p class="text-xs text-slate-400 mt-0.5">يستوعب التغيير داخلياً</p>
                </div>

                <i class="fa-solid fa-arrow-down text-teal-500"></i>

                <div id="loose-interface" class="w-72 p-3 rounded-xl bg-teal-950/50 border-2 border-teal-500 text-center transition-all">
                  <p class="en-term font-bold text-teal-300 text-sm">«interface» PaymentGateway</p>
                  <p class="text-xs text-teal-200/80 mt-0.5">عقد برمجي ثابت (<span class="en-term">Stable Contract</span>)</p>
                </div>

                <div class="flex items-center gap-16 text-teal-500">
                  <i class="fa-solid fa-arrow-down"></i>
                  <i class="fa-solid fa-arrow-down"></i>
                </div>

                <div class="grid grid-cols-2 gap-4 w-full">
                  <div id="loose-dep-1" class="p-3 rounded-xl bg-slate-900 border border-slate-700 text-center transition-all">
                    <p class="en-term font-bold text-slate-200 text-sm">OrderService</p>
                    <p class="text-xs text-slate-400 mt-0.5" id="loose-dep-1-msg">معزول عن التفاصيل</p>
                  </div>
                  <div id="loose-dep-2" class="p-3 rounded-xl bg-slate-900 border border-slate-700 text-center transition-all">
                    <p class="en-term font-bold text-slate-200 text-sm">InvoiceGenerator</p>
                    <p class="text-xs text-slate-400 mt-0.5" id="loose-dep-2-msg">معزول عن التفاصيل</p>
                  </div>
                </div>
              </div>
            </div>

            <div id="loose-summary" class="mt-4 p-3.5 rounded-xl bg-slate-900 border border-slate-800 text-xs text-slate-300 leading-relaxed">
              تعمل الواجهة كحاجز حماية يمنع انتشار التعديلات (<span class="en-term">Blast Radius Containment</span>).
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- MODE 4: PATTERN EXPLORER & ARCHITECTURAL QUIZ (مستكشف الأنماط والاختبار) -->
    <!-- ===================================================================== -->
    <section id="view-lab-explorer" class="hidden flex-col gap-6 slide-fade">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- Left 7 Cols: Interactive GoF Pattern Catalog -->
        <div class="lg:col-span-7 bg-slate-900 border border-slate-800 rounded-2xl p-6 flex flex-col gap-4">
          <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-800 pb-4">
            <div>
              <h2 class="text-xl font-extrabold text-white">مستكشف أنماط <span class="en-term text-teal-400">GoF</span> التفاعلي</h2>
              <p class="text-xs text-slate-400 mt-0.5">صفِّ الأنماط حسب التصنيف واستعرض البنية والقيود لكل نمط</p>
            </div>
            <div class="flex flex-wrap gap-1.5" id="catalog-filters">
              <button onclick="filterCatalog('all')" class="cat-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-teal-600 text-white" data-cat="all">الكل (8)</button>
              <button onclick="filterCatalog('Creational')" class="cat-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-800 text-slate-300 hover:bg-slate-700" data-cat="Creational">إنشائية</button>
              <button onclick="filterCatalog('Structural')" class="cat-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-800 text-slate-300 hover:bg-slate-700" data-cat="Structural">هيكلية</button>
              <button onclick="filterCatalog('Behavioral')" class="cat-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-800 text-slate-300 hover:bg-slate-700" data-cat="Behavioral">سلوكية</button>
            </div>
          </div>

          <div id="catalog-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
        </div>

        <!-- Right 5 Cols: Critical Thinking Architectural Quiz -->
        <div class="lg:col-span-5 bg-slate-900 border border-amber-500/30 rounded-2xl p-6 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between border-b border-slate-800 pb-3 mb-4">
              <span class="text-xs font-bold text-amber-400"><i class="fa-solid fa-graduation-cap ml-1"></i> تمرين التفكير التصميمي النقدي</span>
              <span id="quiz-progress" class="text-xs text-slate-400">السؤال 1 من 4</span>
            </div>

            <h3 id="quiz-scenario-title" class="text-lg font-bold text-white mb-2"></h3>
            <p id="quiz-scenario-desc" class="text-sm text-slate-300 leading-relaxed bg-slate-950/80 p-4 rounded-xl border border-slate-800 mb-4"></p>

            <div id="quiz-options" class="space-y-2.5"></div>

            <div id="quiz-feedback" class="hidden mt-4 p-4 rounded-xl text-sm leading-relaxed"></div>
          </div>

          <div class="mt-6 pt-3 border-t border-slate-800 flex items-center justify-between">
            <span id="quiz-score-badge" class="text-xs font-semibold text-teal-400">النتيجة: 0 / 4</span>
            <button onclick="nextQuizQuestion()" id="quiz-next-btn" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-teal-600 text-white text-xs font-bold transition">
              السؤال التالي <i class="fa-solid fa-arrow-left mr-1"></i>
            </button>
          </div>
        </div>
      </div>
    </section>

  </main>

  <script>
    // =========================================================================
    // 1. COMPLETE 12-SLIDE ACADEMIC CURRICULUM DATA (Arabic + English Terms)
    // =========================================================================
    const slidesData = [
      {
        id: 1,
        part: "الجزء الأول: المقدمة والأسس النظريّة",
        title: "أنماط التصميم البرمجي — Software Design Patterns",
        estTime: "1:00 دقيقة",
        transitionHint: "لماذا تتدهور الأنظمة البرمجية بدون تصميم؟",
        speakerNotes: `
          <p><strong>الافتتاحية:</strong> ابدأ بطرح التساؤل المحوري على الطلاب: "عندما نطور نظاماً برمجياً كبيراً، كم مرة نجد أنفسنا نعيد ابتكار حلول لمشكلات سبق أن واجهها آلاف المهندسين قبلنا؟"</p>
          <p><strong>أهمية التصميم:</strong> وضّح أن كتابة شيفرة تعمل حالياً ليست المعيار الوحيد للنجاح الهندسي؛ بل قدرة البنية البرمجية على التكيف مع المتطلبات المستقبلية دون انهيار.</p>
          <p><strong>الهدف:</strong> في هذه المحاضرة (15 دقيقة) سنستكشف الأساس النظري لأنماط التصميم، تصنيفاتها، تطبيقاتها، وحدود استخدامها بنظرة نقدية.</p>
        `,
        render: () => `
          <div class="flex flex-col justify-center h-full py-4">
            <span class="inline-flex items-center gap-2 text-teal-400 font-bold text-sm sm:text-base mb-3">
              <i class="fa-solid fa-graduation-cap"></i>
              محاضرة أكاديمية في هندسة البرمجيات والتصميم كائني التوجه
            </span>
            <h1 class="text-4xl sm:text-6xl font-extrabold text-white leading-tight mb-2">
              أنماط التصميم البرمجي
            </h1>
            <p class="text-2xl sm:text-3xl font-bold text-amber-400 mb-6">
              <span class="en-term">Software Design Patterns</span>
            </p>
            <div class="w-24 h-1.5 bg-gradient-to-l from-teal-400 to-amber-400 rounded-full mb-6"></div>
            <p class="text-lg sm:text-xl text-slate-300 max-w-3xl leading-relaxed mb-8">
              كيف نعالج المشكلات التصميمية المتكررة في هندسة البرمجيات بأسلوب منهجي قابل لإعادة الاستخدام دون إغراق النظام بالتعقيد؟
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 max-w-4xl">
              <div class="bg-slate-950/70 border border-slate-800 rounded-xl p-4">
                <p class="text-xs text-teal-400 font-bold mb-1">المستوى الأكاديمي</p>
                <p class="text-sm text-slate-200 font-semibold">المرحلة الجامعية (<span class="en-term text-xs">Undergraduate</span>)</p>
              </div>
              <div class="bg-slate-950/70 border border-slate-800 rounded-xl p-4">
                <p class="text-xs text-amber-400 font-bold mb-1">المرجعية العلمية</p>
                <p class="text-sm text-slate-200 font-semibold">عصابة الأربعة (<span class="en-term text-xs">GoF, 1994</span>)</p>
              </div>
              <div class="bg-slate-950/70 border border-slate-800 rounded-xl p-4">
                <p class="text-xs text-sky-400 font-bold mb-1">التجربة التفاعلية</p>
                <p class="text-sm text-slate-200 font-semibold">12 شريحة + 3 مختبرات محاكاة</p>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 2,
        part: "الجزء الأول: المقدمة والأسس النظريّة",
        title: "مشكلات التصميم البرمجي الشائعة",
        estTime: "1:15 دقيقة",
        transitionHint: "كيف ظهر مفهوم الأنماط لمعالجة هذه المشكلات؟",
        speakerNotes: `
          <p><strong>تشخيص المشكلة:</strong> قبل الحديث عن الحلول، يجب تشخيص أعراض التصميم السيء: الاقتران الوثيق، صعوبة التوسع، تكرار الكود، وخلط المسؤوليات.</p>
          <p><strong>شرح المقارنة البصرية:</strong> انظروا إلى الرسم التوضيحي على اليسار: في البنية المتشابكة، أي تعديل في الصنف A ينتقل كعدوى إلى B وC. أما في البنية المفصولة بالتجريد، فتعتمد الأصناف على واجهة مستقرة تعزل التغييرات.</p>
          <p><strong>توجيه للمختبر:</strong> يمكن للطلاب تجربة ذلك عملياً في تبويب "محاكي الاقتران" أعلى الشاشة.</p>
        `,
        render: () => `
          <div>
            <p class="text-xs font-bold text-teal-400 mb-1">دوافع الحاجة إلى أنماط التصميم</p>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-white mb-6">مؤشرات تدهور البنية البرمجية</h2>
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
              <div class="lg:col-span-6 space-y-3">
                <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-4">
                  <h3 class="text-base font-bold text-white mb-1">1. الاقتران الوثيق (<span class="en-term text-xs text-amber-400">Tight Coupling</span>)</h3>
                  <p class="text-sm text-slate-300">اعتماد مفرط بين الأصناف يجعل تعديل وحدة واحدة يهدد بكسر وحدات أخرى.</p>
                </div>
                <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-4">
                  <h3 class="text-base font-bold text-white mb-1">2. صعوبة التوسع (<span class="en-term text-xs text-amber-400">Rigid Extensibility</span>)</h3>
                  <p class="text-sm text-slate-300">إضافة ميزة جديدة تتطلب فتح وتعديل الشيفرة القائمة باستمرار.</p>
                </div>
                <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-4">
                  <h3 class="text-base font-bold text-white mb-1">3. تكرار الشيفرة (<span class="en-term text-xs text-amber-400">Code Duplication</span>)</h3>
                  <p class="text-sm text-slate-300">نسخ المنطق البرمجي في مواضع متعددة يضاعف جهد الصيانة واكتشاف الأخطاء.</p>
                </div>
                <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-4">
                  <h3 class="text-base font-bold text-white mb-1">4. خلط المسؤوليات (<span class="en-term text-xs text-amber-400">Mixed Responsibilities</span>)</h3>
                  <p class="text-sm text-slate-300">تكديس منطق الأعمال وواجهة المستخدم والبيانات داخل صنف واحد متضخم.</p>
                </div>
              </div>

              <!-- Visual Architecture Comparison -->
              <div class="lg:col-span-6 bg-slate-950/90 border border-slate-800 rounded-2xl p-5 flex flex-col gap-5">
                <div>
                  <p class="text-sm font-bold text-amber-400 mb-3 flex items-center gap-2">
                    <i class="fa-solid fa-triangle-exclamation"></i>
                    بنية متشابكة (<span class="en-term text-xs">Tightly Coupled Architecture</span>)
                  </p>
                  <div class="flex items-center justify-between gap-2">
                    <div class="flex-1 bg-amber-500/15 border border-amber-500/40 text-amber-200 py-3 px-2 rounded-xl text-center en-term text-xs sm:text-sm font-bold">Class A</div>
                    <i class="fa-solid fa-arrows-left-right text-amber-400"></i>
                    <div class="flex-1 bg-amber-500/15 border border-amber-500/40 text-amber-200 py-3 px-2 rounded-xl text-center en-term text-xs sm:text-sm font-bold">Class B</div>
                    <i class="fa-solid fa-arrows-left-right text-amber-400"></i>
                    <div class="flex-1 bg-amber-500/15 border border-amber-500/40 text-amber-200 py-3 px-2 rounded-xl text-center en-term text-xs sm:text-sm font-bold">Class C</div>
                  </div>
                </div>

                <div class="border-t border-slate-800"></div>

                <div>
                  <p class="text-sm font-bold text-teal-400 mb-3 flex items-center gap-2">
                    <i class="fa-solid fa-shield-halved"></i>
                    بنية مفصولة بالتجريد (<span class="en-term text-xs">Decoupled via Abstraction</span>)
                  </p>
                  <div class="flex flex-col items-center gap-2.5">
                    <div class="bg-teal-500/20 border-2 border-teal-400 text-teal-200 px-6 py-2.5 rounded-xl en-term text-xs sm:text-sm font-bold">
                      «interface» Abstraction
                    </div>
                    <div class="flex justify-around w-3/4 text-teal-400 text-sm">
                      <i class="fa-solid fa-arrow-up"></i>
                      <i class="fa-solid fa-arrow-up"></i>
                      <i class="fa-solid fa-arrow-up"></i>
                    </div>
                    <div class="grid grid-cols-3 gap-2.5 w-full">
                      <div class="bg-slate-900 border border-slate-700 text-slate-200 py-2.5 rounded-xl text-center en-term text-xs font-semibold">Impl A</div>
                      <div class="bg-slate-900 border border-slate-700 text-slate-200 py-2.5 rounded-xl text-center en-term text-xs font-semibold">Impl B</div>
                      <div class="bg-slate-900 border border-slate-700 text-slate-200 py-2.5 rounded-xl text-center en-term text-xs font-semibold">Impl C</div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 3,
        part: "الجزء الأول: المقدمة والأسس النظريّة",
        title: "التعريف الأكاديمي والخلفية التاريخية",
        estTime: "1:15 دقيقة",
        transitionHint: "كيف صنّفت عصابة الأربعة هذه الأنماط الـ 23؟",
        speakerNotes: `
          <p><strong>التعريف الدقيق:</strong> نمط التصميم هو قالب مفاهيمي يصف مشكلة تتكرر باستمرار في بيئتنا التصميمية، ثم يصف جوهر الحل لتلك المشكلة بطريقة تمكّنك من استخدام هذا الحل ملايين المرات دون تكراره بنفس الشكل الحرفي.</p>
          <p><strong>التأصيل التاريخي:</strong> تعود الجذور الفكرية للمعماري كريستوفر ألكسندر في السبعينيات، ثم نقلها إلى هندسة البرمجيات المؤلفون الأربعة (Gamma, Helm, Johnson, Vlissides) في كتابهم التأسيسي عام 1994.</p>
          <p><strong>التفكير النقدي:</strong> فرّقوا بوضوح بين النمط والكود الجاهز، وبين النمط والخوارزمية.</p>
        `,
        render: () => `
          <div class="space-y-5">
            <div>
              <p class="text-xs font-bold text-teal-400 mb-1">التأصيل التاريخي والمفاهيمي</p>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-white">تعريف الأنماط وعصابة الأربعة (<span class="en-term text-teal-400">GoF</span>)</h2>
            </div>

            <div class="bg-gradient-to-l from-teal-950/60 to-slate-950 border border-teal-500/40 rounded-2xl p-5">
              <p class="text-xs font-bold text-amber-400 mb-1.5">التعريف العلمي المعتمد:</p>
              <p class="text-base sm:text-lg text-slate-100 leading-relaxed font-semibold">
                "وصفٌ عامٌ قابلٌ لإعادة الاستخدام لحل مشكلة تصميمية متكررة ضمن سياق محدد في البرمجة كائنية التوجه (<span class="en-term text-sm text-teal-300">Object-Oriented Design</span>)."
              </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-5">
                <div class="w-9 h-9 rounded-lg bg-teal-500/15 text-teal-400 flex items-center justify-center mb-3">
                  <i class="fa-solid fa-book-open"></i>
                </div>
                <h3 class="text-base font-bold text-white mb-2">الجذور والكتاب المؤسس (1994)</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  استُلهمت الفكرة من المعماري <span class="en-term text-xs text-slate-200">Christopher Alexander</span>، وتبلورت في كتاب <span class="en-term text-xs text-teal-300">Design Patterns: Elements of Reusable Object-Oriented Software</span> لـ <span class="en-term text-xs">Gamma et al.</span>.
                </p>
              </div>

              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-5">
                <div class="w-9 h-9 rounded-lg bg-amber-500/15 text-amber-400 flex items-center justify-center mb-3">
                  <i class="fa-solid fa-compass-drafting"></i>
                </div>
                <h3 class="text-base font-bold text-white mb-2">هل النمط هو إعادة استخدام للكود؟</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  <strong>لا؛</strong> النمط يمثل <em>إعادة استخدام للتصميم</em> (<span class="en-term text-xs text-amber-300">Design Reuse</span>). هو مخطط معماري يُكيَّف حسب سياق المشروع وليس دالة جاهزة تُنسخ حرفياً.
                </p>
              </div>

              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-5">
                <div class="w-9 h-9 rounded-lg bg-sky-500/15 text-sky-400 flex items-center justify-center mb-3">
                  <i class="fa-solid fa-code-branch"></i>
                </div>
                <h3 class="text-base font-bold text-white mb-2">الفرق بين النمط والخوارزمية</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  الخوارزمية (<span class="en-term text-xs text-sky-300">Algorithm</span>) خطوات حسابية محددة لتحقيق نتيجة (مثل الفرز)، أما النمط فينظم بنية الأصناف وتفاعل الكائنات.
                </p>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 4,
        part: "الجزء الثاني: فهم أنماط التصميم",
        title: "التصنيف الثلاثي لأنماط GoF",
        estTime: "1:15 دقيقة",
        transitionHint: "ما المبادئ الهندسية التي ترتكز عليها هذه الفئات الثلاث؟",
        speakerNotes: `
          <p><strong>الهيكلة المعرفية:</strong> حصر كتاب عصابة الأربعة 23 نمطاً أساسياً وصنّفها بناءً على الغرض (<span dir="ltr">Purpose</span>) إلى ثلاث عائلات كبرى.</p>
          <p><strong>الشرح المختصر لكل فئة:</strong></p>
          <p>1. الإنشائية: تتحكم في كيفية ولادة الكائنات دون ربط النظام بنوع محدد.</p>
          <p>2. الهيكلية: تركز على تركيب الأصناف والكائنات لتكوين بنيات أكبر مرنة.</p>
          <p>3. السلوكية: تهتم بتوزيع المسؤوليات وخوارزميات التواصل بين الكائنات.</p>
        `,
        render: () => `
          <div class="space-y-5">
            <div>
              <p class="text-xs font-bold text-teal-400 mb-1">الجزء الثاني: فهم أنماط التصميم</p>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-white">التصنيف الثلاثي لأنماط <span class="en-term text-teal-400">GoF</span> (23 نمطاً)</h2>
            </div>

            <!-- Classification Tree Header -->
            <div class="flex flex-col items-center">
              <div class="bg-slate-950 border-2 border-teal-500/50 px-6 py-2.5 rounded-xl text-center">
                <span class="font-bold text-white text-base">تصنيف أنماط التصميم حسب الغرض</span>
                <span class="en-term text-xs text-amber-400 block">Classification by Purpose</span>
              </div>
              <div class="w-2/3 h-4 border-t-2 border-x-2 border-slate-700 rounded-t-xl mt-2"></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
              <!-- Creational -->
              <div class="bg-slate-950/90 border border-teal-500/30 rounded-2xl p-5 flex flex-col justify-between">
                <div>
                  <div class="flex items-center justify-between mb-3">
                    <span class="w-10 h-10 rounded-xl bg-teal-500/15 text-teal-400 flex items-center justify-center text-lg">
                      <i class="fa-solid fa-cubes"></i>
                    </span>
                    <span class="en-term text-xs font-bold text-teal-400 bg-teal-500/10 px-2.5 py-1 rounded-full">5 Patterns</span>
                  </div>
                  <h3 class="text-lg font-extrabold text-white">الأنماط الإنشائية</h3>
                  <p class="en-term text-xs text-teal-400 mb-3">Creational Patterns</p>
                  <p class="text-sm text-slate-300 leading-relaxed mb-4">
                    تجريد عملية إنشاء الكائنات (<span class="en-term text-xs">Instantiation</span>) لجعل النظام مستقلاً عن كيفية خلق وتكوين كائناته.
                  </p>
                </div>
                <div class="pt-3 border-t border-slate-800 text-xs text-slate-400">
                  <span class="font-bold text-slate-200">أمثلة:</span> <span class="en-term text-teal-300">Singleton, Factory Method, Abstract Factory, Builder</span>
                </div>
              </div>

              <!-- Structural -->
              <div class="bg-slate-950/90 border border-amber-500/30 rounded-2xl p-5 flex flex-col justify-between">
                <div>
                  <div class="flex items-center justify-between mb-3">
                    <span class="w-10 h-10 rounded-xl bg-amber-500/15 text-amber-400 flex items-center justify-center text-lg">
                      <i class="fa-solid fa-network-wired"></i>
                    </span>
                    <span class="en-term text-xs font-bold text-amber-400 bg-amber-500/10 px-2.5 py-1 rounded-full">7 Patterns</span>
                  </div>
                  <h3 class="text-lg font-extrabold text-white">الأنماط الهيكلية</h3>
                  <p class="en-term text-xs text-amber-400 mb-3">Structural Patterns</p>
                  <p class="text-sm text-slate-300 leading-relaxed mb-4">
                    تنظيم تركيب الأصناف والكائنات (<span class="en-term text-xs">Composition</span>) لبناء هياكل أكبر مع الحفاظ على المرونة والكفاءة.
                  </p>
                </div>
                <div class="pt-3 border-t border-slate-800 text-xs text-slate-400">
                  <span class="font-bold text-slate-200">أمثلة:</span> <span class="en-term text-amber-300">Adapter, Decorator, Facade, Composite, Proxy</span>
                </div>
              </div>

              <!-- Behavioral -->
              <div class="bg-slate-950/90 border border-sky-500/30 rounded-2xl p-5 flex flex-col justify-between">
                <div>
                  <div class="flex items-center justify-between mb-3">
                    <span class="w-10 h-10 rounded-xl bg-sky-500/15 text-sky-400 flex items-center justify-center text-lg">
                      <i class="fa-solid fa-comments"></i>
                    </span>
                    <span class="en-term text-xs font-bold text-sky-400 bg-sky-500/10 px-2.5 py-1 rounded-full">11 Patterns</span>
                  </div>
                  <h3 class="text-lg font-extrabold text-white">الأنماط السلوكية</h3>
                  <p class="en-term text-xs text-sky-400 mb-3">Behavioral Patterns</p>
                  <p class="text-sm text-slate-300 leading-relaxed mb-4">
                    إدارة التفاعل وتوزيع المسؤوليات والخوارزميات وتدفق الاتصال بين الكائنات وقت التشغيل.
                  </p>
                </div>
                <div class="pt-3 border-t border-slate-800 text-xs text-slate-400">
                  <span class="font-bold text-slate-200">أمثلة:</span> <span class="en-term text-sky-300">Strategy, Observer, Command, State, Iterator</span>
                </div>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 5,
        part: "الجزء الثاني: فهم أنماط التصميم",
        title: "مبادئ التصميم الأساسية وعلاقتها بالأنماط",
        estTime: "1:15 دقيقة",
        transitionHint: "لنرَ كيف تتجسد هذه المبادئ عملياً في نمط Strategy",
        speakerNotes: `
          <p><strong>الركائز الهندسية:</strong> تعتمد معظم أنماط التصميم على أربعة مبادئ أساسية في البرمجة كائنية التوجه.</p>
          <p><strong>قاعدة GoF الشهيرة:</strong> "برمج نحو الواجهة لا نحو التنفيذ" (<span dir="ltr">Program to an interface, not an implementation</span>) و"فضّل تركيب الكائنات على الوراثة".</p>
          <p><strong>تحذير أكاديمي مهم:</strong> لا تخلطوا بين المبدأ والنمط؛ فالمبدأ قاعدة توجيهية عامة، بينما النمط حل هيكلي لمشكلة محددة، ولا يُشترط أن يحقق كل نمط جميع المبادئ في آن واحد.</p>
        `,
        render: () => `
          <div class="space-y-5">
            <div>
              <p class="text-xs font-bold text-teal-400 mb-1">الأسس الهندسية الموجهة</p>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-white">اهداف و مبادئ التصميم الأساسية وعلاقتها بالأنماط</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-5">
                <h3 class="text-base font-bold text-teal-400 mb-1.5">
                  1. فصل الاهتمامات (<span class="en-term text-xs">Separation of Concerns</span>)
                </h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  تقسيم البرنامج إلى وحدات متميزة تعالج كل منها جانباً وظيفياً محدداً دون تداخل عشوائي.
                </p>
              </div>

              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-5">
                <h3 class="text-base font-bold text-teal-400 mb-1.5">
                  2. الاقتران المرن (<span class="en-term text-xs">Loose Coupling</span>)
                </h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  تقليل الاعتماد المتبادل عبر البرمجة نحو الواجهات المجردة (<span class="en-term text-xs text-slate-200">Interfaces</span>) بدلاً من الأصناف المحسوسة.
                </p>
              </div>

              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-5">
                <h3 class="text-base font-bold text-amber-400 mb-1.5">
                  3. إعادة الاستخدام (<span class="en-term text-xs">Reusability via Composition</span>)
                </h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  تفضيل تركيب الكائنات (<span class="en-term text-xs text-slate-200">Object Composition</span>) على الوراثة الجامدة لتحقيق مرونة أعلى.
                </p>
              </div>

              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-5">
                <h3 class="text-base font-bold text-amber-400 mb-1.5">
                  4. مبدأ الفتح والإغلاق (<span class="en-term text-xs">Open/Closed Principle - OCP</span>)
                </h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  يجب أن تكون الكيانات البرمجية مفتوحة للتوسع (<span class="en-term text-xs">Extension</span>) ومغلقة أمام التعديل المباشر (<span class="en-term text-xs">Modification</span>).
                </p>
              </div>
            </div>

            <div class="bg-amber-500/10 border border-amber-500/30 rounded-xl p-4 flex items-start gap-3">
              <i class="fa-solid fa-scale-balanced text-amber-400 mt-1"></i>
              <p class="text-sm text-slate-200 leading-relaxed">
                <strong>التمييز المنهجي:</strong> المبادئ التصميمية أهداف معيارية عامة، بينما الأنماط آليات هيكلية محددة؛ ولا يعني تطبيق نمط معين أنه يحقق جميع هذه المبادئ تلقائياً (فمثلاً نمط <span class="en-term text-xs text-amber-300">Singleton</span> قد يزيد الاقتران إذا أُسيء استخدامه).
              </p>
            </div>
          </div>
        `
      },
      {
        id: 6,
        part: "الجزء الثاني: فهم أنماط التصميم",
        title: "دراسة حالة نظرية معمّقة: نمط الاستراتيجية (Strategy Pattern)",
        estTime: "2:00 دقيقة",
        transitionHint: "بعد فهم Strategy، لنستعرض أشهر الأنماط في جدول مقارن",
        speakerNotes: `
          <p><strong>المشكلة التصميمية:</strong> تخيل نظاماً لمعالجة المدفوعات أو حساب تكاليف الشحن؛ كلما أضفنا طريقة جديدة، نضطر لفتح الصنف الرئيسي وإضافة فرع <span dir="ltr">else if</span> جديد، مما ينتهك مبدأ الفتح والإغلاق ويعرض الكود المستقر للأخطاء.</p>
          <p><strong>تشريح مخطط UML:</strong></p>
          <p>- <span dir="ltr">Context</span>: يحمل مرجعاً للواجهة ويفوّض لها التنفيذ.</p>
          <p>- <span dir="ltr">Strategy</span>: واجهة موحدة لجميع الخوارزميات.</p>
          <p>- <span dir="ltr">ConcreteStrategies</span>: أصناف مستقلة تغلف كل خوارزمية.</p>
          <p><strong>تفاعل:</strong> ادعُ الطلاب لتجربة هذا المثال حياً في تبويب "مختبر Strategy".</p>
        `,
        render: () => `
          <div class="space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <p class="text-xs font-bold text-teal-400">دراسة حالة نظرية معمّقة</p>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-white">نمط الاستراتيجية (<span class="en-term text-teal-400">Strategy Pattern</span>)</h2>
              </div>
              <button onclick="switchMode('lab-strategy')" class="px-3.5 py-2 rounded-xl bg-teal-600/20 hover:bg-teal-600 text-teal-300 hover:text-white border border-teal-500/40 text-xs font-bold transition flex items-center gap-2">
                <i class="fa-solid fa-flask"></i>
                <span>افتح المحاكي التفاعلي للنمط</span>
              </button>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
              <!-- Conceptual Explanation + Before/After -->
              <div class="lg:col-span-6 flex flex-col justify-between gap-3">
                <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-4">
                  <h3 class="text-sm font-bold text-amber-400 mb-1">المشكلة التصميمية (<span class="en-term text-xs">Conditional Complexity</span>)</h3>
                  <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                    حشر خوارزميات متعددة (مثل طرق الدفع أو الشحن) داخل جمل <span class="en-term text-xs text-amber-300">if/switch</span> في صنف واحد يؤدي لتضخمه وصعوبة اختباره وتعديله.
                  </p>
                </div>

                <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-4">
                  <h3 class="text-sm font-bold text-teal-400 mb-1.5">أدوار المكونات في الحل المفاهيمي:</h3>
                  <ul class="text-xs sm:text-sm text-slate-300 space-y-1.5 pr-4 list-disc">
                    <li><strong class="text-white">السياق (<span class="en-term text-xs text-teal-300">Context</span>):</strong> يحتفظ بمرجع للواجهة ويفوّض التنفيذ إليها دون معرفة تفاصيلها.</li>
                    <li><strong class="text-white">الواجهة (<span class="en-term text-xs text-teal-300">Strategy</span>):</strong> تعرّف العقد الموحد (<span class="en-term text-xs">execute()</span>) لجميع الخوارزميات.</li>
                    <li><strong class="text-white">الاستراتيجيات المحسوسة (<span class="en-term text-xs text-teal-300">ConcreteStrategies</span>):</strong> تنفّذ كل خوارزمية في صنف معزول.</li>
                  </ul>
                </div>

                <!-- Before vs After -->
                <div class="grid grid-cols-2 gap-3">
                  <div class="bg-amber-500/10 border border-amber-500/30 rounded-xl p-3">
                    <p class="text-xs font-bold text-amber-400 mb-1">قبل التطبيق (Before)</p>
                    <p class="text-xs text-slate-300">تعديل الصنف الرئيسي عند كل خوارزمية جديدة + اقتران صلب.</p>
                  </div>
                  <div class="bg-teal-500/10 border border-teal-500/30 rounded-xl p-3">
                    <p class="text-xs font-bold text-teal-400 mb-1">بعد التطبيق (After)</p>
                    <p class="text-xs text-slate-300">إضافة صنف جديد فقط + تبديل ديناميكي وقت التشغيل.</p>
                  </div>
                </div>
              </div>

              <!-- Standard UML Class Diagram (SVG) -->
              <div class="lg:col-span-6 bg-slate-950/90 border border-slate-800 rounded-2xl p-4 flex flex-col justify-center">
                <p class="text-xs font-bold text-slate-400 text-center mb-2">مخطط الأصناف القياسي (<span class="en-term">UML Class Diagram</span>)</p>
                <svg viewBox="0 0 540 280" class="w-full h-auto max-h-[260px]" role="img" aria-label="UML Class Diagram for Strategy Pattern">
                  <!-- Context Class -->
                  <rect x="15" y="25" width="185" height="95" rx="8" fill="#0f172a" stroke="#64748b" stroke-width="2" />
                  <rect x="15" y="25" width="185" height="30" rx="6" fill="#1e293b" />
                  <text x="107" y="45" fill="#f8fafc" font-family="JetBrains Mono, monospace" font-size="13" font-weight="bold" text-anchor="middle">Context</text>
                  <line x1="15" y1="55" x2="200" y2="55" stroke="#475569" stroke-width="1.5" />
                  <text x="107.5" y="75" fill="#94a3b8" font-family="JetBrains Mono, monospace" font-size="11" text-anchor="middle">+ Strategy</text>
                  <line x1="15" y1="85" x2="200" y2="85" stroke="#334155" stroke-width="1" />
                  <text x="107.5" y="105" fill="#e2e8f0" font-family="JetBrains Mono, monospace" font-size="11" text-anchor="middle">+ executeStrategy()</text>

                  <!-- Aggregation Line (Context <>---> Strategy) -->
                  <polygon points="200,72 212,66 224,72 212,78" fill="#0f172a" stroke="#14b8a6" stroke-width="2" />
                  <line x1="224" y1="72" x2="295" y2="72" stroke="#14b8a6" stroke-width="2" />
                  <polyline points="287,66 297,72 287,78" fill="none" stroke="#14b8a6" stroke-width="2" />
                  <text x="260" y="62" fill="#5eead4" font-family="JetBrains Mono, monospace" font-size="10" text-anchor="middle">delegates</text>

                  <!-- Strategy Interface -->
                  <rect x="300" y="25" width="220" height="90" rx="8" fill="#042f2e" stroke="#14b8a6" stroke-width="2" />
                  <text x="410" y="45" fill="#5eead4" font-family="JetBrains Mono, monospace" font-size="11" text-anchor="middle">«interface»</text>
                  <text x="410" y="62" fill="#ffffff" font-family="JetBrains Mono, monospace" font-size="13" font-weight="bold" text-anchor="middle">Strategy</text>
                  <line x1="300" y1="72" x2="520" y2="72" stroke="#14b8a6" stroke-width="1.5" />
                  <text x="480" y="96" fill="#ccfbf1" font-family="JetBrains Mono, monospace" font-size="11" text-annchor="middle">+ execute(data): Result</text>

                  <!-- Realization Dashed Arrows -->
                  <polygon points="410,117 402,131 418,131" fill="#0f172a" stroke="#14b8a6" stroke-width="2" />
                  <line x1="410" y1="131" x2="410" y2="155" stroke="#14b8a6" stroke-width="2" stroke-dasharray="5,4" />
                  <line x1="315" y1="155" x2="495" y2="155" stroke="#14b8a6" stroke-width="2" stroke-dasharray="5,4" />
                  <line x1="315" y1="155" x2="315" y2="180" stroke="#14b8a6" stroke-width="2" stroke-dasharray="5,4" />
                  <line x1="495" y1="155" x2="495" y2="180" stroke="#14b8a6" stroke-width="2" stroke-dasharray="5,4" />

                  <!-- ConcreteStrategyA -->
                  <rect x="230" y="180" width="165" height="75" rx="8" fill="#0f172a" stroke="#475569" stroke-width="2" />
                  <text x="312" y="203" fill="#f8fafc" font-family="JetBrains Mono, monospace" font-size="12" font-weight="bold" text-anchor="middle">ConcreteStrategyA</text>
                  <line x1="230" y1="213" x2="395" y2="213" stroke="#334155" stroke-width="1.5" />
                  <text x="312" y="236" fill="#cbd5e1" font-family="JetBrains Mono, monospace" font-size="11" text-anchor="middle">+ execute(data)</text>

                  <!-- ConcreteStrategyB -->
                  <rect x="405" y="180" width="125" height="75" rx="8" fill="#0f172a" stroke="#475569" stroke-width="2" />
                  <text x="467" y="203" fill="#f8fafc" font-family="JetBrains Mono, monospace" font-size="11" font-weight="bold" text-anchor="middle">ConcreteStrategyB</text>
                  <line x1="405" y1="213" x2="530" y2="213" stroke="#334155" stroke-width="1.5" />
                  <text x="467" y="236" fill="#cbd5e1" font-family="JetBrains Mono, monospace" font-size="10" text-anchor="middle">+ execute(data)</text>
                </svg>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 7,
        part: "الجزء الثالث: التطبيقات والتحليل النقدي",
        title: "مقارنة أشهر أنماط التصميم البرمجي",
        estTime: "1:15 دقيقة",
        transitionHint: "أين نرى هذه الأنماط في البرمجيات الواقعية والمكتبات القياسية؟",
        speakerNotes: `
          <p><strong>نظرة شاملة:</strong> يلخص هذا الجدول ثمانية من أشهر أنماط عصابة الأربعة وأكثرها حضوراً في الأدبيات الهندسية والمقابلات التقنية.</p>
          <p><strong>نقاط للتمييز السريع:</strong> لاحظوا الفارق الدقيق بين <span dir="ltr">Factory Method</span> (إنشاء منتج واحد عبر الوراثة) و<span dir="ltr">Abstract Factory</span> (إنشاء عائلة منتجات متكاملة)، وبين <span dir="ltr">Adapter</span> (تغيير الواجهة للتوافق) و<span dir="ltr">Decorator</span> (إضافة سلوك مع الحفاظ على نفس الواجهة).</p>
        `,
        render: () => `
          <div class="space-y-4">
            <div>
              <p class="text-xs font-bold text-teal-400">الجزء الثالث: التطبيقات والتحليل النقدي</p>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-white">مقارنة أشهر أنماط التصميم البرمجي</h2>
            </div>

            <div class="overflow-x-auto rounded-2xl border border-slate-800 bg-slate-950/90">
              <table class="w-full text-right border-collapse">
                <thead>
                  <tr class="bg-slate-900 border-b border-slate-800 text-xs sm:text-sm text-slate-200">
                    <th class="py-3 px-4 font-bold">النمط (<span class="en-term text-xs">Pattern</span>)</th>
                    <th class="py-3 px-4 font-bold">التصنيف (<span class="en-term text-xs">Category</span>)</th>
                    <th class="py-3 px-4 font-bold">الغرض التصميمي الجوهري (<span class="en-term text-xs">Intent</span>)</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-800/80 text-xs sm:text-sm">
                  <tr class="hover:bg-slate-900/60">
                    <td class="py-2.5 px-4 font-bold text-white en-term">Singleton</td>
                    <td class="py-2.5 px-4"><span class="px-2.5 py-0.5 rounded-full text-xs bg-teal-500/15 text-teal-300 font-semibold">إنشائي (Creational)</span></td>
                    <td class="py-2.5 px-4 text-slate-300">ضمان وجود نسخة وحيدة فقط من الصنف مع توفير نقطة وصول عامة إليها.</td>
                  </tr>
                  <tr class="hover:bg-slate-900/60">
                    <td class="py-2.5 px-4 font-bold text-white en-term">Factory Method</td>
                    <td class="py-2.5 px-4"><span class="px-2.5 py-0.5 rounded-full text-xs bg-teal-500/15 text-teal-300 font-semibold">إنشائي (Creational)</span></td>
                    <td class="py-2.5 px-4 text-slate-300">تعريف واجهة لإنشاء كائن، مع ترك تحديد الصنف الفعلي للأصناف الفرعية.</td>
                  </tr>
                  <tr class="hover:bg-slate-900/60">
                    <td class="py-2.5 px-4 font-bold text-white en-term">Abstract Factory</td>
                    <td class="py-2.5 px-4"><span class="px-2.5 py-0.5 rounded-full text-xs bg-teal-500/15 text-teal-300 font-semibold">إنشائي (Creational)</span></td>
                    <td class="py-2.5 px-4 text-slate-300">توفير واجهة لإنشاء عائلات من الكائنات المترابطة دون تحديد أصنافها المحسوسة.</td>
                  </tr>
                  <tr class="hover:bg-slate-900/60">
                    <td class="py-2.5 px-4 font-bold text-white en-term">Builder</td>
                    <td class="py-2.5 px-4"><span class="px-2.5 py-0.5 rounded-full text-xs bg-teal-500/15 text-teal-300 font-semibold">إنشائي (Creational)</span></td>
                    <td class="py-2.5 px-4 text-slate-300">فصل عملية بناء كائن معقد خطوة بخطوة عن تمثيله النهائي.</td>
                  </tr>
                  <tr class="hover:bg-slate-900/60">
                    <td class="py-2.5 px-4 font-bold text-white en-term">Adapter</td>
                    <td class="py-2.5 px-4"><span class="px-2.5 py-0.5 rounded-full text-xs bg-amber-500/15 text-amber-300 font-semibold">هيكلي (Structural)</span></td>
                    <td class="py-2.5 px-4 text-slate-300">تحويل واجهة صنف موجود إلى واجهة أخرى يتوقعها العميل لتمكين التكامل.</td>
                  </tr>
                  <tr class="hover:bg-slate-900/60">
                    <td class="py-2.5 px-4 font-bold text-white en-term">Decorator</td>
                    <td class="py-2.5 px-4"><span class="px-2.5 py-0.5 rounded-full text-xs bg-amber-500/15 text-amber-300 font-semibold">هيكلي (Structural)</span></td>
                    <td class="py-2.5 px-4 text-slate-300">إلحاق مسؤوليات وسلوكيات إضافية بالكائن ديناميكياً عبر تغليفه كبديل مرن للوراثة.</td>
                  </tr>
                  <tr class="hover:bg-slate-900/60">
                    <td class="py-2.5 px-4 font-bold text-white en-term">Observer</td>
                    <td class="py-2.5 px-4"><span class="px-2.5 py-0.5 rounded-full text-xs bg-sky-500/15 text-sky-300 font-semibold">سلوكي (Behavioral)</span></td>
                    <td class="py-2.5 px-4 text-slate-300">علاقة اعتماد (واحد إلى متعدد) لإشعار وتحديث المشتركين تلقائياً عند تغير الحالة.</td>
                  </tr>
                  <tr class="hover:bg-slate-900/60">
                    <td class="py-2.5 px-4 font-bold text-white en-term">Strategy</td>
                    <td class="py-2.5 px-4"><span class="px-2.5 py-0.5 rounded-full text-xs bg-sky-500/15 text-sky-300 font-semibold">سلوكي (Behavioral)</span></td>
                    <td class="py-2.5 px-4 text-slate-300">تغليف عائلة من الخوارزميات وجعلها قابلة للتبديل باستقلالية عن العملاء.</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        `
      },
      {
        id: 8,
        part: "الجزء الثالث: التطبيقات والتحليل النقدي",
        title: "التطبيقات الواقعية وتكامل الأنماط",
        estTime: "1:15 دقيقة",
        transitionHint: "لكن هل الأنماط حل سحري بلا سلبيات؟",
        speakerNotes: `
          <p><strong>الدقة الأكاديمية:</strong> من المهم التمييز بين الأمثلة التعليمية التوضيحية (مثل أنظمة الدفع أو التنبيهات) وبين التطبيقات الموثقة في المكتبات القياسية المعروفة.</p>
          <p><strong>أمثلة موثقة:</strong> في مكتبة <span dir="ltr">Java I/O</span> يُستخدم <span dir="ltr">Decorator</span> لتغليف مجاري البيانات (<span dir="ltr">BufferedInputStream</span> يغلف <span dir="ltr">FileInputStream</span>). وفي واجهات المستخدم تُستخدم بنية <span dir="ltr">Observer</span> للاستماع للأحداث.</p>
          <p><strong>تكامل الأنماط:</strong> نادراً ما يعمل نمط بمفرده في الأنظمة الكبيرة؛ غالباً ما تتآزر عدة أنماط معاً.</p>
        `,
        render: () => `
          <div class="space-y-5">
            <div>
              <p class="text-xs font-bold text-teal-400">من النظرية إلى الممارسة الهندسية</p>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-white">التطبيقات الواقعية وتكامل الأنماط</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
              <!-- Illustrative Scenarios -->
              <div class="lg:col-span-7 bg-slate-950/80 border border-slate-800 rounded-2xl p-5">
                <h3 class="text-base font-bold text-teal-400 mb-3 flex items-center gap-2">
                  <i class="fa-solid fa-diagram-successor"></i>
                  <span>أولاً: سيناريوهات تصميمية توضيحية (<span class="en-term text-xs">Illustrative Use Cases</span>)</span>
                </h3>
                <ul class="space-y-2.5 text-sm text-slate-300">
                  <li class="flex items-start gap-2.5">
                    <span class="en-term text-xs font-bold text-sky-300 bg-sky-500/10 px-2 py-0.5 rounded mt-0.5">Observer</span>
                    <span>أنظمة الإشعارات الفورية وتحديث عناصر واجهة المستخدم عند تغير البيانات.</span>
                  </li>
                  <li class="flex items-start gap-2.5">
                    <span class="en-term text-xs font-bold text-sky-300 bg-sky-500/10 px-2 py-0.5 rounded mt-0.5">Strategy</span>
                    <span>تبديل بوابات الدفع الإلكتروني أو خوارزميات احتساب تكلفة الشحن والضرائب.</span>
                  </li>
                  <li class="flex items-start gap-2.5">
                    <span class="en-term text-xs font-bold text-teal-300 bg-teal-500/10 px-2 py-0.5 rounded mt-0.5">Factory Method</span>
                    <span>أنظمة توليد التقارير (<span class="en-term text-xs">PDF, CSV, HTML</span>) أو إنشاء موصلات قواعد البيانات.</span>
                  </li>
                  <li class="flex items-start gap-2.5">
                    <span class="en-term text-xs font-bold text-amber-300 bg-amber-500/10 px-2 py-0.5 rounded mt-0.5">Adapter</span>
                    <span>دمج واجهات برمجية خارجية (<span class="en-term text-xs">Third-Party APIs</span>) غير متوافقة مع النظام القائم.</span>
                  </li>
                  <li class="flex items-start gap-2.5">
                    <span class="en-term text-xs font-bold text-teal-300 bg-teal-500/10 px-2 py-0.5 rounded mt-0.5">Singleton</span>
                    <span>إدارة الموارد المشتركة كسجل الأحداث (<span class="en-term text-xs">Logger</span>) أو إعدادات التهيئة المركزية.</span>
                  </li>
                </ul>
              </div>

              <!-- Verified Implementations & Composition -->
              <div class="lg:col-span-5 flex flex-col justify-between gap-4">
                <div class="bg-slate-950/90 border border-amber-500/30 rounded-2xl p-5">
                  <h3 class="text-base font-bold text-amber-400 mb-2 flex items-center gap-2">
                    <i class="fa-solid fa-circle-check"></i>
                    <span>ثانياً: تطبيقات موثقة في مكتبات قياسية</span>
                  </h3>
                  <ul class="text-xs sm:text-sm text-slate-300 space-y-2 pr-4 list-disc leading-relaxed">
                    <li>حزمة <span class="en-term text-xs text-amber-200">java.io</span> في لغة <span class="en-term text-xs">Java</span> تطبق نمط <span class="en-term text-xs text-teal-300">Decorator</span> (مثل <span class="en-term text-xs">BufferedInputStream</span>).</li>
                    <li>واجهة <span class="en-term text-xs text-amber-200">java.util.Comparator</span> تجسد نمط <span class="en-term text-xs text-teal-300">Strategy</span> لترتيب المجموعات.</li>
                    <li>إطارات <span class="en-term text-xs text-amber-200">Event Listeners</span> في المتصفحات تطبق <span class="en-term text-xs text-teal-300">Observer</span>.</li>
                  </ul>
                </div>

                <div class="bg-teal-950/40 border border-teal-500/30 rounded-2xl p-5">
                  <h3 class="text-base font-bold text-teal-300 mb-1.5">هل تعمل عدة أنماط معاً في نظام واحد؟</h3>
                  <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
                    <strong>نعم؛</strong> تتكامل الأنماط في البنية الواحدة: فمثلاً يُستخدم <span class="en-term text-xs text-teal-300">Factory Method</span> لإنشاء كائن <span class="en-term text-xs text-teal-300">Strategy</span> المناسب بناءً على إعدادات المستخدم.
                  </p>
                </div>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 9,
        part: "الجزء الثالث: التطبيقات والتحليل النقدي",
        title: "القيود والسلبيات: متى تصبح الأنماط عبئاً؟",
        estTime: "1:15 دقيقة",
        transitionHint: "كيف نميز بدقة بين أنماط التصميم ومبادئ SOLID؟",
        speakerNotes: `
          <p><strong>التحليل النقدي:</strong> المهندس الواعي يدرك أن لكل قرار تصميمي تكلفة (<span dir="ltr">Trade-off</span>). أنماط التصميم ليست حلولاً مثالية لكل موقف.</p>
          <p><strong>الإفراط الهندسي (Overengineering):</strong> إدخال واجهات ومصانع مجردة لمشروع بسيط يزيد عدد الملفات ويصعّب تتبع تدفق البرنامج.</p>
          <p><strong>أسئلة نقدية:</strong> هل تمنع الأنماط الأخطاء البرمجية؟ لا، هي تنظم البنية ولا تصحح المنطق. وهل يمكن أن تجعل النظام أسوأ؟ نعم، إذا وُضعت في غير موضعها.</p>
        `,
        render: () => `
          <div class="space-y-5">
            <div>
              <p class="text-xs font-bold text-amber-400">التقييم النقدي والمخاطر الهندسية</p>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-white">قيود وسلبيات أنماط التصميم البرمجي</h2>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-5">
                <span class="text-amber-400 text-xl mb-2 block"><i class="fa-solid fa-layer-group"></i></span>
                <h3 class="text-base font-bold text-white mb-1.5">التعقيد غير المبرر</h3>
                <p class="text-sm text-slate-300 leading-relaxed">إضافة مستويات تجريد وغيرية (<span class="en-term text-xs">Indirection</span>) لمشكلات يمكن حلها بدالة بسيطة.</p>
              </div>

              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-5">
                <span class="text-amber-400 text-xl mb-2 block"><i class="fa-solid fa-copy"></i></span>
                <h3 class="text-base font-bold text-white mb-1.5">تضخم الأصناف</h3>
                <p class="text-sm text-slate-300 leading-relaxed">تكاثر الواجهات والأصناف الفرعية مما يصعّب قراءة الكود وتتبع مسار التنفيذ.</p>
              </div>

              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-5">
                <span class="text-amber-400 text-xl mb-2 block"><i class="fa-solid fa-gears"></i></span>
                <h3 class="text-base font-bold text-white mb-1.5">الإفراط الهندسي</h3>
                <p class="text-sm text-slate-300 leading-relaxed"><span class="en-term text-xs text-amber-300">Overengineering</span> عبر افتراض تعقيدات مستقبلية قد لا تحدث أبداً.</p>
              </div>

              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-5">
                <span class="text-amber-400 text-xl mb-2 block"><i class="fa-solid fa-wrench"></i></span>
                <h3 class="text-base font-bold text-white mb-1.5">أعباء الصيانة والتعلم</h3>
                <p class="text-sm text-slate-300 leading-relaxed">زيادة الجهد المعرفي المطلوب من المطورين الجدد لفهم بنية المشروع.</p>
              </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="bg-slate-950 border border-amber-500/30 rounded-xl p-4">
                <h4 class="text-sm font-bold text-amber-400 mb-1">هل تمنع أنماط التصميم الأخطاء البرمجية؟</h4>
                <p class="text-sm text-slate-300"><strong>لا؛</strong> الأنماط تعالج مشكلات <em>البنية والتنظيم</em>، ولا تمنع أخطاء المنطق الخوارزمي أو أخطاء التعامل مع الذاكرة والبيانات.</p>
              </div>
              <div class="bg-slate-950 border border-amber-500/30 rounded-xl p-4">
                <h4 class="text-sm font-bold text-amber-400 mb-1">هل يمكن أن يجعل النمط البرمجية أسوأ؟</h4>
                <p class="text-sm text-slate-300"><strong>نعم؛</strong> عند إقحام نمط في غير سياقه (<span class="en-term text-xs">Patternitis</span>)، يتحول الحل إلى عائق أمام التطوير والفهم.</p>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 10,
        part: "الجزء الرابع: مفاهيم متقدمة وخاتمة",
        title: "العلاقة بين أنماط التصميم ومبادئ SOLID",
        estTime: "1:15 دقيقة",
        transitionHint: "هل ترتبط هذه الأنماط بلغة برمجة محددة مثل Java أو C++؟",
        speakerNotes: `
          <p><strong>التفريق الدقيق:</strong> مبادئ <span dir="ltr">SOLID</span> التي جمعها روبرت مارتن تمثل "البوصلة الأخلاقية والهندسية" لجودة التصميم، بينما تمثل الأنماط "الأدوات التطبيقية".</p>
          <p><strong>تجنب التعميم الخاطئ:</strong> وجود نمط في الكود لا يضمن التزامه بمبدأ <span dir="ltr">SOLID</span> تلقائياً؛ بل يعتمد ذلك على جودة التجريد وتوزيع المسؤوليات.</p>
        `,
        render: () => `
          <div class="space-y-5">
            <div>
              <p class="text-xs font-bold text-teal-400">الجزء الرابع: مفاهيم متقدمة وخاتمة</p>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-white">العلاقة بين أنماط التصميم ومبادئ <span class="en-term text-teal-400">SOLID</span></h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
              <div class="lg:col-span-5 bg-slate-950/90 border border-slate-800 rounded-2xl p-5 space-y-3">
                <h3 class="text-lg font-bold text-white">الفرق الجوهري</h3>
                <p class="text-sm text-slate-300 leading-relaxed">
                  تمثل مبادئ <span class="en-term text-xs text-teal-300">SOLID</span> قواعد ومعايير عامة لتقييم مرونة التصميم، بينما توفر أنماط التصميم حلولاً هيكلية مجربة تساعد في تطبيق تلك المبادئ.
                </p>
                <div class="p-3.5 rounded-xl bg-amber-500/10 border border-amber-500/30 text-xs sm:text-sm text-amber-200 leading-relaxed">
                  <strong>تنبيه علمي:</strong> استخدام نمط تصميمي لا يضمن تلقائياً الامتثال لمبادئ <span class="en-term text-xs">SOLID</span> ما لم يُصمَّم التجريد بعناية.
                </div>
              </div>

              <div class="lg:col-span-7 space-y-3">
                <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-4">
                  <div class="flex items-center justify-between mb-1">
                    <h4 class="text-sm sm:text-base font-bold text-teal-400">مبدأ الفتح والإغلاق (<span class="en-term text-xs">OCP</span>)</h4>
                    <span class="en-term text-xs bg-teal-500/15 text-teal-300 px-2.5 py-0.5 rounded">Strategy / Decorator</span>
                  </div>
                  <p class="text-xs sm:text-sm text-slate-300">يسمح نمط <span class="en-term text-xs">Strategy</span> بإضافة سلوكيات جديدة عبر أصناف مستقلة دون تعديل صنف السياق القائم.</p>
                </div>

                <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-4">
                  <div class="flex items-center justify-between mb-1">
                    <h4 class="text-sm sm:text-base font-bold text-sky-400">مبدأ عكس الاعتماد (<span class="en-term text-xs">DIP</span>)</h4>
                    <span class="en-term text-xs bg-sky-500/15 text-sky-300 px-2.5 py-0.5 rounded">Factory Method / Abstract Factory</span>
                  </div>
                  <p class="text-xs sm:text-sm text-slate-300">تقلل الأنماط الإنشائية الاعتماد المباشر على الأصناف المحسوسة (<span class="en-term text-xs">Concrete Classes</span>) وتوجهه نحو الواجهات.</p>
                </div>

                <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-4">
                  <div class="flex items-center justify-between mb-1">
                    <h4 class="text-sm sm:text-base font-bold text-amber-400">مبدأ المسؤولية الواحدة (<span class="en-term text-xs">SRP</span>)</h4>
                    <span class="en-term text-xs bg-amber-500/15 text-amber-300 px-2.5 py-0.5 rounded">Builder / Observer</span>
                  </div>
                  <p class="text-xs sm:text-sm text-slate-300">يعزل نمط <span class="en-term text-xs">Builder</span> منطق التجميع المعقد للكائن عن منطق العمل الأساسي للكائن نفسه.</p>
                </div>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 11,
        part: "الجزء الرابع: مفاهيم متقدمة وخاتمة",
        title: "هل أنماط التصميم مستقلة عن لغة البرمجة؟",
        estTime: "1:00 دقيقة",
        transitionHint: "نصل الآن إلى الخلاصة والمراجع الأكاديمية المعتمدة",
        speakerNotes: `
          <p><strong>الاستقلالية المفاهيمية:</strong> الفكرة التصميمية لا ترتبط بصياغة نحوية (<span dir="ltr">Syntax</span>) للغة معينة، بل بتنظيم العلاقات وتوزيع الأدوار.</p>
          <p><strong>تأثير ميزات اللغة:</strong> في لغات مثل <span dir="ltr">C++</span> و<span dir="ltr">Java</span> نحتاج إلى واجهات صريحة وأصناف متعددة، بينما في لغات تدعم الدوال ككائنات من الدرجة الأولى مثل <span dir="ltr">Python</span> يمكن تمرير الدالة مباشرة لتنفيذ نمط <span dir="ltr">Strategy</span> باختصار شديد.</p>
        `,
        render: () => `
          <div class="space-y-5">
            <div>
              <p class="text-xs font-bold text-teal-400">التجريد البرمجي وخصائص اللغات</p>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-white">هل أنماط التصميم مستقلة عن لغة البرمجة؟</h2>
            </div>

            <div class="bg-teal-500/10 border border-teal-500/30 rounded-xl p-4">
              <p class="text-sm sm:text-base text-teal-200 font-semibold leading-relaxed">
                <strong>الإجابة الدقيقة:</strong> الأنماط مستقلة من حيث <em>الفكرة المعمارية</em> (<span class="en-term text-xs">Conceptual Independence</span>)، لكن <em>طريقة تنفيذها</em> تتأثر مباشرة بالإمكانات التعبيرية لكل لغة برمجة.
              </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
              <div class="bg-slate-950/90 border border-slate-800 rounded-2xl p-5">
                <div class="flex items-center justify-between mb-3">
                  <span class="en-term text-lg font-extrabold text-sky-400">C++</span>
                  <span class="text-xs text-slate-400">تحكم منخفض المستوى</span>
                </div>
                <p class="text-sm text-slate-300 leading-relaxed">
                  يعتمد التنفيذ على الأصناف المجردة (<span class="en-term text-xs">Pure Virtual Functions</span>)، المؤشرات الذكية (<span class="en-term text-xs">Smart Pointers</span>)، وإدارة دورة حياة الذاكرة الصريحة.
                </p>
              </div>

              <div class="bg-slate-950/90 border border-slate-800 rounded-2xl p-5">
                <div class="flex items-center justify-between mb-3">
                  <span class="en-term text-lg font-extrabold text-amber-400">Java</span>
                  <span class="text-xs text-slate-400">كائنية صريحة</span>
                </div>
                <p class="text-sm text-slate-300 leading-relaxed">
                  تستند الصياغة التقليدية إلى الواجهات الصريحة (<span class="en-term text-xs">Interfaces</span>)، الوراثة، وتعدد الأشكال (<span class="en-term text-xs">Polymorphism</span>)، مع اختصارها حديثاً عبر <span class="en-term text-xs">Lambdas</span>.
                </p>
              </div>

              <div class="bg-slate-950/90 border border-slate-800 rounded-2xl p-5">
                <div class="flex items-center justify-between mb-3">
                  <span class="en-term text-lg font-extrabold text-teal-400">Python</span>
                  <span class="text-xs text-slate-400">ديناميكية ومرنة</span>
                </div>
                <p class="text-sm text-slate-300 leading-relaxed">
                  تُدمج بعض الأنماط في صميم اللغة (مثل <span class="en-term text-xs">Iterator</span> و<span class="en-term text-xs">@decorator</span>)، وتُنفّذ <span class="en-term text-xs">Strategy</span> بتمرير الدوال ككائنات مباشرة.
                </p>
              </div>
            </div>
          </div>
        `
      },
      {
        id: 12,
        part: "الجزء الرابع: مفاهيم متقدمة وخاتمة",
        title: "الخلاصة والمراجع الأكاديمية المعتمدة",
        estTime: "1:00 دقيقة",
        transitionHint: "نهاية العرض — فتح باب النقاش الأكاديمي",
        speakerNotes: `
          <p><strong>الختام الجامع:</strong> استعرضنا رحلة متكاملة بدأت من مشكلات الاقتران وصعوبة الصيانة، مروراً بالتعريف التاريخي وتصنيف GoF الثلاثي، وصولاً للتحليل العملي والنقدي.</p>
          <p><strong>الرسالة الختامية:</strong> اختم بالعبارة الذهبية للطلاب: افهموا المشكلة التصميمية بعمق أولاً، ثم اختاروا النمط الأنسب لها؛ ولا تجعلوا الأنماط غاية في ذاتها.</p>
        `,
        render: () => `
          <div class="space-y-5">
            <div>
              <p class="text-xs font-bold text-teal-400">الخلاصة والتوصيات المنهجية</p>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-white">خلاصة المحاضرة والمراجع الأكاديمية</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-4 space-y-2">
                <h3 class="text-base font-bold text-teal-400">أبرز الاستنتاجات العلمية:</h3>
                <ul class="text-xs sm:text-sm text-slate-300 space-y-1.5 pr-4 list-disc leading-relaxed">
                  <li>نشأت أنماط التصميم لتوثيق الحلول المجربة للمشكلات المتكررة وتوفير لغة هندسية مشتركة.</li>
                  <li>تغطي التصنيفات الثلاثة (<span class="en-term text-xs">Creational, Structural, Behavioral</span>) إنشاء الكائنات وتركيبها وتفاعلها.</li>
                  <li>تعزز الأنماط قابلية الصيانة والتوسع عند توظيفها بتوازن دون إفراط هندسي.</li>
                </ul>
              </div>

              <div class="bg-gradient-to-l from-amber-950/40 to-slate-950 border border-amber-500/40 rounded-xl p-5 flex flex-col justify-center">
                <p class="text-xs font-bold text-amber-400 mb-2"><i class="fa-solid fa-quote-right ml-1"></i> القاعدة الذهبية في هندسة التصميم:</p>
                <p class="text-base sm:text-lg font-extrabold text-white leading-relaxed">
                  "افهم المشكلة التصميمية بعمق أولاً، ثم اختر النمط المناسب لها؛ ولا تبحث عن مشكلة لتطبيق نمط أعجبك."
                </p>
              </div>
            </div>

            <!-- Academic References -->
            <div class="bg-slate-950 border border-slate-800 rounded-xl p-4">
              <h3 class="text-sm font-bold text-teal-400 mb-2">المراجع الأكاديمية المعتمدة (<span class="en-term text-xs">Academic References</span>):</h3>
              <ul class="code-block text-xs text-slate-300 space-y-1.5 pl-4 list-disc">
                <li>Gamma, E., Helm, R., Johnson, R., &amp; Vlissides, J. (1994). <em>Design Patterns: Elements of Reusable Object-Oriented Software</em>. Addison-Wesley.</li>
                <li>Freeman, E., &amp; Robson, E. (2020). <em>Head First Design Patterns: Building Extensible and Maintainable Object-Oriented Software</em> (2nd ed.). O'Reilly Media.</li>
                <li>Martin, R. C. (2017). <em>Clean Architecture: A Craftsman's Guide to Software Structure and Design</em>. Prentice Hall.</li>
                <li>Sommerville, I. (2015). <em>Software Engineering</em> (10th ed.). Pearson.</li>
              </ul>
            </div>
          </div>
        `
      }
    ];

    let currentSlideIndex = 0;
    let speakerNotesOpen = false;

    function renderSlide() {
      const slide = slidesData[currentSlideIndex];
      const contentEl = document.getElementById('slide-content');
      contentEl.classList.remove('slide-fade');
      void contentEl.offsetWidth; // trigger reflow
      contentEl.classList.add('slide-fade');
      contentEl.innerHTML = slide.render();

      document.getElementById('slide-part-label').textContent = slide.part;
      document.getElementById('slide-counter').textContent = `الشريحة ${slide.id} من ${slidesData.length}`;
      document.getElementById('slide-progress-bar').style.width = `${((currentSlideIndex + 1) / slidesData.length) * 100}%`;
      document.getElementById('slide-est-time').innerHTML = `<i class="fa-solid fa-stopwatch ml-1"></i> الزمن المقدر: ${slide.estTime}`;

      document.getElementById('speaker-notes-text').innerHTML = slide.speakerNotes;
      document.getElementById('speaker-transition-hint').textContent = slide.transitionHint;

      document.getElementById('btn-prev-slide').disabled = currentSlideIndex === 0;
      document.getElementById('btn-next-slide').disabled = currentSlideIndex === slidesData.length - 1;

      renderSlidePills();
    }

    function renderSlidePills() {
      const container = document.getElementById('slide-pills');
      container.innerHTML = slidesData.map((s, idx) => {
        const active = idx === currentSlideIndex;
        return `
          <button onclick="goToSlide(${idx})" class="px-2.5 py-1 rounded-lg text-xs font-semibold whitespace-nowrap transition ${
            active ? 'bg-teal-600 text-white' : 'bg-slate-800/80 text-slate-400 hover:bg-slate-800 hover:text-slate-200'
          }">
            ${s.id}. ${s.title.split('—')[0].split(':')[0].trim().slice(0, 22)}
          </button>
        `;
      }).join('');
    }

    function nextSlide() {
      if (currentSlideIndex < slidesData.length - 1) {
        currentSlideIndex++;
        renderSlide();
      }
    }

    function prevSlide() {
      if (currentSlideIndex > 0) {
        currentSlideIndex--;
        renderSlide();
      }
    }

    function goToSlide(idx) {
      currentSlideIndex = idx;
      renderSlide();
    }

    function toggleSpeakerNotes() {
      speakerNotesOpen = !speakerNotesOpen;
      const stage = document.getElementById('slide-stage-wrapper');
      const panel = document.getElementById('speaker-notes-panel');
      const btn = document.getElementById('notes-toggle-btn');
      if (speakerNotesOpen) {
        stage.classList.remove('lg:col-span-12');
        stage.classList.add('lg:col-span-8');
        panel.classList.remove('hidden');
        btn.classList.add('bg-amber-500', 'text-slate-950');
      } else {
        stage.classList.remove('lg:col-span-8');
        stage.classList.add('lg:col-span-12');
        panel.classList.add('hidden');
        btn.classList.remove('bg-amber-500', 'text-slate-950');
      }
    }

    // Keyboard navigation for slides
    document.addEventListener('keydown', (e) => {
      if (document.getElementById('view-slides').classList.contains('hidden')) return;
      if (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA') return;
      if (e.key === 'ArrowLeft') nextSlide(); // RTL next is Left arrow
      if (e.key === 'ArrowRight') prevSlide(); // RTL prev is Right arrow
    });

    // =========================================================================
    // 2. 15-MINUTE LECTURE TIMER
    // =========================================================================
    let timerSeconds = 15 * 60;
    let timerInterval = null;

    function updateTimerDisplay() {
      const mins = Math.floor(timerSeconds / 60).toString().padStart(2, '0');
      const secs = (timerSeconds % 60).toString().padStart(2, '0');
      const el = document.getElementById('timer-display');
      el.textContent = `${mins}:${secs}`;
      if (timerSeconds <= 120) {
        el.classList.add('text-amber-400');
      } else {
        el.classList.remove('text-amber-400');
      }
    }

    function toggleTimer() {
      const btn = document.getElementById('timer-btn');
      if (timerInterval) {
        clearInterval(timerInterval);
        timerInterval = null;
        btn.innerHTML = '<i class="fa-solid fa-play"></i>';
      } else {
        btn.innerHTML = '<i class="fa-solid fa-pause"></i>';
        timerInterval = setInterval(() => {
          if (timerSeconds > 0) {
            timerSeconds--;
            updateTimerDisplay();
          } else {
            clearInterval(timerInterval);
            timerInterval = null;
            btn.innerHTML = '<i class="fa-solid fa-play"></i>';
          }
        }, 1000);
      }
    }

    function resetTimer() {
      clearInterval(timerInterval);
      timerInterval = null;
      timerSeconds = 15 * 60;
      document.getElementById('timer-btn').innerHTML = '<i class="fa-solid fa-play"></i>';
      updateTimerDisplay();
    }

    // =========================================================================
    // 3. MODE SWITCHER (Slides vs Labs)
    // =========================================================================
    function switchMode(mode) {
      const views = ['slides', 'lab-strategy', 'lab-coupling', 'lab-explorer'];
      views.forEach((v) => {
        const section = document.getElementById(`view-${v}`);
        const btn = document.getElementById(`tab-${v}`);
        if (v === mode) {
          section.classList.remove('hidden');
          section.classList.add('flex');
          btn.classList.add('bg-teal-600', 'text-white');
          btn.classList.remove('text-slate-300', 'hover:bg-slate-800');
        } else {
          section.classList.add('hidden');
          section.classList.remove('flex');
          btn.classList.remove('bg-teal-600', 'text-white');
          btn.classList.add('text-slate-300', 'hover:bg-slate-800');
        }
      });
    }

    // =========================================================================
    // 4. INTERACTIVE STRATEGY PATTERN SIMULATOR
    // =========================================================================
    let strategyArch = 'after'; // 'before' | 'after'
    let selectedStrategy = 'credit';
    let selectedCodeLang = 'java';

    const strategiesInfo = {
      credit: {
        className: 'CreditCardStrategy',
        label: 'البطاقة الائتمانية',
        calc: (amt) => +(amt * 1.025).toFixed(2),
        feeText: '2.5% عمولة معالجة'
      },
      paypal: {
        className: 'PayPalStrategy',
        label: 'باي بال',
        calc: (amt) => +(amt * 1.018 + 1.5).toFixed(2),
        feeText: '1.8% + $1.50'
      },
      crypto: {
        className: 'CryptoStrategy',
        label: 'العملات الرقمية',
        calc: (amt) => +(amt + 0.8).toFixed(2),
        feeText: '$0.80 رسوم شبكة ثابتة'
      },
      express: {
        className: 'ExpressCODStrategy',
        label: 'الدفع السريع عند الاستلام',
        calc: (amt) => +(amt + 5.0).toFixed(2),
        feeText: '$5.00 رسوم تحصيل'
      }
    };

    function setStrategyArch(arch) {
      strategyArch = arch;
      const btnBefore = document.getElementById('btn-arch-before');
      const btnAfter = document.getElementById('btn-arch-after');
      const badge = document.getElementById('arch-ocp-badge');

      if (arch === 'before') {
        btnBefore.className = 'px-4 py-2 rounded-lg text-sm font-bold transition bg-amber-600 text-white';
        btnAfter.className = 'px-4 py-2 rounded-lg text-sm font-bold transition text-slate-400 hover:text-white';
        badge.className = 'text-xs px-3 py-1 rounded-full bg-amber-500/15 text-amber-300 border border-amber-500/30 font-semibold';
        badge.textContent = 'انتهاك OCP: كل خوارزمية تتطلب تعديل CheckoutProcessor';
      } else {
        btnAfter.className = 'px-4 py-2 rounded-lg text-sm font-bold transition bg-teal-600 text-white';
        btnBefore.className = 'px-4 py-2 rounded-lg text-sm font-bold transition text-slate-400 hover:text-white';
        badge.className = 'text-xs px-3 py-1 rounded-full bg-teal-500/15 text-teal-300 border border-teal-500/30 font-semibold';
        badge.textContent = 'ممتثل لمبدأ OCP: صنف Context مغلق أمام التعديل';
      }
      renderStrategyLabVisuals(false);
    }

    function selectStrategy(key) {
      selectedStrategy = key;
      document.querySelectorAll('.strat-opt-btn').forEach((btn) => {
        btn.classList.remove('border-teal-500', 'bg-teal-500/15');
        btn.classList.add('border-slate-800', 'bg-slate-900');
      });
      const activeBtn = document.getElementById(`strat-opt-${key}`);
      activeBtn.classList.remove('border-slate-800', 'bg-slate-900');
      activeBtn.classList.add('border-teal-500', 'bg-teal-500/15');
      renderStrategyLabVisuals(false);
    }

    function setCodeLang(lang) {
      selectedCodeLang = lang;
      const btnJava = document.getElementById('code-lang-java');
      const btnPy = document.getElementById('code-lang-python');
      if (lang === 'java') {
        btnJava.className = 'px-3 py-1 rounded text-xs font-semibold bg-teal-600 text-white en-term';
        btnPy.className = 'px-3 py-1 rounded text-xs font-semibold text-slate-400 hover:text-white en-term';
      } else {
        btnPy.className = 'px-3 py-1 rounded text-xs font-semibold bg-teal-600 text-white en-term';
        btnJava.className = 'px-3 py-1 rounded text-xs font-semibold text-slate-400 hover:text-white en-term';
      }
      renderStrategyCode();
    }

    function renderStrategyCode() {
      const viewer = document.getElementById('strategy-code-viewer');
      const strat = strategiesInfo[selectedStrategy];

      if (strategyArch === 'before') {
        if (selectedCodeLang === 'java') {
          viewer.textContent = `// ❌ قبل التطبيق: اقتران وثيق وانتهاك لمبدأ Open/Closed
public class CheckoutProcessor {
    public double processPayment(String type, double amount) {
        if (type.equals("credit")) {
            return amount * 1.025; // CreditCard
        } else if (type.equals("paypal")) {
            return (amount * 1.018) + 1.50; // PayPal
        } else if (type.equals("crypto")) {
            return amount + 0.80; // Crypto
        } else if (type.equals("express")) {
            // ⚠️ اضطررنا لفتح وتعديل هذا الصنف لإضافة Express!
            return amount + 5.00;
        }
        throw new IllegalArgumentException("Unsupported method");
    }
}`;
        } else {
          viewer.textContent = `# ❌ قبل التطبيق: تضخم الجمل الشرطية داخل دالة واحدة
class CheckoutProcessor:
    def process_payment(self, method: str, amount: float) -> float:
        if method == "credit":
            return amount * 1.025
        elif method == "paypal":
            return (amount * 1.018) + 1.50
        elif method == "crypto":
            return amount + 0.80
        elif method == "express":
            # ⚠️ كل ميزة جديدة تجبرنا على تعديل هذا الصنف
            return amount + 5.00
        raise ValueError("Unsupported method")`;
        }
      } else {
        if (selectedCodeLang === 'java') {
          viewer.textContent = `// ✅ بعد التطبيق: فصل الخوارزميات عبر واجهة Strategy
public interface PaymentStrategy {
    double pay(double amount);
}

public class ${strat.className} implements PaymentStrategy {
    public double pay(double amount) { /* ${strat.feeText} */ }
}

// صنف السياق مغلق أمام التعديل ومفتوح للتوسع (OCP)
public class CheckoutContext {
    private PaymentStrategy strategy;
    public void setStrategy(PaymentStrategy s) { this.strategy = s; }
    public double executeCheckout(double amount) {
        return strategy.pay(amount); // تفويض ديناميكي
    }
}`;
        } else {
          viewer.textContent = `# ✅ بعد التطبيق: في Python الدوال كائنات من الدرجة الأولى
from typing import Callable

# كل استراتيجية دالة مستقلة دون الحاجة لتعديل السياق
def ${selectedStrategy}_strategy(amount: float) -> float:
    # ${strat.feeText}
    ...

class CheckoutContext:
    def __init__(self, strategy: Callable[[float], float]):
        self._strategy = strategy

    def execute_checkout(self, amount: float) -> float:
        return self._strategy(amount)  # تفويض مرن وقت التشغيل`;
        }
      }
    }

    function renderStrategyLabVisuals(animateActive) {
      const canvas = document.getElementById('uml-interactive-canvas');
      const strat = strategiesInfo[selectedStrategy];

      if (strategyArch === 'before') {
        canvas.innerHTML = `
          <div class="w-full max-w-md bg-slate-900 border-2 ${animateActive ? 'border-amber-400 bug-shake' : 'border-amber-500/50'} rounded-xl p-4 code-block">
            <div class="flex items-center justify-between border-b border-slate-800 pb-2 mb-2">
              <span class="font-bold text-amber-300 text-sm">CheckoutProcessor (Monolithic Class)</span>
              <span class="text-xs bg-amber-500/20 text-amber-300 px-2 py-0.5 rounded">High Coupling</span>
            </div>
            <div class="space-y-1.5 text-xs">
              <p class="${selectedStrategy === 'credit' ? 'text-amber-300 font-bold bg-amber-500/10 px-2 py-1 rounded' : 'text-slate-400'}">if (type == "credit") -> CreditCard logic</p>
              <p class="${selectedStrategy === 'paypal' ? 'text-amber-300 font-bold bg-amber-500/10 px-2 py-1 rounded' : 'text-slate-400'}">else if (type == "paypal") -> PayPal logic</p>
              <p class="${selectedStrategy === 'crypto' ? 'text-amber-300 font-bold bg-amber-500/10 px-2 py-1 rounded' : 'text-slate-400'}">else if (type == "crypto") -> Crypto logic</p>
              <p class="${selectedStrategy === 'express' ? 'text-amber-300 font-bold bg-amber-500/10 px-2 py-1 rounded' : 'text-slate-400'}">else if (type == "express") -> Express logic [Modified!]</p>
            </div>
          </div>
        `;
      } else {
        const cards = [
          { key: 'credit', name: 'CreditCardStrategy' },
          { key: 'paypal', name: 'PayPalStrategy' },
          { key: 'crypto', name: 'CryptoStrategy' },
          { key: 'express', name: 'ExpressCODStrategy' }
        ];
        canvas.innerHTML = `
          <div class="w-full flex flex-col gap-4 code-block">
            <div class="flex flex-wrap items-center justify-center gap-4">
              <div class="bg-slate-900 border-2 ${animateActive ? 'border-teal-400 pulse-active' : 'border-slate-600'} rounded-xl px-4 py-3 text-center">
                <p class="text-xs font-bold text-white">CheckoutContext</p>
                <p class="text-[11px] text-slate-400 mt-1">- strategy: PaymentStrategy</p>
              </div>
              <div class="flex items-center text-teal-400 text-xs font-bold">
                <span>◇── delegates ──▶</span>
              </div>
              <div class="bg-teal-950/60 border-2 border-teal-400 rounded-xl px-4 py-3 text-center">
                <p class="text-[11px] text-teal-300">«interface»</p>
                <p class="text-xs font-bold text-white">PaymentStrategy</p>
                <p class="text-[11px] text-teal-200 mt-0.5">+ pay(amount)</p>
              </div>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 pt-2 border-t border-slate-800">
              ${cards.map(c => {
                const isSelected = c.key === selectedStrategy;
                return `
                  <div class="p-2.5 rounded-lg border text-center transition ${
                    isSelected
                      ? 'bg-teal-500/20 border-teal-400 text-white ' + (animateActive ? 'pulse-active' : '')
                      : 'bg-slate-900/70 border-slate-800 text-slate-400'
                  }">
                    <p class="text-[11px] font-bold truncate">${c.name}</p>
                    <p class="text-[10px] mt-0.5 ${isSelected ? 'text-teal-300' : 'text-slate-500'}">${isSelected ? '● Active Target' : 'Implements'}</p>
                  </div>
                `;
              }).join('')}
            </div>
          </div>
        `;
      }
      renderStrategyCode();
    }

    function runStrategySimulation() {
      const amtInput = parseFloat(document.getElementById('strategy-amount').value);
      const amount = isNaN(amtInput) || amtInput <= 0 ? 100 : amtInput;
      const strat = strategiesInfo[selectedStrategy];
      const total = strat.calc(amount);

      renderStrategyLabVisuals(true);

      const logEl = document.getElementById('sim-log-text');
      if (strategyArch === 'before') {
        logEl.innerHTML = `
          <span class="text-amber-300 font-bold">[تحذير معماري]</span> قام <span class="en-term">CheckoutProcessor</span> بفحص سلسلة الشروط الداخلية لتنفيذ <strong>${strat.label}</strong>.<br/>
          المبلغ الأساسي: <span class="en-term">$${amount.toFixed(2)}</span> ← الإجمالي: <span class="en-term text-white font-bold">$${total.toFixed(2)}</span> (${strat.feeText}).<br/>
          <span class="text-slate-400">ملاحظة: أي تعديل هنا يتطلب إعادة اختبار جميع وسائل الدفع الأخرى!</span>
        `;
      } else {
        logEl.innerHTML = `
          <span class="text-teal-300 font-bold">[تفويض نظيف]</span> استدعى <span class="en-term">CheckoutContext</span> الدالة <span class="en-term">strategy.pay(${amount.toFixed(2)})</span> عبر الواجهة المجردة.<br/>
          تولى الكائن <span class="en-term text-teal-300">${strat.className}</span> التنفيذ: الإجمالي = <span class="en-term text-white font-bold">$${total.toFixed(2)}</span> (${strat.feeText}).<br/>
          <span class="text-slate-400">لم يتم لمس أو تعديل سطر واحد داخل CheckoutContext.</span>
        `;
      }
    }

    // =========================================================================
    // 5. INTERACTIVE COUPLING & RIPPLE EFFECT SIMULATOR
    // =========================================================================
    function triggerChangePropagation() {
      // Tightly coupled failure cascade
      const tightSource = document.getElementById('tight-source');
      const tightDep1 = document.getElementById('tight-dep-1');
      const tightDep2 = document.getElementById('tight-dep-2');
      tightSource.classList.add('bg-amber-950/60', 'border-amber-400', 'bug-shake');
      document.getElementById('tight-status-badge').className = 'text-xs px-2.5 py-1 rounded-full bg-amber-500/20 text-amber-300 font-bold';
      document.getElementById('tight-status-badge').textContent = 'الحالة: فشل متسلسل (Cascade Failure)';

      setTimeout(() => {
        tightDep1.classList.add('bg-amber-950/50', 'border-amber-500', 'bug-shake');
        document.getElementById('tight-dep-1-msg').innerHTML = '<span class="text-amber-300 font-bold">خطأ ترجمة! يتطلب إعادة كتابة</span>';
        tightDep2.classList.add('bg-amber-950/50', 'border-amber-500', 'bug-shake');
        document.getElementById('tight-dep-2-msg').innerHTML = '<span class="text-amber-300 font-bold">خطأ ترجمة! يتطلب إعادة كتابة</span>';
        document.getElementById('tight-summary').innerHTML =
          '<strong class="text-amber-400">نتيجة التحليل:</strong> انتشر التعديل عبر 100% من الوحدات المعتمدة بسبب غياب طبقة التجريد.';
      }, 300);

      // Loosely coupled containment
      const looseSource = document.getElementById('loose-source');
      const looseInterface = document.getElementById('loose-interface');
      const looseDep1 = document.getElementById('loose-dep-1');
      const looseDep2 = document.getElementById('loose-dep-2');

      looseSource.classList.add('bg-amber-950/40', 'border-amber-400');
      document.getElementById('loose-status-badge').className = 'text-xs px-2.5 py-1 rounded-full bg-teal-500/20 text-teal-300 font-bold';
      document.getElementById('loose-status-badge').textContent = 'الحالة: تم احتواء التغيير';

      setTimeout(() => {
        looseInterface.classList.add('pulse-active');
        looseDep1.classList.add('border-teal-500/60');
        document.getElementById('loose-dep-1-msg').innerHTML = '<span class="text-teal-300 font-bold">سليم 100% — لم يتأثر</span>';
        looseDep2.classList.add('border-teal-500/60');
        document.getElementById('loose-dep-2-msg').innerHTML = '<span class="text-teal-300 font-bold">سليم 100% — لم يتأثر</span>';
        document.getElementById('loose-summary').innerHTML =
          '<strong class="text-teal-400">نتيجة التحليل:</strong> امتص المحوّل (<span class="en-term">Adapter</span>) التغيير خلف الواجهة الثابتة دون المساس ببقية النظام.';
      }, 300);
    }

    function resetCouplingSim() {
      document.getElementById('tight-source').className = 'w-64 p-3.5 rounded-xl bg-slate-900 border-2 border-amber-500/60 text-center transition-all';
      document.getElementById('tight-dep-1').className = 'p-3.5 rounded-xl bg-slate-900 border border-slate-700 text-center transition-all';
      document.getElementById('tight-dep-2').className = 'p-3.5 rounded-xl bg-slate-900 border border-slate-700 text-center transition-all';
      document.getElementById('tight-dep-1-msg').textContent = 'مرتبط مباشرة بالتنفيذ';
      document.getElementById('tight-dep-2-msg').textContent = 'مرتبط مباشرة بالتنفيذ';
      document.getElementById('tight-status-badge').className = 'text-xs px-2.5 py-1 rounded-full bg-slate-800 text-slate-300';
      document.getElementById('tight-status-badge').textContent = 'الحالة: مستقر مبدئياً';
      document.getElementById('tight-summary').textContent = 'انقر على زر "محاكاة تعديل جذري" لقياس تأثير التغيير على بقية وحدات النظام.';

      document.getElementById('loose-source').className = 'w-64 p-3 rounded-xl bg-slate-900 border-2 border-slate-700 text-center transition-all';
      document.getElementById('loose-interface').className = 'w-72 p-3 rounded-xl bg-teal-950/50 border-2 border-teal-500 text-center transition-all';
      document.getElementById('loose-dep-1').className = 'p-3 rounded-xl bg-slate-900 border border-slate-700 text-center transition-all';
      document.getElementById('loose-dep-2').className = 'p-3 rounded-xl bg-slate-900 border border-slate-700 text-center transition-all';
      document.getElementById('loose-dep-1-msg').textContent = 'معزول عن التفاصيل';
      document.getElementById('loose-dep-2-msg').textContent = 'معزول عن التفاصيل';
      document.getElementById('loose-status-badge').className = 'text-xs px-2.5 py-1 rounded-full bg-slate-800 text-slate-300';
      document.getElementById('loose-status-badge').textContent = 'الحالة: مستقر ومعزول';
      document.getElementById('loose-summary').textContent = 'تعمل الواجهة كحاجز حماية يمنع انتشار التعديلات (Blast Radius Containment).';
    }

    // =========================================================================
    // 6. PATTERN CATALOG & ARCHITECTURAL SCENARIO QUIZ
    // =========================================================================
    const patternsCatalog = [
      {
        name: 'Singleton',
        category: 'Creational',
        catAr: 'إنشائي',
        purpose: 'ضمان نسخة وحيدة من الصنف ونقطة وصول عامة.',
        caution: 'قد يصعّب الاختبارات الوحدوية (Unit Testing) لكونه حالة عامة مشتركة.'
      },
      {
        name: 'Factory Method',
        category: 'Creational',
        catAr: 'إنشائي',
        purpose: 'تفويض إنشاء الكائنات للأصناف الفرعية دون كشف الصنف المحسوس.',
        caution: 'قد يتطلب إنشاء تسلسل هرمي موازٍ من الأصناف.'
      },
      {
        name: 'Abstract Factory',
        category: 'Creational',
        catAr: 'إنشائي',
        purpose: 'إنشاء عائلات متكاملة من الكائنات المترابطة دون تحديد أصنافها.',
        caution: 'إضافة منتج جديد للعائلة يتطلب تعديل واجهة المصنع المجرد.'
      },
      {
        name: 'Builder',
        category: 'Creational',
        catAr: 'إنشائي',
        purpose: 'بناء كائنات معقدة خطوة بخطوة مع إمكانية إنتاج تمثيلات مختلفة.',
        caution: 'يزيد عدد الأصناف إذا كان الكائن بسيطاً ذا معاملات قليلة.'
      },
      {
        name: 'Adapter',
        category: 'Structural',
        catAr: 'هيكلي',
        purpose: 'مواءمة واجهة غير متوافقة مع الواجهة التي يتوقعها النظام.',
        caution: 'استخدامه بكثرة قد يشير لخلل في توحيد الواجهات الأساسية.'
      },
      {
        name: 'Decorator',
        category: 'Structural',
        catAr: 'هيكلي',
        purpose: 'إضافة وظائف إضافية للكائن ديناميكياً عبر تغليفه بطبقات متداخلة.',
        caution: 'تتبع الأخطاء عبر طبقات تغليف كثيرة قد يكون معقداً.'
      },
      {
        name: 'Observer',
        category: 'Behavioral',
        catAr: 'سلوكي',
        purpose: 'إشعار مجموعة مشتركين تلقائياً عند تغير حالة الكائن المراقَب.',
        caution: 'عدم إلغاء الاشتراك قد يسبب تسرباً في الذاكرة (Memory Leaks).'
      },
      {
        name: 'Strategy',
        category: 'Behavioral',
        catAr: 'سلوكي',
        purpose: 'تغليف عائلة خوارزميات وجعلها قابلة للتبديل وقت التشغيل.',
        caution: 'يجب أن يكون العميل على دراية بالفروق بين الاستراتيجيات لاختيار الأنسب.'
      }
    ];

    function filterCatalog(cat) {
      document.querySelectorAll('.cat-filter-btn').forEach((btn) => {
        if (btn.dataset.cat === cat) {
          btn.className = 'cat-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-teal-600 text-white';
        } else {
          btn.className = 'cat-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-800 text-slate-300 hover:bg-slate-700';
        }
      });

      const filtered = cat === 'all' ? patternsCatalog : patternsCatalog.filter((p) => p.category === cat);
      const grid = document.getElementById('catalog-grid');
      grid.innerHTML = filtered.map((p) => {
        const badgeColor =
          p.category === 'Creational'
            ? 'bg-teal-500/15 text-teal-300'
            : p.category === 'Structural'
            ? 'bg-amber-500/15 text-amber-300'
            : 'bg-sky-500/15 text-sky-300';
        return `
          <div class="bg-slate-950/90 border border-slate-800 hover:border-slate-700 rounded-xl p-4 flex flex-col justify-between transition">
            <div>
              <div class="flex items-center justify-between mb-2">
                <h3 class="en-term font-bold text-white text-sm">${p.name}</h3>
                <span class="text-[11px] px-2 py-0.5 rounded-full font-semibold ${badgeColor}">${p.catAr}</span>
              </div>
              <p class="text-xs text-slate-300 leading-relaxed mb-2">${p.purpose}</p>
            </div>
            <p class="text-[11px] text-amber-300/90 pt-2 border-t border-slate-800/80">
              <i class="fa-solid fa-triangle-exclamation ml-1"></i> ${p.caution}
            </p>
          </div>
        `;
      }).join('');
    }

    // Critical Thinking Quiz Data
    const quizQuestions = [
      {
        title: 'السيناريو 1: دمج مكتبة خارجية قديمة',
        desc: 'لديك نظام تحليلات مالية يتوقع البيانات بصيغة JSON وفق واجهة محددة، وتريد دمجه مع مزود بيانات قديم يخرج البيانات بصيغة XML بواجهة مختلفة تماماً دون تعديل الكود المصدري للمزود. ما الحل الأنسب؟',
        options: [
          { text: 'تطبيق نمط Adapter لعزل تحويل الواجهة', correct: true },
          { text: 'تطبيق نمط Singleton لتوحيد النسخ', correct: false },
          { text: 'تطبيق نمط Builder لبناء الكائن خطوة بخطوة', correct: false }
        ],
        explanation: 'أحسنت! يعمل نمط Adapter كوسيط يترجم واجهة الصنف غير المتوافق إلى الواجهة التي يتوقعها نظامك دون تعديل المصدر.'
      },
      {
        title: 'السيناريو 2: تجنب الإفراط الهندسي (Overengineering)',
        desc: 'تطور سكريبت صغيراً من 40 سطراً لحساب مساحة المستطيل فقط، ولن يتغير مستقبلاً. يقترح زميلك إنشاء Abstract Factory وStrategy لحساب المساحة. ما التقييم الهندسي السليم؟',
        options: [
          { text: 'ممتاز، يجب تطبيق الأنماط في كل برنامج مهما صغر', correct: false },
          { text: 'إفراط هندسي (Overengineering) يضيف تعقيداً بلا مبرر', correct: true },
          { text: 'يجب استخدام نمط Observer بدلاً منهما', correct: false }
        ],
        explanation: 'دقيق جداً! من أهم مبادئ هندسة البرمجيات تجنب فرض الأنماط عندما تكون المشكلة بسيطة ومستقرة، لأن ذلك يضخم التعقيد بلا فائدة.'
      },
      {
        title: 'السيناريو 3: إشعار وحدات متعددة بتغير سعر السهم',
        desc: 'في منصة تداول، عند تغير سعر سهم معين يجب تحديث الرسم البياني، وإرسال تنبيه للمستخدم، وتسجيل السعر في قاعدة البيانات دون أن يعرف كائن السهم تفاصيل تلك الوحدات. ما النمط الأنسب؟',
        options: [
          { text: 'نمط Observer لفصل الناشر عن المشتركين', correct: true },
          { text: 'نمط Factory Method لإنشاء الأسهم', correct: false },
          { text: 'نمط Adapter لمواءمة الأسعار', correct: false }
        ],
        explanation: 'صحيح! يوفر نمط Observer علاقة (واحد إلى متعدد) تتيح إشعار جميع المشتركين تلقائياً مع الحفاظ على الاقتران المرن.'
      },
      {
        title: 'السيناريو 4: إضافة خصائص ديناميكية لمجرى بيانات',
        desc: 'تريد قراءة ملف، وأحياناً تحتاج إلى ضغط البيانات، وأحياناً تشفيرها، وأحياناً كليهما معاً وقت التشغيل دون إنشاء عشرات الأصناف الفرعية لكل تركيبة. ما النمط الأنسب؟',
        options: [
          { text: 'نمط Singleton', correct: false },
          { text: 'نمط Decorator لتغليف السلوكيات ديناميكياً', correct: true },
          { text: 'نمط Strategy', correct: false }
        ],
        explanation: 'رائع! يتيح نمط Decorator تغليف الكائن بطبقات متداخلة من المسؤوليات (تشفير ثم ضغط) مرونةً وتفادياً لانفجار عدد الأصناف الفرعية.'
      }
    ];

    let currentQuizIdx = 0;
    let quizScore = 0;
    let quizAnswered = false;

    function renderQuiz() {
      const q = quizQuestions[currentQuizIdx];
      quizAnswered = false;
      document.getElementById('quiz-progress').textContent = `السؤال ${currentQuizIdx + 1} من ${quizQuestions.length}`;
      document.getElementById('quiz-scenario-title').textContent = q.title;
      document.getElementById('quiz-scenario-desc').textContent = q.desc;
      document.getElementById('quiz-feedback').classList.add('hidden');

      const optsEl = document.getElementById('quiz-options');
      optsEl.innerHTML = q.options.map((opt, idx) => `
        <button onclick="answerQuiz(${idx})" class="quiz-opt-btn w-full text-right p-3.5 rounded-xl bg-slate-950 border border-slate-800 hover:border-teal-500/50 text-sm text-slate-200 transition">
          ${opt.text}
        </button>
      `).join('');
    }

    function answerQuiz(idx) {
      if (quizAnswered) return;
      quizAnswered = true;
      const q = quizQuestions[currentQuizIdx];
      const chosen = q.options[idx];
      const buttons = document.querySelectorAll('.quiz-opt-btn');

      buttons.forEach((btn, i) => {
        if (q.options[i].correct) {
          btn.classList.remove('border-slate-800', 'bg-slate-950');
          btn.classList.add('border-teal-500', 'bg-teal-500/20', 'text-white', 'font-bold');
        } else if (i === idx) {
          btn.classList.remove('border-slate-800', 'bg-slate-950');
          btn.classList.add('border-amber-500', 'bg-amber-500/20', 'text-amber-200');
        }
      });

      if (chosen.correct) quizScore++;
      document.getElementById('quiz-score-badge').textContent = `النتيجة: ${quizScore} / ${quizQuestions.length}`;

      const fb = document.getElementById('quiz-feedback');
      fb.classList.remove('hidden', 'bg-teal-500/15', 'border-teal-500/40', 'text-teal-200', 'bg-amber-500/15', 'border-amber-500/40', 'text-amber-200');
      if (chosen.correct) {
        fb.classList.add('bg-teal-500/15', 'border', 'border-teal-500/40', 'text-teal-200');
      } else {
        fb.classList.add('bg-amber-500/15', 'border', 'border-amber-500/40', 'text-amber-200');
      }
      fb.innerHTML = `<strong>التحليل الأكاديمي:</strong> ${q.explanation}`;
    }

    function nextQuizQuestion() {
      currentQuizIdx = (currentQuizIdx + 1) % quizQuestions.length;
      if (currentQuizIdx === 0) quizScore = 0;
      document.getElementById('quiz-score-badge').textContent = `النتيجة: ${quizScore} / ${quizQuestions.length}`;
      renderQuiz();
    }

    // =========================================================================
    // INITIALIZE APPLICATION
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      renderSlide();
      renderStrategyLabVisuals(false);
      filterCatalog('all');
      renderQuiz();
    });
  </script>
</body>
</html>
