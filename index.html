<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SISAI｜AI 小說生成與共學平台</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Noto Sans TC (清晰易讀介面) & Noto Serif TC (溫潤閱讀體) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;600;700&family=Noto+Serif+TC:wght@500;600;700&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans TC"', 'system-ui', '-apple-system', 'sans-serif'],
            serif: ['"Noto Serif TC"', 'Georgia', 'serif'],
          },
          colors: {
            paper: '#FAF9F5',
            ink: '#1E293B',
            brand: {
              50: '#EEF2FF',
              100: '#E0E7FF',
              200: '#C7D2FE',
              600: '#4F46E5',
              700: '#4338CA',
              800: '#3730A3',
              900: '#312E81',
            }
          }
        }
      }
    };
  </script>

  <style>
    body {
      background-color: #FAF9F5;
      color: #1E293B;
      -webkit-font-smoothing: antialiased;
    }

    /* 隱藏橫向捲軸（手機版分頁列使用） */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    /* 書籍閱讀排版：適合長輩與所有讀者長時間舒適閱讀 */
    .novel-prose p {
      text-indent: 2em;
      margin-bottom: 1.2em;
      line-height: 2.05;
      letter-spacing: 0.025em;
    }
    .novel-prose p:last-child {
      margin-bottom: 0;
    }

    /* 柔和進場動畫 */
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in {
      animation: fadeIn 0.28s ease-out forwards;
    }

    /* 載入三點動畫 */
    @keyframes bounceDot {
      0%, 80%, 100% { transform: scale(0.6); opacity: 0.35; }
      40% { transform: scale(1); opacity: 1; }
    }
    .dot-1 { animation: bounceDot 1.2s infinite ease-in-out; }
    .dot-2 { animation: bounceDot 1.2s infinite ease-in-out 0.18s; }
    .dot-3 { animation: bounceDot 1.2s infinite ease-in-out 0.36s; }
  </style>
</head>
<body class="font-sans min-h-screen flex flex-col selection:bg-indigo-100 selection:text-indigo-950">

  <!-- ==================== 頂部導覽列 ==================== -->
  <header class="sticky top-0 z-40 bg-[#FAF9F5]/95 backdrop-blur-md border-b border-stone-200/80">
    <div class="max-w-6xl mx-auto px-4 sm:px-6">
      <div class="min-h-16 py-2 flex items-center justify-between gap-3">
        <!-- 左側：SISAI 品牌 Logo -->
        <button onclick="switchTab('studio')" class="flex items-center gap-3 text-left group focus:outline-none shrink-0">
          <div class="w-10 h-10 rounded-2xl bg-indigo-700 text-white flex items-center justify-center shadow-sm group-hover:bg-indigo-800 transition-colors font-serif font-bold text-lg tracking-wider">
            S
          </div>
          <div>
            <div class="font-serif font-bold text-xl tracking-tight text-slate-900 leading-none">SISAI</div>
            <div class="text-[11px] sm:text-xs text-slate-500 mt-1">AI 小說生成與共學平台</div>
          </div>
        </button>

        <!-- 中間：4 大極簡分頁（桌面版） -->
        <nav class="hidden lg:flex items-center gap-1" aria-label="主導覽">
          <button data-tab="studio" onclick="switchTab('studio')" class="nav-tab px-3.5 py-2 rounded-xl text-sm font-medium transition-all">小說創作室</button>
          <button data-tab="shelf" onclick="switchTab('shelf')" class="nav-tab px-3.5 py-2 rounded-xl text-sm font-medium transition-all">範例書架</button>
          <button data-tab="events" onclick="switchTab('events')" class="nav-tab px-3.5 py-2 rounded-xl text-sm font-medium transition-all">工作坊與競賽</button>
          <button data-tab="cart" onclick="switchTab('cart')" class="nav-tab px-3.5 py-2 rounded-xl text-sm font-medium transition-all inline-flex items-center gap-1.5">
            <span>會員與購物車</span>
            <span id="cart-badge-desktop" class="hidden min-w-[18px] h-[18px] px-1 rounded-full bg-indigo-700 text-white text-[11px] font-bold inline-flex items-center justify-center">0</span>
          </button>
        </nav>

        <!-- 右側：連線狀態燈號 + API 設定 + VIP 會員切換 -->
        <!-- 右側：紅／綠連線燈號 + API 設定 + VIP 會員切換 -->
        <div class="flex items-center gap-1.5 sm:gap-2 flex-wrap justify-end">
          <button id="conn-status-pill" onclick="openApiModal()" title="連線狀態指示燈（點擊設定 API）" aria-label="連線狀態指示燈" class="w-8 h-8 sm:w-9 sm:h-9 rounded-full border transition-all flex items-center justify-center cursor-pointer shadow-xs bg-rose-50 border-rose-200 hover:bg-rose-100">
            <span id="conn-status-dot" class="w-3 h-3 rounded-full bg-rose-500 shadow-[0_0_8px_rgba(244,63,94,0.65)]"></span>
          </button>

          <button onclick="openApiModal()" title="輸入 Gemini API Key 與測試連線" class="px-3 py-1.5 sm:py-2 rounded-full text-xs font-bold border border-indigo-200 bg-indigo-50 hover:bg-indigo-100 text-indigo-800 transition-all flex items-center gap-1 cursor-pointer shadow-xs">
            <span>🔑 API 設定</span>
          </button>

          <button id="member-toggle-btn" onclick="toggleDemoMember()" title="課堂報告展示用：一鍵切換訪客與 VIP 會員" class="px-3 py-1.5 sm:py-2 rounded-full text-xs font-semibold border transition-all flex items-center gap-1.5 cursor-pointer shadow-xs">
            <span id="member-dot" class="w-2 h-2 rounded-full bg-emerald-500"></span>
            <span id="member-label">VIP 會員</span>
          </button>
        </div>
      </div>

      <!-- 手機／平板版 4 分頁列 -->
      <div class="lg:hidden flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-3">
        <button data-tab="studio" onclick="switchTab('studio')" class="nav-tab shrink-0 px-3.5 py-2 rounded-xl text-xs font-medium transition-all">小說創作室</button>
        <button data-tab="shelf" onclick="switchTab('shelf')" class="nav-tab shrink-0 px-3.5 py-2 rounded-xl text-xs font-medium transition-all">範例書架</button>
        <button data-tab="events" onclick="switchTab('events')" class="nav-tab shrink-0 px-3.5 py-2 rounded-xl text-xs font-medium transition-all">工作坊與競賽</button>
        <button data-tab="cart" onclick="switchTab('cart')" class="nav-tab shrink-0 px-3.5 py-2 rounded-xl text-xs font-medium transition-all inline-flex items-center gap-1">
          <span>會員與購物車</span>
          <span id="cart-badge-mobile" class="hidden min-w-[18px] h-[18px] px-1 rounded-full bg-indigo-700 text-white text-[10px] font-bold inline-flex items-center justify-center">0</span>
        </button>
      </div>
    </div>
  </header>

  <!-- ==================== 主視圖區域 ==================== -->
  <main class="flex-1 w-full">

    <!-- ================================================================
         分頁 1：小說創作室（首頁・4 大要件點選 ＋ 對話式閱讀、動畫分鏡與預告片）
    ================================================================ -->
    <section id="view-studio" class="app-view max-w-4xl mx-auto px-4 sm:px-6 py-8 sm:py-10 animate-fade-in">
      <!-- 歡迎標語 -->
      <div class="text-center mb-8">
        <span class="inline-flex items-center gap-1.5 px-3.5 py-1 rounded-full bg-indigo-50 border border-indigo-200 text-indigo-800 text-xs sm:text-sm font-medium mb-3">
          ✨ 專為新手與銀髮族設計的直覺創作介面
        </span>
        <h1 class="font-serif text-2xl sm:text-4xl font-bold text-slate-900 tracking-tight mb-2.5">
          點選幾個條件，讓 SISAI 幫你寫小說
        </h1>
        <p class="text-sm sm:text-base text-slate-500">
          不用懂複雜指令，只要依序點選喜歡的劇情、角色、長短與場景，就能輕鬆創作專屬故事與電影預告片。
        </p>
      </div>

      <!-- 核心設定卡片 -->
      <div class="bg-white rounded-3xl border border-stone-200/90 shadow-sm p-5 sm:p-8 space-y-8">

        <!-- 步驟 1｜何種劇情 -->
        <div>
          <div class="flex items-center justify-between gap-2 mb-3">
            <h2 class="text-base sm:text-lg font-bold text-slate-900 flex items-center gap-2">
              <span class="w-7 h-7 rounded-full bg-indigo-700 text-white text-sm font-bold inline-flex items-center justify-center">1</span>
              <span>何種劇情</span>
              <span class="text-xs font-normal text-slate-400">（可複選，也可自填其他題材）</span>
            </h2>
          </div>
          <div id="genre-chips" class="flex flex-wrap gap-2.5"></div>
          <!-- 其他（自填）輸入區 -->
          <div class="mt-3 flex flex-col sm:flex-row gap-2">
            <input
              id="custom-genre-input"
              type="text"
              placeholder="＋ 其他劇情（自填，例如：歷史穿越、商戰推理、家族回憶錄）"
              oninput="updateLivePrompt()"
              onkeydown="if(event.key==='Enter'){ event.preventDefault(); addCustomTag('genre'); }"
              class="flex-1 rounded-2xl border border-stone-200 bg-[#FAF9F5] px-4 py-2.5 text-sm sm:text-base text-slate-800 placeholder:text-slate-400 focus:border-indigo-600 focus:bg-white focus:outline-none transition-colors"
            />
            <button type="button" onclick="addCustomTag('genre')" class="px-4 py-2.5 rounded-2xl bg-stone-100 hover:bg-indigo-50 text-slate-700 hover:text-indigo-800 font-semibold text-sm transition-colors shrink-0">
              ＋ 加入標籤
            </button>
          </div>
        </div>

        <hr class="border-stone-100" />

        <!-- 步驟 2｜角色設定 -->
        <div>
          <div class="flex items-center justify-between gap-2 mb-3">
            <h2 class="text-base sm:text-lg font-bold text-slate-900 flex items-center gap-2">
              <span class="w-7 h-7 rounded-full bg-indigo-700 text-white text-sm font-bold inline-flex items-center justify-center">2</span>
              <span>角色設定</span>
              <span class="text-xs font-normal text-slate-400">（可多選主角與配角，也可自填）</span>
            </h2>
          </div>
          <div id="char-chips" class="flex flex-wrap gap-2.5"></div>
          <!-- 其他（自填）輸入區 -->
          <div class="mt-3 flex flex-col sm:flex-row gap-2">
            <input
              id="custom-char-input"
              type="text"
              placeholder="＋ 其他角色（自填，例如：退休教授、神秘咖啡師、愛貓高中生）"
              oninput="updateLivePrompt()"
              onkeydown="if(event.key==='Enter'){ event.preventDefault(); addCustomTag('char'); }"
              class="flex-1 rounded-2xl border border-stone-200 bg-[#FAF9F5] px-4 py-2.5 text-sm sm:text-base text-slate-800 placeholder:text-slate-400 focus:border-indigo-600 focus:bg-white focus:outline-none transition-colors"
            />
            <button type="button" onclick="addCustomTag('char')" class="px-4 py-2.5 rounded-2xl bg-stone-100 hover:bg-indigo-50 text-slate-700 hover:text-indigo-800 font-semibold text-sm transition-colors shrink-0">
              ＋ 加入角色
            </button>
          </div>
        </div>

        <hr class="border-stone-100" />

        <!-- 步驟 3｜小說長短與章節設定 -->
        <div>
          <h2 class="text-base sm:text-lg font-bold text-slate-900 flex items-center gap-2 mb-3">
            <span class="w-7 h-7 rounded-full bg-indigo-700 text-white text-sm font-bold inline-flex items-center justify-center">3</span>
            <span>小說長短與章節設定</span>
          </h2>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <button type="button" data-length="short" onclick="selectLength('short')" class="length-card text-left p-4 rounded-2xl border-2 transition-all">
              <div class="font-bold text-base text-slate-900">短篇小說</div>
              <div class="text-xs sm:text-sm text-slate-500 mt-1">單篇完整完結，約 600–800 字</div>
            </button>
            <button type="button" data-length="medium" onclick="selectLength('medium')" class="length-card text-left p-4 rounded-2xl border-2 transition-all">
              <div class="font-bold text-base text-slate-900">中篇小說</div>
              <div class="text-xs sm:text-sm text-slate-500 mt-1">多章節連載，預設 3–5 章</div>
            </button>
            <button type="button" data-length="long" onclick="selectLength('long')" class="length-card text-left p-4 rounded-2xl border-2 transition-all">
              <div class="font-bold text-base text-slate-900">長篇小說</div>
              <div class="text-xs sm:text-sm text-slate-500 mt-1">史詩連載，預設 10 章以上</div>
            </button>
          </div>

          <!-- 預計章節數選擇器（選擇中篇或長篇時顯示） -->
          <div id="chapter-config-box" class="hidden mt-4 p-4 rounded-2xl bg-[#FAF9F5] border border-stone-200 animate-fade-in">
            <div class="flex flex-wrap items-center justify-between gap-3">
              <span class="text-sm font-semibold text-slate-700">預計章節數：</span>
              <div class="flex flex-wrap items-center gap-2">
                <button type="button" onclick="setTotalChapters(3)" class="chap-btn px-3.5 py-1.5 rounded-xl text-sm font-medium border transition-colors" data-chap="3">3 章</button>
                <button type="button" onclick="setTotalChapters(5)" class="chap-btn px-3.5 py-1.5 rounded-xl text-sm font-medium border transition-colors" data-chap="5">5 章</button>
                <button type="button" onclick="setTotalChapters(8)" class="chap-btn px-3.5 py-1.5 rounded-xl text-sm font-medium border transition-colors" data-chap="8">8 章</button>
                <button type="button" onclick="setTotalChapters(12)" class="chap-btn px-3.5 py-1.5 rounded-xl text-sm font-medium border transition-colors" data-chap="12">12 章</button>
                <div class="flex items-center gap-1.5 ml-1">
                  <label for="custom-chapter-num" class="text-xs sm:text-sm text-slate-500">自訂</label>
                  <input
                    id="custom-chapter-num"
                    type="number"
                    min="2"
                    max="100"
                    value="5"
                    oninput="handleCustomChapterInput(this.value)"
                    class="w-16 rounded-xl border border-stone-300 bg-white px-2.5 py-1.5 text-sm text-center font-semibold text-slate-800 focus:border-indigo-600 focus:outline-none"
                  />
                  <span class="text-xs sm:text-sm text-slate-500">章</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <hr class="border-stone-100" />

        <!-- 步驟 4｜時空場景之選擇（年代、地點、背景與氛圍） -->
        <div>
          <h2 class="text-base sm:text-lg font-bold text-slate-900 flex items-center gap-2 mb-4">
            <span class="w-7 h-7 rounded-full bg-indigo-700 text-white text-sm font-bold inline-flex items-center justify-center">4</span>
            <span>時空場景之選擇</span>
            <span class="text-xs font-normal text-slate-400">（點選快捷按鈕或自由輸入）</span>
          </h2>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <!-- 年代 -->
            <div class="p-4 rounded-2xl bg-[#FAF9F5] border border-stone-200/80 flex flex-col justify-between">
              <div>
                <label for="era-input" class="block text-sm font-bold text-slate-800 mb-2.5">⏳ 年代</label>
                <div id="era-chips" class="flex flex-wrap gap-1.5 mb-3"></div>
              </div>
              <input
                id="era-input"
                type="text"
                placeholder="自由輸入年代（如：1980年代）"
                oninput="updateLivePrompt()"
                class="w-full rounded-xl border border-stone-200 bg-white px-3 py-2 text-sm text-slate-800 focus:border-indigo-600 focus:outline-none"
              />
            </div>

            <!-- 地點 -->
            <div class="p-4 rounded-2xl bg-[#FAF9F5] border border-stone-200/80 flex flex-col justify-between">
              <div>
                <label for="location-input" class="block text-sm font-bold text-slate-800 mb-2.5">📍 地點</label>
                <div id="location-chips" class="flex flex-wrap gap-1.5 mb-3"></div>
              </div>
              <input
                id="location-input"
                type="text"
                placeholder="自由輸入地點（如：板橋老茶館）"
                oninput="updateLivePrompt()"
                class="w-full rounded-xl border border-stone-200 bg-white px-3 py-2 text-sm text-slate-800 focus:border-indigo-600 focus:outline-none"
              />
            </div>

            <!-- 背景與氛圍 -->
            <div class="p-4 rounded-2xl bg-[#FAF9F5] border border-stone-200/80 flex flex-col justify-between">
              <div>
                <label for="mood-input" class="block text-sm font-bold text-slate-800 mb-2.5">🎨 背景與氛圍</label>
                <div id="mood-chips" class="flex flex-wrap gap-1.5 mb-3"></div>
              </div>
              <input
                id="mood-input"
                type="text"
                placeholder="自由輸入氛圍（如：幽默輕鬆）"
                oninput="updateLivePrompt()"
                class="w-full rounded-xl border border-stone-200 bg-white px-3 py-2 text-sm text-slate-800 focus:border-indigo-600 focus:outline-none"
              />
            </div>
          </div>
        </div>

        <hr class="border-stone-100" />

        <!-- 步驟 5｜一句話補充想法 ＋ 即時 Prompt 界定 ＋ 開始生成 -->
        <div>
          <h2 class="text-base sm:text-lg font-bold text-slate-900 flex items-center gap-2 mb-3">
            <span class="w-7 h-7 rounded-full bg-indigo-700 text-white text-sm font-bold inline-flex items-center justify-center">5</span>
            <span>一句話補充想法</span>
            <span class="text-xs font-normal text-slate-400">（選填，直接按下方按鈕也能生成）</span>
          </h2>

          <textarea
            id="idea-input"
            rows="2"
            oninput="updateLivePrompt()"
            placeholder="還想加入什麼特別的情節或開場？（選填，也可直接按生成）"
            class="w-full resize-none rounded-2xl border border-stone-200 bg-[#FAF9F5] px-4 py-3 text-sm sm:text-base text-slate-800 placeholder:text-slate-400 focus:border-indigo-600 focus:bg-white focus:outline-none leading-relaxed transition-colors"
          ></textarea>

          <!-- 3 個一鍵帶入靈感範例 -->
          <div class="mt-3 flex flex-wrap items-center gap-2">
            <span class="text-xs text-slate-400">靈感範例：</span>
            <button type="button" onclick="applyQuickPreset(0)" class="px-3 py-1.5 rounded-full bg-white hover:bg-indigo-50 border border-stone-200 hover:border-indigo-300 text-xs sm:text-sm text-slate-600 hover:text-indigo-800 transition-all">
              老師與乞丐在古寺討論人生
            </button>
            <button type="button" onclick="applyQuickPreset(1)" class="px-3 py-1.5 rounded-full bg-white hover:bg-indigo-50 border border-stone-200 hover:border-indigo-300 text-xs sm:text-sm text-slate-600 hover:text-indigo-800 transition-all">
              未來太空站的王子與律師
            </button>
            <button type="button" onclick="applyQuickPreset(2)" class="px-3 py-1.5 rounded-full bg-white hover:bg-indigo-50 border border-stone-200 hover:border-indigo-300 text-xs sm:text-sm text-slate-600 hover:text-indigo-800 transition-all">
              民國江湖俠客的雨夜重逢
            </button>
          </div>

          <!-- 即時 AI 指令界定區（可收折展開） -->
          <div class="mt-5 rounded-2xl border border-indigo-100 bg-indigo-50/40 overflow-hidden">
            <button
              type="button"
              onclick="toggleLivePromptBox()"
              class="w-full px-4 py-3 flex items-center justify-between text-left text-xs sm:text-sm font-semibold text-indigo-900 hover:bg-indigo-50 transition-colors"
            >
              <span>📋 查看系統自動界定的 AI 生成指令（Prompt）</span>
              <span id="prompt-toggle-arrow" class="text-indigo-600 text-xs">展開 ▼</span>
            </button>
            <div id="live-prompt-box" class="hidden px-4 pb-4">
              <pre id="live-prompt-preview" class="p-4 rounded-xl bg-slate-900 text-slate-100 text-xs sm:text-sm leading-relaxed whitespace-pre-wrap font-mono overflow-x-auto"></pre>
            </div>
          </div>

          <!-- 開始生成大按鈕 -->
          <div class="mt-6 flex flex-col sm:flex-row items-center justify-between gap-3">
            <button type="button" onclick="resetAllSettings()" class="text-sm text-slate-400 hover:text-slate-700 px-3 py-2 rounded-xl transition-colors">
              重設所有條件
            </button>
            <button
              id="generate-main-btn"
              type="button"
              onclick="handleStartGenerate()"
              class="w-full sm:w-auto px-8 py-4 rounded-2xl bg-indigo-700 hover:bg-indigo-800 active:scale-[0.99] text-white font-bold text-base sm:text-lg shadow-md hover:shadow-lg transition-all flex items-center justify-center gap-2.5"
            >
              <span>✨ 開始生成小說</span>
            </button>
          </div>
        </div>
      </div>

      <!-- ==================== 生成結果與互動續寫區 ==================== -->
      <div id="result-section" class="hidden mt-10 space-y-6 animate-fade-in">
        <div class="flex items-center justify-between">
          <h2 class="font-serif text-xl sm:text-2xl font-bold text-slate-900 flex items-center gap-2">
            <span>📖 您的專屬小說作品</span>
          </h2>
          <span id="story-progress-badge" class="px-3.5 py-1.5 rounded-full bg-indigo-100 text-indigo-800 text-xs sm:text-sm font-bold"></span>
        </div>

        <!-- 章節卡片列表（對話式閱讀流） -->
        <div id="chapters-container" class="space-y-6"></div>

        <!-- 載入中提示卡片 -->
        <div id="generating-indicator" class="hidden bg-white rounded-3xl border border-stone-200 p-6 shadow-xs">
          <div class="flex items-center gap-3 text-slate-600 text-sm sm:text-base">
            <div class="flex items-center gap-1.5">
              <span class="w-2.5 h-2.5 rounded-full bg-indigo-700 dot-1"></span>
              <span class="w-2.5 h-2.5 rounded-full bg-indigo-500 dot-2"></span>
              <span class="w-2.5 h-2.5 rounded-full bg-indigo-400 dot-3"></span>
            </div>
            <span id="generating-status-text">SISAI 正在為您構思起承轉合與精彩章節...</span>
          </div>
        </div>

        <!-- 對話式微調／續寫控制面板 -->
        <div id="followup-panel" class="bg-white rounded-3xl border border-indigo-200/80 shadow-sm p-5 sm:p-6 space-y-4">
          <div class="flex flex-wrap items-center gap-2">
            <button type="button" onclick="openTrailerForCurrentStory()" class="px-4 py-2.5 rounded-xl bg-gradient-to-r from-indigo-700 via-indigo-600 to-amber-600 hover:from-indigo-800 hover:to-amber-700 text-white text-sm font-bold shadow-sm hover:shadow-md transition-all flex items-center gap-1.5">
              <span>🎬 生成作品預告片</span>
            </button>
            <button id="btn-next-chapter" type="button" onclick="handleNextChapter()" class="px-4 py-2.5 rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white text-sm font-semibold transition-colors">
              ➡️ 生成下一章
            </button>
            <button type="button" onclick="handleConvertStoryboard()" class="px-4 py-2.5 rounded-xl bg-amber-50 hover:bg-amber-100 border border-amber-300 text-amber-900 text-sm font-semibold transition-colors">
              🎞️ 轉為動畫分鏡腳本
            </button>
            <button type="button" onclick="copyFullStory()" class="px-4 py-2.5 rounded-xl bg-stone-100 hover:bg-stone-200 text-slate-700 text-sm font-medium transition-colors">
              📋 複製內容
            </button>
            <button type="button" onclick="downloadFullStory()" class="px-4 py-2.5 rounded-xl bg-stone-100 hover:bg-stone-200 text-slate-700 text-sm font-medium transition-colors">
              💾 下載 .txt
            </button>
            <button type="button" onclick="sendStoryToContest()" class="px-4 py-2.5 rounded-xl bg-white hover:bg-indigo-50 border border-indigo-300 text-indigo-800 text-sm font-semibold transition-colors">
              🏆 投稿書局競賽
            </button>
          </div>

          <!-- 對話式微調輸入框 -->
          <div class="flex flex-col sm:flex-row gap-2 pt-2 border-t border-stone-100">
            <input
              id="followup-input"
              type="text"
              placeholder="想微調或續寫什麼？例如：「主角突然發現秘密」、「氣氛改溫馨一點」、「加入幽默對話」..."
              onkeydown="if(event.key==='Enter'){ event.preventDefault(); handleFollowupSubmit(); }"
              class="flex-1 rounded-2xl border border-stone-200 bg-[#FAF9F5] px-4 py-3 text-sm sm:text-base text-slate-800 focus:border-indigo-600 focus:bg-white focus:outline-none"
            />
            <button type="button" onclick="handleFollowupSubmit()" class="px-6 py-3 rounded-2xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm sm:text-base transition-colors shrink-0">
              送出微調／續寫
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ================================================================
         分頁 2：範例書架（A. 各類小說範例導讀・無版權爭議）
    ================================================================ -->
    <section id="view-shelf" class="app-view hidden max-w-5xl mx-auto px-4 sm:px-6 py-8 sm:py-10 animate-fade-in">
      <div class="mb-8">
        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-semibold mb-3">
          <span>✨ 全站範例皆由 SISAI 原創生成・100% 無版權爭議</span>
        </div>
        <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900">各類 AI 小說範例導讀書架</h2>
        <p class="text-sm sm:text-base text-slate-500 mt-1.5">
          收錄科幻、愛情、武打、宗教寓言、懸疑推理 5 大類型原創範例。點開可閱讀全文、拆解起承轉合、觀看預告片，並一鍵套用設定去創作。
        </p>
      </div>

      <div id="shelf-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>
    </section>

    <!-- ================================================================
         分頁 3：工作坊與競賽（C. 教育訓練 ＆ D. 書局聯名創意競賽）
    ================================================================ -->
    <section id="view-events" class="app-view hidden max-w-5xl mx-auto px-4 sm:px-6 py-8 sm:py-10 space-y-12 animate-fade-in">
      <!-- 區塊 C：教育訓練與顧問指導 -->
      <div>
        <div class="mb-6">
          <span class="text-xs sm:text-sm font-semibold text-indigo-700">C. 教育訓練與專屬陪伴</span>
          <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900 mt-1">咖啡廳實作工作坊與寫作顧問</h2>
          <p class="text-sm sm:text-base text-slate-500 mt-1">輕鬆喝杯咖啡，由講師帶您一步步用 SISAI 完成人生第一篇小說初胚。</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <!-- 咖啡廳實作工作坊 -->
          <div class="bg-white rounded-3xl border border-stone-200 p-6 sm:p-7 flex flex-col justify-between shadow-xs hover:border-indigo-300 transition-colors">
            <div>
              <div class="flex items-center justify-between mb-4">
                <span class="px-3 py-1 rounded-full bg-amber-50 text-amber-800 border border-amber-200 text-xs font-semibold">☕ 咖啡廳包場實作</span>
                <span class="text-xs text-slate-400">每月開班・小班互動</span>
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900 mb-2">咖啡廳實作工作坊</h3>
              <p class="text-sm sm:text-base text-slate-600 leading-relaxed mb-5">
                與質感咖啡餐廳合作包場，費用包含<strong>精品咖啡、手作簡餐與專業講師手把手教學</strong>。現場實際操作 SISAI 平台，下課直接帶走您的原創小說初胚！
              </p>
              <div class="flex flex-wrap gap-2 text-xs sm:text-sm text-slate-600 mb-6">
                <span class="px-3 py-1 rounded-xl bg-[#FAF9F5] border border-stone-200">✓ 附精品咖啡與簡餐</span>
                <span class="px-3 py-1 rounded-xl bg-[#FAF9F5] border border-stone-200">✓ 現場完成小說初胚</span>
                <span class="px-3 py-1 rounded-xl bg-[#FAF9F5] border border-stone-200">✓ 銀髮族與新手友善</span>
              </div>
            </div>
            <div class="pt-4 border-t border-stone-100 flex items-center justify-between">
              <div>
                <span class="text-2xl font-bold text-slate-900">NT$500</span>
                <span class="text-xs text-slate-400"> / 場</span>
              </div>
              <button onclick="addToCart('workshop')" class="px-5 py-2.5 rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white text-sm font-semibold transition-colors">
                加入購物車
              </button>
            </div>
          </div>

          <!-- 一對一寫作顧問指導 -->
          <div class="bg-white rounded-3xl border border-stone-200 p-6 sm:p-7 flex flex-col justify-between shadow-xs hover:border-indigo-300 transition-colors">
            <div>
              <div class="flex items-center justify-between mb-4">
                <span class="px-3 py-1 rounded-full bg-indigo-50 text-indigo-800 border border-indigo-200 text-xs font-semibold">🧭 專屬寫作教練</span>
                <span class="text-xs text-slate-400">線上／實體皆可預約</span>
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900 mb-2">一對一寫作顧問指導</h3>
              <p class="text-sm sm:text-base text-slate-600 leading-relaxed mb-5">
                協助您調整小說大綱、潤飾角色對話與掌握進階 AI 詠唱技巧。無論是想寫家族回憶錄、長篇連載或準備投稿書局競賽，都能獲得專屬建議。
              </p>
              <div class="flex flex-wrap gap-2 text-xs sm:text-sm text-slate-600 mb-6">
                <span class="px-3 py-1 rounded-xl bg-[#FAF9F5] border border-stone-200">✓ 大綱與起承轉合健檢</span>
                <span class="px-3 py-1 rounded-xl bg-[#FAF9F5] border border-stone-200">✓ AI 詠唱指令優化</span>
                <span class="px-3 py-1 rounded-xl bg-[#FAF9F5] border border-stone-200">✓ 45 分鐘深度指導</span>
              </div>
            </div>
            <div class="pt-4 border-t border-stone-100 flex items-center justify-between">
              <div>
                <span class="text-2xl font-bold text-slate-900">NT$500</span>
                <span class="text-xs text-slate-400"> / 次</span>
              </div>
              <button onclick="addToCart('advisor')" class="px-5 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold transition-colors">
                加入購物車
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- 區塊 D：書局聯名 AI 小說創意競賽 ＋ 線上投稿表單 -->
      <div class="bg-white rounded-3xl border border-stone-200 p-6 sm:p-8 shadow-xs">
        <div class="mb-6">
          <span class="inline-flex items-center gap-1.5 px-3.5 py-1 rounded-full bg-amber-50 border border-amber-200 text-amber-800 text-xs sm:text-sm font-semibold mb-3">
            🏆 D. 書局聯名合作 × 版權分潤計畫
          </span>
          <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900 mb-2">SISAI × 合作書局 AI 小說創意競賽</h2>
          <p class="text-sm sm:text-base text-slate-600 leading-relaxed">
            我們與合作書局共同選拔優秀的 AI 協作原創小說，得獎作品將由書局<strong>共同發行推廣</strong>；若獲選收錄為 SISAI 平台範例，原作者更可持續享有<strong>平台範例版權分潤收入</strong>！
          </p>
        </div>

        <!-- 內建線上作品投稿表單 -->
        <form id="contest-form" onsubmit="submitContest(event)" class="bg-[#FAF9F5] rounded-2xl border border-stone-200 p-5 sm:p-6 space-y-4">
          <h3 class="font-bold text-base sm:text-lg text-slate-900">📝 線上作品投稿表單</h3>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="sub-author" class="block text-sm font-medium text-slate-700 mb-1">作者姓名／筆名 <span class="text-rose-500">*</span></label>
              <input id="sub-author" type="text" required placeholder="請輸入姓名或筆名" class="w-full rounded-xl border border-stone-200 bg-white px-4 py-2.5 text-sm sm:text-base focus:border-indigo-600 focus:outline-none" />
            </div>
            <div>
              <label for="sub-email" class="block text-sm font-medium text-slate-700 mb-1">聯絡 Email <span class="text-rose-500">*</span></label>
              <input id="sub-email" type="email" required placeholder="example@email.com" class="w-full rounded-xl border border-stone-200 bg-white px-4 py-2.5 text-sm sm:text-base focus:border-indigo-600 focus:outline-none" />
            </div>
          </div>
          <div>
            <label for="sub-title" class="block text-sm font-medium text-slate-700 mb-1">作品名稱 <span class="text-rose-500">*</span></label>
            <input id="sub-title" type="text" required placeholder="請輸入小說標題（可從創作室一鍵帶入）" class="w-full rounded-xl border border-stone-200 bg-white px-4 py-2.5 text-sm sm:text-base focus:border-indigo-600 focus:outline-none" />
          </div>
          <div>
            <label for="sub-content" class="block text-sm font-medium text-slate-700 mb-1">作品內容 <span class="text-rose-500">*</span></label>
            <textarea id="sub-content" rows="5" required placeholder="請貼上您的小說作品，或從創作室點選「🏆 投稿書局競賽」自動帶入" class="w-full rounded-xl border border-stone-200 bg-white px-4 py-3 text-sm sm:text-base leading-relaxed focus:border-indigo-600 focus:outline-none"></textarea>
          </div>
          <label class="flex items-start gap-2.5 text-xs sm:text-sm text-slate-600 cursor-pointer">
            <input type="checkbox" checked class="mt-1 rounded text-indigo-700" />
            <span>我同意作品若獲選入圍，授權收錄為 SISAI 平台範例並享有<strong>版權分潤收入</strong>。</span>
          </label>
          <div class="pt-1">
            <button type="submit" class="px-7 py-3 rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white font-semibold text-sm sm:text-base transition-colors">
              送出參賽作品
            </button>
          </div>
        </form>
      </div>
    </section>

    <!-- ================================================================
         分頁 4：會員與購物車（E. 會員購物車與基本資料表單）
    ================================================================ -->
    <section id="view-cart" class="app-view hidden max-w-5xl mx-auto px-4 sm:px-6 py-8 sm:py-10 animate-fade-in">
      <div class="mb-8">
        <span class="text-xs sm:text-sm font-semibold text-indigo-700">E. 會員方案與課程結帳</span>
        <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900 mt-1">SISAI 會員與購物車</h2>
        <p class="text-sm sm:text-base text-slate-500 mt-1">選購年度尊榮會員或實作課程，填寫基本資料送出後即可立即開通 VIP 會員權限。</p>
      </div>

      <!-- 三項可加購方案 -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
        <div class="bg-white rounded-2xl border-2 border-indigo-600/50 p-5 flex flex-col justify-between shadow-xs">
          <div>
            <div class="flex items-center justify-between mb-2">
              <span class="text-xs font-bold text-indigo-800 bg-indigo-50 px-2.5 py-1 rounded-full">VIP 必備</span>
              <span class="font-bold text-lg text-slate-900">NT$2,000<span class="text-xs font-normal text-slate-400">/年</span></span>
            </div>
            <h3 class="font-serif font-bold text-lg text-slate-900 mb-1.5">SISAI 年度尊榮會員</h3>
            <p class="text-xs sm:text-sm text-slate-500 leading-relaxed mb-4">解鎖全功能 AI 小說生成引擎、無限續寫章節、動畫分鏡與電影預告片製作。</p>
          </div>
          <button onclick="addToCart('membership')" class="w-full py-2.5 rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white text-sm font-semibold transition-colors">
            ＋ 加入購物車
          </button>
        </div>

        <div class="bg-white rounded-2xl border border-stone-200 p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-2">
              <span class="text-xs font-medium text-amber-800 bg-amber-50 px-2.5 py-1 rounded-full">教育訓練</span>
              <span class="font-bold text-lg text-slate-900">NT$500<span class="text-xs font-normal text-slate-400">/場</span></span>
            </div>
            <h3 class="font-serif font-bold text-lg text-slate-900 mb-1.5">咖啡廳實作工作坊入場券</h3>
            <p class="text-xs sm:text-sm text-slate-500 leading-relaxed mb-4">含精品咖啡、簡餐與講師手把手教學，現場帶走您的第一篇小說初胚。</p>
          </div>
          <button onclick="addToCart('workshop')" class="w-full py-2.5 rounded-xl bg-stone-100 hover:bg-stone-200 text-slate-800 text-sm font-semibold transition-colors">
            ＋ 加入購物車
          </button>
        </div>

        <div class="bg-white rounded-2xl border border-stone-200 p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-2">
              <span class="text-xs font-medium text-slate-600 bg-stone-100 px-2.5 py-1 rounded-full">專屬輔導</span>
              <span class="font-bold text-lg text-slate-900">NT$500<span class="text-xs font-normal text-slate-400">/次</span></span>
            </div>
            <h3 class="font-serif font-bold text-lg text-slate-900 mb-1.5">一對一寫作顧問指導</h3>
            <p class="text-xs sm:text-sm text-slate-500 leading-relaxed mb-4">專業寫作顧問協助調整小說大綱、角色魅力與 AI 詠唱技巧。</p>
          </div>
          <button onclick="addToCart('advisor')" class="w-full py-2.5 rounded-xl bg-stone-100 hover:bg-stone-200 text-slate-800 text-sm font-semibold transition-colors">
            ＋ 加入購物車
          </button>
        </div>
      </div>

      <!-- 購物車明細 ＋ 會員基本資料表單 -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- 左：購物車明細 -->
        <div class="lg:col-span-6 bg-white rounded-3xl border border-stone-200 p-6">
          <div class="flex items-center justify-between pb-4 mb-4 border-b border-stone-100">
            <h3 class="font-bold text-lg text-slate-900">購物車明細</h3>
            <button id="cart-clear-btn" onclick="clearCart()" class="hidden text-xs text-slate-400 hover:text-rose-600 transition-colors">清空全部</button>
          </div>
          <div id="cart-list" class="space-y-3"></div>
          <div class="mt-6 pt-4 border-t border-stone-100 flex items-center justify-between">
            <span class="text-base font-medium text-slate-600">訂單總金額</span>
            <span id="cart-total" class="text-2xl font-bold text-indigo-800">NT$0</span>
          </div>
        </div>

        <!-- 右：會員基本資料 -->
        <div class="lg:col-span-6 bg-white rounded-3xl border border-stone-200 p-6">
          <div class="pb-4 mb-5 border-b border-stone-100">
            <h3 class="font-bold text-lg text-slate-900">會員基本資料</h3>
            <p class="text-xs sm:text-sm text-slate-500 mt-0.5">填寫基本資料後送出訂單，含會員方案將自動開通 VIP 權限。</p>
          </div>
          <form id="checkout-form" onsubmit="submitOrder(event)" class="space-y-4">
            <div>
              <label for="reg-name" class="block text-sm font-medium text-slate-700 mb-1">姓名 <span class="text-rose-500">*</span></label>
              <input id="reg-name" type="text" required placeholder="請輸入真實姓名" class="w-full rounded-xl border border-stone-200 bg-[#FAF9F5] px-4 py-2.5 text-sm sm:text-base focus:border-indigo-600 focus:bg-white focus:outline-none" />
            </div>
            <div>
              <label for="reg-email" class="block text-sm font-medium text-slate-700 mb-1">Email <span class="text-rose-500">*</span></label>
              <input id="reg-email" type="email" required placeholder="example@email.com" class="w-full rounded-xl border border-stone-200 bg-[#FAF9F5] px-4 py-2.5 text-sm sm:text-base focus:border-indigo-600 focus:bg-white focus:outline-none" />
            </div>
            <div>
              <label for="reg-phone" class="block text-sm font-medium text-slate-700 mb-1">聯絡電話 <span class="text-rose-500">*</span></label>
              <input id="reg-phone" type="tel" required placeholder="09XX-XXX-XXX" class="w-full rounded-xl border border-stone-200 bg-[#FAF9F5] px-4 py-2.5 text-sm sm:text-base focus:border-indigo-600 focus:bg-white focus:outline-none" />
            </div>
            <div>
              <label for="reg-group" class="block text-sm font-medium text-slate-700 mb-1">身分族群 <span class="text-rose-500">*</span></label>
              <select id="reg-group" required class="w-full rounded-xl border border-stone-200 bg-[#FAF9F5] px-4 py-2.5 text-sm sm:text-base focus:border-indigo-600 focus:bg-white focus:outline-none">
                <option value="">請選擇您的身分族群</option>
                <option value="高中生">高中生</option>
                <option value="大學生">大學生</option>
                <option value="家庭主婦">家庭主婦</option>
                <option value="社區大學銀髮族">社區大學銀髮族</option>
                <option value="社會人士">社會人士</option>
              </select>
            </div>
            <button type="submit" class="w-full mt-2 py-3.5 rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white font-bold text-base transition-colors shadow-sm">
              確認送出訂單
            </button>
          </form>
        </div>
      </div>
    </section>
  </main>

  <!-- ==================== 頁尾 ==================== -->
  <footer class="mt-16 border-t border-stone-200/80 py-6 text-center text-xs sm:text-sm text-slate-400">
    SISAI｜AI 小說生成與共學平台・全站示範作品皆由 AI 原創生成，無版權爭議
  </footer>

  <!-- ==================== MODAL 1：VIP 會員權限提示彈窗 ==================== -->
  <div id="gate-modal" onclick="if(event.target===this) closeGateModal()" class="fixed inset-0 z-50 hidden bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-xl border border-stone-200 text-center animate-fade-in">
      <div class="w-14 h-14 mx-auto rounded-2xl bg-indigo-50 text-indigo-700 flex items-center justify-center text-2xl mb-4">
        👑
      </div>
      <h3 class="font-serif text-xl sm:text-2xl font-bold text-slate-900 mb-2">VIP 會員專屬功能</h3>
      <p class="text-sm sm:text-base text-slate-600 leading-relaxed mb-6">
        加入 <strong>SISAI 年度會員（NT$2,000）</strong>即可無限使用 AI 小說引擎、自由續寫多章節、生成電影預告片並轉換「動畫分鏡腳本」！
      </p>
      <div class="space-y-2.5">
        <button onclick="unlockVipAndProceed()" class="w-full py-3.5 px-4 rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white font-bold text-sm sm:text-base transition-colors">
          課堂展示：一鍵體驗 VIP 會員
        </button>
        <button onclick="goJoinMembership()" class="w-full py-3 px-4 rounded-xl bg-stone-100 hover:bg-stone-200 text-slate-800 font-semibold text-sm sm:text-base transition-colors">
          前往加入會員
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 2：範例書架閱讀與結構導讀 ==================== -->
  <div id="reader-modal" onclick="if(event.target===this) closeReaderModal()" class="fixed inset-0 z-50 hidden bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-3 sm:p-6">
    <div class="bg-white rounded-3xl max-w-3xl w-full max-h-[88vh] flex flex-col shadow-xl border border-stone-200 overflow-hidden animate-fade-in">
      <div class="px-6 py-4 border-b border-stone-100 flex items-center justify-between gap-4">
        <div class="min-w-0">
          <div class="flex items-center gap-2 mb-1">
            <span id="reader-genre" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-indigo-50 text-indigo-800"></span>
            <span class="text-xs text-emerald-700 font-medium">SISAI 原創無版權</span>
          </div>
          <h3 id="reader-title" class="font-serif text-xl sm:text-2xl font-bold text-slate-900 truncate"></h3>
        </div>
        <button onclick="closeReaderModal()" class="p-2 rounded-xl hover:bg-stone-100 text-slate-400 hover:text-slate-700 text-lg">✕</button>
      </div>

      <div class="flex-1 overflow-y-auto p-6 space-y-6">
        <div class="rounded-2xl bg-[#FAF9F5] border border-stone-200 p-4 sm:p-5 text-sm space-y-2.5">
          <div class="font-bold text-slate-900">📖 小說結構導讀解析</div>
          <p><span class="font-semibold text-indigo-800">時空背景：</span><span id="reader-setting" class="text-slate-700"></span></p>
          <p><span class="font-semibold text-indigo-800">角色設定：</span><span id="reader-chars" class="text-slate-700"></span></p>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
            <div class="bg-white rounded-xl p-3 border border-stone-200/80"><strong class="text-slate-900">【起】</strong><span id="reader-qi" class="text-slate-600"></span></div>
            <div class="bg-white rounded-xl p-3 border border-stone-200/80"><strong class="text-slate-900">【承】</strong><span id="reader-cheng" class="text-slate-600"></span></div>
            <div class="bg-white rounded-xl p-3 border border-stone-200/80"><strong class="text-slate-900">【轉】</strong><span id="reader-zhuan" class="text-slate-600"></span></div>
            <div class="bg-white rounded-xl p-3 border border-stone-200/80"><strong class="text-slate-900">【合】</strong><span id="reader-he" class="text-slate-600"></span></div>
          </div>
        </div>

        <!-- 範例正文 -->
        <div id="reader-body" class="novel-prose font-serif text-slate-800 text-base sm:text-lg"></div>
      </div>

      <div class="px-6 py-4 border-t border-stone-100 bg-[#FAF9F5] flex flex-wrap items-center justify-end gap-2.5">
        <button onclick="closeReaderModal()" class="px-4 py-2.5 rounded-xl border border-stone-200 bg-white text-slate-600 text-sm font-medium hover:bg-stone-50">關閉</button>
        <button id="reader-trailer-btn" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-indigo-700 to-amber-600 hover:from-indigo-800 hover:to-amber-700 text-white text-sm font-bold shadow-xs transition-all">
          🎬 觀看作品預告片
        </button>
        <button id="reader-apply-btn" class="px-5 py-2.5 rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white text-sm font-semibold transition-colors">
          ✨ 套用此範例設定去創作
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 3：通用確認訊息（結帳／投稿成功） ==================== -->
  <div id="info-modal" onclick="if(event.target===this) closeInfoModal()" class="fixed inset-0 z-50 hidden bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-7 shadow-xl border border-stone-200 text-center animate-fade-in">
      <div class="w-12 h-12 mx-auto rounded-full bg-emerald-50 text-emerald-700 flex items-center justify-center text-2xl mb-4">
        ✅
      </div>
      <h3 id="info-modal-title" class="font-serif text-xl font-bold text-slate-900 mb-3"></h3>
      <div id="info-modal-body" class="text-left bg-[#FAF9F5] rounded-2xl p-4 border border-stone-200/80 mb-5"></div>
      <div id="info-modal-actions" class="flex flex-col sm:flex-row gap-2 justify-center"></div>
    </div>
  </div>

  <!-- ==================== MODAL 4：SISAI 電影級作品預告片劇場 ==================== -->
  <div id="trailer-modal" onclick="if(event.target===this && !trailerEngine.isRecording) closeTrailerModal()" class="fixed inset-0 z-50 hidden bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-2 sm:p-5">
    <div class="bg-slate-900 text-slate-100 rounded-3xl max-w-4xl w-full max-h-[94vh] flex flex-col shadow-2xl border border-slate-700/80 overflow-hidden animate-fade-in">
      <!-- 頂部標題列 -->
      <div class="px-5 sm:px-6 py-4 border-b border-slate-800 flex items-center justify-between gap-3 bg-slate-950/60">
        <div class="min-w-0">
          <div class="flex flex-wrap items-center gap-2 mb-1">
            <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-amber-500/20 text-amber-300 border border-amber-500/40">🎭 SISAI AI 短劇＆爆款預告劇場</span>
            <span id="trailer-genre-badge" class="text-xs text-indigo-300 font-medium"></span>
            <span id="trailer-source-badge" class="inline-flex items-center justify-center w-5 h-5 rounded-full border" title="連線狀態指示燈"></span>
          </div>
          <h3 id="trailer-modal-title" class="font-serif text-lg sm:text-xl font-bold text-white truncate">正在載入作品預告片...</h3>
        </div>
        <button onclick="closeTrailerModal()" class="p-2 rounded-xl hover:bg-slate-800 text-slate-400 hover:text-white text-lg transition-colors">✕</button>
      </div>

      <!-- 主捲動內容區 -->
      <div class="flex-1 overflow-y-auto p-4 sm:p-6 space-y-5">
        <!-- 16:9 預告片畫布容器 -->
        <div class="relative w-full aspect-video rounded-2xl overflow-hidden bg-black border border-slate-700/80 shadow-2xl">
          <canvas id="trailer-canvas" width="1280" height="720" class="w-full h-full block"></canvas>

          <!-- 腳本生成中遮罩 -->
          <div id="trailer-loading-overlay" class="hidden absolute inset-0 bg-slate-950/90 flex flex-col items-center justify-center gap-3 z-10">
            <div class="flex items-center gap-2">
              <span class="w-3 h-3 rounded-full bg-amber-400 dot-1"></span>
              <span class="w-3 h-3 rounded-full bg-indigo-400 dot-2"></span>
              <span class="w-3 h-3 rounded-full bg-amber-400 dot-3"></span>
            </div>
            <p class="text-sm sm:text-base font-medium text-slate-200">🎬 SISAI AI 導演正在剪輯 5 幕專屬預告片...</p>
          </div>

          <!-- 錄影進度徽章 -->
          <div id="trailer-rec-badge" class="hidden absolute top-3 right-3 px-3.5 py-1.5 rounded-full bg-rose-600/95 text-white text-xs font-bold flex items-center gap-2 shadow-lg z-20">
            <span class="w-2.5 h-2.5 rounded-full bg-white animate-pulse"></span>
            <span id="trailer-rec-text">🔴 錄製中 0%</span>
          </div>
        </div>

        <!-- 錄製即時進度條（錄影時顯示） -->
        <div id="trailer-rec-progress-box" class="hidden bg-rose-950/60 border border-rose-500/40 rounded-2xl p-3.5 space-y-2">
          <div class="flex items-center justify-between text-xs sm:text-sm font-bold text-rose-200">
            <span id="trailer-rec-status-line">🔴 正在錄製預告片... 0% (0s / 15s)</span>
            <button type="button" onclick="stopRecordingEarly()" class="px-3 py-1 rounded-lg bg-rose-600 hover:bg-rose-500 text-white text-xs font-bold transition-colors">
              ⏹️ 結束並匯出
            </button>
          </div>
          <div class="w-full h-2.5 bg-slate-800 rounded-full overflow-hidden">
            <div id="trailer-rec-bar" class="h-full bg-gradient-to-r from-rose-500 to-amber-400 transition-all duration-150" style="width: 0%"></div>
          </div>
        </div>

        <!-- 錄製完成成品預覽區（內嵌 HTML5 <video> + 下載按鈕） -->
        <div id="trailer-export-preview" class="hidden bg-emerald-950/40 border border-emerald-500/40 rounded-2xl p-4 space-y-3 animate-fade-in">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="text-sm sm:text-base font-bold text-emerald-300">✅ 預告片影片檔已生成完成！可直接預覽或下載</div>
            <a id="trailer-download-link" href="#" download="SISAI_預告片.webm" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-bold shadow-sm transition-colors inline-flex items-center gap-1.5">
              <span>📥 下載預告片影片檔 (.webm)</span>
            </a>
          </div>
          <video id="trailer-preview-video" controls playsinline class="w-full rounded-xl bg-black border border-slate-700 max-h-72"></video>
        </div>

        <!-- 互動時間軸與 5 幕標記 -->
        <div class="space-y-2">
          <div class="flex items-center justify-between text-xs text-slate-400 font-mono">
            <span id="trailer-time-current">00:00</span>
            <span id="trailer-scene-indicator" class="text-amber-300 font-sans font-semibold">準備播放</span>
            <span id="trailer-time-total">00:15</span>
          </div>
          <input
            id="trailer-scrubber"
            type="range"
            min="0"
            max="1000"
            value="0"
            oninput="seekTrailer(this.value)"
            class="w-full accent-amber-500 cursor-pointer h-2 bg-slate-800 rounded-lg"
          />
          <div class="grid grid-cols-5 gap-1 text-[11px] text-center text-slate-400">
            <button type="button" onclick="jumpToTrailerScene(0)" class="hover:text-amber-300 truncate py-0.5 rounded hover:bg-slate-800 transition-colors">1. 震撼開場</button>
            <button type="button" onclick="jumpToTrailerScene(1)" class="hover:text-amber-300 truncate py-0.5 rounded hover:bg-slate-800 transition-colors">2. 衝突交鋒</button>
            <button type="button" onclick="jumpToTrailerScene(2)" class="hover:text-amber-300 truncate py-0.5 rounded hover:bg-slate-800 transition-colors">3. 命運抉擇</button>
            <button type="button" onclick="jumpToTrailerScene(3)" class="hover:text-amber-300 truncate py-0.5 rounded hover:bg-slate-800 transition-colors">4. 逆襲高潮</button>
            <button type="button" onclick="jumpToTrailerScene(4)" class="hover:text-amber-300 truncate py-0.5 rounded hover:bg-slate-800 transition-colors">5. 懸念收尾</button>
          </div>
        </div>

        <!-- 播放、風格、片長與錄製匯出控制列 -->
        <div class="flex flex-wrap items-center justify-between gap-2.5 bg-slate-800/70 rounded-2xl p-3.5 border border-slate-700/70">
          <div class="flex flex-wrap items-center gap-2">
            <button id="trailer-play-btn" type="button" onclick="toggleTrailerPlay()" class="px-4 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-sm transition-colors">
              ▶ 播放預告
            </button>
            <button type="button" onclick="replayTrailer()" class="px-3.5 py-2 rounded-xl bg-slate-700 hover:bg-slate-600 text-white text-sm font-medium transition-colors">
              ↺ 重頭播放
            </button>
            <button id="trailer-bgm-btn" type="button" onclick="toggleTrailerBgm()" class="px-3 py-2 rounded-xl bg-slate-700 hover:bg-slate-600 text-slate-100 text-xs font-medium transition-colors">
              🎵 配樂：開
            </button>
            <button id="trailer-voice-btn" type="button" onclick="toggleTrailerVoice()" class="px-3 py-2 rounded-xl bg-slate-700 hover:bg-slate-600 text-slate-100 text-xs font-medium transition-colors">
              🔇 中文旁白：關
            </button>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <select id="trailer-mode-select" onchange="changeTrailerMode(this.value)" class="rounded-xl bg-slate-900 border border-amber-500/60 text-amber-200 font-semibold text-xs px-3 py-2 focus:border-amber-400 focus:outline-none">
              <option value="drama" selected>🔥 AI 短劇／手遊廣告風（人物演出）</option>
              <option value="cinema">🎬 電影質感預告風（人物剪影）</option>
            </select>
            <select id="trailer-duration-select" onchange="changeTrailerDuration(this.value)" class="rounded-xl bg-slate-900 border border-slate-600 text-slate-100 text-xs px-3 py-2 focus:border-amber-400 focus:outline-none">
              <option value="15" selected>15 秒精華預告（錄製最快）</option>
              <option value="25">25 秒完整預告（每幕 5 秒）</option>
            </select>
            <button type="button" onclick="regenerateTrailerStyle()" class="px-3 py-2 rounded-xl bg-slate-700 hover:bg-indigo-600 text-slate-100 text-xs font-medium transition-colors">
              ✨ 換色調
            </button>
            <button id="trailer-export-btn" type="button" onclick="recordAndDownloadTrailer()" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-500 text-white text-xs sm:text-sm font-bold shadow-sm transition-colors">
              🔴 開始錄製影片檔
            </button>
          </div>
        </div>

        <!-- 預告片 5 幕分鏡台詞腳本清單 -->
        <div class="bg-slate-950/60 rounded-2xl border border-slate-800 p-4 sm:p-5">
          <div class="flex items-center justify-between mb-3">
            <h4 class="font-bold text-sm sm:text-base text-amber-300">📜 預告片分鏡台詞腳本（共 5 幕）</h4>
            <span class="text-xs text-slate-400">點選任一幕可立即跳轉預覽</span>
          </div>
          <div id="trailer-script-list" class="grid grid-cols-1 md:grid-cols-5 gap-2.5"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 5：🔑 API 金鑰與線上模式設定 ==================== -->
  <div id="api-modal" onclick="if(event.target===this) closeApiModal()" class="fixed inset-0 z-50 hidden bg-slate-900/55 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full max-h-[90vh] flex flex-col shadow-2xl border border-stone-200 overflow-hidden animate-fade-in">
      <div class="px-6 py-4 border-b border-stone-100 flex items-center justify-between bg-[#FAF9F5]">
        <h3 class="font-serif text-lg sm:text-xl font-bold text-slate-900">🔑 API 金鑰與模型設定</h3>
        <button onclick="closeApiModal()" class="p-1.5 rounded-xl hover:bg-stone-200/70 text-slate-400 hover:text-slate-700 text-lg">✕</button>
      </div>

      <div class="flex-1 overflow-y-auto p-6 space-y-4">
        <!-- 目前連線狀態指示條（紅燈／綠燈） -->
        <div id="api-modal-status-banner" class="p-3.5 rounded-2xl border flex items-center justify-between gap-2 text-sm font-bold">
          <span class="inline-flex items-center gap-2">
            <span id="api-modal-status-dot" class="w-3 h-3 rounded-full bg-rose-500 shadow-[0_0_8px_rgba(244,63,94,0.65)]"></span>
          </span>
          <span id="api-modal-model-badge" class="text-xs font-mono px-2.5 py-1 rounded-lg bg-white/80 truncate max-w-[260px]"></span>
        </div>

        <!-- 步驟 1：API 供應商選擇（支援貼上金鑰自動偵測） -->
        <div>
          <label for="api-provider-select" class="block text-sm font-bold text-slate-800 mb-1.5">API 供應商</label>
          <select id="api-provider-select" onchange="handleProviderChange(this.value)" class="w-full rounded-2xl border border-stone-300 bg-[#FAF9F5] px-4 py-2.5 text-sm text-slate-900 focus:border-indigo-600 focus:bg-white focus:outline-none">
            <option value="gemini">Google Gemini（金鑰開頭 AIzaSy...）</option>
            <option value="openai">OpenAI / 相容介面（ChatGPT、OpenRouter、Groq、DeepSeek）</option>
            <option value="claude">Anthropic Claude（金鑰開頭 sk-ant-...）</option>
          </select>
        </div>

        <!-- 步驟 2：API Key 輸入欄位（含眼睛顯示切換與自動辨識） -->
        <div>
          <label for="api-key-input" class="block text-sm font-bold text-slate-800 mb-1.5">API Key</label>
          <div class="relative flex items-center">
            <input
              id="api-key-input"
              type="password"
              autocomplete="off"
              oninput="autoDetectProviderFromKey(this.value)"
              placeholder="請貼上你的 API Key（會自動辨識供應商）"
              class="w-full rounded-2xl border border-stone-300 bg-[#FAF9F5] pl-4 pr-12 py-3 text-sm text-slate-900 focus:border-indigo-600 focus:bg-white focus:outline-none font-mono"
            />
            <button type="button" onclick="toggleApiKeyVisibility()" id="api-eye-btn" title="顯示或隱藏金鑰" class="absolute right-3 p-1.5 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-stone-200/60 transition-colors">
              👁️
            </button>
          </div>
        </div>

        <!-- OpenAI 相容介面專用：Base URL（選擇 OpenAI 相容時才顯示） -->
        <div id="api-baseurl-wrap" class="hidden space-y-2">
          <label for="api-baseurl-input" class="block text-sm font-bold text-slate-800">API 伺服器網址（Base URL）</label>
          <input
            id="api-baseurl-input"
            type="text"
            placeholder="https://api.openai.com/v1"
            class="w-full rounded-2xl border border-stone-300 bg-[#FAF9F5] px-4 py-2.5 text-xs sm:text-sm text-slate-900 focus:border-indigo-600 focus:bg-white focus:outline-none font-mono"
          />
          <div class="flex flex-wrap gap-1.5 text-[11px]">
            <button type="button" onclick="applyOpenAIPreset('https://api.openai.com/v1', 'gpt-4o-mini')" class="px-2.5 py-1 rounded-lg bg-stone-100 hover:bg-indigo-50 text-slate-700 hover:text-indigo-800 font-medium">OpenAI</button>
            <button type="button" onclick="applyOpenAIPreset('https://openrouter.ai/api/v1', 'google/gemini-2.5-flash')" class="px-2.5 py-1 rounded-lg bg-stone-100 hover:bg-indigo-50 text-slate-700 hover:text-indigo-800 font-medium">OpenRouter</button>
            <button type="button" onclick="applyOpenAIPreset('https://api.groq.com/openai/v1', 'llama-3.3-70b-versatile')" class="px-2.5 py-1 rounded-lg bg-stone-100 hover:bg-indigo-50 text-slate-700 hover:text-indigo-800 font-medium">Groq</button>
            <button type="button" onclick="applyOpenAIPreset('https://api.deepseek.com/v1', 'deepseek-chat')" class="px-2.5 py-1 rounded-lg bg-stone-100 hover:bg-indigo-50 text-slate-700 hover:text-indigo-800 font-medium">DeepSeek</button>
          </div>
        </div>

        <!-- 步驟 3：模型選擇 ＋ 自動偵測可用模型 ＋ 自由手打模型名稱 -->
        <div class="space-y-2">
          <div class="flex items-center justify-between gap-2">
            <label for="api-model-select" class="block text-sm font-bold text-slate-800">使用模型（可偵測或自填）</label>
            <button id="api-detect-btn" type="button" onclick="detectAvailableModels(false)" class="px-3 py-1 rounded-xl bg-indigo-50 hover:bg-indigo-100 border border-indigo-200 text-indigo-800 text-xs font-bold transition-colors">
              🔍 偵測此金鑰可用模型
            </button>
          </div>
          <select id="api-model-select" onchange="syncModelInputFromSelect(this.value)" class="w-full rounded-2xl border border-stone-300 bg-[#FAF9F5] px-4 py-2.5 text-sm text-slate-900 focus:border-indigo-600 focus:bg-white focus:outline-none">
          </select>
          <input
            id="api-model-input"
            type="text"
            placeholder="也可直接手動輸入你的模型名稱（例如：gemini-2.5-flash-lite）"
            class="w-full rounded-2xl border border-stone-300 bg-white px-4 py-2.5 text-xs sm:text-sm text-slate-900 focus:border-indigo-600 focus:outline-none font-mono"
          />
        </div>

        <!-- 測試連線結果回饋區 -->
        <div id="api-test-result" class="hidden p-3.5 rounded-2xl text-xs sm:text-sm font-medium leading-relaxed"></div>

        <!-- 主要操作按鈕 -->
        <div class="flex flex-col sm:flex-row gap-2.5 pt-1">
          <button id="api-test-btn" type="button" onclick="testAndSaveApiKey()" class="flex-1 py-3 px-4 rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white font-bold text-sm transition-colors shadow-xs">
            🔌 儲存並測試連線
          </button>
          <button id="api-offline-toggle-btn" type="button" onclick="toggleForceOffline()" class="py-3 px-4 rounded-xl bg-rose-50 hover:bg-rose-100 border border-rose-200 text-rose-800 font-bold text-sm transition-colors">
            🔴 暫停連線
          </button>
        </div>

        <div class="flex items-center justify-between pt-1">
          <button type="button" onclick="clearApiKey()" class="text-xs font-semibold text-rose-600 hover:underline">
            🗑️ 清除金鑰
          </button>
          <span class="text-[11px] text-slate-400">金鑰僅保存在您的瀏覽器本機，不會上傳至第三方伺服器</span>
        </div>

        <!-- 簡易排查提示 -->
        <div class="rounded-2xl bg-[#FAF9F5] border border-stone-200 p-3.5 text-xs text-slate-600 space-y-1">
          <div class="font-bold text-slate-800">💡 模型版本不相容怎麼辦？</div>
          <p>1. 貼上你的 API Key 後，先點右上方 <strong>「🔍 偵測此金鑰可用模型」</strong>，系統會直接向官方查詢你的金鑰支援哪些版本並更新清單。</p>
          <p>2. 或直接按下 <strong>「🔌 儲存並測試連線」</strong>，若目前模型不相容（404），系統也會自動幫你切換到該金鑰可正常使用的模型！</p>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== Toast 輕量提示 ==================== -->
  <div id="toast-box" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- ==================== 應用程式完整邏輯 ==================== -->
  <script>
    // =========================================================================
    // 1. 狀態管理與預設選項設定
    // =========================================================================
    const PRESET_GENRES = ['科幻', '愛情', '武打', '宗教', '懸疑', '奇幻', '溫馨日常', '校園青春'];
    const PRESET_CHARS = ['王子', '公主', '老師', '乞丐', '律師', '俠客', '科學家', '偵探'];
    const PRESET_ERAS = ['現代', '古代江湖', '民國時期', '中世紀歐洲', '未來 2099'];
    const PRESET_LOCATIONS = ['台北街頭', '神秘王國', '深山古寺', '太空殖民站', '海邊小鎮'];
    const PRESET_MOODS = ['熱血冒險', '溫馨療癒', '神秘懸疑', '浪漫唯美', '哲理禪意'];

    const QUICK_PRESETS = [
      {
        genres: ['宗教', '溫馨日常'],
        chars: ['老師', '乞丐'],
        lengthMode: 'short',
        totalChapters: 1,
        era: '現代',
        location: '深山古寺',
        mood: '哲理禪意',
        idea: '退休老師在深山古寺躲雨時，遇見一位談吐不凡的乞丐，兩人泡茶暢談人生的得與失。'
      },
      {
        genres: ['科幻', '懸疑'],
        chars: ['王子', '律師'],
        lengthMode: 'medium',
        totalChapters: 5,
        era: '未來 2099',
        location: '太空殖民站',
        mood: '神秘懸疑',
        idea: '流亡到太空殖民站的年輕王子，委託一位堅持正義的地球律師，揭開星際條約背後的陰謀。'
      },
      {
        genres: ['武打', '愛情'],
        chars: ['俠客'],
        lengthMode: 'short',
        totalChapters: 1,
        era: '民國時期',
        location: '海邊小鎮',
        mood: '浪漫唯美',
        idea: '隱姓埋名的民國江湖俠客，在雨夜的海邊小鎮客棧裡，重逢十年前失散的摯愛。'
      }
    ];

    const PRODUCTS = {
      membership: { id: 'membership', name: 'SISAI 年度尊榮會員', desc: '無限使用 AI 小說引擎、章節續寫、電影預告片與動畫分鏡轉換', price: 2000 },
      workshop: { id: 'workshop', name: '咖啡廳實作工作坊入場券', desc: '含精品咖啡、簡餐與講師手把手教學，帶走小說初胚', price: 500 },
      advisor: { id: 'advisor', name: '一對一寫作顧問指導', desc: '45 分鐘專屬大綱健檢與 AI 詠唱技巧指導', price: 500 }
    };

    // 5 篇涵蓋老師提到類型的 SISAI 原創無版權範例
    const SAMPLE_BOOKS = [
      {
        id: 's1',
        genre: '科幻',
        title: '星際圖書館的最後一位借書人',
        summary: '2099 年的月球軌道太空站，所有人類都改用晶片下載知識，唯獨一位老科學家每晚前來借閱實體紙本書。',
        era: '未來 2099', location: '太空殖民站', mood: '溫馨療癒',
        charsList: ['科學家'],
        setting: '未來 2099 年，環繞月球運行的「靜海號」太空殖民站',
        chars: '陳博士（堅持手翻紙本的退休科學家）、艾莉（負責管理星際館藏的 AI 館員）',
        qi: '太空站即將汰除所有實體紙本書，陳博士卻在最後一晚前來借閱一本泛黃的舊詩集。',
        cheng: 'AI 館員艾莉不解紙張的低效率，便跟著博士在觀景窗旁一頁頁朗讀。',
        zhuan: '原來那本詩集的夾頁裡，藏著五十年前地球植物園最後一顆銀杏種子與妻子的筆跡。',
        he: '艾莉決定保留這座小小的紙本角落，讓冰冷的太空站多了一份屬於人類記憶的溫度。',
        idea: '2099 年太空殖民站裡，退休科學家與 AI 館員在最後一夜守護實體書與地球記憶。',
        paragraphs: [
          '西元 2099 年的「靜海號」太空殖民站，知識早已不再需要用紙張承載。居民只要戴上神經環，三秒鐘就能把整套百科全書下載進大腦。因此，位於第七環艙的紙本圖書館，成了整座太空站最安靜的角落。',
          '就在紙本館藏即將封存的前一晚，白髮蒼蒼的陳博士推開了氣密門。管理員 AI 艾莉投射出溫柔的藍光：「博士，這本《地球四季詩選》已經數位化了，您為何還要親自翻閱？」',
          '陳博士笑著戴上老花眼鏡，輕輕翻開第 48 頁。一張乾枯卻依然金黃的銀杏葉，靜靜夾在微黃的紙頁間，旁邊寫著一行娟秀的鋼筆字。「晶片能複製文字，卻複製不了五十年前她在秋天夾進這片葉子時，指尖留下的溫度。」',
          '艾莉的光影微微閃爍，系統首次計算出一種無法被壓縮的數據——那是名為「思念」的重量。她輕聲調整了全艙的照明，將冷白光轉為地球黃昏般的暖橘色。',
          '隔天清晨，太空站公告取消了紙本圖書館的拆除計畫。從此以後，越來越多年輕太空人喜歡在休假時走進第七環艙，只為了聽聽紙頁翻動時，那宛如地球微風吹過樹梢的沙沙聲。'
        ]
      },
      {
        id: 's2',
        genre: '愛情',
        title: '雨後台北街頭的兩把傘',
        summary: '總是在同一家老咖啡館躲雨的律師與花店老闆，因為一次拿錯雨傘，意外展開一段溫柔真摯的城市戀曲。',
        era: '現代', location: '台北街頭', mood: '浪漫唯美',
        charsList: ['律師'],
        setting: '梅雨季節的台北大安區巷弄，飄著烘焙香氣的街角咖啡館',
        chars: '林語安（工作嚴謹、習慣獨來獨往的年輕律師）、周辰（溫柔細心的街角花店老闆）',
        qi: '滂沱大雨的傍晚，語安匆忙離開咖啡館時，誤拿了周辰掛著乾燥薰衣草吊飾的深藍長傘。',
        cheng: '隔天語安循著吊飾上的花店名片前去歸還，卻發現自己的透明傘上多了一朵新鮮的向日葵。',
        zhuan: '語安因一場棘手官司陷入低潮，周辰默默在雨夜送來熱薑茶，陪她走過最迷茫的時刻。',
        he: '雨季結束的晴朗午後，兩人並肩走在台北街頭，決定以後不管晴天雨天都要一起撐傘。',
        idea: '台北雨季的街角咖啡館，律師與花店老闆因拿錯雨傘而相識相戀的溫馨都會愛情故事。',
        paragraphs: [
          '台北五月的雨總是下得毫無預警。林語安抱著厚厚的卷宗衝出事務所，躲進巷口那間有著木頭窗框的小咖啡館時，肩頭已經濕了一半。',
          '匆忙結帳離開時，她隨手從傘桶抽出一把深藍色的長柄傘。直到走回住處收傘，她才驚覺傘柄上繫著一只散發淡淡香氣的乾燥薰衣草小袋，底下掛著一張手寫名片：「微光花室・周辰」。',
          '隔天傍晚，語安拿著傘推開花店玻璃門。門鈴清脆作響，站在花架後的男子抬起頭，眼裡帶著像陽光一樣的笑意：「妳好，我一直在等這把傘回家。對了，妳留下的那把透明傘，我幫妳修好了鬆掉的傘骨。」',
          '那之後的每個雨天，花店總會多留一杯溫熱的伯爵茶。當語安因為艱難的官司疲憊不堪時，周辰沒有說教，只是遞給她一束剛包好的向日葵：「妳幫別人撐起公義，偶爾也該讓別人幫妳撐一下傘。」',
          '梅雨季結束的那個星期天，台北迎來久違的蔚藍晴空。語安笑著收起摺疊傘，牽起周辰的手。原來城市裡最動人的風景，從來不是多華麗的巧合，而是有人願意在雨聲裡靜靜等你。'
        ]
      },
      {
        id: 's3',
        genre: '武打',
        title: '竹林斷劍與無名俠客',
        summary: '退隱江湖十年的斷劍俠客，為保護海邊小鎮的無辜百姓，再度拔出塵封已久的木劍，迎戰來勢洶洶的黑風幫。',
        era: '古代江湖', location: '海邊小鎮', mood: '熱血冒險',
        charsList: ['俠客'],
        setting: '風起雲湧的古代海邊漁村與翠綠竹林，暮色四合',
        chars: '沈孤舟（隱姓埋名賣漁網的斷劍俠客）、鐵面閻羅（橫行江湖的黑風幫副幫主）',
        qi: '黑風幫強收保護費並威脅漁村老弱，平日沉默寡言的補網大叔沈孤舟默默站了出來。',
        cheng: '眾人以為他只是尋常漁夫，不料他隨手折下一根翠竹，三招便震退數名幫眾。',
        zhuan: '鐵面閻羅認出他正是十年前威震武林的「斷劍尊者」，使出毒掌偷襲，卻被孤舟以柔克剛化解。',
        he: '黑風幫倉皇退去，沈孤舟將竹枝插回土裡，繼續過著平靜補網的日子，成為小鎮最安心的傳說。',
        idea: '退隱海邊小鎮的古代俠客，為守護百姓以一根翠竹擊退惡霸幫派的熱血武打故事。',
        paragraphs: [
          '海風吹過青石板巷，帶來陣陣鹹濕氣息。黑風幫十餘名惡漢橫刀立在碼頭中央，領頭的鐵面閻羅冷笑一聲，一腳踢翻了老漁夫剛曬好的魚乾。',
          '就在眾人敢怒不敢言之際，角落裡正低頭補網的粗布漢子緩緩站起身。他沒有配劍，只是隨手從路旁折下一根青竹枝，平靜地說：「這片海是大家吃飯的地方，各位請回吧。」',
          '「哪來的瘋子！」三名幫眾揮刀劈來，刀風凌厲。只見那漢子身形如鬼魅般側移半步，青竹輕點刀背，竟發出金鐵交鳴的清響！三把大刀瞬間脫手飛出，叮噹落地。',
          '鐵面閻羅臉色驟變，失聲喊道：「以氣御竹、化剛為柔……你是十年前退隱的斷劍俠客沈孤舟！」話音未落，他雙掌泛起黑氣猛然撲上。沈孤舟目光如電，腳踏七星步，竹枝在空中劃出一道圓融劍弧，借力打力將對方震退七步，正好撞在旗桿上動彈不得。',
          '黑風幫眾人見勢不妙，連滾帶爬地逃離了碼頭。夕陽灑在波光粼粼的海面上，沈孤舟拍了拍衣袖上的灰塵，將青竹輕輕插回土裡，轉身笑著幫老漁夫撿起魚乾。江湖再大，也大不過心裡想守護的那一方安寧。'
        ]
      },
      {
        id: 's4',
        genre: '宗教',
        title: '古寺茶香：老師與乞丐的一席話',
        summary: '退休國文老師在深山古寺躲雨，與一位衣衫襤褸卻笑口常開的乞丐對坐喝茶，從一盞清茶中悟出放下執念的智慧。',
        era: '現代', location: '深山古寺', mood: '哲理禪意',
        charsList: ['老師', '乞丐'],
        setting: '雲霧繚繞的深山百年古寺，午後細雨綿綿',
        chars: '周老師（退休後仍掛心名利與子女的國文老師）、阿明（行腳四方、隨遇而安的豁達乞丐）',
        qi: '周老師上山散心遇雨躲進古寺屋簷，看見一名衣著破舊的乞丐正安然煮著山泉茶。',
        cheng: '兩人對坐品茶，周老師傾訴退休後的失落與焦慮，乞丐卻指著茶壺笑問為何水滿則溢。',
        zhuan: '原來這位乞丐曾是大企業主管，歷經變故後才明白，真正的富足不是擁有多少，而是心無罣礙。',
        he: '雨停雲散，周老師帶著滿心澄明下山，從此學會把每一天都過成最珍貴的修行。',
        idea: '深山古寺的雨天午後，退休老師與豁達乞丐喝茶論道，領悟放下執念的宗教寓言。',
        paragraphs: [
          '山裡的雨來得又急又靜，把百年古寺的青瓦洗得發亮。剛退休半年的周老師收起雨傘，步上石階躲雨，卻見大殿走廊下，一名衣衫洗得發白的老乞丐正對著小炭爐煮水，神情安詳得像座古佛。',
          '「老師，天涼，喝口熱茶吧。」乞丐遞來一只粗陶杯。周老師略感驚訝地接過，輕啜一口，苦澀之後竟湧起甘甜。聊起近況，周老師忍不住嘆氣：「教了一輩子書，突然閒下來，總覺得自己沒了價值，連孩子不回訊息都會胡思亂想。」',
          '乞丐笑著指了指炭爐上的茶壺：「您看這壺水，若一直塞滿過去的茶葉，新泉就注不進來。人活一世，前半生學著『拿起來』，後半生其實是在學『放得下』。」',
          '周老師愣住了，望著簷外滴落的雨珠。原來眼前這位看似一無所有的行腳人，曾是呼風喚雨的商場人物，看盡起落後才選擇輕裝簡行。「心若寬了，草木皆是道場；心若窄了，豪宅也是牢籠。」',
          '不知何時，雨停了，一道金光照破山谷雲霧。周老師雙手合十向乞丐道謝，腳步竟比上山時輕快了許多。這盞古寺清茶，讓他終於懂了，最好的福氣，就是此刻心安。'
        ]
      },
      {
        id: 's5',
        genre: '懸疑',
        title: '中世紀王國的密室皇冠案',
        summary: '中世紀神秘王國在加冕前夕，鎖在石塔密室裡的翡翠皇冠不翼而飛，年輕偵探與公主攜手抽絲剝繭，揭開驚人真相。',
        era: '中世紀歐洲', location: '神秘王國', mood: '神秘懸疑',
        charsList: ['公主', '偵探'],
        setting: '中世紀歐洲迷霧籠罩的「銀月王國」古堡石塔',
        chars: '艾琳公主（冷靜聰慧的王室繼承人）、亞瑟（觀察入微的民間青年偵探）',
        qi: '加冕大典前夜，由十二名侍衛看守的石塔密室門鎖完好，裡頭的翡翠皇冠卻憑空消失。',
        cheng: '亞瑟受艾琳公主秘密委託查案，發現窗台外沒有腳印，卻留有一片罕見的白色貓頭鷹羽毛。',
        zhuan: '循著羽毛追查，兩人發現皇冠根本沒離開石塔，而是被利用吊燈滑輪藏在壁爐煙囪夾層裡，設局者竟是想延後加冕以阻止和親的宰相。',
        he: '皇冠物歸原主，真相水落石出，艾琳公主感謝亞瑟的機智，封他為王國首席皇家顧問。',
        idea: '中世紀王國加冕前夕皇冠在密室離奇失竊，聰明公主與偵探合作破解密室機關的懸疑推理故事。',
        paragraphs: [
          '銀月王國的鐘樓敲響午夜十二下，整座古堡卻陷入一片死寂。明日便是加冕大典，然而由十二名騎士日夜看守的石塔密室裡，象徵王權的翡翠皇冠竟在眾目睽睽下不翼而飛。',
          '「門鎖沒有被撬開的痕跡，窗戶也從內側反鎖。」艾琳公主站在石桌前，神情冷靜得令人佩服。她轉向身旁受邀而來的青年偵探亞瑟：「天亮之前，我們必須找出真相。」',
          '亞瑟舉起燭台，仔細檢視密室的每一寸石磚。他沒有急著盤問侍衛，反而蹲下身，從壁爐灰燼旁拾起一根幾乎看不見的銀色細絲，以及窗台縫隙裡一片沾著松脂的白色羽毛。',
          '「皇冠從頭到尾都沒離開過這座石塔。」亞瑟抬頭望向高聳的鐵製吊燈，嘴角揚起篤定的微笑，「有人趁傍晚點燈時，利用吊燈滑輪把皇冠吊進煙囪上方的暗格，再故意留下羽毛誤導大家以為是外賊潛入。」',
          '隨著機關被拉動，璀璨的翡翠皇冠緩緩降回石桌。原來這一切是忠心卻固執的老宰相為了拖延鄰國使者逼婚而設下的苦肉計。黎明升起時，風波平息，銀月王國迎來了既和平又充滿智慧的新時代。'
        ]
      }
    ];

    const state = {
      activeTab: 'studio',
      isVip: true, // 預設開啟 VIP 展示模式方便直接測試，可於頂部一鍵切換回訪客模式展示付費牆
      isGenerating: false,
      pendingAction: null,
      // API 與連線模式設定
      envApiKey: "",
      userApiKey: "",
      apiProvider: "gemini", // 'gemini' | 'openai' | 'claude'
      apiBaseUrl: "https://api.openai.com/v1",
      geminiModel: "gemini-2.5-flash",
      detectedModels: [],
      forceOffline: false,
      // 創作室 4 大要件狀態
      selectedGenres: ['溫馨日常'],
      customGenres: [],
      selectedChars: ['老師'],
      customChars: [],
      lengthMode: 'short', // 'short' | 'medium' | 'long'
      totalChapters: 1,
      era: '現代',
      location: '台北街頭',
      mood: '溫馨療癒',
      // 當前故事紀錄
      currentStory: {
        title: '',
        cfg: null,
        chapters: []
      },
      // 購物車
      cart: []
    };

    // =========================================================================
    // 2. 初始化與分頁切換
    // =========================================================================
    document.addEventListener('DOMContentLoaded', () => {
      loadApiSettings();
      updateConnectionUI();
      renderAllChips();
      selectLength('short', false);
      updateLivePrompt();
      renderShelf();
      renderCart();
      updateMemberUI();
      switchTab('studio');
    });

    function switchTab(tabId) {
      state.activeTab = tabId;
      document.querySelectorAll('.app-view').forEach(v => v.classList.add('hidden'));
      const activeView = document.getElementById(`view-${tabId}`);
      if (activeView) activeView.classList.remove('hidden');

      document.querySelectorAll('.nav-tab').forEach(btn => {
        const active = btn.dataset.tab === tabId;
        if (active) {
          btn.classList.add('bg-indigo-700', 'text-white', 'shadow-xs', 'font-semibold');
          btn.classList.remove('text-slate-600', 'hover:text-indigo-800', 'hover:bg-indigo-50');
        } else {
          btn.classList.remove('bg-indigo-700', 'text-white', 'shadow-xs', 'font-semibold');
          btn.classList.add('text-slate-600', 'hover:text-indigo-800', 'hover:bg-indigo-50');
        }
      });

      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // =========================================================================
    // 3. VIP 會員展示切換與權限門檻彈窗
    // =========================================================================
    function updateMemberUI() {
      const btn = document.getElementById('member-toggle-btn');
      const dot = document.getElementById('member-dot');
      const label = document.getElementById('member-label');
      if (!btn || !dot || !label) return;

      if (state.isVip) {
        btn.className = 'px-3 py-1.5 sm:py-2 rounded-full text-xs font-semibold border transition-all flex items-center gap-1.5 cursor-pointer shadow-xs bg-emerald-50 text-emerald-800 border-emerald-200 hover:bg-emerald-100';
        dot.className = 'w-2 h-2 rounded-full bg-emerald-500';
        label.textContent = 'VIP 會員';
      } else {
        btn.className = 'px-3 py-1.5 sm:py-2 rounded-full text-xs font-semibold border transition-all flex items-center gap-1.5 cursor-pointer shadow-xs bg-white text-slate-600 border-stone-300 hover:bg-stone-50';
        dot.className = 'w-2 h-2 rounded-full bg-stone-400';
        label.textContent = '訪客模式';
      }
    }

    function toggleDemoMember() {
      state.isVip = !state.isVip;
      updateMemberUI();
      showToast(state.isVip ? '👑 已切換為 VIP 會員（全功能解鎖）' : '🔒 已切換為訪客模式（可展示付費牆）');
    }

    function openGateModal() {
      document.getElementById('gate-modal').classList.remove('hidden');
    }

    function closeGateModal() {
      document.getElementById('gate-modal').classList.add('hidden');
    }

    function unlockVipAndProceed() {
      state.isVip = true;
      updateMemberUI();
      closeGateModal();
      showToast('👑 已開啟 VIP 體驗權限！');
      if (typeof state.pendingAction === 'function') {
        const fn = state.pendingAction;
        state.pendingAction = null;
        fn();
      }
    }

    function goJoinMembership() {
      closeGateModal();
      addToCart('membership', false);
      switchTab('cart');
      showToast('已將「SISAI 年度尊榮會員」加入購物車！');
    }

    // =========================================================================
    // 3.5 API 金鑰管理、連線狀態 UI 與測試連線（支援多供應商與自動偵測可用模型）
    // =========================================================================
    const PROVIDER_DEFAULT_MODELS = {
      gemini: [
        'gemini-2.5-flash',
        'gemini-2.5-flash-lite',
        'gemini-2.5-pro',
        'gemini-3-flash-preview',
        'gemini-2.0-flash',
        'gemini-2.0-flash-lite',
        'gemini-1.5-flash',
        'gemini-1.5-pro'
      ],
      openai: [
        'gpt-4o-mini',
        'gpt-4o',
        'gpt-4.1-mini',
        'deepseek-chat',
        'llama-3.3-70b-versatile',
        'google/gemini-2.5-flash'
      ],
      claude: [
        'claude-sonnet-4-20250514',
        'claude-3-7-sonnet-latest',
        'claude-3-5-sonnet-latest',
        'claude-3-5-haiku-latest'
      ]
    };

    function loadApiSettings() {
      try {
        state.apiProvider = localStorage.getItem('sisai_api_provider') || 'gemini';
        state.userApiKey = (localStorage.getItem('sisai_gemini_api_key') || '').trim();
        state.geminiModel = localStorage.getItem('sisai_gemini_model') || PROVIDER_DEFAULT_MODELS[state.apiProvider]?.[0] || 'gemini-2.5-flash';
        state.apiBaseUrl = localStorage.getItem('sisai_api_baseurl') || 'https://api.openai.com/v1';
        state.forceOffline = localStorage.getItem('sisai_force_offline') === 'true';
      } catch (e) {}
    }

    function getActiveApiKey() {
      if (state.userApiKey) return state.userApiKey;
      if (state.envApiKey) return state.envApiKey;
      return '';
    }

    function isOnlineModeActive() {
      return !state.forceOffline && Boolean(getActiveApiKey());
    }

    function updateConnectionUI() {
      const online = isOnlineModeActive();
      const pill = document.getElementById('conn-status-pill');
      const dot = document.getElementById('conn-status-dot');

      if (pill && dot) {
        if (online) {
          pill.className = 'w-8 h-8 sm:w-9 sm:h-9 rounded-full border transition-all flex items-center justify-center cursor-pointer shadow-xs bg-emerald-50 border-emerald-200 hover:bg-emerald-100';
          dot.className = 'w-3 h-3 rounded-full bg-emerald-500 shadow-[0_0_8px_rgba(16,185,129,0.7)] animate-pulse';
          pill.title = `綠燈：${state.geminiModel}（點擊設定 API）`;
        } else {
          pill.className = 'w-8 h-8 sm:w-9 sm:h-9 rounded-full border transition-all flex items-center justify-center cursor-pointer shadow-xs bg-rose-50 border-rose-200 hover:bg-rose-100';
          dot.className = 'w-3 h-3 rounded-full bg-rose-500 shadow-[0_0_8px_rgba(244,63,94,0.65)]';
          pill.title = '紅燈（點擊設定 API）';
        }
      }

      // 同步更新 Modal 內的紅／綠狀態燈號
      const banner = document.getElementById('api-modal-status-banner');
      const bannerDot = document.getElementById('api-modal-status-dot');
      const modelBadge = document.getElementById('api-modal-model-badge');
      const offlineBtn = document.getElementById('api-offline-toggle-btn');

      if (banner && bannerDot && modelBadge) {
        if (online) {
          banner.className = 'p-3.5 rounded-2xl border flex items-center justify-between gap-2 text-sm font-bold bg-emerald-50 border-emerald-200 text-emerald-900';
          bannerDot.className = 'w-3 h-3 rounded-full bg-emerald-500 shadow-[0_0_8px_rgba(16,185,129,0.7)] animate-pulse';
          modelBadge.textContent = `${state.apiProvider.toUpperCase()} / ${state.geminiModel}`;
        } else {
          banner.className = 'p-3.5 rounded-2xl border flex items-center justify-between gap-2 text-sm font-bold bg-rose-50 border-rose-200 text-rose-900';
          bannerDot.className = 'w-3 h-3 rounded-full bg-rose-500 shadow-[0_0_8px_rgba(244,63,94,0.65)]';
          modelBadge.textContent = getActiveApiKey() ? '已暫停' : '未設定金鑰';
        }
      }
      if (offlineBtn) {
        offlineBtn.textContent = state.forceOffline ? '🟢 恢復連線' : '🔴 暫停連線';
      }
    }

    function renderModelSelectOptions(provider, selectedModel, customList = null) {
      const sel = document.getElementById('api-model-select');
      const inp = document.getElementById('api-model-input');
      if (!sel || !inp) return;

      const list = (customList && customList.length > 0)
        ? customList
        : (PROVIDER_DEFAULT_MODELS[provider] || PROVIDER_DEFAULT_MODELS.gemini);

      const finalList = list.includes(selectedModel) || !selectedModel
        ? [...list]
        : [selectedModel, ...list];

      sel.innerHTML = finalList.map(m =>
        `<option value="${escapeHtml(m)}">${escapeHtml(m)}</option>`
      ).join('');

      const active = selectedModel || finalList[0] || '';
      sel.value = active;
      inp.value = active;
    }

    function syncModelInputFromSelect(val) {
      const inp = document.getElementById('api-model-input');
      if (inp && val) inp.value = val;
    }

    function updateProviderFieldsVisibility(provider) {
      const baseWrap = document.getElementById('api-baseurl-wrap');
      const detectBtn = document.getElementById('api-detect-btn');
      if (baseWrap) baseWrap.classList.toggle('hidden', provider !== 'openai');
      if (detectBtn) detectBtn.classList.toggle('hidden', provider === 'claude');
    }

    function handleProviderChange(provider) {
      updateProviderFieldsVisibility(provider);
      const defaults = PROVIDER_DEFAULT_MODELS[provider] || [];
      renderModelSelectOptions(provider, defaults[0] || '');
    }

    function applyOpenAIPreset(url, defaultModel) {
      const urlInp = document.getElementById('api-baseurl-input');
      if (urlInp) urlInp.value = url;
      renderModelSelectOptions('openai', defaultModel);
    }

    function autoDetectProviderFromKey(rawVal) {
      const key = (rawVal || '').trim();
      const provSel = document.getElementById('api-provider-select');
      if (!provSel || key.length < 6) return;

      if (key.startsWith('AIza')) {
        if (provSel.value !== 'gemini') {
          provSel.value = 'gemini';
          handleProviderChange('gemini');
        }
      } else if (key.startsWith('sk-ant-')) {
        if (provSel.value !== 'claude') {
          provSel.value = 'claude';
          handleProviderChange('claude');
        }
      } else if (key.startsWith('gsk_')) {
        provSel.value = 'openai';
        updateProviderFieldsVisibility('openai');
        applyOpenAIPreset('https://api.groq.com/openai/v1', 'llama-3.3-70b-versatile');
      } else if (key.startsWith('sk-or-')) {
        provSel.value = 'openai';
        updateProviderFieldsVisibility('openai');
        applyOpenAIPreset('https://openrouter.ai/api/v1', 'google/gemini-2.5-flash');
      } else if (key.startsWith('sk-') && provSel.value === 'gemini') {
        provSel.value = 'openai';
        updateProviderFieldsVisibility('openai');
        applyOpenAIPreset('https://api.openai.com/v1', 'gpt-4o-mini');
      }
    }

    function openApiModal() {
      document.getElementById('api-provider-select').value = state.apiProvider || 'gemini';
      document.getElementById('api-key-input').value = state.userApiKey;
      document.getElementById('api-baseurl-input').value = state.apiBaseUrl || 'https://api.openai.com/v1';
      updateProviderFieldsVisibility(state.apiProvider || 'gemini');
      renderModelSelectOptions(
        state.apiProvider || 'gemini',
        state.geminiModel,
        state.detectedModels.length > 0 ? state.detectedModels : null
      );
      document.getElementById('api-test-result').classList.add('hidden');
      updateConnectionUI();
      document.getElementById('api-modal').classList.remove('hidden');
    }

    function closeApiModal() {
      document.getElementById('api-modal').classList.add('hidden');
    }

    function toggleApiKeyVisibility() {
      const inp = document.getElementById('api-key-input');
      const btn = document.getElementById('api-eye-btn');
      if (inp.type === 'password') {
        inp.type = 'text';
        btn.textContent = '🙈';
      } else {
        inp.type = 'password';
        btn.textContent = '👁️';
      }
    }

    function toggleForceOffline() {
      state.forceOffline = !state.forceOffline;
      try { localStorage.setItem('sisai_force_offline', String(state.forceOffline)); } catch (e) {}
      updateConnectionUI();
      if (!state.forceOffline && !getActiveApiKey()) {
        showToast('請先貼上 API Key 才能亮起綠燈！');
      } else {
        showToast(state.forceOffline ? '🔴 已暫停 API 連線' : '🟢 已恢復 API 連線');
      }
    }

    function clearApiKey() {
      state.userApiKey = '';
      state.forceOffline = false;
      state.detectedModels = [];
      try {
        localStorage.removeItem('sisai_gemini_api_key');
        localStorage.removeItem('sisai_force_offline');
      } catch (e) {}
      document.getElementById('api-key-input').value = '';
      const resBox = document.getElementById('api-test-result');
      resBox.className = 'p-3.5 rounded-2xl text-xs sm:text-sm font-medium bg-rose-50 border border-rose-200 text-rose-900';
      resBox.textContent = '🔴 已清除金鑰。';
      resBox.classList.remove('hidden');
      updateConnectionUI();
    }

    // 偵測使用者這組 API Key 真正支援的模型清單
    async function detectAvailableModels(silent = false) {
      const provider = document.getElementById('api-provider-select').value;
      const key = document.getElementById('api-key-input').value.trim();
      const baseUrl = (document.getElementById('api-baseurl-input').value.trim() || 'https://api.openai.com/v1').replace(/\/+$/, '');
      const resBox = document.getElementById('api-test-result');
      const detectBtn = document.getElementById('api-detect-btn');

      if (!key) {
        if (!silent && resBox) {
          resBox.className = 'p-3.5 rounded-2xl text-xs sm:text-sm font-medium bg-rose-50 border border-rose-200 text-rose-800';
          resBox.textContent = '❌ 請先貼上 API Key，再點擊偵測可用模型。';
          resBox.classList.remove('hidden');
        }
        return [];
      }

      if (detectBtn) {
        detectBtn.disabled = true;
        detectBtn.textContent = '⏳ 偵測中...';
      }

      const controller = new AbortController();
      const timer = setTimeout(() => controller.abort(), 9000);

      try {
        let foundModels = [];
        if (provider === 'gemini') {
          const url = `https://generativelanguage.googleapis.com/v1beta/models?key=${encodeURIComponent(key)}`;
          const resp = await fetch(url, { signal: controller.signal });
          clearTimeout(timer);
          if (!resp.ok) {
            let errMsg = `HTTP ${resp.status}`;
            try { const ej = await resp.json(); errMsg = ej?.error?.message || errMsg; } catch (e) {}
            throw new Error(errMsg);
          }
          const data = await resp.json();
          const rawModels = Array.isArray(data.models) ? data.models : [];
          foundModels = rawModels
            .filter(m =>
              Array.isArray(m.supportedGenerationMethods) &&
              m.supportedGenerationMethods.includes('generateContent') &&
              /gemini/i.test(m.name || '') &&
              !/embedding|imagen|tts|veo|aqa|robotics|computer-use|image-generation/i.test(m.name || '')
            )
            .map(m => String(m.name).replace(/^models\//, ''));

          // 依優先順序排序（偏好最新 flash，再來 pro）
          const scoreModel = (name) => {
            let s = 0;
            if (/flash/i.test(name)) s += 50;
            if (/pro/i.test(name)) s += 30;
            if (/3\./.test(name)) s += 40;
            else if (/2\.5/.test(name)) s += 35;
            else if (/2\.0/.test(name)) s += 20;
            else if (/1\.5/.test(name)) s += 10;
            if (/lite/i.test(name)) s -= 2;
            if (/exp|preview|thinking/i.test(name)) s -= 5;
            return s;
          };
          foundModels.sort((a, b) => scoreModel(b) - scoreModel(a));
        } else if (provider === 'openai') {
          const resp = await fetch(`${baseUrl}/models`, {
            headers: { 'Authorization': `Bearer ${key}` },
            signal: controller.signal
          });
          clearTimeout(timer);
          if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
          const data = await resp.json();
          const rawModels = Array.isArray(data.data) ? data.data : [];
          foundModels = rawModels
            .map(m => m.id)
            .filter(id => id && !/embed|whisper|tts|dall-e|moderation|audio/i.test(id))
            .slice(0, 60);
        }

        if (foundModels.length > 0) {
          state.detectedModels = foundModels;
          const currentInput = document.getElementById('api-model-input').value.trim();
          const preferred = foundModels.includes(currentInput) ? currentInput : foundModels[0];
          renderModelSelectOptions(provider, preferred, foundModels);
          if (!silent && resBox) {
            resBox.className = 'p-3.5 rounded-2xl text-xs sm:text-sm font-bold bg-emerald-50 border border-emerald-200 text-emerald-800';
            resBox.textContent = `✅ 偵測到 ${foundModels.length} 個此金鑰可用的模型！已自動選取：${preferred}，請按「儲存並測試連線」。`;
            resBox.classList.remove('hidden');
          }
          return foundModels;
        } else {
          if (!silent && resBox) {
            resBox.className = 'p-3.5 rounded-2xl text-xs sm:text-sm font-medium bg-amber-50 border border-amber-200 text-amber-900';
            resBox.textContent = '⚠️ 查詢成功但未回傳文字模型，請直接手動輸入你的模型名稱。';
            resBox.classList.remove('hidden');
          }
          return [];
        }
      } catch (err) {
        clearTimeout(timer);
        if (!silent && resBox) {
          resBox.className = 'p-3.5 rounded-2xl text-xs sm:text-sm font-medium bg-rose-50 border border-rose-200 text-rose-800';
          resBox.textContent = `❌ 無法偵測模型清單：${err.message || '連線失敗'}`;
          resBox.classList.remove('hidden');
        }
        return [];
      } finally {
        if (detectBtn) {
          detectBtn.disabled = false;
          detectBtn.textContent = '🔍 偵測此金鑰可用模型';
        }
      }
    }

    // 統一發送單次文字請求（供測試連線與正式生成共用）
    async function sendProviderRequest({ provider, apiKey, model, baseUrl, promptText, maxTokens = 2048, timeoutMs = 12000 }) {
      const controller = new AbortController();
      const timer = setTimeout(() => controller.abort(), timeoutMs);

      try {
        let resp;
        if (provider === 'gemini') {
          const cleanModel = model.replace(/^models\//, '');
          const url = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(cleanModel)}:generateContent?key=${encodeURIComponent(apiKey)}`;
          resp = await fetch(url, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              contents: [{ parts: [{ text: promptText }] }],
              generationConfig: { temperature: 0.85, maxOutputTokens: maxTokens }
            }),
            signal: controller.signal
          });
          clearTimeout(timer);
          if (resp.ok) {
            const data = await resp.json();
            const text = data?.candidates?.[0]?.content?.parts?.[0]?.text || '';
            return { ok: true, status: resp.status, text: text.trim(), error: '' };
          }
          let errMsg = `HTTP ${resp.status}`;
          try { const ej = await resp.json(); errMsg = ej?.error?.message || errMsg; } catch (e) {}
          return { ok: false, status: resp.status, text: '', error: errMsg };
        }

        if (provider === 'openai') {
          const endpoint = `${(baseUrl || 'https://api.openai.com/v1').replace(/\/+$/, '')}/chat/completions`;
          resp = await fetch(endpoint, {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
              'Authorization': `Bearer ${apiKey}`
            },
            body: JSON.stringify({
              model,
              messages: [{ role: 'user', content: promptText }],
              temperature: 0.85,
              max_tokens: maxTokens
            }),
            signal: controller.signal
          });
          clearTimeout(timer);
          if (resp.ok) {
            const data = await resp.json();
            const text = data?.choices?.[0]?.message?.content || '';
            return { ok: true, status: resp.status, text: text.trim(), error: '' };
          }
          let errMsg = `HTTP ${resp.status}`;
          try { const ej = await resp.json(); errMsg = ej?.error?.message || errMsg; } catch (e) {}
          return { ok: false, status: resp.status, text: '', error: errMsg };
        }

        if (provider === 'claude') {
          resp = await fetch('https://api.anthropic.com/v1/messages', {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
              'x-api-key': apiKey,
              'anthropic-version': '2023-06-01',
              'anthropic-dangerous-direct-browser-access': 'true'
            },
            body: JSON.stringify({
              model,
              max_tokens: maxTokens,
              messages: [{ role: 'user', content: promptText }]
            }),
            signal: controller.signal
          });
          clearTimeout(timer);
          if (resp.ok) {
            const data = await resp.json();
            const text = (data?.content || []).map(c => c.text || '').join('\n');
            return { ok: true, status: resp.status, text: text.trim(), error: '' };
          }
          let errMsg = `HTTP ${resp.status}`;
          try { const ej = await resp.json(); errMsg = ej?.error?.message || errMsg; } catch (e) {}
          return { ok: false, status: resp.status, text: '', error: errMsg };
        }

        clearTimeout(timer);
        return { ok: false, status: 0, text: '', error: '不支援的供應商類型' };
      } catch (err) {
        clearTimeout(timer);
        const reason = err.name === 'AbortError' ? '連線逾時' : (err.message || '網路無法連線');
        return { ok: false, status: 0, text: '', error: reason };
      }
    }

    async function testAndSaveApiKey() {
      const provider = document.getElementById('api-provider-select').value;
      const key = document.getElementById('api-key-input').value.trim();
      const baseUrl = (document.getElementById('api-baseurl-input').value.trim() || 'https://api.openai.com/v1').replace(/\/+$/, '');
      let model = document.getElementById('api-model-input').value.trim() || document.getElementById('api-model-select').value;
      const resBox = document.getElementById('api-test-result');
      const testBtn = document.getElementById('api-test-btn');

      if (!key) {
        resBox.className = 'p-3.5 rounded-2xl text-xs sm:text-sm font-medium bg-rose-50 border border-rose-200 text-rose-800';
        resBox.textContent = '❌ 請先貼上 API Key。';
        resBox.classList.remove('hidden');
        return;
      }

      if (!model) {
        model = PROVIDER_DEFAULT_MODELS[provider]?.[0] || 'gemini-2.5-flash';
      }

      testBtn.disabled = true;
      testBtn.textContent = '⏳ 測試連線中...';
      resBox.className = 'p-3.5 rounded-2xl text-xs sm:text-sm font-medium bg-indigo-50 border border-indigo-200 text-indigo-900';
      resBox.textContent = `正在測試 ${provider.toUpperCase()}（${model}）連線...`;
      resBox.classList.remove('hidden');

      let result = await sendProviderRequest({
        provider,
        apiKey: key,
        model,
        baseUrl,
        promptText: '請只回覆：OK',
        maxTokens: 32,
        timeoutMs: 10000
      });

      // 若模型不支援 (404 / not found)，自動偵測此金鑰真正可用的模型並重試！
      if (!result.ok && (result.status === 404 || /not found|not supported|does not exist/i.test(result.error)) && provider !== 'claude') {
        resBox.textContent = `模型「${model}」不適用此金鑰，正在自動偵測可用的模型版本...`;
        const detected = await detectAvailableModels(true);
        for (const candidate of detected.slice(0, 3)) {
          if (candidate === model) continue;
          resBox.textContent = `正在自動改試可用模型：${candidate}...`;
          const retry = await sendProviderRequest({
            provider,
            apiKey: key,
            model: candidate,
            baseUrl,
            promptText: '請只回覆：OK',
            maxTokens: 32,
            timeoutMs: 10000
          });
          if (retry.ok) {
            model = candidate;
            result = retry;
            renderModelSelectOptions(provider, model, detected);
            break;
          }
        }
      }

      if (result.ok) {
        state.apiProvider = provider;
        state.userApiKey = key;
        state.geminiModel = model;
        state.apiBaseUrl = baseUrl;
        state.forceOffline = false;
        try {
          localStorage.setItem('sisai_api_provider', provider);
          localStorage.setItem('sisai_gemini_api_key', key);
          localStorage.setItem('sisai_gemini_model', model);
          localStorage.setItem('sisai_api_baseurl', baseUrl);
          localStorage.setItem('sisai_force_offline', 'false');
        } catch (e) {}
        updateConnectionUI();
        resBox.className = 'p-3.5 rounded-2xl text-xs sm:text-sm font-bold bg-emerald-50 border border-emerald-200 text-emerald-800';
        resBox.textContent = `🟢 連線成功！目前使用：${provider.toUpperCase()} / ${model}`;
        showToast(`🟢 連線成功（${model}）！`);
      } else {
        let friendly = '金鑰無效、權限不足或模型名稱不正確';
        if (result.status === 429) friendly = '此金鑰額度已達上限（429 Rate Limit）';
        else if (result.status === 404) friendly = '找不到此模型，請點上方「🔍 偵測此金鑰可用模型」挑選支援的版本';
        else if (result.status === 401 || result.status === 403) friendly = 'API Key 無效或尚未開通權限';
        resBox.className = 'p-3.5 rounded-2xl text-xs sm:text-sm font-medium bg-rose-50 border border-rose-200 text-rose-800';
        resBox.textContent = `❌ 連線失敗：${friendly}（${result.error}）`;
      }

      testBtn.disabled = false;
      testBtn.textContent = '🔌 儲存並測試連線';
    }

    // 呼叫 AI API（依使用者設定自動對應 Gemini / OpenAI 相容 / Claude）
    async function callGeminiAPI(promptText, timeoutMs = 15000) {
      if (!isOnlineModeActive()) {
        return { success: false, text: '', reason: '' };
      }

      const apiKey = getActiveApiKey();
      const provider = state.apiProvider || 'gemini';
      const model = state.geminiModel || PROVIDER_DEFAULT_MODELS[provider]?.[0] || 'gemini-2.5-flash';
      const baseUrl = state.apiBaseUrl || 'https://api.openai.com/v1';

      const res = await sendProviderRequest({
        provider,
        apiKey,
        model,
        baseUrl,
        promptText,
        maxTokens: 2048,
        timeoutMs: Math.max(timeoutMs, 15000)
      });

      if (res.ok && res.text && res.text.length > 20) {
        return { success: true, text: res.text, reason: '' };
      }
      return { success: false, text: '', reason: res.error || '連線失敗' };
    }

    // =========================================================================
    // 4. 步驟 1～4 膠囊按鈕渲染與互動邏輯
    // =========================================================================
    function renderAllChips() {
      renderMultiChips('genre-chips', [...PRESET_GENRES, ...state.customGenres], state.selectedGenres, toggleGenre);
      renderMultiChips('char-chips', [...PRESET_CHARS, ...state.customChars], state.selectedChars, toggleChar);
      renderSingleChips('era-chips', PRESET_ERAS, 'era', 'era-input');
      renderSingleChips('location-chips', PRESET_LOCATIONS, 'location', 'location-input');
      renderSingleChips('mood-chips', PRESET_MOODS, 'mood', 'mood-input');

      document.getElementById('era-input').value = state.era;
      document.getElementById('location-input').value = state.location;
      document.getElementById('mood-input').value = state.mood;
    }

    function renderMultiChips(containerId, items, selectedArr, onClickFn) {
      const box = document.getElementById(containerId);
      box.innerHTML = '';
      items.forEach(item => {
        const isSelected = selectedArr.includes(item);
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.textContent = isSelected ? `✓ ${item}` : item;
        btn.className = isSelected
          ? 'px-4 py-2 rounded-full text-sm sm:text-base font-semibold bg-indigo-700 text-white border border-indigo-700 shadow-xs transition-all'
          : 'px-4 py-2 rounded-full text-sm sm:text-base font-medium bg-[#FAF9F5] text-slate-700 border border-stone-200 hover:border-indigo-300 hover:bg-indigo-50/60 transition-all';
        btn.onclick = () => onClickFn(item);
        box.appendChild(btn);
      });
    }

    function renderSingleChips(containerId, items, stateKey, inputId) {
      const box = document.getElementById(containerId);
      box.innerHTML = '';
      items.forEach(item => {
        const isSelected = state[stateKey] === item;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.textContent = item;
        btn.className = isSelected
          ? 'px-3 py-1.5 rounded-full text-xs sm:text-sm font-semibold bg-indigo-700 text-white border border-indigo-700 transition-all'
          : 'px-3 py-1.5 rounded-full text-xs sm:text-sm font-medium bg-white text-slate-600 border border-stone-200 hover:border-indigo-300 hover:text-indigo-800 transition-all';
        btn.onclick = () => {
          state[stateKey] = item;
          document.getElementById(inputId).value = item;
          renderSingleChips(containerId, items, stateKey, inputId);
          updateLivePrompt();
        };
        box.appendChild(btn);
      });
    }

    function toggleGenre(item) {
      const idx = state.selectedGenres.indexOf(item);
      if (idx > -1) state.selectedGenres.splice(idx, 1);
      else state.selectedGenres.push(item);
      renderMultiChips('genre-chips', [...PRESET_GENRES, ...state.customGenres], state.selectedGenres, toggleGenre);
      updateLivePrompt();
    }

    function toggleChar(item) {
      const idx = state.selectedChars.indexOf(item);
      if (idx > -1) state.selectedChars.splice(idx, 1);
      else state.selectedChars.push(item);
      renderMultiChips('char-chips', [...PRESET_CHARS, ...state.customChars], state.selectedChars, toggleChar);
      updateLivePrompt();
    }

    function addCustomTag(type) {
      const inputId = type === 'genre' ? 'custom-genre-input' : 'custom-char-input';
      const inputEl = document.getElementById(inputId);
      const raw = inputEl.value.trim();
      if (!raw) return;

      const parts = raw.split(/[、,，\s]+/).map(s => s.trim()).filter(Boolean);
      parts.forEach(val => {
        if (type === 'genre') {
          if (!PRESET_GENRES.includes(val) && !state.customGenres.includes(val)) state.customGenres.push(val);
          if (!state.selectedGenres.includes(val)) state.selectedGenres.push(val);
        } else {
          if (!PRESET_CHARS.includes(val) && !state.customChars.includes(val)) state.customChars.push(val);
          if (!state.selectedChars.includes(val)) state.selectedChars.push(val);
        }
      });

      inputEl.value = '';
      renderAllChips();
      updateLivePrompt();
      showToast(`已加入自訂${type === 'genre' ? '劇情' : '角色'}：${parts.join('、')}`);
    }

    function selectLength(mode, refreshPrompt = true) {
      state.lengthMode = mode;
      const chapBox = document.getElementById('chapter-config-box');

      if (mode === 'short') {
        state.totalChapters = 1;
        chapBox.classList.add('hidden');
      } else if (mode === 'medium') {
        state.totalChapters = 5;
        chapBox.classList.remove('hidden');
      } else {
        state.totalChapters = 12;
        chapBox.classList.remove('hidden');
      }

      document.getElementById('custom-chapter-num').value = state.totalChapters;

      document.querySelectorAll('.length-card').forEach(card => {
        const active = card.dataset.length === mode;
        if (active) {
          card.classList.add('border-indigo-700', 'bg-indigo-50/70', 'shadow-xs');
          card.classList.remove('border-stone-200', 'bg-white', 'hover:border-indigo-300');
        } else {
          card.classList.remove('border-indigo-700', 'bg-indigo-50/70', 'shadow-xs');
          card.classList.add('border-stone-200', 'bg-white', 'hover:border-indigo-300');
        }
      });

      updateChapterButtonsUI();
      if (refreshPrompt) updateLivePrompt();
    }

    function setTotalChapters(num) {
      state.totalChapters = Math.max(2, Math.min(100, parseInt(num, 10) || 5));
      document.getElementById('custom-chapter-num').value = state.totalChapters;
      updateChapterButtonsUI();
      updateLivePrompt();
    }

    function handleCustomChapterInput(val) {
      const n = parseInt(val, 10);
      if (!isNaN(n) && n >= 2 && n <= 100) {
        state.totalChapters = n;
        updateChapterButtonsUI();
        updateLivePrompt();
      }
    }

    function updateChapterButtonsUI() {
      document.querySelectorAll('.chap-btn').forEach(btn => {
        const active = parseInt(btn.dataset.chap, 10) === state.totalChapters;
        if (active) {
          btn.classList.add('bg-indigo-700', 'text-white', 'border-indigo-700');
          btn.classList.remove('bg-white', 'text-slate-700', 'border-stone-200');
        } else {
          btn.classList.remove('bg-indigo-700', 'text-white', 'border-indigo-700');
          btn.classList.add('bg-white', 'text-slate-700', 'border-stone-200');
        }
      });
    }

    function applyQuickPreset(index) {
      const p = QUICK_PRESETS[index];
      if (!p) return;
      state.selectedGenres = [...p.genres];
      state.selectedChars = [...p.chars];
      state.era = p.era;
      state.location = p.location;
      state.mood = p.mood;
      document.getElementById('idea-input').value = p.idea;
      renderAllChips();
      selectLength(p.lengthMode, false);
      if (p.lengthMode !== 'short') setTotalChapters(p.totalChapters);
      updateLivePrompt();
      showToast('已帶入靈感設定，按下「開始生成小說」即可創作！');
    }

    function resetAllSettings() {
      state.selectedGenres = ['溫馨日常'];
      state.customGenres = [];
      state.selectedChars = ['老師'];
      state.customChars = [];
      state.era = '現代';
      state.location = '台北街頭';
      state.mood = '溫馨療癒';
      document.getElementById('custom-genre-input').value = '';
      document.getElementById('custom-char-input').value = '';
      document.getElementById('idea-input').value = '';
      renderAllChips();
      selectLength('short', true);
      showToast('已重設為預設條件');
    }

    // =========================================================================
    // 5. 即時收集使用者設定與組合結構化 Prompt
    // =========================================================================
    function collectCurrentConfig() {
      const extraGenre = document.getElementById('custom-genre-input').value.trim();
      const extraChar = document.getElementById('custom-char-input').value.trim();

      const genres = [...state.selectedGenres];
      if (extraGenre) genres.push(extraGenre);

      const chars = [...state.selectedChars];
      if (extraChar) chars.push(extraChar);

      const era = document.getElementById('era-input').value.trim() || '現代';
      const location = document.getElementById('location-input').value.trim() || '台北街頭';
      const mood = document.getElementById('mood-input').value.trim() || '溫馨療癒';
      const idea = document.getElementById('idea-input').value.trim();

      const lengthLabel = state.lengthMode === 'short'
        ? '短篇小說（單篇完結，約 600–800 字）'
        : state.lengthMode === 'medium'
          ? `中篇小說（共 ${state.totalChapters} 章連載）`
          : `長篇小說（共 ${state.totalChapters} 章史詩連載）`;

      return {
        genres: genres.length ? genres : ['溫馨日常'],
        chars: chars.length ? chars : ['主角'],
        lengthMode: state.lengthMode,
        totalChapters: state.totalChapters,
        lengthLabel,
        era,
        location,
        mood,
        idea
      };
    }

    function buildStructuredPrompt(cfg, chapterNum = 1, followupInstruction = '') {
      const isSingle = cfg.lengthMode === 'short';
      const chapterScope = isSingle
        ? '單篇完整完結（具備完整起承轉合）'
        : `第 ${chapterNum} 章（共 ${cfg.totalChapters} 章連載，本章結尾請自然留白或埋下伏筆以利續寫）`;

      let prompt = `【SISAI 系統自動界定之 AI 小說生成指令（Prompt）】
• 角色定位：精通繁體中文文學與故事節奏的專業小說家
• 1. 何種劇情：${cfg.genres.join('、')}
• 2. 核心角色：${cfg.chars.join('、')}
• 3. 篇幅與進度：${cfg.lengthLabel}｜本次撰寫：${chapterScope}
• 4. 時空場景：年代「${cfg.era}」／地點「${cfg.location}」／氛圍「${cfg.mood}」
• 5. 補充情節：${cfg.idea || '由 AI 依據上述要件自由發揮精彩開場與衝突'}
• 敘事結構規範：
  - 【起】迅速建立「${cfg.era}・${cfg.location}」畫面感並讓「${cfg.chars.join('、')}」登場
  - 【承】圍繞「${cfg.genres.join('、')}」主軸推進互動與事件張力
  - 【轉】安排令人眼睛一亮的關鍵轉折或情感高潮
  - 【合】呼應「${cfg.mood}」氛圍收束本章
• 輸出格式：第一行請輸出《作品或章節標題》，正文以流暢繁體中文分段撰寫（約 650–850 字），不顯示大綱標籤。`;

      if (followupInstruction) {
        prompt += `\n• 本次對話微調／續寫指令：${followupInstruction}`;
      }
      return prompt;
    }

    function updateLivePrompt() {
      const cfg = collectCurrentConfig();
      const prompt = buildStructuredPrompt(cfg, 1);
      document.getElementById('live-prompt-preview').textContent = prompt;
    }

    function toggleLivePromptBox() {
      const box = document.getElementById('live-prompt-box');
      const arrow = document.getElementById('prompt-toggle-arrow');
      const hidden = box.classList.toggle('hidden');
      arrow.textContent = hidden ? '展開 ▼' : '收合 ▲';
    }

    // =========================================================================
    // 6. 小說生成、續寫與「轉為動畫分鏡腳本」核心引擎
    // =========================================================================
    function handleStartGenerate() {
      if (state.isGenerating) return;
      if (!state.isVip) {
        state.pendingAction = () => startNewStoryGeneration();
        openGateModal();
        return;
      }
      startNewStoryGeneration();
    }

    async function startNewStoryGeneration() {
      const cfg = collectCurrentConfig();
      state.currentStory = { title: '', cfg, chapters: [] };
      document.getElementById('chapters-container').innerHTML = '';
      document.getElementById('result-section').classList.remove('hidden');

      await generateChapter(1, '');
    }

    async function handleNextChapter() {
      if (state.isGenerating) return;
      if (!state.isVip) {
        state.pendingAction = () => handleNextChapter();
        openGateModal();
        return;
      }
      const nextNum = state.currentStory.chapters.length + 1;
      await generateChapter(nextNum, '自然承接上一章結尾，推進全新劇情與角色互動');
    }

    async function handleFollowupSubmit() {
      if (state.isGenerating) return;
      const inputEl = document.getElementById('followup-input');
      const instruction = inputEl.value.trim();
      if (!instruction) {
        showToast('請輸入您想微調或續寫的想法！');
        inputEl.focus();
        return;
      }
      if (!state.isVip) {
        state.pendingAction = () => handleFollowupSubmit();
        openGateModal();
        return;
      }
      inputEl.value = '';
      const nextNum = state.currentStory.chapters.length + 1;
      await generateChapter(nextNum, instruction);
    }

    async function generateChapter(chapterNum, followupInstruction) {
      state.isGenerating = true;
      const cfg = state.currentStory.cfg || collectCurrentConfig();
      const promptUsed = buildStructuredPrompt(cfg, chapterNum, followupInstruction);

      showGeneratingIndicator(`SISAI 正在撰寫${cfg.lengthMode === 'short' && chapterNum === 1 ? '短篇小說' : `第 ${chapterNum} 章`}...`);

      // 組合前情提要（若有前章）
      let apiPrompt = promptUsed;
      if (chapterNum > 1 && state.currentStory.chapters.length > 0) {
        const lastChap = state.currentStory.chapters[state.currentStory.chapters.length - 1];
        apiPrompt = `【前情提要（第 ${lastChap.chapterNum} 章：《${lastChap.title}》）】\n${lastChap.fullText.slice(-800)}\n\n${promptUsed}`;
      }

      const apiRes = await callGeminiAPI(apiPrompt, 12000);
      let title = '';
      let paragraphs = [];
      let engineMode = 'cloud';
      let fallbackReason = '';

      if (apiRes.success) {
        const parsed = parseTitleAndParagraphs(apiRes.text, chapterNum);
        title = parsed.title;
        paragraphs = parsed.paragraphs;
      } else {
        if (!isOnlineModeActive()) {
          await new Promise(r => setTimeout(r, 450));
        }
        engineMode = 'offline';
        fallbackReason = apiRes.reason || '';
        const fallback = buildOfflineNovelChapter(cfg, chapterNum, followupInstruction);
        title = fallback.title;
        paragraphs = fallback.paragraphs;
      }

      if (chapterNum === 1) {
        state.currentStory.title = title;
      }

      const chapterObj = {
        id: 'ch-' + Date.now(),
        chapterNum,
        title,
        paragraphs,
        fullText: paragraphs.join('\n\n'),
        promptUsed,
        engineMode,
        fallbackReason,
        followupInstruction,
        storyboard: null
      };

      state.currentStory.chapters.push(chapterObj);
      hideGeneratingIndicator();
      renderChapterCard(chapterObj);
      updateProgressBadge();

      state.isGenerating = false;
    }

    function parseTitleAndParagraphs(raw, chapterNum) {
      const lines = raw.replace(/\r\n/g, '\n').split('\n').map(l => l.trim()).filter(Boolean);
      let title = chapterNum === 1 ? 'SISAI 原創物語' : `第 ${chapterNum} 章・新篇章`;
      let body = lines;

      if (lines.length > 1) {
        const first = lines[0].replace(/^#+\s*/, '').replace(/^\*\*|\*\*$/g, '').trim();
        const m = first.match(/《(.+?)》/);
        if (m) {
          title = m[1].trim();
          body = lines.slice(1);
        } else if (first.length <= 28 && !/[。！？]$/.test(first)) {
          title = first.replace(/[《》「」]/g, '');
          body = lines.slice(1);
        }
      }
      return { title, paragraphs: body };
    }

    // 離線保底引擎：把所有勾選與自填的劇情、角色、年代、地點、氛圍、想法自然編織成通順章節
    function buildOfflineNovelChapter(cfg, chapterNum, followupInstruction) {
      const genreStr = cfg.genres.join('與');
      const mainChar = cfg.chars[0] || '主角';
      const subChar = cfg.chars[1] || '神秘旅人';
      const allCharsStr = cfg.chars.join('、');
      const ideaSnippet = cfg.idea ? `「${cfg.idea.replace(/[。！？]$/, '')}」` : `一場融合${genreStr}色彩的命運交會`;

      if (chapterNum === 1) {
        const title = `${cfg.location}的${mainChar}：${cfg.genres[0]}序曲`;
        return {
          title,
          paragraphs: [
            `在${cfg.era}的${cfg.location}，空氣裡瀰漫著一股令人難忘的${cfg.mood}氣息。這一天原本與往常並無不同，直到${mainChar}在轉角停下腳步，無意間捲入了${ideaSnippet}。`,
            `「沒想到會在這裡遇見你。」${subChar}緩緩走近，眼神裡藏著只有局中人才懂的深意。隨著${allCharsStr}彼此展開對話，原本平靜的表象底下，屬於${genreStr}故事特有的伏筆與張力，正悄然浮上水面。`,
            `兩人沿著${cfg.location}的熟悉小徑前行，一面交換彼此掌握的線索，一面試著釐清眼前的謎團。過程中既有意外的考驗，也有直擊人心的真誠互動，讓這場相遇變得格外立體生動。`,
            `就在局勢陷入膠著的關鍵時刻，${mainChar}忽然想起先前被忽略的一個微小細節——原來真正的轉折點，就藏在${subChar}最初留下的那句提醒裡。這個發現瞬間扭轉了眼前的僵局，也讓所有人的命運齒輪重新開始轉動。`,
            cfg.lengthMode === 'short'
              ? `風波終於在${cfg.mood}的餘韻中圓滿落幕。回望${cfg.era}的${cfg.location}，${allCharsStr}相視而笑，明白這段經歷早已在彼此生命裡，刻下了最珍貴而永恆的印記。`
              : `夜幕降臨在${cfg.location}，第一場風波雖暫告一段落，但遠方微亮的燈火與未解的線索，正悄悄預告著第 2 章即將到來的更大考驗。`
          ]
        };
      }

      const focusNote = followupInstruction || '延續前章埋下的伏筆並揭開新線索';
      const title = `第 ${chapterNum} 章・${focusNote.slice(0, 10)}`;
      return {
        title,
        paragraphs: [
          `承接上一章的餘韻，${cfg.era}的${cfg.location}迎來了截然不同的清晨。針對「${focusNote}」這條全新的發展脈絡，${mainChar}再次整理好思緒，決定主動踏出下一步。`,
          `「這件事比我們想像的還要耐人尋味。」${subChar}將手邊的新發現遞到${mainChar}眼前，周遭瀰漫著濃厚的${cfg.mood}氛圍。圍繞著${genreStr}的核心衝突，${allCharsStr}之間的默契也在一次次交鋒與互信中逐漸升溫。`,
          `正當他們以為已經接近答案時，一個意想不到的轉折打破了原有的推測。${mainChar}臨危不亂，憑藉細膩的觀察與勇氣，在關鍵時刻做出果斷的選擇，成功為眾人開闢出一條嶄新的出路。`,
          `隨著本章漸近尾聲，${cfg.location}的風聲似乎也溫柔了幾分。無論前方還有多少未知在等待，${allCharsStr}都已經做好準備，攜手迎接下一段更加精彩的篇章。`
        ]
      };
    }

    // 🎞️ 轉為動畫分鏡腳本
    async function handleConvertStoryboard() {
      if (state.isGenerating || state.currentStory.chapters.length === 0) return;
      if (!state.isVip) {
        state.pendingAction = () => handleConvertStoryboard();
        openGateModal();
        return;
      }

      const lastChap = state.currentStory.chapters[state.currentStory.chapters.length - 1];
      state.isGenerating = true;
      showGeneratingIndicator('🎞️ SISAI 正在將最新章節轉換為「AI 動畫分鏡腳本」...');

      const sbPrompt = `請將以下小說章節改寫為 4 個鏡頭的「AI 動畫分鏡腳本」，請嚴格使用 JSON 陣列格式回傳，不要有其他多餘文字，每個物件包含 shot（鏡頭編號與景別，如「鏡頭 1｜遠景」）、visual（畫面描述，適合給 AI 動畫工具生成畫面）、narration（旁白）、dialogue（角色對白）。\n\n小說內容：\n${lastChap.fullText}`;

      let scenes = null;
      let sbMode = 'offline';
      let sbReason = '';
      const apiRes = await callGeminiAPI(sbPrompt, 9000);
      if (apiRes.success) {
        try {
          const jsonMatch = apiRes.text.match(/\[[\s\S]*\]/);
          if (jsonMatch) {
            const parsed = JSON.parse(jsonMatch[0]);
            if (Array.isArray(parsed) && parsed.length > 0) {
              scenes = parsed;
              sbMode = 'cloud';
            }
          }
        } catch (e) {
          scenes = null;
          sbReason = '分鏡格式解析失敗';
        }
      } else {
        sbReason = apiRes.reason || '';
      }

      if (!scenes) {
        await new Promise(r => setTimeout(r, 350));
        scenes = buildOfflineStoryboard(state.currentStory.cfg || collectCurrentConfig(), lastChap);
      }

      lastChap.storyboard = scenes;
      hideGeneratingIndicator();
      renderStoryboardInChapter(lastChap.id, scenes, sbMode, sbReason);
      state.isGenerating = false;
      showToast('🎞️ 已成功生成動畫分鏡腳本！');
    }

    function buildOfflineStoryboard(cfg, chap) {
      const mainChar = cfg.chars[0] || '主角';
      const subChar = cfg.chars[1] || '夥伴';
      return [
        {
          shot: '鏡頭 1｜建立遠景',
          visual: `動畫電影質感，緩慢推鏡展現「${cfg.era}・${cfg.location}」全景，光影呈現「${cfg.mood}」色調，微風與粒子細節生動。`,
          narration: `在${cfg.era}的${cfg.location}，一段關於${cfg.genres.join('與')}的故事正悄然展開。`,
          dialogue: '（環境音與柔和配樂漸入）'
        },
        {
          shot: '鏡頭 2｜中景互動',
          visual: `${mainChar}與${subChar}在場景中初次交會，人物表情細膩生動，鏡頭在兩人之間流暢切換。`,
          narration: '一場看似偶然的相遇，卻悄悄牽動了命運的齒輪。',
          dialogue: `${subChar}：「沒想到會在這裡遇見你，準備好聽聽真正的故事了嗎？」`
        },
        {
          shot: '鏡頭 3｜特寫轉折',
          visual: `特寫${mainChar}恍然大悟的眼神與手中關鍵信物，背景光線瞬間變化，營造戲劇張力。`,
          narration: '原來最關鍵的答案，從一開始就藏在細節裡。',
          dialogue: `${mainChar}：「我終於明白了……這一切都不是巧合！」`
        },
        {
          shot: '鏡頭 4｜溫暖拉遠',
          visual: `鏡頭緩緩拉遠，${cfg.chars.join('與')}並肩望向遠方天際線，畫面柔和淡出，留白感十足。`,
          narration: `《${chap.title}》的餘韻在${cfg.location}久久不散。`,
          dialogue: '（主題旋律響起，準備進入下一章）'
        }
      ];
    }

    function renderChapterCard(chap) {
      const container = document.getElementById('chapters-container');
      const card = document.createElement('article');
      card.id = `card-${chap.id}`;
      card.className = 'bg-white rounded-3xl border border-stone-200 shadow-xs overflow-hidden animate-fade-in';

      const engineTag = chap.engineMode === 'cloud'
        ? `<span title="綠燈" class="inline-flex items-center justify-center w-6 h-6 rounded-full bg-emerald-50 border border-emerald-200"><span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span></span>`
        : `<button type="button" onclick="openApiModal()" title="${chap.fallbackReason ? escapeHtml(chap.fallbackReason) : '紅燈（點擊設定 API）'}" class="inline-flex items-center justify-center w-6 h-6 rounded-full bg-rose-50 hover:bg-rose-100 border border-rose-200 transition-colors"><span class="w-2.5 h-2.5 rounded-full bg-rose-500"></span></button>`;

      const followupBanner = chap.followupInstruction
        ? `<div class="px-6 py-2.5 bg-indigo-50/70 border-b border-indigo-100 text-xs sm:text-sm text-indigo-900">💬 您的微調／續寫指令：${escapeHtml(chap.followupInstruction)}</div>`
        : '';

      card.innerHTML = `
        ${followupBanner}
        <div class="px-6 sm:px-8 pt-6 pb-3 flex flex-wrap items-center justify-between gap-2 border-b border-stone-100">
          <h3 class="font-serif text-xl sm:text-2xl font-bold text-slate-900">《${escapeHtml(chap.title)}》</h3>
          <div class="flex flex-wrap items-center gap-2">
            <span class="px-2.5 py-0.5 rounded-full bg-indigo-50 text-indigo-800 text-xs font-semibold">第 ${chap.chapterNum} 章</span>
            ${engineTag}
          </div>
        </div>
        <div class="px-6 sm:px-9 py-6">
          <div class="novel-prose font-serif text-slate-800 text-base sm:text-[18px]">
            ${chap.paragraphs.map(p => `<p>${escapeHtml(p)}</p>`).join('')}
          </div>
        </div>
        <div id="storyboard-slot-${chap.id}" class="hidden px-6 sm:px-8 pb-6"></div>
      `;

      container.appendChild(card);
      card.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function renderStoryboardInChapter(chapId, scenes, engineMode = 'offline', fallbackReason = '') {
      const slot = document.getElementById(`storyboard-slot-${chapId}`);
      if (!slot) return;
      slot.classList.remove('hidden');

      const sbBadge = engineMode === 'cloud'
        ? `<span title="綠燈" class="inline-flex items-center justify-center w-5 h-5 rounded-full bg-emerald-50 border border-emerald-200"><span class="w-2 h-2 rounded-full bg-emerald-500"></span></span>`
        : `<button type="button" onclick="openApiModal()" title="${fallbackReason ? escapeHtml(fallbackReason) : '紅燈（點擊設定 API）'}" class="inline-flex items-center justify-center w-5 h-5 rounded-full bg-rose-50 hover:bg-rose-100 border border-rose-200 transition-colors"><span class="w-2 h-2 rounded-full bg-rose-500"></span></button>`;

      slot.innerHTML = `
        <div class="mt-2 rounded-2xl border border-amber-200 bg-amber-50/50 p-4 sm:p-5 animate-fade-in">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <h4 class="font-bold text-sm sm:text-base text-amber-950">🎞️ AI 動畫分鏡腳本（可直接用於 AI 動畫製作）</h4>
            <div class="flex items-center gap-2">
              ${sbBadge}
              <span class="text-xs text-amber-700 font-medium">共 ${scenes.length} 個鏡頭</span>
            </div>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm bg-white rounded-xl overflow-hidden border border-amber-200/70">
              <thead class="bg-amber-100/70 text-amber-950">
                <tr>
                  <th class="p-3 font-bold w-28">鏡頭</th>
                  <th class="p-3 font-bold">畫面描述（AI 繪圖／動畫提示）</th>
                  <th class="p-3 font-bold">旁白</th>
                  <th class="p-3 font-bold">角色對白</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-amber-100 text-slate-700">
                ${scenes.map(s => `
                  <tr>
                    <td class="p-3 font-semibold text-indigo-900 align-top">${escapeHtml(s.shot || '')}</td>
                    <td class="p-3 align-top leading-relaxed">${escapeHtml(s.visual || '')}</td>
                    <td class="p-3 align-top leading-relaxed">${escapeHtml(s.narration || '')}</td>
                    <td class="p-3 align-top leading-relaxed font-medium text-slate-900">${escapeHtml(s.dialogue || '')}</td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
      slot.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    }

    function updateProgressBadge() {
      const badge = document.getElementById('story-progress-badge');
      const count = state.currentStory.chapters.length;
      const cfg = state.currentStory.cfg || collectCurrentConfig();
      if (cfg.lengthMode === 'short' && count === 1) {
        badge.textContent = '短篇完結';
      } else {
        const total = Math.max(cfg.totalChapters, count);
        badge.textContent = `第 ${count} 章 / 共 ${total} 章`;
      }
    }

    function showGeneratingIndicator(msg) {
      document.getElementById('generating-status-text').textContent = msg;
      document.getElementById('generating-indicator').classList.remove('hidden');
      document.getElementById('generate-main-btn').disabled = true;
    }

    function hideGeneratingIndicator() {
      document.getElementById('generating-indicator').classList.add('hidden');
      document.getElementById('generate-main-btn').disabled = false;
    }

    function getFullStoryText() {
      return state.currentStory.chapters
        .map(c => `《${c.title}》（第 ${c.chapterNum} 章）\n\n${c.fullText}`)
        .join('\n\n────────────────\n\n');
    }

    function copyFullStory() {
      const text = getFullStoryText();
      if (!text) return;
      copyToClipboard(text, '已複製整篇小說內容到剪貼簿！');
    }

    function downloadFullStory() {
      const text = getFullStoryText();
      if (!text) return;
      const title = state.currentStory.title || 'SISAI原創小說';
      const content = `作品：${title}\n創作平台：SISAI｜AI 小說生成與共學平台\n============================\n\n${text}`;
      const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `${title}.txt`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('已下載 .txt 小說文字檔！');
    }

    function sendStoryToContest() {
      const text = getFullStoryText();
      if (!text) return;
      document.getElementById('sub-title').value = state.currentStory.title || '';
      document.getElementById('sub-content').value = text;
      switchTab('events');
      setTimeout(() => {
        document.getElementById('contest-form').scrollIntoView({ behavior: 'smooth', block: 'center' });
      }, 150);
      showToast('已自動將您的小說帶入競賽投稿表單！');
    }

    // =========================================================================
    // 7. 分頁 2：範例書架渲染與閱讀 Modal
    // =========================================================================
    function renderShelf() {
      const grid = document.getElementById('shelf-grid');
      grid.innerHTML = SAMPLE_BOOKS.map(book => `
        <article onclick="openReaderModal('${book.id}')" class="bg-white rounded-3xl border border-stone-200 p-6 cursor-pointer hover:border-indigo-400 hover:shadow-md transition-all flex flex-col justify-between group">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-3 py-1 rounded-full text-xs font-bold bg-indigo-50 text-indigo-800">${book.genre}</span>
              <span class="text-xs text-emerald-700 font-medium">SISAI 原創</span>
            </div>
            <h3 class="font-serif text-xl font-bold text-slate-900 group-hover:text-indigo-800 transition-colors mb-2.5">${book.title}</h3>
            <p class="text-sm text-slate-600 leading-relaxed mb-5">${book.summary}</p>
          </div>
          <div class="pt-3.5 border-t border-stone-100 flex items-center justify-between text-xs sm:text-sm font-semibold text-indigo-700">
            <span>閱讀全文與起承轉合解析</span>
            <span class="group-hover:translate-x-1 transition-transform">→</span>
          </div>
        </article>
      `).join('');
    }

    function openReaderModal(bookId) {
      const book = SAMPLE_BOOKS.find(b => b.id === bookId);
      if (!book) return;

      document.getElementById('reader-genre').textContent = book.genre;
      document.getElementById('reader-title').textContent = book.title;
      document.getElementById('reader-setting').textContent = book.setting;
      document.getElementById('reader-chars').textContent = book.chars;
      document.getElementById('reader-qi').textContent = book.qi;
      document.getElementById('reader-cheng').textContent = book.cheng;
      document.getElementById('reader-zhuan').textContent = book.zhuan;
      document.getElementById('reader-he').textContent = book.he;
      document.getElementById('reader-body').innerHTML = book.paragraphs.map(p => `<p>${escapeHtml(p)}</p>`).join('');

      document.getElementById('reader-trailer-btn').onclick = () => {
        closeReaderModal();
        openTrailerForSample(book.id);
      };

      document.getElementById('reader-apply-btn').onclick = () => {
        closeReaderModal();
        state.selectedGenres = [book.genre];
        state.selectedChars = [...book.charsList];
        state.era = book.era;
        state.location = book.location;
        state.mood = book.mood;
        document.getElementById('idea-input').value = book.idea;
        renderAllChips();
        selectLength('short', true);
        switchTab('studio');
        showToast(`已套用《${book.title}》設定，按下「開始生成小說」即可創作！`);
      };

      document.getElementById('reader-modal').classList.remove('hidden');
    }

    function closeReaderModal() {
      document.getElementById('reader-modal').classList.add('hidden');
    }

    // =========================================================================
    // 8. 分頁 3：書局聯名創意競賽投稿
    // =========================================================================
    function submitContest(e) {
      e.preventDefault();
      const author = document.getElementById('sub-author').value.trim();
      const email = document.getElementById('sub-email').value.trim();
      const title = document.getElementById('sub-title').value.trim();
      const code = 'SISAI-' + Math.floor(10000 + Math.random() * 90000);

      document.getElementById('contest-form').reset();
      openInfoModal(
        '🏆 作品投稿成功！',
        `
          <div class="space-y-1.5 text-sm">
            <div class="flex justify-between"><span class="text-slate-500">投稿編號</span><span class="font-mono font-bold text-slate-900">${code}</span></div>
            <div class="flex justify-between"><span class="text-slate-500">作品名稱</span><span class="font-semibold text-slate-900">《${escapeHtml(title)}》</span></div>
            <div class="flex justify-between"><span class="text-slate-500">作者</span><span>${escapeHtml(author)}</span></div>
            <p class="pt-2 mt-2 border-t border-stone-200 text-xs text-slate-500">書局評選結果與平台範例版權分潤通知將寄送至 ${escapeHtml(email)}。</p>
          </div>
        `,
        `<button onclick="closeInfoModal()" class="px-6 py-2.5 rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white text-sm font-semibold">完成</button>`
      );
    }

    // =========================================================================
    // 9. 分頁 4：會員與購物車
    // =========================================================================
    function addToCart(productId, notify = true) {
      const p = PRODUCTS[productId];
      if (!p) return;
      const found = state.cart.find(i => i.id === productId);
      if (found) {
        if (productId === 'membership') {
          if (notify) showToast('「SISAI 年度尊榮會員」已在購物車中');
          renderCart();
          return;
        }
        found.qty += 1;
      } else {
        state.cart.push({ id: productId, qty: 1 });
      }
      renderCart();
      if (notify) showToast(`已加入購物車：${p.name}`);
    }

    function changeQty(productId, delta) {
      const idx = state.cart.findIndex(i => i.id === productId);
      if (idx === -1) return;
      state.cart[idx].qty += delta;
      if (state.cart[idx].qty <= 0) state.cart.splice(idx, 1);
      renderCart();
    }

    function clearCart() {
      state.cart = [];
      renderCart();
      showToast('已清空購物車');
    }

    function renderCart() {
      const list = document.getElementById('cart-list');
      const totalQty = state.cart.reduce((s, i) => s + i.qty, 0);
      const totalPrice = state.cart.reduce((s, i) => s + PRODUCTS[i.id].price * i.qty, 0);

      ['cart-badge-desktop', 'cart-badge-mobile'].forEach(id => {
        const b = document.getElementById(id);
        if (!b) return;
        if (totalQty > 0) {
          b.textContent = totalQty;
          b.classList.remove('hidden');
        } else {
          b.classList.add('hidden');
        }
      });

      document.getElementById('cart-total').textContent = `NT$${totalPrice.toLocaleString()}`;
      document.getElementById('cart-clear-btn').classList.toggle('hidden', state.cart.length === 0);

      if (state.cart.length === 0) {
        list.innerHTML = `
          <div class="py-10 text-center rounded-2xl bg-[#FAF9F5] border border-dashed border-stone-300">
            <p class="text-sm font-medium text-slate-600">購物車目前是空的</p>
            <p class="text-xs text-slate-400 mt-1">請從上方點選加入會員或工作坊方案</p>
          </div>
        `;
        return;
      }

      list.innerHTML = state.cart.map(item => {
        const p = PRODUCTS[item.id];
        return `
          <div class="p-4 rounded-2xl bg-[#FAF9F5] border border-stone-200/80 flex items-center justify-between gap-3">
            <div class="min-w-0">
              <div class="font-bold text-sm text-slate-900">${p.name}</div>
              <div class="text-xs text-slate-500 mt-0.5">${p.desc}</div>
            </div>
            <div class="flex items-center gap-3 shrink-0">
              <div class="flex items-center bg-white border border-stone-200 rounded-xl overflow-hidden">
                <button type="button" onclick="changeQty('${item.id}', -1)" class="px-2.5 py-1 text-xs font-bold text-slate-600 hover:bg-stone-100">−</button>
                <span class="px-2 text-xs font-semibold text-slate-900">${item.qty}</span>
                <button type="button" onclick="changeQty('${item.id}', 1)" ${item.id === 'membership' ? 'disabled class="px-2.5 py-1 text-xs text-stone-300 cursor-not-allowed"' : 'class="px-2.5 py-1 text-xs font-bold text-slate-600 hover:bg-stone-100"'}>+</button>
              </div>
              <div class="text-right min-w-[72px]">
                <div class="text-sm font-bold text-slate-900">NT$${(p.price * item.qty).toLocaleString()}</div>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function submitOrder(e) {
      e.preventDefault();
      if (state.cart.length === 0) {
        showToast('請先至少加入一項服務到購物車！');
        return;
      }

      const name = document.getElementById('reg-name').value.trim();
      const email = document.getElementById('reg-email').value.trim();
      const phone = document.getElementById('reg-phone').value.trim();
      const group = document.getElementById('reg-group').value;

      const hasMembership = state.cart.some(i => i.id === 'membership');
      const total = state.cart.reduce((s, i) => s + PRODUCTS[i.id].price * i.qty, 0);
      const orderNo = 'SIS-' + Date.now().toString().slice(-6);
      const itemsHtml = state.cart.map(i => `
        <div class="flex justify-between text-xs sm:text-sm py-1">
          <span>${PRODUCTS[i.id].name} × ${i.qty}</span>
          <span class="font-medium">NT$${(PRODUCTS[i.id].price * i.qty).toLocaleString()}</span>
        </div>
      `).join('');

      if (hasMembership) {
        state.isVip = true;
        updateMemberUI();
      }

      state.cart = [];
      renderCart();
      document.getElementById('checkout-form').reset();

      openInfoModal(
        hasMembership ? '訂單完成！VIP 會員已自動開通' : '訂單已成立！感謝您的預約',
        `
          <div class="space-y-1.5 text-sm">
            <div class="flex justify-between"><span class="text-slate-500">訂單編號</span><span class="font-mono font-bold text-slate-900">${orderNo}</span></div>
            <div class="flex justify-between"><span class="text-slate-500">會員姓名</span><span>${escapeHtml(name)}（${escapeHtml(group)}）</span></div>
            <div class="flex justify-between"><span class="text-slate-500">聯絡信箱</span><span>${escapeHtml(email)}</span></div>
            <div class="flex justify-between"><span class="text-slate-500">聯絡電話</span><span>${escapeHtml(phone)}</span></div>
            <div class="pt-2 mt-2 border-t border-stone-200">${itemsHtml}</div>
            <div class="flex justify-between pt-2 mt-1 border-t border-stone-200 font-bold text-indigo-800 text-base">
              <span>總計金額</span>
              <span>NT$${total.toLocaleString()}</span>
            </div>
            ${hasMembership ? '<p class="mt-2.5 p-3 rounded-xl bg-emerald-50 text-emerald-800 text-xs sm:text-sm font-medium">👑 您現在已是 SISAI VIP 會員，歡迎立即回到創作室生成小說！</p>' : ''}
          </div>
        `,
        hasMembership
          ? `<button onclick="closeInfoModal(); switchTab('studio');" class="px-5 py-2.5 rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white text-sm font-semibold">立即前往創作室</button>
             <button onclick="closeInfoModal()" class="px-5 py-2.5 rounded-xl border border-stone-200 text-slate-600 text-sm font-medium">留在此頁</button>`
          : `<button onclick="closeInfoModal()" class="px-6 py-2.5 rounded-xl bg-indigo-700 hover:bg-indigo-800 text-white text-sm font-semibold">完成</button>`
      );
    }

    // =========================================================================
    // 10. 共用 Modal、剪貼簿與 Toast 工具函式
    // =========================================================================
    function openInfoModal(title, bodyHtml, actionsHtml) {
      document.getElementById('info-modal-title').textContent = title;
      document.getElementById('info-modal-body').innerHTML = bodyHtml;
      document.getElementById('info-modal-actions').innerHTML = actionsHtml;
      document.getElementById('info-modal').classList.remove('hidden');
    }

    function closeInfoModal() {
      document.getElementById('info-modal').classList.add('hidden');
    }

    function copyToClipboard(text, msg) {
      try {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        document.body.removeChild(ta);
        showToast(msg);
      } catch (e) {
        showToast('複製失敗，請手動選取複製');
      }
    }

    function showToast(message) {
      const box = document.getElementById('toast-box');
      const el = document.createElement('div');
      el.className = 'pointer-events-auto px-4 py-3 rounded-2xl bg-slate-900 text-white text-xs sm:text-sm font-medium shadow-lg animate-fade-in';
      el.textContent = message;
      box.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s ease';
        setTimeout(() => el.remove(), 260);
      }, 2800);
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    // =========================================================================
    // 11. SISAI 電影級作品預告片劇場（Canvas 動畫 ＋ 配樂 ＋ 中文旁白 ＋ WebM 錄製）
    // =========================================================================
    // 11. SISAI AI 短劇／爆款廣告風＆電影預告片劇場（2D 人物演出 ＋ 互動抉擇 ＋ 配樂音效 ＋ WebM 錄製）
    // =========================================================================
    const trailerEngine = {
      sourceData: null,
      scenes: [],
      scriptSourceMode: 'offline',
      visualMode: 'drama',    // 'drama' (AI短劇/瘋狂水世界廣告風) | 'cinema' (電影海報預告風)
      styleVariant: 0,
      totalDuration: 15,      // 預設 15 秒精華預告（每幕 3 秒，錄製最快）
      sceneDuration: 3,
      isPlaying: false,
      isRecording: false,
      currentTime: 0,
      lastFrameTs: 0,
      lastSpokenScene: -1,
      lastSfxScene: -1,
      choiceClickSfxDone: false,
      rafId: null,
      bgmEnabled: true,
      voiceEnabled: false,
      audioCtx: null,
      masterGain: null,
      audioDest: null,
      bgmNodes: [],
      bgmInterval: null,
      particles: [],
      mediaRecorder: null,
      recordedChunks: [],
      lastExportUrl: null
    };

    function openTrailerForCurrentStory() {
      if (!state.currentStory.chapters.length) {
        showToast('請先生成一篇小說，即可製作專屬作品預告片！');
        return;
      }
      if (!state.isVip) {
        state.pendingAction = () => openTrailerForCurrentStory();
        openGateModal();
        return;
      }
      const cfg = state.currentStory.cfg || collectCurrentConfig();
      const firstChap = state.currentStory.chapters[0];
      const count = state.currentStory.chapters.length;
      const chapterLabel = cfg.lengthMode === 'short' && count === 1
        ? '短篇原創完結'
        : `連載第 1–${count} 章`;

      launchTrailerModal({
        title: state.currentStory.title || firstChap.title,
        genre: cfg.genres[0] || '溫馨日常',
        allGenres: cfg.genres.join('・'),
        chars: cfg.chars.join('、'),
        era: cfg.era,
        location: cfg.location,
        mood: cfg.mood,
        chapterLabel,
        fullText: getFullStoryText()
      });
    }

    function openTrailerForSample(bookId) {
      const book = SAMPLE_BOOKS.find(b => b.id === bookId);
      if (!book) return;
      launchTrailerModal({
        title: book.title,
        genre: book.genre,
        allGenres: book.genre,
        chars: book.charsList.join('、'),
        era: book.era,
        location: book.location,
        mood: book.mood,
        chapterLabel: 'SISAI 精選原創範例',
        fullText: book.paragraphs.join('\n\n')
      });
    }

    function parseCharacterPair(charsStr, genre) {
      const list = String(charsStr || '')
        .split(/[、,，\s]+/)
        .map(s => s.trim())
        .filter(Boolean);
      const char1 = list[0] || '主角';
      let fallback2 = '神秘對手';
      if (/科幻|未來|太空/.test(genre)) fallback2 = 'AI 艦長';
      else if (/愛情|溫馨|浪漫/.test(genre)) fallback2 = '命定之人';
      else if (/武打|俠客|奇幻/.test(genre)) fallback2 = '霸道幫主';
      else if (/宗教|禪|古寺/.test(genre)) fallback2 = '神祕高僧';
      else if (/懸疑|推理/.test(genre)) fallback2 = '幕後黑手';
      const char2 = list[1] || fallback2;
      return { char1, char2 };
    }

    async function launchTrailerModal(sourceData) {
      stopTrailerPlayback();
      trailerEngine.sourceData = sourceData;
      trailerEngine.styleVariant = 0;

      const modeSel = document.getElementById('trailer-mode-select');
      trailerEngine.visualMode = (modeSel && modeSel.value) || 'drama';

      const durVal = parseInt(document.getElementById('trailer-duration-select').value, 10) || 15;
      trailerEngine.totalDuration = durVal;
      trailerEngine.sceneDuration = durVal / 5;

      document.getElementById('trailer-export-preview').classList.add('hidden');
      document.getElementById('trailer-rec-progress-box').classList.add('hidden');
      document.getElementById('trailer-rec-badge').classList.add('hidden');

      document.getElementById('trailer-modal-title').textContent = `《${sourceData.title}》— AI 爆款短劇預告片`;
      document.getElementById('trailer-genre-badge').textContent = `${sourceData.allGenres}｜${sourceData.era}・${sourceData.location}`;
      document.getElementById('trailer-modal').classList.remove('hidden');

      const canvas = document.getElementById('trailer-canvas');
      canvas.width = 1280;
      canvas.height = 720;

      initTrailerParticles(sourceData.genre);

      if (isOnlineModeActive()) {
        document.getElementById('trailer-loading-overlay').classList.remove('hidden');
      } else {
        document.getElementById('trailer-loading-overlay').classList.add('hidden');
      }

      await prepareTrailerScript(sourceData);

      document.getElementById('trailer-loading-overlay').classList.add('hidden');
      updateTrailerSourceBadge();
      renderTrailerScriptCards();
      trailerEngine.currentTime = 0;
      trailerEngine.lastSpokenScene = -1;
      trailerEngine.lastSfxScene = -1;
      trailerEngine.choiceClickSfxDone = false;
      drawTrailerFrame(0);
      startTrailerPlayback();
    }

    function updateTrailerSourceBadge() {
      const el = document.getElementById('trailer-source-badge');
      if (!el) return;
      if (trailerEngine.scriptSourceMode === 'cloud') {
        el.className = 'inline-flex items-center justify-center w-5 h-5 rounded-full bg-emerald-500/20 border border-emerald-400/40';
        el.title = '綠燈';
        el.innerHTML = '<span class="w-2 h-2 rounded-full bg-emerald-400"></span>';
      } else {
        el.className = 'inline-flex items-center justify-center w-5 h-5 rounded-full bg-rose-500/20 border border-rose-400/40';
        el.title = '紅燈';
        el.innerHTML = '<span class="w-2 h-2 rounded-full bg-rose-500"></span>';
      }
    }

    function changeTrailerMode(val) {
      if (trailerEngine.isRecording) {
        showToast('錄製進行中，請先等待完成或停止錄製');
        return;
      }
      trailerEngine.visualMode = val || 'drama';
      drawTrailerFrame(trailerEngine.currentTime);
      showToast(val === 'drama' ? '🔥 已切換為「AI 短劇／手遊廣告風（人物演出）」' : '🎬 已切換為「電影質感預告風」');
    }

    function changeTrailerDuration(val) {
      if (trailerEngine.isRecording) {
        showToast('錄製進行中，請先等待錄製完成或停止錄製');
        return;
      }
      const dur = parseInt(val, 10) || 15;
      trailerEngine.totalDuration = dur;
      trailerEngine.sceneDuration = dur / 5;
      trailerEngine.currentTime = Math.min(trailerEngine.currentTime, dur);
      document.getElementById('trailer-time-total').textContent = formatTrailerTime(dur);
      renderTrailerScriptCards();
      drawTrailerFrame(trailerEngine.currentTime);
    }

    function formatTrailerTime(sec) {
      const s = Math.max(0, Math.floor(sec));
      const mm = String(Math.floor(s / 60)).padStart(2, '0');
      const ss = String(s % 60).padStart(2, '0');
      return `${mm}:${ss}`;
    }

    async function prepareTrailerScript(sourceData) {
      let scenes = null;
      trailerEngine.scriptSourceMode = 'offline';
      const { char1, char2 } = parseCharacterPair(sourceData.chars, sourceData.genre);

      if (isOnlineModeActive()) {
        const trailerPrompt = `請為小說《${sourceData.title}》（題材：${sourceData.allGenres}，時空：${sourceData.era}・${sourceData.location}，主角1：${char1}，角色2：${char2}）設計 5 幕「爆款 AI 短劇／手遊廣告風」預告腳本。請嚴格回傳 JSON 陣列（共 5 個物件，不要多餘文字），每個物件包含：
- tag（短標籤，6字內）
- headline（吸睛大標，14字內）
- subtitle（爆款短劇字幕，22字內）
- char1Line（${char1}的氣泡台詞，14字內，無則空字串）
- char2Line（${char2}的氣泡台詞，14字內，無則空字串）
- choiceA（僅第3幕填寫：搞笑或慘烈的錯誤選項，10字內）
- choiceB（僅第3幕填寫：霸氣逆襲的正確選項，10字內）
- voiceover（中文旁白短句，24字內）
第 5 幕的 headline 必須是《${sourceData.title}》。

故事節錄：
${(sourceData.fullText || '').slice(0, 850)}`;

        const apiRes = await callGeminiAPI(trailerPrompt, 7500);
        if (apiRes.success) {
          try {
            const match = apiRes.text.match(/\[[\s\S]*\]/);
            if (match) {
              const parsed = JSON.parse(match[0]);
              if (Array.isArray(parsed) && parsed.length >= 5) {
                scenes = parsed.slice(0, 5).map((item, idx) => ({
                  tag: String(item.tag || `第 ${idx + 1} 幕`).slice(0, 16),
                  headline: String(item.headline || sourceData.title).slice(0, 20),
                  subtitle: String(item.subtitle || '').slice(0, 32),
                  char1Line: String(item.char1Line || '').slice(0, 20),
                  char2Line: String(item.char2Line || '').slice(0, 20),
                  choiceA: String(item.choiceA || '轉身逃跑（後悔終生）').slice(0, 16),
                  choiceB: String(item.choiceB || '正面迎戰（戰力覺醒！）').slice(0, 16),
                  voiceover: String(item.voiceover || item.subtitle || item.headline || '').slice(0, 44)
                }));
                trailerEngine.scriptSourceMode = 'cloud';
              }
            }
          } catch (e) {
            scenes = null;
          }
        }
      }

      if (!scenes) {
        scenes = buildOfflineTrailerScript(sourceData, trailerEngine.styleVariant);
      }
      trailerEngine.scenes = scenes;
    }

    function buildOfflineTrailerScript(sourceData, variant = 0) {
      const { char1, char2 } = parseCharacterPair(sourceData.chars, sourceData.genre);
      const sentences = (sourceData.fullText || '')
        .replace(/\r\n/g, '\n')
        .split(/[。！？\n]+/)
        .map(s => s.trim())
        .filter(s => s.length >= 8 && s.length <= 36);

      const q1 = (sentences[0] || `在${sourceData.location}，意外竟突然降臨！`).slice(0, 24);
      const q2 = (sentences[Math.floor(sentences.length / 2)] || `沒人想到${char2}竟藏著驚天秘密！`).slice(0, 24);
      const q3 = (sentences[sentences.length - 1] || `一念之間的抉擇，將徹底改寫結局！`).slice(0, 24);

      const g = sourceData.genre || '';
      let choiceA = '低頭忍氣吞聲', choiceB = '霸氣反擊逆襲！';
      let line1 = '等等！這裡發生什麼事了？！';
      let line2 = `哼，憑你一個${char1}也敢管？`;
      let line4 = '看招！真正的實力現在才開始！';

      if (/愛情|溫馨|浪漫/.test(g)) {
        choiceA = '害羞轉身逃跑'; choiceB = '勇敢遞出真心！';
        line1 = '怎麼辦，心跳快停不住了！';
        line2 = '我們是不是在哪裡見過？';
        line4 = '這一次，我絕對不會放手！';
      } else if (/宗教|禪|古寺/.test(g)) {
        choiceA = '繼續執著煩惱'; choiceB = '一盞清茶悟道！';
        line1 = '人生為何如此多煩惱……';
        line2 = '施主，不如先喝口熱茶吧！';
        line4 = '我終於明白放下的真諦了！';
      } else if (/懸疑|推理/.test(g)) {
        choiceA = '假裝沒看見'; choiceB = '揭穿密室真相！';
        line1 = '不對！這現場一定有破綻！';
        line2 = '別白費力氣了，你找不到證據！';
        line4 = '真相只有一個，兇手就是你！';
      } else if (/科幻|未來|太空/.test(g)) {
        choiceA = '關閉系統投降'; choiceB = '啟動終極協議！';
        line1 = '警告！能源護盾快撐不住了！';
        line2 = '星際條約已經無法保護你！';
        line4 = '啟動隱藏核心，全線逆轉！';
      }

      const vOffset = variant % 3;
      const hookHead2 = ['竟然敢小看主角？！', '宿敵正面開嗆！', '危機瞬間引爆！'][vOffset];
      const hookHead4 = ['戰力飆升！絕地大反轉', '全場震驚！隱藏實力覺醒', '一招定勝負！爽度爆表'][vOffset];

      return [
        {
          tag: '開局震驚',
          headline: `${sourceData.location}突發危機！`,
          subtitle: q1,
          char1Line: line1,
          char2Line: '',
          choiceA,
          choiceB,
          voiceover: `在${sourceData.era}的${sourceData.location}，${char1}竟然遇上突發危機！`
        },
        {
          tag: '衝突升級',
          headline: hookHead2,
          subtitle: q2,
          char1Line: '你別太過分了！',
          char2Line: line2,
          choiceA,
          choiceB,
          voiceover: `${char2}霸氣登場挑釁，局面一觸即發！`
        },
        {
          tag: '命運二選一',
          headline: '換作是你，該怎麼選？',
          subtitle: `⚠️ ${char1}面臨人生最關鍵的抉擇！`,
          char1Line: '我該怎麼辦才好？！',
          char2Line: '快做決定吧！',
          choiceA,
          choiceB,
          voiceover: `關鍵時刻！你會選擇${choiceA}，還是${choiceB}？`
        },
        {
          tag: '爽劇逆襲',
          headline: hookHead4,
          subtitle: q3,
          char1Line: line4,
          char2Line: '不可能！這怎麼可能？！',
          choiceA,
          choiceB,
          voiceover: `選擇${choiceB}！${char1}瞬間覺醒逆轉全場！`
        },
        {
          tag: 'SISAI 爆款原創',
          headline: `《${sourceData.title}》`,
          subtitle: '想知道震撼結局？立即點開完整閱讀！',
          char1Line: '快來 SISAI 看我的故事！',
          char2Line: '下集更精彩！',
          choiceA,
          choiceB,
          voiceover: `SISAI 原創爆款短劇，${sourceData.title}，現在立即觀看完整結局！`
        }
      ];
    }

    function renderTrailerScriptCards() {
      const box = document.getElementById('trailer-script-list');
      if (!box) return;
      const seg = trailerEngine.sceneDuration;
      box.innerHTML = trailerEngine.scenes.map((sc, idx) => {
        const startStr = formatTrailerTime(idx * seg);
        const endStr = formatTrailerTime((idx + 1) * seg);
        return `
          <button
            type="button"
            id="trailer-script-card-${idx}"
            onclick="jumpToTrailerScene(${idx})"
            class="text-left p-3 rounded-xl bg-slate-900/90 hover:bg-slate-800 border border-slate-800 transition-all flex flex-col justify-between gap-1.5"
          >
            <div class="flex items-center justify-between gap-1 text-[10px] font-mono text-amber-400">
              <span>第 ${idx + 1} 幕</span>
              <span>${startStr}–${endStr}</span>
            </div>
            <div class="font-bold text-xs text-white line-clamp-1">${escapeHtml(sc.headline)}</div>
            <div class="text-[11px] text-slate-400 line-clamp-2 leading-relaxed">${escapeHtml(sc.char1Line || sc.subtitle)}</div>
          </button>
        `;
      }).join('');
    }

    function highlightActiveScriptCard(activeIdx) {
      for (let i = 0; i < 5; i++) {
        const card = document.getElementById(`trailer-script-card-${i}`);
        if (!card) continue;
        if (i === activeIdx) {
          card.classList.add('border-amber-400', 'bg-slate-800/95', 'ring-1', 'ring-amber-400/40');
          card.classList.remove('border-slate-800', 'bg-slate-900/90');
        } else {
          card.classList.remove('border-amber-400', 'bg-slate-800/95', 'ring-1', 'ring-amber-400/40');
          card.classList.add('border-slate-800', 'bg-slate-900/90');
        }
      }
    }

    function getTrailerTheme(genre, variant = 0) {
      const themes = [
        { id: 'scifi', bgTop: '#030B21', bgMid: '#0D2149', bgBot: '#1B144A', accent: '#38BDF8', secondary: '#818CF8', particleColor: 'rgba(125, 211, 252, 0.85)' },
        { id: 'romance', bgTop: '#26112E', bgMid: '#59204A', bgBot: '#8B3553', accent: '#FBBF24', secondary: '#F472B6', particleColor: 'rgba(251, 207, 232, 0.9)' },
        { id: 'martial', bgTop: '#140C09', bgMid: '#361A10', bgBot: '#6B2B0D', accent: '#F59E0B', secondary: '#EF4444', particleColor: 'rgba(251, 146, 60, 0.9)' },
        { id: 'zen', bgTop: '#101D2E', bgMid: '#243447', bgBot: '#593714', accent: '#FDE68A', secondary: '#D97706', particleColor: 'rgba(253, 230, 138, 0.88)' },
        { id: 'mystery', bgTop: '#060B19', bgMid: '#151E38', bgBot: '#29214D', accent: '#A5B4FC', secondary: '#6366F1', particleColor: 'rgba(199, 210, 254, 0.8)' }
      ];
      let baseIdx = 4;
      const g = String(genre || '');
      if (/科幻|未來|太空/.test(g)) baseIdx = 0;
      else if (/愛情|溫馨|校園|浪漫/.test(g)) baseIdx = 1;
      else if (/武打|俠客|奇幻|熱血/.test(g)) baseIdx = 2;
      else if (/宗教|禪|古寺|哲理/.test(g)) baseIdx = 3;
      return themes[(baseIdx + variant) % themes.length];
    }

    function initTrailerParticles(genre) {
      const list = [];
      for (let i = 0; i < 60; i++) {
        list.push({
          x: Math.random() * 1280,
          y: Math.random() * 720,
          r: 1.5 + Math.random() * 4.2,
          vx: (Math.random() - 0.5) * 34,
          vy: -14 - Math.random() * 32,
          alpha: 0.25 + Math.random() * 0.65,
          phase: Math.random() * Math.PI * 2
        });
      }
      trailerEngine.particles = list;
    }

    function roundRectPath(ctx, x, y, w, h, r) {
      const rr = Math.min(r, w / 2, h / 2);
      ctx.beginPath();
      ctx.moveTo(x + rr, y);
      ctx.arcTo(x + w, y, x + w, y + h, rr);
      ctx.arcTo(x + w, y + h, x, y + h, rr);
      ctx.arcTo(x, y + h, x, y, rr);
      ctx.arcTo(x, y, x + w, y, rr);
      ctx.closePath();
    }

    function wrapCanvasText(ctx, text, maxWidth) {
      const chars = Array.from(String(text || ''));
      const lines = [];
      let current = '';
      for (const ch of chars) {
        const test = current + ch;
        if (ctx.measureText(test).width > maxWidth && current.length > 0) {
          lines.push(current);
          current = ch;
        } else {
          current = test;
        }
      }
      if (current) lines.push(current);
      return lines.slice(0, 3);
    }

    // ---- 角色外觀系統：依角色名稱自動對應造型與道具 ----
    function getCharacterArchetype(roleName, isSecond = false) {
      const r = String(roleName || '');
      if (/王子|國王|皇子/.test(r)) {
        return { kind: 'prince', hair: '#F59E0B', outfit: '#1D4ED8', trim: '#FCD34D', skin: '#FFE2C6', prop: 'sword', hat: 'crown' };
      }
      if (/公主|女王|小姐|花店/.test(r)) {
        return { kind: 'princess', hair: '#6D28D9', outfit: '#EC4899', trim: '#FDE68A', skin: '#FFE6D4', prop: 'wand', hat: 'tiara', longHair: true };
      }
      if (/老師|教授|師/.test(r)) {
        return { kind: 'teacher', hair: '#334155', outfit: '#0F766E', trim: '#FEF3C7', skin: '#FFE0C2', prop: 'book', glasses: true };
      }
      if (/乞丐|行腳|高僧|和尚/.test(r)) {
        return { kind: 'beggar', hair: '#475569', outfit: '#78350F', trim: '#D97706', skin: '#F5CBA7', prop: 'staff', patched: true };
      }
      if (/律師|總裁|官員/.test(r)) {
        return { kind: 'lawyer', hair: '#1E293B', outfit: '#111827', trim: '#EF4444', skin: '#FFE2C8', prop: 'briefcase', glasses: true };
      }
      if (/俠客|幫主|武|劍/.test(r)) {
        return { kind: 'martial', hair: '#0F172A', outfit: isSecond ? '#7F1D1D' : '#1E3A8A', trim: '#F59E0B', skin: '#FAD7B8', prop: 'sword', headband: true };
      }
      if (/科學|博士|AI|艦長/.test(r)) {
        return { kind: 'scientist', hair: '#38BDF8', outfit: '#F1F5F9', trim: '#0284C7', skin: '#FFE4CC', prop: 'flask', visor: true };
      }
      if (/偵探|警|黑手/.test(r)) {
        return { kind: 'detective', hair: '#27272A', outfit: '#713F12', trim: '#FBBF24', skin: '#FDE0C6', prop: 'magnifier', hat: 'fedora' };
      }
      // 任何自訂角色：依名字雜湊配色
      let hash = 0;
      for (let i = 0; i < r.length; i++) hash = r.charCodeAt(i) + ((hash << 5) - hash);
      const palettes = [
        { hair: '#1E293B', outfit: '#4338CA', trim: '#FBBF24' },
        { hair: '#7C2D12', outfit: '#BE123C', trim: '#FDE047' },
        { hair: '#064E3B', outfit: '#0D9488', trim: '#FED7AA' },
        { hair: '#312E81', outfit: '#7E22CE', trim: '#F9A8D4' }
      ];
      const pal = palettes[Math.abs(hash + (isSecond ? 1 : 0)) % palettes.length];
      return { kind: 'custom', hair: pal.hair, outfit: pal.outfit, trim: pal.trim, skin: '#FFE2C6', prop: isSecond ? 'cape' : 'spark', longHair: isSecond };
    }

    // ---- 繪製生動 2D 動畫短劇人物（含呼吸、眨眼、講話嘴型、表情、揮動道具與名牌） ----
    function drawDramaCharacter(ctx, opts) {
      const {
        x, y, scale = 1, facing = 1, roleName = '主角', isSecond = false,
        emotion = 'normal', speaking = false, time = 0, aura = false,
        levelLabel = '', silhouette = false, knockedBack = false
      } = opts;

      const arch = getCharacterArchetype(roleName, isSecond);
      const bob = Math.sin(time * (speaking ? 11 : 4.2) + (isSecond ? 1.5 : 0)) * (speaking ? 6 : 3.5);
      const tilt = knockedBack ? -0.32 * facing : Math.sin(time * 3.1 + (isSecond ? 1 : 0)) * 0.03;

      ctx.save();
      ctx.translate(x, y + bob);
      ctx.rotate(tilt);
      ctx.scale(scale, scale);

      // 黃金覺醒氣場（逆襲高潮時！）
      if (aura && !silhouette) {
        for (let k = 0; k < 3; k++) {
          const pulse = 1 + 0.14 * Math.sin(time * 12 + k * 2);
          const g = ctx.createRadialGradient(0, -40, 20, 0, -40, 175 * pulse);
          g.addColorStop(0, 'rgba(253, 224, 71, 0.55)');
          g.addColorStop(0.55, 'rgba(249, 115, 22, 0.25)');
          g.addColorStop(1, 'rgba(251, 191, 36, 0)');
          ctx.fillStyle = g;
          ctx.beginPath();
          ctx.arc(0, -40, 175 * pulse, 0, Math.PI * 2);
          ctx.fill();
        }
        // 上升火焰光絲
        ctx.strokeStyle = 'rgba(254, 240, 138, 0.85)';
        ctx.lineWidth = 4;
        for (let i = -3; i <= 3; i++) {
          const fy = ((time * 240 + i * 37) % 180);
          ctx.beginPath();
          ctx.moveTo(i * 28, 70 - fy);
          ctx.lineTo(i * 28 + Math.sin(time * 10 + i) * 8, 25 - fy);
          ctx.stroke();
        }
      }

      // 腳下陰影
      ctx.fillStyle = 'rgba(0, 0, 0, 0.35)';
      ctx.beginPath();
      ctx.ellipse(0, 128, 72, 18, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.save();
      ctx.scale(facing, 1);

      // 長髮後擺（若為女性／長髮角色）
      if (arch.longHair) {
        ctx.fillStyle = silhouette ? '#0F172A' : arch.hair;
        ctx.beginPath();
        ctx.moveTo(-54, -95);
        ctx.quadraticCurveTo(-82, 10, -64 + Math.sin(time * 5) * 6, 82);
        ctx.lineTo(64 + Math.sin(time * 5) * 6, 82);
        ctx.quadraticCurveTo(80, 10, 54, -95);
        ctx.closePath();
        ctx.fill();
      }

      // 披風（王子／俠客）
      if (arch.kind === 'prince' || arch.kind === 'martial' || arch.prop === 'cape') {
        ctx.fillStyle = silhouette ? '#0B1120' : (arch.kind === 'prince' ? '#B91C1C' : arch.outfit);
        ctx.beginPath();
        ctx.moveTo(-48, -12);
        ctx.quadraticCurveTo(-102 + Math.sin(time * 7) * 12, 55, -88 + Math.sin(time * 7) * 14, 120);
        ctx.lineTo(52, 112);
        ctx.lineTo(44, -12);
        ctx.closePath();
        ctx.fill();
      }

      // 身體／服裝
      ctx.fillStyle = silhouette ? '#0F172A' : arch.outfit;
      ctx.strokeStyle = silhouette ? 'rgba(251, 191, 36, 0.55)' : '#0F172A';
      ctx.lineWidth = 4;
      roundRectPath(ctx, -56, -15, 112, 132, 30);
      ctx.fill();
      ctx.stroke();

      // 服裝飾邊／領口／領帶
      if (!silhouette) {
        ctx.fillStyle = arch.trim;
        if (arch.kind === 'lawyer' || arch.kind === 'teacher') {
          // 襯衫領與領帶
          ctx.fillStyle = '#FFFFFF';
          ctx.beginPath();
          ctx.moveTo(-22, -14);
          ctx.lineTo(22, -14);
          ctx.lineTo(0, 32);
          ctx.closePath();
          ctx.fill();
          ctx.fillStyle = arch.trim;
          ctx.beginPath();
          ctx.moveTo(-7, 2);
          ctx.lineTo(7, 2);
          ctx.lineTo(10, 62);
          ctx.lineTo(0, 74);
          ctx.lineTo(-10, 62);
          ctx.closePath();
          ctx.fill();
        } else if (arch.patched) {
          // 乞丐補丁
          ctx.fillStyle = '#A16207';
          ctx.fillRect(-32, 26, 24, 22);
          ctx.fillStyle = '#57534E';
          ctx.fillRect(14, 58, 22, 20);
        } else {
          // 英雄腰帶／裝飾線
          ctx.fillRect(-54, 48, 108, 12);
          ctx.beginPath();
          ctx.arc(0, 54, 10, 0, Math.PI * 2);
          ctx.fillStyle = '#FEF08A';
          ctx.fill();
        }
      }

      // 手臂與動態道具（揮動演出！）
      const armWave = Math.sin(time * (aura ? 14 : 6)) * (speaking || aura ? 0.35 : 0.12);
      ctx.save();
      ctx.translate(48, 12);
      ctx.rotate(-0.45 + armWave);
      ctx.fillStyle = silhouette ? '#0F172A' : arch.outfit;
      roundRectPath(ctx, -12, -10, 26, 62, 12);
      ctx.fill();
      ctx.stroke();
      // 手掌
      ctx.fillStyle = silhouette ? '#1E293B' : arch.skin;
      ctx.beginPath();
      ctx.arc(2, 54, 13, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      // 道具繪製
      if (!silhouette) {
        if (arch.prop === 'sword') {
          ctx.fillStyle = '#F59E0B';
          ctx.fillRect(-14, 44, 32, 8);
          ctx.fillStyle = aura ? '#FEF08A' : '#E2E8F0';
          ctx.beginPath();
          ctx.moveTo(-5, 44);
          ctx.lineTo(5, 44);
          ctx.lineTo(0, -68);
          ctx.closePath();
          ctx.fill();
          if (aura) {
            ctx.strokeStyle = '#F59E0B';
            ctx.lineWidth = 3;
            ctx.stroke();
          }
        } else if (arch.prop === 'book') {
          ctx.fillStyle = '#92400E';
          roundRectPath(ctx, -10, 24, 36, 44, 5);
          ctx.fill();
          ctx.fillStyle = '#FEF3C7';
          ctx.fillRect(-4, 30, 24, 32);
        } else if (arch.prop === 'staff') {
          ctx.strokeStyle = '#92400E';
          ctx.lineWidth = 8;
          ctx.beginPath();
          ctx.moveTo(4, -55);
          ctx.lineTo(4, 95);
          ctx.stroke();
        } else if (arch.prop === 'magnifier') {
          ctx.strokeStyle = '#F59E0B';
          ctx.lineWidth = 6;
          ctx.beginPath();
          ctx.arc(8, 12, 20, 0, Math.PI * 2);
          ctx.fillStyle = 'rgba(186, 230, 253, 0.55)';
          ctx.fill();
          ctx.stroke();
        } else if (arch.prop === 'flask') {
          ctx.fillStyle = '#38BDF8';
          ctx.beginPath();
          ctx.arc(6, 28, 18, 0, Math.PI * 2);
          ctx.fill();
          ctx.strokeStyle = '#E0F2FE';
          ctx.lineWidth = 3;
          ctx.stroke();
        } else if (arch.prop === 'wand') {
          ctx.strokeStyle = '#FBBF24';
          ctx.lineWidth = 5;
          ctx.beginPath();
          ctx.moveTo(2, 54);
          ctx.lineTo(14, -22);
          ctx.stroke();
          ctx.fillStyle = '#FEF08A';
          ctx.beginPath();
          ctx.arc(15, -26, 12, 0, Math.PI * 2);
          ctx.fill();
        }
      }
      ctx.restore();

      // 脖子與頭部
      ctx.fillStyle = silhouette ? '#0F172A' : arch.skin;
      ctx.fillRect(-15, -34, 30, 24);

      ctx.beginPath();
      ctx.arc(0, -76, 56, 0, Math.PI * 2);
      ctx.fillStyle = silhouette ? '#0F172A' : arch.skin;
      ctx.fill();
      ctx.strokeStyle = silhouette ? 'rgba(251, 191, 36, 0.65)' : '#0F172A';
      ctx.lineWidth = 4;
      ctx.stroke();

      // 瀏海與頭髮
      ctx.fillStyle = silhouette ? '#0B1120' : arch.hair;
      ctx.beginPath();
      ctx.arc(0, -86, 58, Math.PI * 0.96, Math.PI * 2.04);
      ctx.lineTo(54, -74);
      ctx.lineTo(32, -92);
      ctx.lineTo(16, -70);
      ctx.lineTo(-4, -90);
      ctx.lineTo(-26, -70);
      ctx.lineTo(-52, -80);
      ctx.closePath();
      ctx.fill();

      // 頭飾（皇冠／頭巾／偵探帽）
      if (!silhouette) {
        if (arch.hat === 'crown' || arch.hat === 'tiara') {
          ctx.fillStyle = '#FBBF24';
          ctx.strokeStyle = '#92400E';
          ctx.lineWidth = 2.5;
          ctx.beginPath();
          ctx.moveTo(-34, -126);
          ctx.lineTo(-28, -162);
          ctx.lineTo(-10, -138);
          ctx.lineTo(0, -170);
          ctx.lineTo(10, -138);
          ctx.lineTo(28, -162);
          ctx.lineTo(34, -126);
          ctx.closePath();
          ctx.fill();
          ctx.stroke();
        } else if (arch.hat === 'fedora') {
          ctx.fillStyle = '#451A03';
          roundRectPath(ctx, -64, -134, 128, 14, 7);
          ctx.fill();
          roundRectPath(ctx, -40, -168, 80, 38, 12);
          ctx.fill();
          ctx.fillStyle = '#F59E0B';
          ctx.fillRect(-40, -142, 80, 7);
        } else if (arch.headband) {
          ctx.fillStyle = '#DC2626';
          ctx.fillRect(-56, -112, 112, 12);
        }
      }

      // 臉部表情（眼睛、眉毛、腮紅、張合嘴型）
      if (!silhouette) {
        const isBlink = (time % 3.4) > 3.22 && emotion !== 'shocked';
        const eyeY = -72;

        // 眼睛
        ctx.strokeStyle = '#0F172A';
        ctx.fillStyle = '#0F172A';
        ctx.lineWidth = 4;

        if (isBlink) {
          [-20, 20].forEach(ex => {
            ctx.beginPath();
            ctx.moveTo(ex - 10, eyeY);
            ctx.lineTo(ex + 10, eyeY);
            ctx.stroke();
          });
        } else if (emotion === 'shocked') {
          [-20, 20].forEach(ex => {
            ctx.fillStyle = '#FFFFFF';
            ctx.beginPath();
            ctx.arc(ex, eyeY, 13, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();
            ctx.fillStyle = '#0F172A';
            ctx.beginPath();
            ctx.arc(ex + 2, eyeY, 4.5, 0, Math.PI * 2);
            ctx.fill();
          });
        } else {
          [-20, 20].forEach(ex => {
            ctx.fillStyle = '#0F172A';
            ctx.beginPath();
            ctx.ellipse(ex + 2, eyeY, 7.5, 10, 0, 0, Math.PI * 2);
            ctx.fill();
            // 動漫眼神高光
            ctx.fillStyle = '#FFFFFF';
            ctx.beginPath();
            ctx.arc(ex + 4.5, eyeY - 3.5, 3, 0, Math.PI * 2);
            ctx.fill();
          });
        }

        // 眉毛依情緒變化
        ctx.strokeStyle = '#1E293B';
        ctx.lineWidth = 4.5;
        if (emotion === 'angry' || emotion === 'determined') {
          ctx.beginPath();
          ctx.moveTo(-32, eyeY - 19); ctx.lineTo(-9, eyeY - 11);
          ctx.moveTo(32, eyeY - 19); ctx.lineTo(9, eyeY - 11);
          ctx.stroke();
        } else if (emotion === 'shocked') {
          ctx.beginPath();
          ctx.arc(-20, eyeY - 18, 10, Math.PI * 1.1, Math.PI * 1.9);
          ctx.moveTo(10, eyeY - 18);
          ctx.arc(20, eyeY - 18, 10, Math.PI * 1.1, Math.PI * 1.9);
          ctx.stroke();
        }

        // 眼鏡／科技護目鏡
        if (arch.glasses) {
          ctx.strokeStyle = '#1E293B';
          ctx.lineWidth = 3;
          ctx.strokeRect(-35, eyeY - 12, 28, 22);
          ctx.strokeRect(7, eyeY - 12, 28, 22);
          ctx.beginPath(); ctx.moveTo(-7, eyeY - 2); ctx.lineTo(7, eyeY - 2); ctx.stroke();
        } else if (arch.visor) {
          ctx.fillStyle = 'rgba(56, 189, 248, 0.45)';
          roundRectPath(ctx, -40, eyeY - 13, 80, 24, 10);
          ctx.fill();
          ctx.strokeStyle = '#38BDF8';
          ctx.lineWidth = 2.5;
          ctx.stroke();
        }

        // 腮紅
        ctx.fillStyle = 'rgba(244, 114, 182, 0.35)';
        ctx.beginPath(); ctx.ellipse(-34, -55, 8, 4.5, 0, 0, Math.PI * 2); ctx.fill();
        ctx.beginPath(); ctx.ellipse(34, -55, 8, 4.5, 0, 0, Math.PI * 2); ctx.fill();

        // 嘴巴（講話時自動開合！）
        const mouthOpen = speaking ? (0.35 + Math.abs(Math.sin(time * 18)) * 0.65) : 0;
        ctx.fillStyle = '#991B1B';
        ctx.strokeStyle = '#0F172A';
        ctx.lineWidth = 3;
        if (emotion === 'shocked') {
          ctx.beginPath();
          ctx.ellipse(0, -44, 11, 13 + mouthOpen * 4, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
        } else if (speaking) {
          ctx.beginPath();
          ctx.ellipse(0, -45, 12, 4 + mouthOpen * 10, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();
        } else if (emotion === 'angry') {
          ctx.beginPath();
          ctx.moveTo(-12, -42); ctx.quadraticCurveTo(0, -50, 12, -42);
          ctx.stroke();
        } else {
          ctx.beginPath();
          ctx.arc(0, -50, 11, 0.2 * Math.PI, 0.8 * Math.PI);
          ctx.stroke();
        }

        // 漫畫情緒符號（冷汗／青筋）
        if (emotion === 'shocked') {
          ctx.fillStyle = '#38BDF8';
          ctx.beginPath();
          ctx.moveTo(46, -112);
          ctx.quadraticCurveTo(58, -94, 46, -86);
          ctx.quadraticCurveTo(34, -94, 46, -112);
          ctx.fill();
        } else if (emotion === 'angry') {
          ctx.strokeStyle = '#EF4444';
          ctx.lineWidth = 4;
          ctx.beginPath();
          ctx.moveTo(32, -124); ctx.lineTo(44, -112);
          ctx.moveTo(44, -124); ctx.lineTo(32, -112);
          ctx.stroke();
        }
      }
      ctx.restore(); // 結束 facing 翻轉

      // 角色名牌與手遊廣告風 LV 戰力條
      if (!silhouette) {
        if (levelLabel) {
          ctx.save();
          const isMax = /999|MAX|覺醒/.test(levelLabel);
          roundRectPath(ctx, -78, -214, 156, 36, 18);
          ctx.fillStyle = isMax ? '#F59E0B' : (isSecond ? '#DC2626' : '#2563EB');
          ctx.fill();
          ctx.strokeStyle = '#FFFFFF';
          ctx.lineWidth = 3;
          ctx.stroke();
          ctx.font = '800 20px "Noto Sans TC", sans-serif';
          ctx.fillStyle = isMax ? '#1E1B4B' : '#FFFFFF';
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.fillText(levelLabel, 0, -195);
          ctx.restore();
        }

        roundRectPath(ctx, -68, 122, 136, 34, 17);
        ctx.fillStyle = 'rgba(15, 23, 42, 0.88)';
        ctx.fill();
        ctx.strokeStyle = aura ? '#FBBF24' : 'rgba(255,255,255,0.45)';
        ctx.lineWidth = 2;
        ctx.stroke();
        ctx.font = '700 20px "Noto Sans TC", sans-serif';
        ctx.fillStyle = '#FFFFFF';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(roleName.slice(0, 6), 0, 140);
      }

      ctx.restore();
    }

    // ---- 繪製漫畫／短劇對話氣泡 ----
    function drawSpeechBubble(ctx, x, y, text, tailDir = 'left', popScale = 1, urgent = false) {
      if (!text) return;
      ctx.save();
      ctx.translate(x, y);
      ctx.scale(popScale, popScale);
      ctx.font = '800 25px "Noto Sans TC", sans-serif';
      const lines = wrapCanvasText(ctx, text, 320);
      const padX = 24;
      const lineH = 34;
      let maxW = 0;
      lines.forEach(ln => { maxW = Math.max(maxW, ctx.measureText(ln).width); });
      const bw = Math.max(170, maxW + padX * 2);
      const bh = lines.length * lineH + 28;

      ctx.shadowColor = 'rgba(0, 0, 0, 0.45)';
      ctx.shadowBlur = 16;
      roundRectPath(ctx, -bw / 2, -bh / 2, bw, bh, 22);
      ctx.fillStyle = urgent ? '#FEF08A' : '#FFFFFF';
      ctx.fill();
      ctx.lineWidth = 4;
      ctx.strokeStyle = urgent ? '#DC2626' : '#0F172A';
      ctx.stroke();
      ctx.shadowBlur = 0;

      // 氣泡小尾巴
      ctx.beginPath();
      const tx = tailDir === 'left' ? -bw * 0.22 : bw * 0.22;
      ctx.moveTo(tx - 14, bh / 2 - 2);
      ctx.lineTo(tx + (tailDir === 'left' ? -22 : 22), bh / 2 + 24);
      ctx.lineTo(tx + 14, bh / 2 - 2);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = urgent ? '#991B1B' : '#0F172A';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      const startY = -((lines.length - 1) * lineH) / 2;
      lines.forEach((ln, idx) => {
        ctx.fillText(ln, 0, startY + idx * lineH);
      });
      ctx.restore();
    }

    // ---- 繪製依場景變換的 2D 動畫背景 ----
    function drawDramaBackground(ctx, W, H, t, source, theme) {
      const bgGrad = ctx.createLinearGradient(0, 0, 0, H);
      bgGrad.addColorStop(0, theme.bgTop);
      bgGrad.addColorStop(0.58, theme.bgMid);
      bgGrad.addColorStop(1, theme.bgBot);
      ctx.fillStyle = bgGrad;
      ctx.fillRect(0, 0, W, H);

      const loc = String(source.location || '') + String(source.era || '') + String(source.genre || '');
      ctx.save();
      if (/太空|科幻|未來/.test(loc)) {
        // 太空艙巨型觀景窗與星球
        const pGrad = ctx.createRadialGradient(W * 0.78, H * 0.28, 12, W * 0.78, H * 0.28, 140);
        pGrad.addColorStop(0, '#7DD3FC');
        pGrad.addColorStop(0.6, '#3B82F6');
        pGrad.addColorStop(1, 'rgba(30, 27, 75, 0)');
        ctx.fillStyle = pGrad;
        ctx.beginPath(); ctx.arc(W * 0.78, H * 0.28, 140, 0, Math.PI * 2); ctx.fill();

        // 透視甲板網格
        ctx.strokeStyle = 'rgba(56, 189, 248, 0.24)';
        ctx.lineWidth = 2;
        for (let i = -6; i <= 6; i++) {
          ctx.beginPath(); ctx.moveTo(W / 2 + i * 50, H * 0.68); ctx.lineTo(W / 2 + i * 240, H); ctx.stroke();
        }
        ctx.fillStyle = 'rgba(15, 23, 42, 0.7)';
        ctx.fillRect(0, H * 0.72, W, H * 0.28);
      } else if (/古寺|江湖|武打|宗教|古代/.test(loc)) {
        // 一輪明月＋遠山＋古建築飛簷
        ctx.fillStyle = 'rgba(254, 243, 199, 0.25)';
        ctx.beginPath(); ctx.arc(W * 0.5, H * 0.28, 110, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = '#FEF3C7';
        ctx.beginPath(); ctx.arc(W * 0.5, H * 0.28, 68, 0, Math.PI * 2); ctx.fill();

        ctx.fillStyle = 'rgba(15, 23, 42, 0.55)';
        ctx.beginPath();
        ctx.moveTo(0, H);
        for (let x = 0; x <= W; x += 60) {
          ctx.lineTo(x, H * 0.66 - Math.sin(x * 0.005) * 65 - Math.cos(x * 0.012) * 28);
        }
        ctx.lineTo(W, H);
        ctx.closePath();
        ctx.fill();
        ctx.fillStyle = 'rgba(12, 10, 9, 0.72)';
        ctx.fillRect(0, H * 0.73, W, H * 0.27);
      } else if (/海邊|小鎮/.test(loc)) {
        // 夕陽與波光海面
        ctx.fillStyle = 'rgba(251, 191, 36, 0.85)';
        ctx.beginPath(); ctx.arc(W * 0.5, H * 0.56, 78, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = 'rgba(30, 58, 138, 0.72)';
        ctx.fillRect(0, H * 0.58, W, H * 0.42);
        ctx.strokeStyle = 'rgba(253, 224, 71, 0.45)';
        ctx.lineWidth = 3;
        for (let i = 0; i < 6; i++) {
          const wy = H * 0.62 + i * 26;
          ctx.beginPath();
          ctx.moveTo(W * 0.32 + Math.sin(t * 3 + i) * 18, wy);
          ctx.lineTo(W * 0.68 + Math.sin(t * 3 + i) * 18, wy);
          ctx.stroke();
        }
      } else {
        // 都市剪影＋霓虹窗燈（台北街頭／王國城堡通用華麗背景）
        ctx.fillStyle = 'rgba(15, 23, 42, 0.68)';
        const heights = [240, 320, 190, 360, 270, 210, 340, 260, 300, 220];
        heights.forEach((bh, idx) => {
          const bx = idx * 132;
          ctx.fillRect(bx, H * 0.74 - bh, 118, bh + 40);
          ctx.fillStyle = idx % 2 === 0 ? 'rgba(251, 191, 36, 0.35)' : 'rgba(125, 211, 252, 0.3)';
          for (let wy = H * 0.74 - bh + 22; wy < H * 0.7; wy += 32) {
            for (let wx = bx + 16; wx < bx + 98; wx += 26) {
              if (((wx + wy + idx) % 3) !== 0) ctx.fillRect(wx, wy, 12, 16);
            }
          }
          ctx.fillStyle = 'rgba(15, 23, 42, 0.68)';
        });
        // 地板街道
        ctx.fillStyle = 'rgba(15, 23, 42, 0.88)';
        ctx.fillRect(0, H * 0.73, W, H * 0.27);
      }

      // 飄浮光粒
      trailerEngine.particles.forEach(p => {
        const px = ((p.x + p.vx * t) % W + W) % W;
        const py = ((p.y + p.vy * t) % H + H) % H;
        ctx.globalAlpha = p.alpha * (0.6 + 0.4 * Math.sin(t * 3 + p.phase));
        ctx.fillStyle = theme.particleColor;
        ctx.beginPath(); ctx.arc(px, py, p.r, 0, Math.PI * 2); ctx.fill();
      });
      ctx.restore();
    }

    // ---- 漫畫速度線（高潮衝擊感！） ----
    function drawSpeedLines(ctx, W, H, t, color = 'rgba(255,255,255,0.22)') {
      ctx.save();
      ctx.translate(W / 2, H / 2);
      ctx.strokeStyle = color;
      for (let i = 0; i < 36; i++) {
        const ang = (i / 36) * Math.PI * 2 + Math.sin(t * 20 + i) * 0.03;
        const inner = 260 + ((i * 47 + Math.floor(t * 600)) % 140);
        ctx.lineWidth = (i % 3) + 1.5;
        ctx.beginPath();
        ctx.moveTo(Math.cos(ang) * inner, Math.sin(ang) * inner);
        ctx.lineTo(Math.cos(ang) * 820, Math.sin(ang) * 820);
        ctx.stroke();
      }
      ctx.restore();
    }

    // ---- 爆款短劇／廣告粗邊字幕條 ----
    function drawDramaSubtitle(ctx, W, H, text) {
      if (!text) return;
      ctx.save();
      ctx.font = '900 34px "Noto Sans TC", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.lineJoin = 'round';
      ctx.lineWidth = 9;
      ctx.strokeStyle = '#0F172A';
      ctx.strokeText(text, W / 2, H - 54);
      ctx.fillStyle = '#FEF08A';
      ctx.fillText(text, W / 2, H - 54);
      ctx.restore();
    }

    // ---- 頂部爆款吸睛橫幅（像短劇／手遊廣告頂部標語） ----
    function drawTopDramaBanner(ctx, W, tag, headline) {
      ctx.save();
      roundRectPath(ctx, W / 2 - 360, 22, 720, 74, 20);
      const grad = ctx.createLinearGradient(W / 2 - 360, 22, W / 2 + 360, 96);
      grad.addColorStop(0, 'rgba(15, 23, 42, 0.92)');
      grad.addColorStop(0.5, 'rgba(49, 46, 129, 0.94)');
      grad.addColorStop(1, 'rgba(15, 23, 42, 0.92)');
      ctx.fillStyle = grad;
      ctx.fill();
      ctx.lineWidth = 3;
      ctx.strokeStyle = '#F59E0B';
      ctx.stroke();

      // 左上角紅底標籤
      roundRectPath(ctx, W / 2 - 344, 34, 146, 48, 12);
      ctx.fillStyle = '#E11D48';
      ctx.fill();
      ctx.font = '800 20px "Noto Sans TC", sans-serif';
      ctx.fillStyle = '#FFFFFF';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText(tag.slice(0, 6), W / 2 - 271, 59);

      // 吸睛大標題
      ctx.font = '900 30px "Noto Sans TC", sans-serif';
      ctx.fillStyle = '#FFFFFF';
      ctx.textAlign = 'left';
      ctx.fillText(headline.slice(0, 16), W / 2 - 178, 60);
      ctx.restore();
    }

    // ---- 主畫布渲染：支援「AI 短劇／手遊廣告風」與「電影質感風」 ----
    function drawTrailerFrame(t) {
      const canvas = document.getElementById('trailer-canvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      const W = canvas.width;
      const H = canvas.height;
      const total = trailerEngine.totalDuration;
      const seg = trailerEngine.sceneDuration;
      const clampedT = Math.max(0, Math.min(total, t));
      const sceneIdx = Math.min(4, Math.floor(clampedT / seg));
      const localT = clampedT - sceneIdx * seg;
      const progress = Math.max(0, Math.min(1, localT / seg));

      const source = trailerEngine.sourceData || { title: 'SISAI', genre: '懸疑', chars: '主角' };
      const { char1, char2 } = parseCharacterPair(source.chars, source.genre);
      const scene = trailerEngine.scenes[sceneIdx] || {
        tag: 'SISAI', headline: source.title, subtitle: '', char1Line: '', char2Line: '', choiceA: '逃跑', choiceB: '逆襲！'
      };
      const theme = getTrailerTheme(source.genre, trailerEngine.styleVariant);

      // 鏡頭震動（衝突、覺醒、片名砸落時）
      let shakeX = 0, shakeY = 0;
      if (trailerEngine.visualMode === 'drama') {
        const isImpact = (sceneIdx === 1 && progress < 0.25) || (sceneIdx === 3 && progress < 0.45) || (sceneIdx === 4 && progress < 0.22);
        if (isImpact) {
          const amp = sceneIdx === 3 ? 12 : 7;
          shakeX = Math.sin(clampedT * 75) * amp * (1 - progress);
          shakeY = Math.cos(clampedT * 62) * amp * (1 - progress);
        }
      }

      ctx.save();
      ctx.translate(shakeX, shakeY);

      // 1. 繪製 2D 動畫場景背景
      drawDramaBackground(ctx, W, H, clampedT, source, theme);

      if (trailerEngine.visualMode === 'drama') {
        // ============================================================
        // 🔥 模式 A：AI 短劇／瘋狂水世界爆款廣告風（人物完整演出！）
        // ============================================================
        const easeOut = 1 - Math.pow(1 - Math.min(1, progress * 2.4), 3);

        if (sceneIdx === 0) {
          // 第 1 幕：主角慌張衝出場 + 震撼語氣泡
          drawSpeedLines(ctx, W, H, clampedT, 'rgba(255,255,255,0.14)');
          const c1x = 180 + easeOut * 280;
          drawDramaCharacter(ctx, {
            x: c1x, y: 465, scale: 1.18, facing: 1, roleName: char1,
            emotion: 'shocked', speaking: true, time: clampedT, levelLabel: 'LV.1 陷入危機'
          });
          // 右方遠處黑影逼近
          drawDramaCharacter(ctx, {
            x: 1080 - easeOut * 110, y: 455, scale: 1.02, facing: -1, roleName: char2,
            isSecond: true, silhouette: true, time: clampedT
          });
          const pop = Math.min(1, Math.max(0.01, (progress - 0.1) * 4));
          drawSpeechBubble(ctx, c1x + 250, 265, scene.char1Line || '等等！這怎麼可能？！', 'left', pop, true);
          drawTopDramaBanner(ctx, W, scene.tag, scene.headline);
          drawDramaSubtitle(ctx, W, H, scene.subtitle);
        } else if (sceneIdx === 1) {
          // 第 2 幕：雙方正面交鋒 + VS 閃電對決！
          drawSpeedLines(ctx, W, H, clampedT, 'rgba(239, 68, 68, 0.2)');
          const c1x = 320;
          const c2x = 1140 - easeOut * 180;
          drawDramaCharacter(ctx, {
            x: c1x, y: 470, scale: 1.15, facing: 1, roleName: char1,
            emotion: 'angry', speaking: progress > 0.55, time: clampedT, levelLabel: 'LV.10 主角'
          });
          drawDramaCharacter(ctx, {
            x: c2x, y: 470, scale: 1.18, facing: -1, roleName: char2, isSecond: true,
            emotion: 'angry', speaking: progress <= 0.65, time: clampedT, levelLabel: 'LV.88 強敵'
          });

          // 中央爆炸 VS 標誌
          ctx.save();
          ctx.translate(W / 2, 390);
          const vsScale = 0.9 + Math.sin(clampedT * 16) * 0.08;
          ctx.scale(vsScale, vsScale);
          ctx.font = 'italic 900 84px Georgia, serif';
          ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
          ctx.lineWidth = 10; ctx.strokeStyle = '#7F1D1D'; ctx.strokeText('VS', 0, 0);
          ctx.fillStyle = '#FACC15'; ctx.fillText('VS', 0, 0);
          ctx.restore();

          if (progress <= 0.65) {
            drawSpeechBubble(ctx, c2x - 140, 230, scene.char2Line || `哼，憑你也能改變結局？`, 'right', Math.min(1, progress * 5), false);
          } else {
            drawSpeechBubble(ctx, c1x + 140, 230, scene.char1Line || '你別太過分了！', 'left', Math.min(1, (progress - 0.6) * 5), true);
          }
          drawTopDramaBanner(ctx, W, scene.tag, scene.headline);
          drawDramaSubtitle(ctx, W, H, scene.subtitle);
        } else if (sceneIdx === 2) {
          // 第 3 幕：瘋狂水世界經典「命運二選一」＋巨型手指點擊互動！
          drawDramaCharacter(ctx, {
            x: 225, y: 485, scale: 1.05, facing: 1, roleName: char1,
            emotion: 'shocked', speaking: true, time: clampedT, levelLabel: '⚠️ 命運抉擇'
          });
          drawDramaCharacter(ctx, {
            x: 1055, y: 485, scale: 1.05, facing: -1, roleName: char2, isSecond: true,
            emotion: 'normal', speaking: false, time: clampedT
          });

          const clickedB = progress > 0.68;
          // 選項 A（紅色失敗感）
          const boxAX = W / 2 - 235, boxAY = 235, boxW = 470, boxH = 92;
          ctx.save();
          ctx.globalAlpha = clickedB ? 0.45 : 1;
          roundRectPath(ctx, boxAX, boxAY, boxW, boxH, 22);
          ctx.fillStyle = '#DC2626'; ctx.fill();
          ctx.lineWidth = 4; ctx.strokeStyle = '#FCA5A5'; ctx.stroke();
          ctx.font = '800 28px "Noto Sans TC", sans-serif';
          ctx.fillStyle = '#FFFFFF'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
          ctx.fillText(`❌ A：${scene.choiceA || '轉身逃跑'}`, W / 2, boxAY + boxH / 2);
          ctx.restore();

          // 選項 B（綠色／金色逆襲選項）
          const boxBY = 358;
          const bPulse = clickedB ? (1.06 + Math.sin(clampedT * 28) * 0.04) : 1;
          ctx.save();
          ctx.translate(W / 2, boxBY + boxH / 2);
          ctx.scale(bPulse, bPulse);
          roundRectPath(ctx, -boxW / 2, -boxH / 2, boxW, boxH, 22);
          ctx.fillStyle = clickedB ? '#F59E0B' : '#16A34A'; ctx.fill();
          ctx.lineWidth = 5; ctx.strokeStyle = clickedB ? '#FEF08A' : '#86EFAC'; ctx.stroke();
          ctx.font = '900 30px "Noto Sans TC", sans-serif';
          ctx.fillStyle = clickedB ? '#1E1B4B' : '#FFFFFF'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
          ctx.fillText(`✅ B：${scene.choiceB || '正面迎戰逆襲！'}`, 0, 0);
          ctx.restore();

          // 巨型手遊廣告風游標手指：先猶豫在 A，再果斷點擊 B！
          let handX = W / 2 + 120;
          let handY = boxAY + 55;
          if (progress > 0.35) {
            const pMove = Math.min(1, (progress - 0.35) / 0.3);
            handY = (boxAY + 55) + pMove * (boxBY - boxAY);
            handX = W / 2 + 120 - pMove * 40;
          }
          const tapPress = clickedB && progress < 0.8 ? 0.85 : 1;
          ctx.save();
          ctx.translate(handX, handY);
          ctx.scale(tapPress, tapPress);
          ctx.font = '68px sans-serif';
          ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
          ctx.fillText('👆', 0, 22);
          ctx.restore();

          // 點中 B 的爆金光特效
          if (clickedB) {
            const burstR = (progress - 0.68) * 420;
            ctx.save();
            ctx.strokeStyle = `rgba(254, 240, 138, ${Math.max(0, 1 - (progress - 0.68) * 3)})`;
            ctx.lineWidth = 8;
            ctx.beginPath(); ctx.arc(W / 2, boxBY + boxH / 2, burstR, 0, Math.PI * 2); ctx.stroke();
            ctx.restore();
          }

          drawTopDramaBanner(ctx, W, scene.tag, scene.headline);
          drawDramaSubtitle(ctx, W, H, scene.subtitle);
        } else if (sceneIdx === 3) {
          // 第 4 幕：戰力狂飆 LV.999 MAX!! 黃金覺醒逆襲＋對手震飛！
          drawSpeedLines(ctx, W, H, clampedT, 'rgba(253, 224, 71, 0.35)');
          const lvNum = Math.min(999, Math.floor(10 + progress * 1400));
          drawDramaCharacter(ctx, {
            x: 420, y: 465, scale: 1.28, facing: 1, roleName: char1,
            emotion: 'determined', speaking: true, time: clampedT, aura: true,
            levelLabel: lvNum >= 999 ? '🔥 LV.999 覺醒！' : `⚡ LV.${lvNum} 飆升中`
          });
          drawDramaCharacter(ctx, {
            x: 920 + progress * 120, y: 475 - Math.sin(progress * Math.PI) * 30, scale: 1.05, facing: -1,
            roleName: char2, isSecond: true, emotion: 'shocked', speaking: progress > 0.35,
            time: clampedT, knockedBack: true, levelLabel: '💥 防線崩潰！'
          });

          drawSpeechBubble(ctx, 430, 210, scene.char1Line || '看招！逆轉現在才開始！', 'left', Math.min(1, progress * 5), true);
          if (progress > 0.32) {
            drawSpeechBubble(ctx, 920, 235, scene.char2Line || '不可能！這怎麼可能？！', 'right', Math.min(1, (progress - 0.3) * 5), false);
          }

          drawTopDramaBanner(ctx, W, scene.tag, scene.headline);
          drawDramaSubtitle(ctx, W, H, scene.subtitle);
        } else {
          // 第 5 幕：雙主角海報同框 ＋ 震撼書名砸落 ＋ 爆款立即閱讀按鈕！
          drawSpeedLines(ctx, W, H, clampedT, 'rgba(251, 191, 36, 0.16)');
          drawDramaCharacter(ctx, {
            x: 240, y: 495, scale: 1.15, facing: 1, roleName: char1,
            emotion: 'happy', speaking: false, time: clampedT, aura: true
          });
          drawDramaCharacter(ctx, {
            x: 1040, y: 495, scale: 1.12, facing: -1, roleName: char2, isSecond: true,
            emotion: 'normal', speaking: false, time: clampedT
          });

          // 中央光輝卡片與巨大書名
          const slam = progress < 0.2 ? (1.55 - progress * 2.75) : 1;
          ctx.save();
          ctx.translate(W / 2, 290);
          ctx.scale(slam, slam);
          ctx.font = '800 24px "Noto Sans TC", sans-serif';
          ctx.fillStyle = '#FBBF24';
          ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
          ctx.fillText(`★  ${source.allGenres}・SISAI 爆款原創  ★`, 0, -96);

          ctx.font = '900 62px "Noto Serif TC", Georgia, serif';
          ctx.lineJoin = 'round'; ctx.lineWidth = 12; ctx.strokeStyle = '#0F172A';
          const titleLines = wrapCanvasText(ctx, `《${source.title}》`, 640);
          titleLines.forEach((ln, idx) => {
            const ty = -10 + idx * 74;
            ctx.strokeText(ln, 0, ty);
            ctx.fillStyle = '#FFFFFF';
            ctx.fillText(ln, 0, ty);
          });
          ctx.restore();

          // 像廣告片結尾的脈動 CTA 按鈕
          const ctaPulse = 1 + Math.sin(clampedT * 9) * 0.045;
          ctx.save();
          ctx.translate(W / 2, 535);
          ctx.scale(ctaPulse, ctaPulse);
          roundRectPath(ctx, -230, -38, 460, 76, 38);
          const ctaGrad = ctx.createLinearGradient(-230, 0, 230, 0);
          ctaGrad.addColorStop(0, '#F59E0B');
          ctaGrad.addColorStop(1, '#EA580C');
          ctx.fillStyle = ctaGrad;
          ctx.fill();
          ctx.lineWidth = 4; ctx.strokeStyle = '#FEF08A'; ctx.stroke();
          ctx.font = '900 28px "Noto Sans TC", sans-serif';
          ctx.fillStyle = '#FFFFFF';
          ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
          ctx.fillText('▶ 立即在 SISAI 觀看完整結局！', 0, 2);
          ctx.restore();

          drawDramaSubtitle(ctx, W, H, scene.subtitle);
        }

        // 右上角浮水印徽章
        ctx.save();
        roundRectPath(ctx, W - 210, 18, 192, 34, 17);
        ctx.fillStyle = 'rgba(0, 0, 0, 0.55)'; ctx.fill();
        ctx.font = '700 15px "Noto Sans TC", sans-serif';
        ctx.fillStyle = '#FDE68A'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
        ctx.fillText(`SISAI AI短劇 • ${sceneIdx + 1}/5`, W - 114, 36);
        ctx.restore();
      } else {
        // ============================================================
        // 🎬 模式 B：電影質感預告風（人物剪影＋2.35:1 寬銀幕）
        // ============================================================
        drawDramaCharacter(ctx, {
          x: 240 + progress * 26, y: 495, scale: 1.15, facing: 1, roleName: char1, silhouette: true, time: clampedT
        });
        drawDramaCharacter(ctx, {
          x: 1040 - progress * 26, y: 495, scale: 1.12, facing: -1, roleName: char2, isSecond: true, silhouette: true, time: clampedT
        });

        const vig = ctx.createRadialGradient(W / 2, H / 2, H * 0.2, W / 2, H / 2, W * 0.65);
        vig.addColorStop(0, 'rgba(0,0,0,0.12)');
        vig.addColorStop(1, 'rgba(0,0,0,0.75)');
        ctx.fillStyle = vig;
        ctx.fillRect(0, 0, W, H);

        let textAlpha = 1;
        if (progress < 0.16) textAlpha = progress / 0.16;
        else if (progress > 0.86 && sceneIdx < 4) textAlpha = (1 - progress) / 0.14;

        ctx.save();
        ctx.globalAlpha = Math.max(0, Math.min(1, textAlpha));
        ctx.translate(W / 2, H / 2);
        const sc = 0.96 + progress * 0.06;
        ctx.scale(sc, sc);
        ctx.textAlign = 'center'; ctx.textBaseline = 'middle';

        ctx.font = '600 22px "Noto Sans TC", sans-serif';
        ctx.fillStyle = theme.accent;
        ctx.fillText(`—  ${scene.tag}  —`, 0, -110);

        ctx.font = sceneIdx === 4 ? '700 62px "Noto Serif TC", Georgia, serif' : '700 52px "Noto Serif TC", Georgia, serif';
        ctx.fillStyle = '#FFFFFF';
        ctx.shadowColor = 'rgba(0,0,0,0.8)'; ctx.shadowBlur = 18;
        const headLines = wrapCanvasText(ctx, scene.headline, 860);
        headLines.forEach((ln, i) => ctx.fillText(ln, 0, -10 + i * 68));

        ctx.font = '500 28px "Noto Sans TC", sans-serif';
        ctx.fillStyle = '#E2E8F0';
        const subLines = wrapCanvasText(ctx, scene.subtitle, 860);
        subLines.forEach((ln, i) => ctx.fillText(ln, 0, 95 + i * 38));
        ctx.restore();

        const barH = 66;
        ctx.fillStyle = '#000000';
        ctx.fillRect(0, 0, W, barH);
        ctx.fillRect(0, H - barH, W, barH);
        ctx.fillStyle = 'rgba(226, 232, 240, 0.65)';
        ctx.font = '500 16px "Noto Sans TC", sans-serif';
        ctx.textAlign = 'left'; ctx.textBaseline = 'middle';
        ctx.fillText('SISAI｜AI 小說生成與共學平台', 36, H - barH / 2);
        ctx.textAlign = 'right'; ctx.fillStyle = 'rgba(251, 191, 36, 0.8)';
        ctx.fillText(`第 ${sceneIdx + 1} / 5 幕  •  ${formatTrailerTime(clampedT)} / ${formatTrailerTime(total)}`, W - 36, H - barH / 2);
      }

      ctx.restore(); // 結束鏡頭震動

      // 同步外部時間軸與進度條
      const timeCur = document.getElementById('trailer-time-current');
      const timeTot = document.getElementById('trailer-time-total');
      const scrubber = document.getElementById('trailer-scrubber');
      const sceneInd = document.getElementById('trailer-scene-indicator');
      if (timeCur) timeCur.textContent = formatTrailerTime(clampedT);
      if (timeTot) timeTot.textContent = formatTrailerTime(total);
      if (scrubber) scrubber.value = String(Math.round((clampedT / total) * 1000));
      if (sceneInd) sceneInd.textContent = `第 ${sceneIdx + 1} 幕：${scene.tag}`;
      highlightActiveScriptCard(sceneIdx);
    }

    // ---- Web Audio 短劇節奏配樂 ＋ 爆款廣告音效引擎（同步錄入影片！） ----
    function ensureTrailerAudioContext() {
      try {
        if (!trailerEngine.audioCtx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (!AudioCtx) return false;
          const ctx = new AudioCtx();
          const masterGain = ctx.createGain();
          masterGain.gain.value = trailerEngine.bgmEnabled ? 0.26 : 0.0001;
          masterGain.connect(ctx.destination);

          let dest = null;
          if (typeof ctx.createMediaStreamDestination === 'function') {
            dest = ctx.createMediaStreamDestination();
            masterGain.connect(dest);
          }

          trailerEngine.audioCtx = ctx;
          trailerEngine.masterGain = masterGain;
          trailerEngine.audioDest = dest;
        }
        if (trailerEngine.audioCtx.state === 'suspended') {
          trailerEngine.audioCtx.resume().catch(() => {});
        }
        return true;
      } catch (e) {
        return false;
      }
    }

    // 短劇／廣告音效（衝擊重音、氣泡彈出、選擇叮咚、覺醒飆升）
    function playTrailerSfx(type) {
      if (!trailerEngine.bgmEnabled || !ensureTrailerAudioContext()) return;
      try {
        const ctx = trailerEngine.audioCtx;
        const now = ctx.currentTime;
        const osc = ctx.createOscillator();
        const g = ctx.createGain();
        osc.connect(g);
        g.connect(trailerEngine.masterGain);

        if (type === 'impact') {
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(160, now);
          osc.frequency.exponentialRampToValueAtTime(42, now + 0.28);
          g.gain.setValueAtTime(0.65, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + 0.32);
          osc.start(now); osc.stop(now + 0.33);
        } else if (type === 'ding') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(880, now);
          osc.frequency.setValueAtTime(1318.5, now + 0.09);
          g.gain.setValueAtTime(0.45, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + 0.35);
          osc.start(now); osc.stop(now + 0.36);
        } else if (type === 'powerup') {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(220, now);
          osc.frequency.exponentialRampToValueAtTime(880, now + 0.42);
          g.gain.setValueAtTime(0.32, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + 0.48);
          osc.start(now); osc.stop(now + 0.5);
        } else {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(420, now);
          osc.frequency.exponentialRampToValueAtTime(660, now + 0.12);
          g.gain.setValueAtTime(0.32, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
          osc.start(now); osc.stop(now + 0.16);
        }
      } catch (e) {}
    }

    function startTrailerBgm() {
      stopTrailerBgm();
      if (!ensureTrailerAudioContext()) return;
      try {
        const ctx = trailerEngine.audioCtx;
        const master = trailerEngine.masterGain;
        master.gain.setTargetAtTime(trailerEngine.bgmEnabled ? 0.24 : 0.0001, ctx.currentTime, 0.12);

        const freqs = [130.81, 196.0, 261.63, 311.13];
        const filter = ctx.createBiquadFilter();
        filter.type = 'lowpass';
        filter.frequency.value = 700;
        filter.connect(master);

        const nodes = [filter];
        freqs.forEach((f, idx) => {
          const osc = ctx.createOscillator();
          const g = ctx.createGain();
          osc.type = idx === 0 ? 'triangle' : 'sine';
          osc.frequency.value = f;
          g.gain.value = idx === 0 ? 0.22 : 0.09;
          osc.connect(g);
          g.connect(filter);
          osc.start();
          nodes.push(osc, g);
        });
        trailerEngine.bgmNodes = nodes;

        // 輕快短劇節拍脈衝
        let step = 0;
        const beatNotes = [130.81, 155.56, 174.61, 196.0];
        trailerEngine.bgmInterval = setInterval(() => {
          if (!trailerEngine.isPlaying || !trailerEngine.bgmEnabled || !trailerEngine.audioCtx) return;
          try {
            const c = trailerEngine.audioCtx;
            const tNow = c.currentTime;
            const o = c.createOscillator();
            const g = c.createGain();
            o.type = 'triangle';
            o.frequency.value = beatNotes[step % beatNotes.length] * (step % 8 === 7 ? 1.5 : 1);
            g.gain.setValueAtTime(0.18, tNow);
            g.gain.exponentialRampToValueAtTime(0.001, tNow + 0.18);
            o.connect(g);
            g.connect(trailerEngine.masterGain);
            o.start(tNow); o.stop(tNow + 0.2);
            step++;
          } catch (e) {}
        }, 360);
      } catch (e) {}
    }

    function stopTrailerBgm() {
      if (trailerEngine.bgmInterval) {
        clearInterval(trailerEngine.bgmInterval);
        trailerEngine.bgmInterval = null;
      }
      if (trailerEngine.bgmNodes.length > 0) {
        trailerEngine.bgmNodes.forEach(n => {
          try { if (typeof n.stop === 'function') n.stop(); } catch (e) {}
          try { if (typeof n.disconnect === 'function') n.disconnect(); } catch (e) {}
        });
        trailerEngine.bgmNodes = [];
      }
    }

    function speakSceneVoiceover(sceneIdx) {
      if (!trailerEngine.voiceEnabled || !('speechSynthesis' in window)) return;
      const sc = trailerEngine.scenes[sceneIdx];
      if (!sc || !sc.voiceover) return;
      try {
        window.speechSynthesis.cancel();
        const utter = new SpeechSynthesisUtterance(sc.voiceover);
        utter.lang = 'zh-TW';
        utter.rate = 1.12;
        utter.pitch = 1.05;
        window.speechSynthesis.speak(utter);
      } catch (e) {}
    }

    function stopVoiceover() {
      try {
        if ('speechSynthesis' in window) window.speechSynthesis.cancel();
      } catch (e) {}
    }

    // ---- 播放迴圈與控制 ----
    function startTrailerPlayback() {
      if (trailerEngine.currentTime >= trailerEngine.totalDuration) {
        trailerEngine.currentTime = 0;
        trailerEngine.lastSpokenScene = -1;
        trailerEngine.lastSfxScene = -1;
        trailerEngine.choiceClickSfxDone = false;
      }
      trailerEngine.isPlaying = true;
      trailerEngine.lastFrameTs = performance.now();
      updateTrailerPlayBtn();
      startTrailerBgm();

      if (trailerEngine.rafId) cancelAnimationFrame(trailerEngine.rafId);
      const tick = (now) => {
        if (!trailerEngine.isPlaying) return;
        const dt = Math.min(0.1, (now - trailerEngine.lastFrameTs) / 1000);
        trailerEngine.lastFrameTs = now;
        trailerEngine.currentTime += dt;

        const seg = trailerEngine.sceneDuration;
        const sceneIdx = Math.min(4, Math.floor(trailerEngine.currentTime / seg));
        const localProgress = (trailerEngine.currentTime - sceneIdx * seg) / seg;

        if (sceneIdx !== trailerEngine.lastSfxScene) {
          trailerEngine.lastSfxScene = sceneIdx;
          if (sceneIdx === 1 || sceneIdx === 4) playTrailerSfx('impact');
          else if (sceneIdx === 3) playTrailerSfx('powerup');
          else playTrailerSfx('pop');
        }

        if (sceneIdx === 2 && localProgress > 0.68 && !trailerEngine.choiceClickSfxDone) {
          trailerEngine.choiceClickSfxDone = true;
          playTrailerSfx('ding');
        }

        if (sceneIdx !== trailerEngine.lastSpokenScene) {
          trailerEngine.lastSpokenScene = sceneIdx;
          speakSceneVoiceover(sceneIdx);
        }

        drawTrailerFrame(trailerEngine.currentTime);

        if (trailerEngine.isRecording) {
          updateRecordingProgressUI();
        }

        if (trailerEngine.currentTime >= trailerEngine.totalDuration) {
          trailerEngine.currentTime = trailerEngine.totalDuration;
          drawTrailerFrame(trailerEngine.totalDuration);
          pauseTrailerPlayback();
          if (trailerEngine.isRecording) {
            finishTrailerRecording();
          }
          return;
        }
        trailerEngine.rafId = requestAnimationFrame(tick);
      };
      trailerEngine.rafId = requestAnimationFrame(tick);
    }

    function pauseTrailerPlayback() {
      trailerEngine.isPlaying = false;
      if (trailerEngine.rafId) {
        cancelAnimationFrame(trailerEngine.rafId);
        trailerEngine.rafId = null;
      }
      stopTrailerBgm();
      stopVoiceover();
      updateTrailerPlayBtn();
    }

    function stopTrailerPlayback() {
      pauseTrailerPlayback();
      trailerEngine.currentTime = 0;
      trailerEngine.lastSpokenScene = -1;
      trailerEngine.lastSfxScene = -1;
      trailerEngine.choiceClickSfxDone = false;
    }

    function updateTrailerPlayBtn() {
      const btn = document.getElementById('trailer-play-btn');
      if (!btn) return;
      btn.textContent = trailerEngine.isPlaying ? '⏸ 暫停播放' : '▶ 播放預告';
    }

    function toggleTrailerPlay() {
      if (trailerEngine.isRecording) {
        showToast('正在錄製預告片中，請稍候或按「結束並匯出」');
        return;
      }
      if (trailerEngine.isPlaying) pauseTrailerPlayback();
      else startTrailerPlayback();
    }

    function replayTrailer() {
      if (trailerEngine.isRecording) return;
      trailerEngine.currentTime = 0;
      trailerEngine.lastSpokenScene = -1;
      trailerEngine.lastSfxScene = -1;
      trailerEngine.choiceClickSfxDone = false;
      startTrailerPlayback();
    }

    function seekTrailer(val) {
      if (trailerEngine.isRecording) return;
      const ratio = Math.max(0, Math.min(1, Number(val) / 1000));
      trailerEngine.currentTime = ratio * trailerEngine.totalDuration;
      const idx = Math.min(4, Math.floor(trailerEngine.currentTime / trailerEngine.sceneDuration));
      trailerEngine.lastSpokenScene = idx;
      trailerEngine.lastSfxScene = idx;
      trailerEngine.choiceClickSfxDone = idx > 2;
      drawTrailerFrame(trailerEngine.currentTime);
    }

    function jumpToTrailerScene(idx) {
      if (trailerEngine.isRecording) return;
      trailerEngine.currentTime = idx * trailerEngine.sceneDuration + 0.05;
      trailerEngine.lastSpokenScene = idx;
      trailerEngine.lastSfxScene = idx;
      trailerEngine.choiceClickSfxDone = idx > 2;
      drawTrailerFrame(trailerEngine.currentTime);
      if (trailerEngine.isPlaying) {
        speakSceneVoiceover(idx);
      }
    }

    function toggleTrailerBgm() {
      trailerEngine.bgmEnabled = !trailerEngine.bgmEnabled;
      const btn = document.getElementById('trailer-bgm-btn');
      if (btn) btn.textContent = trailerEngine.bgmEnabled ? '🎵 配樂：開' : '🔇 配樂：關';
      if (trailerEngine.audioCtx && trailerEngine.masterGain) {
        trailerEngine.masterGain.gain.setTargetAtTime(
          trailerEngine.bgmEnabled ? 0.24 : 0.0001,
          trailerEngine.audioCtx.currentTime,
          0.1
        );
      }
    }

    function toggleTrailerVoice() {
      trailerEngine.voiceEnabled = !trailerEngine.voiceEnabled;
      const btn = document.getElementById('trailer-voice-btn');
      if (btn) btn.textContent = trailerEngine.voiceEnabled ? '🔊 中文旁白：開' : '🔇 中文旁白：關';
      if (!trailerEngine.voiceEnabled) {
        stopVoiceover();
      } else if (trailerEngine.isPlaying) {
        const idx = Math.min(4, Math.floor(trailerEngine.currentTime / trailerEngine.sceneDuration));
        speakSceneVoiceover(idx);
      }
    }

    function regenerateTrailerStyle() {
      if (trailerEngine.isRecording || !trailerEngine.sourceData) return;
      trailerEngine.styleVariant = (trailerEngine.styleVariant + 1) % 5;
      if (trailerEngine.scriptSourceMode !== 'cloud') {
        trailerEngine.scenes = buildOfflineTrailerScript(trailerEngine.sourceData, trailerEngine.styleVariant);
        renderTrailerScriptCards();
      }
      initTrailerParticles(trailerEngine.sourceData.genre);
      drawTrailerFrame(trailerEngine.currentTime);
      showToast('✨ 已切換短劇場景色調！');
    }

    function closeTrailerModal() {
      if (trailerEngine.isRecording) {
        stopRecordingEarly();
      }
      stopTrailerPlayback();
      document.getElementById('trailer-modal').classList.add('hidden');
    }

    // ---- 錄製並匯出 .webm 影片檔 ----
    function updateRecordingProgressUI() {
      const pct = Math.min(100, Math.round((trailerEngine.currentTime / trailerEngine.totalDuration) * 100));
      const curSec = Math.min(trailerEngine.totalDuration, Math.floor(trailerEngine.currentTime));
      const badgeText = document.getElementById('trailer-rec-text');
      const statusLine = document.getElementById('trailer-rec-status-line');
      const bar = document.getElementById('trailer-rec-bar');
      if (badgeText) badgeText.textContent = `🔴 錄製中 ${pct}%`;
      if (statusLine) statusLine.textContent = `🔴 正在錄製預告片... ${pct}% (${curSec}s / ${trailerEngine.totalDuration}s)`;
      if (bar) bar.style.width = `${pct}%`;
    }

    function recordAndDownloadTrailer() {
      if (trailerEngine.isRecording) {
        stopRecordingEarly();
        return;
      }

      const canvas = document.getElementById('trailer-canvas');
      if (!canvas || typeof canvas.captureStream !== 'function' || typeof MediaRecorder === 'undefined') {
        showToast('目前瀏覽器不支援直接錄製影片，建議改用 Chrome 或 Edge 開啟！');
        return;
      }

      try {
        pauseTrailerPlayback();
        ensureTrailerAudioContext();

        const videoStream = canvas.captureStream(30);
        const tracks = [...videoStream.getVideoTracks()];
        if (trailerEngine.audioDest && trailerEngine.audioDest.stream) {
          trailerEngine.audioDest.stream.getAudioTracks().forEach(t => tracks.push(t));
        }
        const combinedStream = new MediaStream(tracks);

        const mimeCandidates = [
          'video/webm;codecs=vp9,opus',
          'video/webm;codecs=vp8,opus',
          'video/webm;codecs=vp9',
          'video/webm;codecs=vp8',
          'video/webm'
        ];
        const chosenMime = mimeCandidates.find(m => MediaRecorder.isTypeSupported(m)) || '';
        const recorder = chosenMime
          ? new MediaRecorder(combinedStream, { mimeType: chosenMime, videoBitsPerSecond: 3500000 })
          : new MediaRecorder(combinedStream);

        trailerEngine.recordedChunks = [];
        trailerEngine.mediaRecorder = recorder;
        trailerEngine.isRecording = true;

        recorder.ondataavailable = (ev) => {
          if (ev.data && ev.data.size > 0) {
            trailerEngine.recordedChunks.push(ev.data);
          }
        };

        recorder.onstop = () => {
          trailerEngine.isRecording = false;
          document.getElementById('trailer-rec-badge').classList.add('hidden');
          document.getElementById('trailer-rec-progress-box').classList.add('hidden');
          const expBtn = document.getElementById('trailer-export-btn');
          if (expBtn) expBtn.textContent = '🔴 開始錄製影片檔';

          if (!trailerEngine.recordedChunks.length) {
            showToast('錄製時間過短，未能產生影片資料');
            return;
          }

          const blob = new Blob(trailerEngine.recordedChunks, { type: chosenMime || 'video/webm' });
          if (trailerEngine.lastExportUrl) {
            URL.revokeObjectURL(trailerEngine.lastExportUrl);
          }
          const url = URL.createObjectURL(blob);
          trailerEngine.lastExportUrl = url;

          const safeTitle = (trailerEngine.sourceData?.title || 'SISAI短劇預告').replace(/[\\/:*?"<>|]/g, '_');
          const filename = `${safeTitle}_SISAI短劇預告.webm`;

          const videoEl = document.getElementById('trailer-preview-video');
          const linkEl = document.getElementById('trailer-download-link');
          const previewBox = document.getElementById('trailer-export-preview');
          if (videoEl) {
            videoEl.src = url;
            videoEl.load();
          }
          if (linkEl) {
            linkEl.href = url;
            linkEl.download = filename;
          }
          if (previewBox) {
            previewBox.classList.remove('hidden');
            previewBox.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
          }

          try {
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
          } catch (e) {}

          showToast('✅ 短劇預告片錄製完成！已準備好預覽與下載');
        };

        document.getElementById('trailer-export-preview').classList.add('hidden');
        document.getElementById('trailer-rec-badge').classList.remove('hidden');
        document.getElementById('trailer-rec-progress-box').classList.remove('hidden');
        const expBtn = document.getElementById('trailer-export-btn');
        if (expBtn) expBtn.textContent = '⏹️ 停止並匯出';

        trailerEngine.currentTime = 0;
        trailerEngine.lastSpokenScene = -1;
        trailerEngine.lastSfxScene = -1;
        trailerEngine.choiceClickSfxDone = false;
        updateRecordingProgressUI();
        recorder.start(250);
        startTrailerPlayback();
        showToast('🔴 開始錄製 1280×720 AI 短劇預告片...');
      } catch (err) {
        trailerEngine.isRecording = false;
        showToast('錄製啟動失敗：' + (err.message || '瀏覽器不支援此編碼'));
      }
    }

    function stopRecordingEarly() {
      pauseTrailerPlayback();
      finishTrailerRecording();
    }

    function finishTrailerRecording() {
      if (trailerEngine.mediaRecorder && trailerEngine.mediaRecorder.state !== 'inactive') {
        try {
          trailerEngine.mediaRecorder.stop();
        } catch (e) {
          trailerEngine.isRecording = false;
        }
      } else {
        trailerEngine.isRecording = false;
      }
    }
  </script>
</body>
</html>
