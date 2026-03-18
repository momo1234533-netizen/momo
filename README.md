<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>四國．香媛之行 | 旅遊助手</title>
    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&display=swap');
        body {
            font-family: 'Noto Sans TC', sans-serif;
            background-color: #F5EBE0;
            color: #463F3A;
            -webkit-tap-highlight-color: transparent;
        }
        .app-container {
            max-width: 500px;
            margin: 0 auto;
            min-height: 100vh;
            background-color: #F5EBE0;
            padding-bottom: 80px;
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.6);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.3);
        }
        .day-tab-active {
            background-color: #D5BDAF !important;
            color: white !important;
            transform: scale(1.05);
        }
        /* 隱藏捲軸但保有功能 */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body>
    <div id="app" class="app-container shadow-xl">
        
        <header class="p-6 pt-10">
            <h1 class="text-2xl font-bold text-[#8A7E72]">四國．香媛之行</h1>
            <p class="text-sm text-[#B7A99A]">Professional Travel Assistant</p>
        </header>

        <div class="flex overflow-x-auto px-4 gap-3 no-scrollbar mb-8">
            <button 
                v-for="(day, index) in itinerary" 
                :key="index"
                @click="currentDay = index"
                class="flex-shrink-0 px-6 py-2 rounded-full transition-all duration-300 text-sm font-medium glass-card shadow-sm"
                :class="{'day-tab-active': currentDay === index}"
            >
                Day {{ index + 1 }}
            </button>
        </div>

        <main class="px-6">
            <div class="mb-6">
                <h2 class="text-xl font-bold text-[#7E746A] mb-1">{{ itinerary[currentDay].date }}</h2>
                <p class="text-sm text-[#A09386]"><i class="fa-solid fa-location-dot mr-1"></i> {{ itinerary[currentDay].location }}</p>
            </div>

            <div class="space-y-6">
                <div v-for="(item, idx) in itinerary[currentDay].spots" :key="idx" class="relative pl-8 border-l-2 border-[#D5BDAF]/30">
                    <div class="absolute -left-[9px] top-1 w-4 h-4 rounded-full bg-[#D5BDAF] border-4 border-[#F5EBE0]"></div>
                    
                    <div class="glass-card rounded-2xl p-4 shadow-sm hover:shadow-md transition-shadow">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="font-bold text-lg text-[#5E544B]">{{ item.name }}</h3>
                            <span class="text-xs px-2 py-1 bg-[#E3D5CA] rounded-md text-[#8A7E72] font-medium">{{ item.time }}</span>
                        </div>
                        <p class="text-sm text-[#8A7E72] mb-4 leading-relaxed">{{ item.desc }}</p>
                        
                        <div class="flex gap-2">
                            <a :href="'https://www.google.com/maps/search/?api=1&query=' + item.name" target="_blank"
                               class="flex-1 flex items-center justify-center gap-2 py-2 bg-white rounded-xl text-xs font-bold text-[#D5BDAF] border border-[#D5BDAF] active:scale-95 transition-transform">
                                <i class="fa-solid fa-map"></i> 地圖
                            </a>
                            <a :href="'https://www.google.com/maps/dir/?api=1&destination=' + item.name" target="_blank"
                               class="flex-1 flex items-center justify-center gap-2 py-2 bg-[#D5BDAF] rounded-xl text-xs font-bold text-white active:scale-95 transition-transform">
                                <i class="fa-solid fa-paper-plane"></i> 導航
                            </a>
                        </div>
                    </div>
                </div>
            </div>

            <div class="mt-10 p-5 bg-[#EDDCD2] rounded-3xl">
                <h4 class="font-bold text-[#8A7E72] mb-2"><i class="fa-solid fa-wand-magic-sparkles mr-2"></i>助理溫馨提示</h4>
                <p class="text-sm text-[#9A8C81] leading-relaxed">{{ itinerary[currentDay].note }}</p>
            </div>
        </main>

        <nav class="fixed bottom-0 w-full max-w-[500px] h-20 bg-white/80 backdrop-blur-md flex items-center justify-around px-10 rounded-t-[35px] shadow-[0_-5px_20px_rgba(0,0,0,0.05)]">
            <div class="text-[#D5BDAF] flex flex-col items-center"><i class="fa-solid fa-calendar-day text-xl"></i><span class="text-[10px] mt-1">行程</span></div>
            <div class="text-[#D5BDAF]/40 flex flex-col items-center" @click="alert('預算功能即將上線')"><i class="fa-solid fa-wallet text-xl"></i><span class="text-[10px] mt-1">預算</span></div>
            <div class="text-[#D5BDAF]/40 flex flex-col items-center" @click="alert('備忘錄功能即將上線')"><i class="fa-solid fa-pen-to-square text-xl"></i><span class="text-[10px] mt-1">備忘</span></div>
        </nav>
    </div>

    <script>
        const { createApp, ref } = Vue;
        createApp({
            setup() {
                const currentDay = ref(0);
                const itinerary = ref([
                    {
                        date: "9/26 週六",
                        location: "高松市區",
                        note: "第一晚建議先去買好接下來幾天的零食。晚餐推薦一鶴骨付鳥，記得避開用餐高峰期。",
                        spots: [
                            { name: "高松機場", time: "14:00", desc: "抵達並辦理租車手續。" },
                            { name: "瓦町 FLAG", time: "16:00", desc: "市區暖身，逛街與選購必需品。" },
                            { name: "一鶴 高松店", time: "18:30", desc: "品嚐香川名物「骨付鳥」，建議點「若雞」較嫩。" }
                        ]
                    },
                    {
                        date: "9/27 週日",
                        location: "三豐市/父母之濱",
                        note: "今天是拍天空之鏡的大日子！乾潮 16:45，夕陽 17:55，這段時間光線最美。",
                        spots: [
                            { name: "栗林公園", time: "09:30", desc: "米其林三星庭園，搭乘南湖周遊船非常愜意。" },
                            { name: "紫雲出山", time: "14:30", desc: "俯瞰瀨戶內海群島，下午的光影最適合拍海。" },
                            { name: "父母之濱", time: "16:45", desc: "天空之鏡絕佳拍攝時刻，記得找水窪倒影。" }
                        ]
                    },
                    {
                        date: "9/28 週一",
                        location: "琴平/松山",
                        note: "今日體力負荷大，金刀比羅宮有 785 階，週一高屋神社可直接開車上山，務必把握。",
                        spots: [
                            { name: "高屋神社 天空鳥居", time: "09:00", desc: "週一管制解除，直接開車上山頂俯瞰圓明園海景。" },
                            { name: "金刀比羅宮", time: "11:30", desc: "參拜海之神，爬完後推薦在山下吃烏龍麵消暑。" },
                            { name: "道後溫泉", time: "17:30", desc: "入住旅館，享受四國最古老的溫泉紓解疲勞。" }
                        ]
                    },
                    {
                        date: "9/29 週二",
                        location: "道後放空",
                        note: "完整放空日，建議可以穿著浴衣到處走動，享受慢活節奏。",
                        spots: [
                            { name: "道後溫泉本館", time: "10:00", desc: "早晨泡湯，體驗《神隱少女》般的復古氛圍。" },
                            { name: "圓滿寺", time: "14:00", desc: "色彩繽紛的結緣球，非常適合拍照。" },
                            { name: "少爺機關鐘", time: "16:00", desc: "整點有動態表演，就在車站前方。" }
                        ]
                    },
                    {
                        date: "9/30 週三",
                        location: "松山市區",
                        note: "松山城建議搭乘個人吊椅上山，視野極佳且非常有趣。",
                        spots: [
                            { name: "松山城", time: "09:30", desc: "日本僅存 12 座現存天守之一，歷史感十足。" },
                            { name: "Mustakivi", time: "14:30", desc: "北歐風日式咖啡廳，享受質感的下午茶時光。" },
                            { name: "道後商店街", time: "19:00", desc: "最後衝刺採買今治毛巾與橘子製品。" }
                        ]
                    },
                    {
                        date: "10/01 週四",
                        location: "返台",
                        note: "松山機場很小，可以預留 1.5 小時即可。記得在機場喝橘子汁水龍頭！",
                        spots: [
                            { name: "松山機場", time: "11:00", desc: "還車、最後採買、辦理登機。" }
                        ]
                    }
                ]);

                return { currentDay, itinerary };
            }
        }).mount('#app');
    </script>
</body>
</html>
