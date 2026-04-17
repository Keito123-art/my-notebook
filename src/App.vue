<template>
  <div :class="['app-container', { 'dark-mode': isDarkMode, 'zhuyin-mode': hasZhuyin }]">
    <!-- 頂部導覽列 -->
    <header class="header">
      <div class="header-content">
        <a href="https://www.et.tku.edu.tw/" target="_blank" class="nav-button">
          <ruby v-if="hasZhuyin">淡<rt>ㄉㄢˋ</rt>江<rt>ㄐㄧㄤ</rt>教<rt>ㄐㄧㄠˋ</rt>科<rt>ㄎㄜ</rt>系<rt>ㄒㄧˋ</rt></ruby>
          <span v-else>淡江教科系</span>
        </a>
        <h1 class="title">
          <ruby v-if="hasZhuyin">互<rt>ㄏㄨˋ</rt>動<rt>ㄉㄨㄥˋ</rt>程<rt>ㄔㄥˊ</rt>式<rt>ㄕˋ</rt>設<rt>ㄕㄜˋ</rt>計<rt>ㄐㄧˋ</rt></ruby>
          <span v-else>互動程式設計</span> 
          413730309
        </h1>
      </div>
    </header>

    <!-- 工具按鈕區 -->
    <nav class="toolbar">
      <button @click="toggleTimerMode" class="tool-btn">
        {{ isCountdown ? '切換現在時間' : '切換倒數計時' }}
      </button>
      <button @click="hasZhuyin = !hasZhuyin" class="tool-btn">
        {{ hasZhuyin ? '隱藏注音' : '顯示注音' }}
      </button>
      <button @click="isDarkMode = !isDarkMode" class="tool-btn">
        {{ isDarkMode ? '淺色模式' : '深色模式' }}
      </button>
    </nav>

    <!-- 時間顯示區 -->
    <main class="display-section">
      <div class="time-display">
        <h2 v-if="isCountdown">
          <ruby v-if="hasZhuyin">倒<rt>ㄉㄠˋ</rt>數<rt>ㄕㄨˇ</rt>時<rt>ㄕˊ</rt>間<rt>ㄐㄧㄢ</rt></ruby>
          <span v-else>倒數時間</span>：{{ countdownDisplay }}
        </h2>
        <h2 v-else>
          <ruby v-if="hasZhuyin">現<rt>ㄒㄧㄢˋ</rt>在<rt>ㄗㄞˋ</rt>時<rt>ㄕˊ</rt>間<rt>ㄐㄧㄢ</rt></ruby>
          <span v-else>現在時間</span>：{{ currentTime }}
        </h2>
      </div>
    </main>

    <!-- 資料輸入區 -->
    <section class="input-form">
      <div class="input-group">
        <label>
          <ruby v-if="hasZhuyin">考<rt>ㄎㄠˇ</rt>試<rt>ㄕˋ</rt>時<rt>ㄕˊ</rt>間<rt>ㄐㄧㄢ</rt></ruby>
          <span v-else>考試時間</span>
        </label>
        <input v-model="examData.time" type="text" placeholder="例如：100 分鐘">
      </div>
      <div class="input-group">
        <label>
          <ruby v-if="hasZhuyin">考<rt>ㄎㄠˇ</rt>試<rt>ㄕˋ</rt>科<rt>ㄎㄜ</rt>目<rt>ㄇㄨˋ</rt></ruby>
          <span v-else>考試科目</span>
        </label>
        <input v-model="examData.subject" type="text" placeholder="請輸入科目">
      </div>
      <div class="input-group">
        <label>
          <ruby v-if="hasZhuyin">監<rt>ㄐㄧㄢ</rt>考<rt>ㄎㄠˇ</rt>老<rt>ㄌㄠˇ</rt>師<rt>ㄕ</rt></ruby>
          <span v-else>監考老師</span>
        </label>
        <input v-model="examData.proctor" type="text" placeholder="請輸入姓名">
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue';

// 狀態管理
const isDarkMode = ref(false);
const hasZhuyin = ref(false);
const isCountdown = ref(false);
const currentTime = ref('');
const countdownSeconds = ref(3600); // 預設 60 分鐘倒數
const examData = ref({
  time: '',
  subject: '',
  proctor: ''
});

// 更新現在時間
const updateTime = () => {
  const now = new Date();
  currentTime.value = now.toLocaleTimeString();
};

// 倒數計時格式化
const countdownDisplay = computed(() => {
  const mins = Math.floor(countdownSeconds.value / 60);
  const secs = countdownSeconds.value % 60;
  return `${mins}:${secs.toString().padStart(2, '0')}`;
});

let timer;
onMounted(() => {
  updateTime();
  timer = setInterval(() => {
    updateTime();
    if (isCountdown.value && countdownSeconds.value > 0) {
      countdownSeconds.value--;
    }
  }, 1000);
});

onUnmounted(() => {
  clearInterval(timer);
});

const toggleTimerMode = () => {
  isCountdown.value = !isCountdown.value;
};
</script>

<style scoped>
/* 基礎樣式與響應式設計 */
.app-container {
  min-height: 100vh;
  padding: 20px;
  font-family: sans-serif;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  background-color: #ffffff;
  color: #000000;
}

/* 深色模式樣式 */
.dark-mode {
  background-color: #000000;
  color: #ffffff;
}

.header {
  width: 100%;
  margin-bottom: 30px;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
}

.title {
  font-size: 1.5rem;
  margin: 0;
}

.nav-button {
  padding: 8px 16px;
  background-color: #42b883;
  color: white;
  text-decoration: none;
  border-radius: 5px;
}

.toolbar {
  display: flex;
  gap: 10px;
  margin-bottom: 40px;
  flex-wrap: wrap;
  justify-content: center;
}

.tool-btn {
  padding: 10px 15px;
  cursor: pointer;
  border: 1px solid #ccc;
  background: #f0f0f0;
  border-radius: 4px;
}

.dark-mode .tool-btn {
  background: #333;
  color: white;
  border-color: #555;
}

.time-display {
  font-size: 2rem;
  margin: 20px 0;
  text-align: center;
  border: 2px solid currentColor;
  padding: 20px 40px;
  border-radius: 10px;
}

.input-form {
  width: 100%;
  max-width: 400px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.input-group {
  display: flex;
  flex-direction: column;
}

.input-group label {
  margin-bottom: 5px;
  font-weight: bold;
}

.input-group input {
  padding: 10px;
  border-radius: 4px;
  border: 1px solid #ccc;
}

/* 響應式優化：手機端 */
@media (max-width: 600px) {
  .header {
    flex-direction: column;
    text-align: center;
  }
  .time-display {
    font-size: 1.5rem;
    padding: 15px 20px;
  }
  .title {
    font-size: 1.2rem;
  }
}

/* 注音標點樣式調整 */
ruby rt {
  font-size: 0.6em;
  color: #888;
}
.dark-mode ruby rt {
  color: #aaa;
}
</style>
