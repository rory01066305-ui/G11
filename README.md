import React, { useState, useEffect } from 'react';
import { 
  Sun, Moon, Globe, Volume2, CheckCircle2, 
  Users, Target, TrendingUp, Newspaper, Award, 
  BrainCircuit, Github, BarChart3, ShieldCheck, Zap,
  Cpu, Smartphone, Play, Pause, Headphones
} from 'lucide-react';

// Google Drive 直接播放連結轉換
const AUDIO_URL = "https://docs.google.com/uc?export=download&id=1e1edm9bJfzKJmDPMY19wpM7AXKoLs8kJ";

// --- MediaTek 雙語資料庫 ---
const translations = {
  zh: {
    nav: {
      home: "首頁",
      overview: "公司簡介",
      analysis: "策略分析",
      performance: "營運績效",
      interactive: "互動專區",
      team: "團隊與AI"
    },
    hero: {
      title: "聯發科技 (MediaTek) 企業分析報告",
      subtitle: "1142 國際策略管理 - 第 11 小組 (G11) 期末專案",
      listenBtn: "語音導覽",
      jumpTo: "快速跳轉：",
      audioTitle: "專題音檔介紹"
    },
    motivation: {
      title: "研究動機",
      content: "聯發科技（MediaTek）身為全球無晶圓廠半導體公司領導者，成功從光碟機與電視晶片轉型至 5G 手機與 AIoT 市場。面對高通（Qualcomm）的強力競爭與邊緣運算（Edge AI）的興起，聯發科如何透過高度整合與成本優勢建立競爭障礙，並在全球半導體價值鏈中維持高成長，是本小組研究的核心目標。"
    },
    overview: {
      title: "公司簡介",
      vision: "願景 (Vision)", visionDesc: "提升與豐富大眾生活。",
      mission: "使命 (Mission)", missionDesc: "提供最優異的行動通訊及數位多媒體方案。",
      value: "核心價值", valueDesc: "誠信、勇氣、深思熟慮、團隊合作、不斷學習。",
      metrics: {
        scope: "主要產品", scopeVal: "5G 手機晶片、AIoT、車用電子、無線連結",
        hq: "總部", hqVal: "台灣新竹科學園區 (Hsinchu)",
        tech: "旗艦產品", techVal: "天璣 (Dimensity) 系列、Filogic",
        revenue: "2023 營收", revenueVal: "約 4,334 億新台幣",
        employees: "全球員工", employeesVal: "約 19,000 人",
        stock: "股票代號", stockVal: "2454.TW"
      }
    },
    analysis: {
      pestel: {
        title: "市場環境分析 (PESTEL)",
        p: "政治：中美貿易爭端對全球供應鏈穩定之挑戰。",
        e: "經濟：5G 智慧手機市場進入成熟期，尋求車用電子與資料中心增長點。",
        s: "社會：全球數位包容（Digital Inclusion），對高性價比裝置的需求。"
      },
      vrio: {
        title: "核心資源評價 (VRIO)",
        r1: "高度整合 SoC 技術", r1Desc: "整合通訊與運算，具備稀少性與難以模仿性。",
        r2: "低功耗技術優勢", r2Desc: "提升行動裝置續航力，為客戶創造關鍵價值。",
        r3: "成熟的生態系支持", r3Desc: "與多家 Android 品牌建立長期緊密合作關係。"
      },
      ansoff: {
        title: "成長策略 (Ansoff Matrix)",
        desc: "聯發科採取「多元化策略」，利用原本在通訊晶片的優勢，積極切入車用電子（Dimensity Auto）與客製化晶片（ASIC）市場。"
      }
    },
    performance: {
      title: "營運績效 (2021-2025預估)",
      desc: "單位：十億新台幣。聯發科在 5G 轉型期迎來營收爆發，後續轉向穩定成長。"
    },
    interactive: {
      title: "互動學習專區",
      flashcardTitle: "聯發科關鍵技術",
      quizTitle: "隨堂小測驗",
      cards: [
        { front: "天璣 (Dimensity)", back: "聯發科的高階 5G 行動平台品牌，以領先的性能功耗比著稱。" },
        { front: "Edge AI", back: "邊緣運算人工智慧，讓手機與 IoT 裝置能直接在本地進行 AI 推論。" },
        { front: "Neuropilot", back: "聯發科的 AI 開發平台，支援多種框架並發揮硬體運算效能。" }
      ],
      quiz: [
        { 
          q: "聯發科目前最主要的 5G 晶片品牌名稱為何？", 
          options: ["驍龍 (Snapdragon)", "天璣 (Dimensity)", "麒麟 (Kirin)"], 
          ans: 1 
        },
        { 
          q: "聯發科在哪個市場佔有率曾多次位居全球第一？", 
          options: ["智慧手機 SoC", "高效能伺服器", "高效能顯示卡"], 
          ans: 0 
        }
      ],
      quizResults: ["太強了！您簡直是聯發科專家！", "不錯喔！再仔細看一看策略分析內容。", "沒關係，可以再回去看一遍公司簡介喔！"]
    },
    team: {
      title: "團隊與 AI 使用聲明",
      collabDesc: "本專案由 G11 小組成員共同協作，透過心智圖收斂聯發科的複雜策略，並確保中英文內容皆符合學術格式。",
      aiDesc: "本專案 AI 輔助揭露：\n1. 程式開發：使用 Gemini 2.5 Flash 輔助 React 元件封裝與分頁邏輯。\n2. 翻譯校對：利用 AI 進行專業策略名詞之英譯校對。"
    },
    footer: {
      course: "1142 國際策略管理 - 期末互動式學習網頁競賽",
      professor: "授課教師：梅筱珍 教授",
      assistants: "助教：戴子然、王毓翰",
      copyright: "© 2026 國際策略管理 G2 Merida. All rights reserved."
    }
  },
  en: {
    nav: {
      home: "Home",
      overview: "Overview",
      analysis: "Strategy",
      performance: "Performance",
      interactive: "Interactive",
      team: "Team & AI"
    },
    hero: {
      title: "MediaTek Strategic Report",
      subtitle: "1142 International Strategic Management - G11 Project",
      listenBtn: "Audio Guide",
      jumpTo: "Quick Links:",
      audioTitle: "Project Audio Introduction"
    },
    motivation: {
      title: "Motivation",
      content: "MediaTek is a global leader in fabless semiconductor design. Our study focuses on its ability to compete with Qualcomm through high integration and power efficiency."
    },
    overview: {
      title: "Company Overview",
      vision: "Vision", visionDesc: "To enrich and enhance everyone's life.",
      mission: "Mission", missionDesc: "To provide the best mobile and multimedia solutions.",
      value: "Values", valueDesc: "Integrity, Courage, Conviction, Teamwork, Constant Learning.",
      metrics: {
        scope: "Key Products", scopeVal: "5G SoC, AIoT, Auto, Connectivity",
        hq: "HQ", hqVal: "Hsinchu, Taiwan",
        tech: "Flagship", techVal: "Dimensity Series",
        revenue: "2023 Revenue", revenueVal: "Approx. 433B TWD",
        employees: "Employees", employeesVal: "19,000+",
        stock: "Ticker", stockVal: "2454.TW"
      }
    },
    analysis: {
      pestel: {
        title: "Market Analysis (PESTEL)",
        p: "Political: Geopolitical risks affecting supply chain security.",
        e: "Economic: Maturity of the 5G market, seeking growth in Auto.",
        s: "Social: Global demand for high-performance devices."
      },
      vrio: {
        title: "Resource Evaluation (VRIO)",
        r1: "Highly Integrated SoC", r1Desc: "Rare hardware/software integration capability.",
        r2: "Low Power Advantage", r2Desc: "Superior battery life management.",
        r3: "Ecosystem Partners", r3Desc: "Strong ties with global Android brands."
      },
      ansoff: {
        title: "Growth Strategy",
        desc: "MediaTek utilizes a 'Diversification Strategy' by entering Automotive and ASIC markets."
      }
    },
    performance: {
      title: "Financial Performance (2021-2025E)",
      desc: "Unit: Billion TWD. MediaTek saw explosive growth during the 5G transition."
    },
    interactive: {
      title: "Interactive Zone",
      flashcardTitle: "Key Technologies",
      quizTitle: "Interactive Quiz",
      cards: [
        { front: "Dimensity", back: "MediaTek's premier 5G platform." },
        { front: "Edge AI", back: "On-device AI processing for faster inferencing." },
        { front: "Neuropilot", back: "Platform for deploying AI models." }
      ],
      quiz: [
        { 
          q: "What is MediaTek's main 5G chip brand?", 
          options: ["Snapdragon", "Dimensity", "Kirin"], 
          ans: 1 
        },
        { 
          q: "In which market has MediaTek frequently ranked #1?", 
          options: ["Smartphone SoC", "Server CPUs", "Discrete GPUs"], 
          ans: 0 
        }
      ],
      quizResults: ["Excellent! You are a MediaTek expert!", "Good! Review the strategy section.", "Keep going! Re-read the company overview!"]
    },
    team: {
      title: "Team & AI Disclosure",
      collabDesc: "G11 members collaborated using mind maps to analyze MediaTek's strategy.",
      aiDesc: "AI usage disclosure:\n1. Development: Gemini 2.5 Flash.\n2. Translation: AI for terminology."
    },
    footer: {
      course: "1142 International Strategic Management - Web Competition",
      professor: "Instructor: Prof. Hsiao-Chen Mei",
      assistants: "TAs: Tzu-Jan Tai, Yu-Han Wang",
      copyright: "© 2026 International Strategic Management G2 Merida. All rights reserved."
    }
  }
};

const financialData = [
  { year: "2021", revenue: 493 },
  { year: "2022", revenue: 548 },
  { year: "2023", revenue: 433 },
  { year: "2024E", revenue: 510 },
  { year: "2025E", revenue: 560 }
];

export default function App() {
  const [lang, setLang] = useState('zh');
  const [theme, setTheme] = useState('light');
  const [currentPage, setCurrentPage] = useState('home');
  const [quizScores, setQuizScores] = useState({ 0: null, 1: null });
  const [showQuizResult, setShowQuizResult] = useState(false);
  
  const content = translations[lang];

  useEffect(() => {
    document.documentElement.classList.toggle('dark', theme === 'dark');
  }, [theme]);

  // 原有的語音導覽 (TTS)
  const handleVoiceNavigation = () => {
    if (!window.speechSynthesis) return;
    const synth = window.speechSynthesis;
    synth.cancel();
    
    let textToRead = "";
    if(currentPage === 'home') textToRead = `${content.hero.title}. ${content.motivation.content}`;
    else if(currentPage === 'overview') textToRead = `${content.overview.title}. ${content.overview.visionDesc}`;
    else textToRead = `${content.nav[currentPage]} section.`;

    const utterance = new SpeechSynthesisUtterance(textToRead);
    let voices = synth.getVoices();
    
    const setVoiceAndSpeak = () => {
      voices = synth.getVoices();
      if (lang === 'en') {
        utterance.voice = voices.find(v => v.lang.includes('en-GB')) || voices.find(v => v.lang.startsWith('en'));
      } else {
        utterance.voice = voices.find(v => v.lang.includes('zh-TW')) || voices.find(v => v.lang.startsWith('zh'));
      }
      synth.speak(utterance);
    };

    voices.length === 0 ? synth.onvoiceschanged = setVoiceAndSpeak : setVoiceAndSpeak();
  };

  // 渲染音檔播放器元件
  const AudioPlayer = () => (
    <div className={`mt-8 p-4 rounded-2xl border flex flex-col sm:flex-row items-center gap-4 ${theme === 'dark' ? 'bg-slate-800 border-slate-700' : 'bg-indigo-50 border-indigo-100 shadow-sm'}`}>
      <div className="flex items-center gap-3 shrink-0">
        <div className="w-10 h-10 rounded-full bg-indigo-600 flex items-center justify-center text-white animate-pulse">
          <Headphones size={20} />
        </div>
        <div className="text-left">
          <p className="text-xs font-bold uppercase tracking-wider text-indigo-600 dark:text-indigo-400">Audio Preview</p>
          <h4 className="text-sm font-bold">{content.hero.audioTitle}</h4>
        </div>
      </div>
      <audio 
        controls 
        className="w-full h-10 rounded-lg filter drop-shadow-sm"
        src={AUDIO_URL}
      >
        Your browser does not support the audio element.
      </audio>
    </div>
  );

  const renderContent = () => {
    switch (currentPage) {
      case 'home':
        return (
          <div className="animate-fade-in-up">
            <section className="text-center py-12">
              <div className="inline-block px-4 py-1.5 rounded-full text-xs font-semibold bg-indigo-100 text-indigo-800 mb-6 border border-indigo-200">
                G11_TP0 / MediaTek Case Study
              </div>
              <h1 className="text-4xl md:text-5xl font-extrabold tracking-tight mb-6 bg-clip-text text-transparent bg-gradient-to-r from-indigo-600 to-blue-600">
                {content.hero.title}
              </h1>
              <p className="text-lg md:text-xl max-w-2xl mx-auto mb-10 opacity-80">
                {content.hero.subtitle}
              </p>
              
              <div className={`p-4 rounded-xl inline-flex flex-wrap justify-center gap-3 items-center ${theme === 'dark' ? 'bg-slate-800' : 'bg-white shadow-sm border'}`}>
                <span className="text-sm font-semibold opacity-70">{content.hero.jumpTo}</span>
                {['overview', 'analysis', 'performance', 'interactive'].map((page, idx) => (
                  <button key={page} onClick={() => setCurrentPage(page)} className="text-sm hover:text-indigo-500 hover:underline">
                    {idx + 1}. {content.nav[page]}
                  </button>
                ))}
              </div>
            </section>

            <section className="mt-8 grid grid-cols-1 lg:grid-cols-3 gap-6">
              <div className={`lg:col-span-2 p-8 rounded-2xl border h-full flex flex-col justify-between ${theme === 'dark' ? 'bg-slate-800 border-slate-700' : 'bg-white border-slate-200 shadow-sm'}`}>
                <div>
                  <h2 className="text-2xl font-bold mb-4 flex items-center gap-2">
                    <Target className="text-indigo-500" /> {content.motivation.title}
                  </h2>
                  <p className="leading-relaxed opacity-90 text-lg">{content.motivation.content}</p>
                </div>
                <AudioPlayer />
              </div>
              <div className={`p-8 rounded-2xl border flex items-center justify-center text-center ${theme === 'dark' ? 'bg-indigo-900/20 border-indigo-800/30' : 'bg-indigo-600 text-white'}`}>
                <div className="space-y-4">
                  <div className="w-16 h-16 bg-white/20 backdrop-blur-md rounded-2xl mx-auto flex items-center justify-center">
                    <TrendingUp size={32} />
                  </div>
                  <h3 className="text-xl font-bold tracking-tight">Global Market Leader</h3>
                  <p className="text-sm opacity-80">MediaTek dominates the Global Smartphone SoC shipments market in 2024.</p>
                </div>
              </div>
            </section>
          </div>
        );
      case 'overview':
        return (
          <section className="animate-fade-in-up">
            <div className="flex flex-col md:flex-row md:items-center justify-between mb-8 gap-4">
              <h2 className="text-3xl font-bold pl-4 border-l-4 border-indigo-500">{content.overview.title}</h2>
              <div className="md:w-1/2">
                <AudioPlayer />
              </div>
            </div>
            <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
              <div className={`p-6 rounded-xl border ${theme === 'dark' ? 'bg-slate-800' : 'bg-indigo-50'}`}>
                <h3 className="font-bold text-lg mb-2 text-indigo-600">{content.overview.vision}</h3>
                <p className="text-sm">{content.overview.visionDesc}</p>
              </div>
              <div className={`p-6 rounded-xl border ${theme === 'dark' ? 'bg-slate-800' : 'bg-blue-50'}`}>
                <h3 className="font-bold text-lg mb-2 text-blue-600">{content.overview.mission}</h3>
                <p className="text-sm">{content.overview.missionDesc}</p>
              </div>
              <div className={`p-6 rounded-xl border ${theme === 'dark' ? 'bg-slate-800' : 'bg-violet-50'}`}>
                <h3 className="font-bold text-lg mb-2 text-violet-600">{content.overview.value}</h3>
                <p className="text-sm">{content.overview.valueDesc}</p>
              </div>
            </div>
            <div className={`rounded-2xl border overflow-hidden ${theme === 'dark' ? 'bg-slate-800 border-slate-700' : 'bg-white'}`}>
              <div className="px-6 py-4 border-b font-bold bg-slate-50 dark:bg-slate-700">基本資料 (Key Facts)</div>
              <div className="grid grid-cols-1 sm:grid-cols-2 p-6 gap-6">
                {Object.entries(content.overview.metrics).map(([key, val]) => (
                  <div key={key}>
                    <span className="text-xs opacity-60 block uppercase">{key}</span>
                    <span className="font-medium">{val}</span>
                  </div>
                ))}
              </div>
            </div>
          </section>
        );
      case 'analysis':
        return (
          <section className="space-y-8 animate-fade-in-up">
            <h2 className="text-3xl font-bold pl-4 border-l-4 border-indigo-500">策略分析 (Strategy)</h2>
            <div className="grid md:grid-cols-2 gap-6">
              <div className={`p-6 rounded-2xl border ${theme === 'dark' ? 'bg-slate-800' : 'bg-white'}`}>
                <h3 className="text-xl font-bold mb-4 flex items-center gap-2"><Globe className="text-indigo-500" /> {content.analysis.pestel.title}</h3>
                <ul className="space-y-3 text-sm">
                  <li><strong>P:</strong> {content.analysis.pestel.p}</li>
                  <li><strong>E:</strong> {content.analysis.pestel.e}</li>
                  <li><strong>S:</strong> {content.analysis.pestel.s}</li>
                </ul>
              </div>
              <div className={`p-6 rounded-2xl border ${theme === 'dark' ? 'bg-slate-800' : 'bg-white'}`}>
                <h3 className="text-xl font-bold mb-4 flex items-center gap-2"><ShieldCheck className="text-green-500" /> {content.analysis.vrio.title}</h3>
                <div className="space-y-4">
                  <div><span className="font-bold text-indigo-600 text-sm">{content.analysis.vrio.r1}</span><p className="text-xs opacity-70">{content.analysis.vrio.r1Desc}</p></div>
                  <div><span className="font-bold text-indigo-600 text-sm">{content.analysis.vrio.r2}</span><p className="text-xs opacity-70">{content.analysis.vrio.r2Desc}</p></div>
                </div>
              </div>
            </div>
            <div className={`p-6 rounded-2xl border bg-slate-900 text-white`}>
              <h3 className="text-xl font-bold mb-2 flex items-center gap-2"><Zap className="text-yellow-400" /> {content.analysis.ansoff.title}</h3>
              <p className="opacity-80">{content.analysis.ansoff.desc}</p>
            </div>
          </section>
        );
      case 'performance':
        return (
          <section className="animate-fade-in-up">
            <div className={`p-8 rounded-2xl border ${theme === 'dark' ? 'bg-slate-800' : 'bg-white'}`}>
              <h2 className="text-2xl font-bold mb-2">{content.performance.title}</h2>
              <p className="text-sm opacity-70 mb-8">{content.performance.desc}</p>
              <div className="h-64 flex items-end justify-around gap-2">
                {financialData.map((data, idx) => (
                  <div key={idx} className="flex-1 flex flex-col items-center group">
                    <div className="opacity-0 group-hover:opacity-100 transition text-[10px] mb-1 bg-black text-white px-1 rounded">{data.revenue}</div>
                    <div className="w-full bg-indigo-500 hover:bg-indigo-400 rounded-t transition-all" style={{ height: `${(data.revenue/600)*100}%` }}></div>
                    <span className="text-[10px] mt-2 font-mono">{data.year}</span>
                  </div>
                ))}
              </div>
            </div>
          </section>
        );
      case 'interactive':
        return (
          <section className="animate-fade-in-up space-y-8">
            <h2 className="text-3xl font-bold text-center mb-8">{content.interactive.title}</h2>
            <div className="grid md:grid-cols-3 gap-4">
              {content.interactive.cards.map((card, i) => (
                <div key={i} className="group h-40 [perspective:1000px] cursor-pointer">
                  <div className="relative h-full w-full rounded-xl transition-all duration-500 [transform-style:preserve-3d] group-hover:[transform:rotateY(180deg)] shadow-sm">
                    <div className={`absolute inset-0 flex items-center justify-center rounded-xl p-4 text-center border [backface-visibility:hidden] ${theme === 'dark' ? 'bg-slate-800' : 'bg-white'}`}>
                      <span className="font-bold">{card.front}</span>
                    </div>
                    <div className={`absolute inset-0 flex items-center justify-center rounded-xl p-4 text-center border [backface-visibility:hidden] [transform:rotateY(180deg)] bg-indigo-600 text-white`}>
                      <span className="text-xs">{card.back}</span>
                    </div>
                  </div>
                </div>
              ))}
            </div>
            <div className={`p-6 rounded-2xl border ${theme === 'dark' ? 'bg-slate-800' : 'bg-white'}`}>
              <h3 className="text-xl font-bold mb-6 flex items-center gap-2"><BrainCircuit className="text-indigo-500" /> {content.interactive.quizTitle}</h3>
              {content.interactive.quiz.map((q, i) => (
                <div key={i} className="mb-6">
                  <p className="font-medium mb-3">Q{i+1}: {q.q}</p>
                  <div className="flex flex-wrap gap-2">
                    {q.options.map((opt, oi) => (
                      <button key={oi} onClick={() => setQuizScores({...quizScores, [i]: oi})} className={`px-4 py-2 text-xs rounded-full border transition ${quizScores[i] === oi ? 'bg-indigo-600 text-white' : 'hover:bg-slate-100 dark:hover:bg-slate-700'}`}>{opt}</button>
                    ))}
                  </div>
                </div>
              ))}
              <button onClick={() => setShowQuizResult(true)} className="mt-4 px-6 py-2 bg-indigo-600 text-white rounded-lg">查看結果</button>
              {showQuizResult && <p className="mt-4 font-bold text-indigo-500">{getQuizResult()}</p>}
            </div>
          </section>
        );
      case 'team':
        return (
          <section className="grid md:grid-cols-2 gap-6 animate-fade-in-up">
            <div className={`p-6 rounded-2xl border ${theme === 'dark' ? 'bg-slate-800' : 'bg-white'}`}>
              <h3 className="font-bold mb-4 flex items-center gap-2"><Users className="text-indigo-500" /> 團隊協作與歷程</h3>
              <p className="text-sm opacity-80">{content.team.collabDesc}</p>
            </div>
            <div className={`p-6 rounded-2xl border ${theme === 'dark' ? 'bg-slate-800' : 'bg-white'}`}>
              <h3 className="font-bold mb-4 flex items-center gap-2"><Github className="text-indigo-500" /> AI 工具使用揭露</h3>
              <p className="text-sm opacity-80 whitespace-pre-line">{content.team.aiDesc}</p>
            </div>
          </section>
        );
      default: return null;
    }
  };

  const getQuizResult = () => {
    const score = (quizScores[0] === 1 ? 1 : 0) + (quizScores[1] === 0 ? 1 : 0);
    return content.interactive.quizResults[2 - score];
  };

  return (
    <div className={`min-h-screen flex flex-col font-sans transition-colors duration-300 ${theme === 'dark' ? 'bg-slate-900 text-slate-100' : 'bg-slate-50 text-slate-800'}`}>
      
      {/* Top Header Section (Pinned Controls) */}
      <nav className={`fixed w-full z-50 top-0 backdrop-blur-md border-b shadow-sm ${theme === 'dark' ? 'bg-slate-900/90 border-slate-700' : 'bg-white/90 border-slate-200'}`}>
        <div className="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
          {/* Logo */}
          <div className="font-bold text-lg flex items-center gap-2 cursor-pointer transition-opacity hover:opacity-70" onClick={() => setCurrentPage('home')}>
            <Cpu className="text-indigo-500" /> 
            <span className="tracking-tight">G11 MediaTek</span>
          </div>

          {/* Navigation Links (Desktop) */}
          <div className="hidden lg:flex gap-6 text-xs font-bold uppercase tracking-wider">
            {['home', 'overview', 'analysis', 'performance', 'interactive', 'team'].map(page => (
              <button 
                key={page} 
                onClick={() => setCurrentPage(page)} 
                className={`transition-all hover:text-indigo-500 relative py-1 ${currentPage === page ? 'text-indigo-600' : 'opacity-60'}`}
              >
                {content.nav[page]}
                {currentPage === page && <span className="absolute bottom-0 left-0 w-full h-0.5 bg-indigo-500 rounded-full animate-pulse"></span>}
              </button>
            ))}
          </div>

          {/* Global Functional Controls (Pinned Right) */}
          <div className="flex items-center gap-2 border-l pl-4 border-slate-200 dark:border-slate-700">
            {/* Audio Guide (TTS) */}
            <button 
              onClick={handleVoiceNavigation} 
              className={`p-2 rounded-lg flex items-center gap-2 transition-colors ${theme === 'dark' ? 'hover:bg-slate-800' : 'hover:bg-slate-100'}`}
              title={content.hero.listenBtn}
            >
              <Volume2 size={18} className="text-indigo-500" />
              <span className="text-[10px] font-bold hidden sm:inline uppercase">{content.hero.listenBtn}</span>
            </button>

            {/* Language Toggle */}
            <button 
              onClick={() => setLang(lang === 'zh' ? 'en' : 'zh')} 
              className={`p-2 rounded-lg flex items-center gap-2 transition-colors ${theme === 'dark' ? 'hover:bg-slate-800' : 'hover:bg-slate-100'}`}
            >
              <Globe size={18} className="text-blue-500" />
              <span className="text-[10px] font-bold uppercase">{lang.toUpperCase()}</span>
            </button>

            {/* Theme Toggle */}
            <button 
              onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')} 
              className={`p-2 rounded-lg transition-colors ${theme === 'dark' ? 'hover:bg-slate-800' : 'hover:bg-slate-100'}`}
            >
              {theme === 'dark' ? <Sun size={18} className="text-yellow-400" /> : <Moon size={18} className="text-slate-500" />}
            </button>
          </div>
        </div>
      </nav>

      {/* Main Content Space */}
      <main className="pt-24 pb-20 max-w-6xl w-full mx-auto px-4 flex-grow">
        {renderContent()}
      </main>

      {/* Persistent Footer with Teacher/Course Info and Requested Copyright */}
      <footer className={`py-12 border-t mt-auto ${theme === 'dark' ? 'border-slate-800 bg-slate-900/50' : 'border-slate-200 bg-slate-50/50'}`}>
        <div className="max-w-4xl mx-auto px-4 text-center space-y-4">
          <div className="space-y-1">
            <h4 className="font-black text-xl bg-clip-text text-transparent bg-gradient-to-r from-indigo-500 to-blue-500 tracking-tight">
              {content.footer.course}
            </h4>
            <div className="flex flex-col sm:flex-row justify-center items-center gap-2 sm:gap-6 text-sm font-semibold opacity-80">
              <span className="flex items-center gap-2">
                <Users size={16} className="text-indigo-500" />
                {content.footer.professor}
              </span>
              <span className="opacity-40 hidden sm:inline">|</span>
              <span className="text-xs opacity-60">
                {content.footer.assistants}
              </span>
            </div>
          </div>
          
          <div className="pt-6 border-t border-slate-200 dark:border-slate-800">
            <p className="text-sm font-medium opacity-60 mb-2">
              {content.footer.copyright}
            </p>
            <p className="text-[10px] uppercase tracking-widest opacity-40 font-mono">
              Designed by Group 11 • MediaTek Strategic Analysis Case Study • 2026
            </p>
          </div>
        </div>
      </footer>
    </div>
  );
}
