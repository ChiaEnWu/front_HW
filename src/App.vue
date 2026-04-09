<script setup>
import { ref } from 'vue'

// 【名字盒子】：存放用戶輸入的 GitHub 用戶名
let 名字盒子 = ''

// 【用戶資料盒子】：存放 GitHub 回傳的用戶基本資料
let 用戶資料盒子 = ref(null)

// 【Repo 列表盒子】：用來存放用戶的專案列表
let Repo列表盒子 = ref([])

// 【開關盒子】：控制 loading 狀態
let 正在等快遞 = ref(false)

// 【錯誤盒子】：存放錯誤訊息
let 錯誤訊息 = ref('')

// 【深色模式開關】：控制主題切換
let 深色模式 = ref(false)

// 【盒子工廠】：當你按下按鈕時會執行
async function 按下按鈕事件() {
    // 檢查：名字盒子是空的話，就不放快遞了
    if (!名字盒子.trim()) {
        錯誤訊息.value = '請先輸入用戶名喔！'
        return
    }
    
    // 第一步：清空錯誤訊息、舊資料
    錯誤訊息.value = ''
    用戶資料盒子.value = null
    Repo列表盒子.value = []
    
    // 第二步：開關 ON，顯示 loading
    正在等快遞.value = true
    
    // 第三步：叫快遞員去 GitHub
    try {
        // 任務一：問 GitHub「這個用戶是誰？」
        let 用戶回應 = await fetch(`https://api.github.com/users/${名字盒子}`)
        
        if (!用戶回應.ok) {
            錯誤訊息.value = '❌ 查無此人'
            正在等快遞.value = false
            return
        }
        
        // 把用戶資料放進盒子
        let 用戶資料 = await 用戶回應.json()
        用戶資料盒子.value = 用戶資料
        
        // 任務二：問 GitHub「這個用戶有哪些專案？」
        let Repo回應 = await fetch(`https://api.github.com/users/${名字盒子}/repos?sort=updated&per_page=10`)
        let Repo資料 = await Repo回應.json()
        Repo列表盒子.value = Repo資料
        
    } catch (e) {
        // 如果網路斷了
        錯誤訊息.value = '網路好像有問題...請稍後再試'
    }
    
    // 第四步：快遞完成，關掉 loading
    正在等快遞.value = false
}
</script>

<template>
    <!-- 根據「深色模式開關」套用不同的主題 class -->
    <main :class="{ dark: 深色模式 }">
        <!-- 深色模式切換按鈕 -->
        <button class="theme-toggle" @click="深色模式 = !深色模式">
            {{ 深色模式 ? '☀️ 淺色模式' : '🌙 深色模式' }}
        </button>
        
        <h1>🔍 GitHub 偵察機</h1>
        <p class="subtitle">輸入 GitHub 用戶名，看看他在做什麼專案！</p>
        
        <!-- 搜尋區塊 -->
        <div class="search-box">
            <input 
                v-model="名字盒子" 
                type="text" 
                placeholder="例如：vuejs"
                @keyup.enter="按下按鈕事件"
            >
            <button 
                @click="按下按鈕事件"
                :disabled="正在等快遞"
            >
                {{ 正在等快遞 ? '搜尋中...' : '🔍 搜尋' }}
            </button>
        </div>
        
        <!-- 錯誤盒子：有錯誤訊息時顯示 -->
        <p v-if="錯誤訊息" class="error">
            {{ 錯誤訊息 }}
        </p>
        
        <!-- Loading 動畫：開關 ON 才顯示 -->
        <div v-if="正在等快遞" class="loading">
            <div class="spinner"></div>
            <p>快遞員正在趕路中...</p>
        </div>
        
        <!-- 用戶資料盒子：有資料時顯示 -->
        <div v-if="用戶資料盒子 && !正在等快遞" class="user-card">
            <img :src="用戶資料盒子.avatar_url" alt="大頭照" class="avatar">
            <h2>{{ 用戶資料盒子.name || 用戶資料盒子.login }}</h2>
            <p class="bio">{{ 用戶資料盒子.bio || '' }}</p>
            <div class="user-stats">
                <span>📂 {{ 用戶資料盒子.public_repos }} 個專案</span>
                <span>👥 {{ 用戶資料盒子.followers }} 粉絲</span>
                <span>✨ {{ 用戶資料盒子.following }} 追蹤中</span>
            </div>
            <a :href="用戶資料盒子.html_url" target="_blank" class="github-link">
                訪問 GitHub 主頁 →
            </a>
        </div>
        
        <!-- Repo 列表盒子：有資料時顯示 -->
        <div v-if="Repo列表盒子.length > 0 && !正在等快遞" class="repos-section">
            <h3>📁 最近更新的專案</h3>
            
            <!-- 沒有專案時 -->
            <p v-if="Repo列表盒子.length === 0" class="no-repos">
                這個用戶沒有公開的專案
            </p>
            
            <!-- 用 v-for 把專案一個個拿出來 -->
            <div 
                v-for="專案 in Repo列表盒子" 
                :key="專案.id" 
                class="repo-card"
            >
                <a :href="專案.html_url" target="_blank" class="repo-name">
                    {{ 專案.name }}
                </a>
                <p class="repo-desc">{{ 專案.description || '沒有描述' }}</p>
                <div class="repo-stats">
                    <!-- 程式語言 -->
                    <span v-if="專案.language" class="language">
                        <span class="dot" :class="專案.language.toLowerCase()"></span>
                        {{ 專案.language }}
                    </span>
                    <!-- 星星數 -->
                    <span>⭐ {{ 專案.stargazers_count }}</span>
                    <!-- 分叉數 -->
                    <span>🍴 {{ 專案.forks_count }}</span>
                </div>
            </div>
        </div>
    </main>
</template>

<style scoped>
main {
    font-family: 'Segoe UI', sans-serif;
    max-width: 600px;
    margin: 0 auto;
    padding: 40px 20px;
    background: #f5f7fa;
    min-height: 100vh;
    transition: background 0.3s, color 0.3s;
}

/* 深色模式樣式 */
main.dark {
    background: #1a1a2e;
    color: #eee;
}

h1 {
    color: #24292e;
    margin-bottom: 5px;
}

main.dark h1 {
    color: #eee;
}

main.dark .subtitle {
    color: #aaa;
}

.subtitle {
    color: #586069;
    margin-top: 0;
}

/* 深色模式切換按鈕 */
.theme-toggle {
    position: fixed;
    top: 20px;
    right: 20px;
    padding: 10px 16px;
    background: white;
    border: 1px solid #ddd;
    border-radius: 20px;
    cursor: pointer;
    font-size: 14px;
    transition: all 0.3s;
}

main.dark .theme-toggle {
    background: #2d2d44;
    border-color: #444;
    color: #eee;
}

.theme-toggle:hover {
    transform: scale(1.05);
}

.search-box {
    display: flex;
    gap: 10px;
    justify-content: center;
    margin: 20px 0;
}

input {
    padding: 12px 16px;
    font-size: 16px;
    width: 200px;
    border: 2px solid #ddd;
    border-radius: 8px;
    transition: border-color 0.3s, background 0.3s;
    background: white;
}

main.dark input {
    background: #2d2d44;
    border-color: #444;
    color: #eee;
}

input:focus {
    border-color: #007bff;
    outline: none;
}

main.dark input:focus {
    border-color: #58a6ff;
}

button {
    padding: 12px 24px;
    font-size: 16px;
    background: #007bff;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: background 0.3s;
}

button:hover:not(:disabled) {
    background: #0056b3;
}

button:disabled {
    background: #ccc;
    cursor: not-allowed;
}

.error {
    color: #dc3545;
    background: #f8d7da;
    padding: 10px;
    border-radius: 8px;
}

main.dark .error {
    background: #3d1f1f;
    color: #ff6b6b;
}

.loading {
    text-align: center;
    padding: 40px;
}

.spinner {
    width: 40px;
    height: 40px;
    border: 4px solid #f3f3f3;
    border-top: 4px solid #007bff;
    border-radius: 50%;
    animation: spin 1s linear infinite;
    margin: 0 auto;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}

/* 用戶卡片 */
.user-card {
    background: white;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    margin: 20px 0;
    transition: background 0.3s;
}

main.dark .user-card {
    background: #2d2d44;
    box-shadow: 0 2px 10px rgba(0,0,0,0.3);
}

.avatar {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    border: 4px solid #fff;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.bio {
    color: #586069;
}

main.dark .bio {
    color: #aaa;
}

.user-stats {
    display: flex;
    gap: 20px;
    justify-content: center;
    color: #586069;
    margin: 15px 0;
}

main.dark .user-stats {
    color: #aaa;
}

.github-link {
    display: inline-block;
    color: #007bff;
    text-decoration: none;
    font-weight: bold;
}

/* Repo 列表 */
.repos-section {
    margin-top: 30px;
}

.repo-card {
    background: white;
    padding: 20px;
    border-radius: 8px;
    margin: 15px 0;
    text-align: left;
    border: 1px solid #e1e4e8;
    transition: background 0.3s, border-color 0.3s;
}

main.dark .repo-card {
    background: #2d2d44;
    border-color: #444;
}

.repo-card:hover {
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

main.dark .repo-card:hover {
    box-shadow: 0 4px 12px rgba(0,0,0,0.3);
}

.repo-name {
    color: #0366d6;
    font-size: 18px;
    font-weight: bold;
    text-decoration: none;
}

main.dark .repo-name {
    color: #58a6ff;
}

.repo-name:hover {
    text-decoration: underline;
}

.repo-desc {
    color: #586069;
    margin: 10px 0;
}

main.dark .repo-desc {
    color: #aaa;
}

.repo-stats {
    display: flex;
    gap: 15px;
    color: #586069;
    font-size: 14px;
}

main.dark .repo-stats {
    color: #aaa;
}

.language {
    display: flex;
    align-items: center;
    gap: 5px;
}

.dot {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: #ccc;
}

.dot.javascript { background: #f1e05a; }
.dot.python { background: #3572A5; }
.dot.vue { background: #41b883; }
.dot.typescript { background: #3178c6; }
.dot.html { background: #e34c26; }
.dot.css { background: #563d7c; }
</style>
