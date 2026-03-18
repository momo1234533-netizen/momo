<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>四國．香媛之行 | V2.0</title>
    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&display=swap');
        body { font-family: 'Noto Sans TC', sans-serif; background-color: #F5EBE0; color: #463F3A; }
        .glass-card { background: rgba(255, 255, 255, 0.7); backdrop-filter: blur(10px); border: 1px solid rgba(255, 255, 255, 0.4); }
        .day-tab-active { background-color: #D5BDAF !important; color: white !important; transform: scale(1.05); }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .btn-shadow { box-shadow: 0 4px 14px 0 rgba(213, 189, 175, 0.39); }
    </style>
</head>
<body>
    <div id="app" class="max-w-[500px] mx-auto min-height-screen pb-32">
        
        <header class="p-8 pt-12 flex justify-between items-end">
            <div>
                <h1 class="text-3xl font-bold text-[#8A7E72] tracking-tight">四國之旅</h1>
                <p class="text-[#B7A99A] font-light">9/26 - 10/01 · 香川 x 愛媛</p>
            </div>
            <div class="bg-white/50 p-2 rounded-2xl text-xs text-[#8A7E72] flex flex-col items-center">
                <i class="fa-solid fa-cloud-sun mb-1"></i>
                <span>24°C</span>
            </div>
        </header>

        <div class="flex overflow-x-auto px-6 gap-3 no-scrollbar mb-8">
            <button v-for="(day, index) in itinerary" :key="index" @click="currentTab = 'itinerary'; currentDay = index"
                class="flex-shrink-0 px-5 py-2 rounded-2xl glass-card text-sm transition-all"
                :class="{'day-tab-active': currentDay === index && currentTab === 'itinerary'}">
                Day {{ index + 1 }}
            </button>
            <button @click="currentTab = 'tools'" class="flex-shrink-0 px-5 py-2 rounded-2xl glass-card text-sm transition-all"
                :class="{'day-tab-active': currentTab === 'tools'}">
                <i class="fa-solid fa-suitcase mr-1"></i> 備忘
            </button>
        </div>

        <main v-if="currentTab === 'itinerary'" class="px-6 animate-fadeIn">
            <div class="mb-6 flex justify-between items-center">
                <h2 class="text-xl font-bold text-[#7E746A]">{{ itinerary[currentDay].date }}</h2>
                <span class="text-xs bg-[#E3D5CA] text-[#8A7E72] px-3 py-1 rounded-full">{{ itinerary[currentDay].location }}</span>
            </div>

            <div class="space-y-6">
                <div v-for="(item, idx) in itinerary[currentDay].spots" :key="idx" class="relative pl-8 border-l-2 border-[#D5BDAF]/30 pb-2">
                    <div class="absolute -left-[9px] top-1 w-4 h-4 rounded-full bg-[#D5BDAF] border-4 border-[#F5EBE0]"></div>
                    <div class="glass-card rounded-3xl p-5 shadow-sm">
                        <div class="flex justify-between items-center mb-2">
                            <h3 class="font-bold text-[#5E544B]">{{ item.name }}</h3>
                            <span class="text-[10px] text-[#A09386]">{{ item.time }}</span>
                        </div>
                        <p class="text-sm text-[#8A7E72] mb-5 leading-relaxed">{{ item.desc }}</p>
                        <div class="flex gap-3">
                            <a :href="'https://www.google.com/maps/search/?api=1&query=' + item.name" target="_blank"
                               class="flex-1 py-2.5 bg-white rounded-xl text-xs font-bold text-[#D5BDAF] border border-[#D5BDAF] text-center">
                                <i class="fa-solid fa-location-dot mr-1"></i> 地圖
                            </a>
                            <a :href="'https://www.google.com/maps/dir/?api=1&destination=' + item.name" target="_blank"
                               class="flex-1 py-2.5 bg-[#D5BDAF] rounded-xl text-xs font-bold text-white text-center btn-shadow">
                                <i class="fa-solid fa-paper-plane mr-1"></i> 導航
                            </a>
                        </div>
                    </div>
                </div>
            </div>

            <div class="mt-10 p-6 bg-[#EDDCD2] rounded-[32px] border border-white">
                <h4 class="font-bold text-[#8A7E72] mb-3 flex items-center">
                    <i class="fa-solid fa-wand-magic-sparkles mr-2 text-white"></i> 助理建議
                </h4>
                <p class="text-sm text-[#9A8C81] leading-relaxed italic">"{{ itinerary[currentDay].note }}"</p>
            </div>
        </main>

        <main v-if="currentTab === 'tools'" class="px-6 space-y-8 animate-fadeIn">
            <section class="glass-card rounded-[32px] p-6">
                <h3 class="font-bold text-[#8A7E72] mb-4"><i class="fa-solid fa-list-check mr-2"></i>行李檢查</h3>
                <div class="space-y-3">
                    <label v-for="(item, i) in checklist" :key="i" class="flex items-center gap-3 p-3 bg-white/40 rounded-xl cursor-pointer">
                        <input type="checkbox" v-model="item.checked" class="w-5 h-5 accent-[#D5BDAF] rounded-full">
                        <span class="text-sm" :class="{'line-through opacity-40': item.checked}">{{ item.text }}</span>
                    </label>
                </div>
            </section>

            <section class="glass-card rounded-[32px] p-6 bg-red-50/50">
                <h3 class="font-bold text-[#8A7E72] mb-4"><i class="fa-solid fa-phone-flip mr-2"></i>緊急聯繫</h3>
                <div class="grid grid-cols-2 gap-3">
                    <a href="tel:110" class="p-4 bg-white rounded-2xl text-center shadow-sm">
                        <div class="text-xs text-red-400">警察</div><div class="font-bold">110</div>
                    </a>
                    <a href="tel:119" class="p-4 bg-white rounded-2xl text-center shadow-sm">
                        <div class="text-xs text-red-400">救護</div><div class="font-bold">119</div>
                    </a>
                    <a href="tel:+81332807811" class="col-span-2 p-4 bg-white rounded-2xl text-center shadow-sm">
                        <div class="text-xs text-blue-400">台日辦事處 (東京)</div><div class="font-bold">+81 3-3280-7811</div>
                    </a>
                </div>
            </section>
        </main>

        <nav class="fixed bottom-0 w-full max-w-[500px] h-20 bg-white/90 backdrop-blur-xl flex items-center justify-around px-10 rounded-t-[35px] shadow-[0_-5px_25px_rgba(213,189,175,0.2)]">
            <button @click="currentTab = 'itinerary'" :class="currentTab === 'itinerary' ? 'text-[#D5BDAF]' : 'text-[#D5BDAF]/40'">
                <i class="fa-solid fa-calendar-day text-2xl"></i>
            </button>
            <button @click="currentTab = 'tools'" :class="currentTab === 'tools' ? 'text-[#D5BDAF]' : 'text-[#D5BDAF]/40'">
                <i class="fa-solid fa-suitcase-rolling text-2xl"></i>
            </button>
            <button @click="alert('四國之旅，祝您玩得開心！')" class="text-[#D5BDAF]/40">
                <i class="fa-solid fa-heart text-2xl"></i>
            </button>
        </nav>
    </div>

    <script>
        const { createApp, ref } = Vue;
        createApp({
            setup() {
                const currentTab = ref('itinerary');
                const currentDay = ref(0);
                const checklist = ref([
                    { text: '護照 & 簽證', checked: false },
                    { text: '駕照正本 & 日文譯本 (重要!)', checked: false },
                    { text: '保險證明 & 預約文件', checked: false },
                    { text: '日本網卡 / Wifi分享器', checked: false },
                    { text: '個人藥品 & 保養品', checked: false }
                ]);
                const itinerary = ref([
                    { date: "9/26 周六", location: "高松", note: "首日進市區先吃「一鶴」，若要排隊可先去對面逛逛。", spots: [{ name: "高松機場", time: "14:00", desc: "取車並檢查車況。" }, { name: "瓦町 FLAG", time: "16:30", desc: "高松最熱鬧的逛街據點。" }] },
                    { date: "9/27 周日", location: "三豐/夕陽", note: "今天是拍天空之鏡的大日子！乾潮 16:45，夕陽 17:55。", spots: [{ name: "栗林公園", time: "10:00", desc: "米其林三星庭園。" }, { name: "紫雲出山", time: "14:30", desc: "絕美瀨戶內海展望。" }, { name: "父母之濱", time: "17:00", desc: "拍天空之鏡。記得找水窪。" }] },
                    { date: "9/28 周一", location: "琴平/松山", note: "周一高屋神社可直接開車上山，爬完金刀比羅宮去泡腳。", spots: [{ name: "高屋神社 天空鳥居", time: "09:00", desc: "俯瞰圓明園景觀。" }, { name: "金刀比羅宮", time: "11:30", desc: "785 階挑戰參拜。" }, { name: "道後溫泉", time: "17:30", desc: "體驗日本最古老溫泉。" }] },
                    { date: "9/29 周二", location: "道後", note: "穿著浴衣在溫泉街慢行，是這趟最奢侈的時光。", spots: [{ name: "道後溫泉本館", time: "10:00", desc: "神隱少女氛圍泡湯。" }, { name: "圓滿寺", time: "14:00", desc: "超可愛結緣球拍照。" }] },
                    { date: "9/30 周三", location: "松山", note: "松山城搭單人吊椅上山，涼爽又好玩。", spots: [{ name: "松山城", time: "09:30", desc: "現存天守之一。" }, { name: "Mustakivi", time: "15:00", desc: "松山最美北歐風咖啡廳。" }] },
                    { date: "10/1 周四", location: "返台", note: "檢查後座是否有行李，松山機場還車只要 5 分鐘。", spots: [{ name: "松山機場", time: "11:00", desc: "最後衝刺採買與還車。" }] }
                ]);
                return { currentTab, currentDay, itinerary, checklist };
            }
        }).mount('#app');
    </script>
</body>
</html>
