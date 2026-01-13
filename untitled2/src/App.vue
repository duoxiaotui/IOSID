<template>
  <div class="full-screen-container">
    <!-- 顶部导航 -->
    <header class="header">
      <div class="logo">电商资源审核平台</div>
      <div class="tabs">
        <button
            class="tab-btn"
            :class="{ 'active': currentTab === 'domestic' }"
            @click="switchTab('domestic')"
        >
          国内资源
        </button>
        <button
            class="tab-btn"
            :class="{ 'active': currentTab === 'overseas' }"
            @click="switchTab('overseas')"
        >
          国外货源
        </button>
        <button
            class="tab-btn"
            :class="{ 'active': currentTab === 'violation' }"
            @click="switchTab('violation')"
        >
          违规警示
        </button>
      </div>
    </header>

    <!-- 内容区域 -->
    <div class="content-wrapper">
      <Swiper
          :direction="'vertical'"
          :mousewheel="true"
          :loop="false"
          :modules="[Mousewheel]"
          @slideChange="onSlideChange"
          class="screen-container"
      >
        <!-- 动态渲染当前标签页的内容 -->
        <SwiperSlide v-for="(item, index) in currentResources" :key="`${currentTab}-${item.id}`">
          <div class="screen-content" :class="getContentClass()">
            <div class="screen-header">
              <div class="tag" :class="getTagClass()">
                <i class="icon">{{ getTagIcon() }}</i>
                {{ item.tag || item.platform }}
              </div>
              <div class="date">
                <i class="icon">📅</i>
                {{ item.date }}
              </div>
            </div>

            <h1 class="screen-title" :class="getTitleClass()">
              {{ item.title }}
            </h1>

            <!-- 描述或违规信息 -->
            <template v-if="currentTab !== 'violation'">
              <p class="screen-description" :class="getDescClass()">
                {{ item.description }}
              </p>
            </template>
            <template v-else>
              <div class="violation-reason">
                <span class="reason-label">违规原因：</span>
                <span class="reason-value">{{ item.reason }}</span>
              </div>
              <div class="violation-penalty">
                <span class="penalty-label">处罚结果：</span>
                <span class="penalty-value">{{ item.penalty }}</span>
              </div>
              <div class="progress-container">
                <div class="progress-bar" :style="{ width: item.progress + '%' }"></div>
              </div>
            </template>

            <!-- 元信息 -->
            <div v-if="currentTab !== 'violation'" class="screen-meta">
              <span class="meta-item">
                <i class="icon">💰</i>
                预算: {{ item.budget }}
              </span>
              <span class="meta-item">
                <i class="icon">⏰</i>
                发布时间: {{ item.time }}
              </span>
            </div>

            <!-- 联系按钮 -->
            <button class="contact-button" @click="showToastMessage('已为您联系平台获取资源！')">
              <span class="button-text">立即获取资源</span>
              <span class="button-icon">→</span>
            </button>
          </div>
        </SwiperSlide>
      </Swiper>
    </div>

    <!-- Toast 提示 -->
    <div v-if="showToast" class="toast active">
      <div class="toast-content">
        <i class="toast-icon">✅</i>
        <span class="toast-message">{{ toastMessage }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
// ✅ 正确导入 Swiper（兼容 Swiper v9/v10/v11）
import { Swiper, SwiperSlide } from 'swiper/vue'
import { Mousewheel } from 'swiper/modules'

// 样式必须导入
import 'swiper/css'
import 'swiper/css/mousewheel'

// ===== 数据定义 =====
const currentTab = ref('domestic')

const domesticResources = [
  {
    id: 1,
    tag: '求服务',
    date: '2026-01-03',
    title: '抖音小店全托管运营团队',
    description: '类目：家居日用。需要有起号经验，能做短视频+直播，要求稳定不掉线',
    budget: '底薪+佣金，面议',
    time: '1天前'
  },
  {
    id: 2,
    tag: '求服务',
    date: '2026-01-02',
    title: '拼多多防关联浏览器',
    description: '支持多开账号，IP隔离，自动去重，已服务3000+商家',
    budget: '500元/月',
    time: '2天前'
  }
]

const overseasResources = [
  {
    id: 3,
    tag: '求货源',
    date: '2026-01-01',
    title: '美国美妆品牌代运营',
    description: '支持亚马逊/独立站运营，需有FDA认证经验',
    budget: '3000美元/月',
    time: '3天前'
  },
  {
    id: 4,
    tag: '求货源',
    date: '2025-12-30',
    title: '欧洲家居用品直供',
    description: '支持DHL/海运，需提供原产地证明',
    budget: '10000欧元/月',
    time: '5天前'
  }
]

const violations = [
  {
    id: 1,
    platform: '淘宝',
    date: '2026-01-03',
    title: '使用“全网最低价”宣传语被投诉',
    reason: '无法提供价格对比证明，构成虚假宣传',
    penalty: '扣6分 + 罚款8,000元',
    progress: 85
  },
  {
    id: 2,
    platform: 'TikTok Shop',
    date: '2026-01-02',
    title: '商品详情页未标注“Made in China”',
    reason: '违反美国FTC标签规定',
    penalty: '商品下架 + 店铺警告',
    progress: 70
  }
]

// ===== 计算属性 =====
const currentResources = computed(() => {
  switch (currentTab.value) {
    case 'domestic': return domesticResources
    case 'overseas': return overseasResources
    case 'violation': return violations
    default: return domesticResources
  }
})

// ===== 方法 =====
const switchTab = (tab) => {
  currentTab.value = tab
  // 重置滑动位置（Swiper 会自动处理）
}

const onSlideChange = () => {
  // 可扩展逻辑
}

// 样式辅助函数
const getContentClass = () => {
  if (currentTab.value === 'violation') return 'violation-content'
  return ''
}

const getTagClass = () => {
  if (currentTab.value === 'domestic') return 'tag-domestic'
  if (currentTab.value === 'overseas') return 'tag-overseas'
  return 'tag-violation'
}

const getTagIcon = () => {
  if (currentTab.value === 'domestic') return '🔍'
  if (currentTab.value === 'overseas') return '🌍'
  return '🛒'
}

const getTitleClass = () => {
  if (currentTab.value === 'domestic') return 'title-domestic'
  if (currentTab.value === 'overseas') return 'title-overseas'
  return 'title-violation'
}

const getDescClass = () => {
  if (currentTab.value === 'domestic') return 'desc-domestic'
  if (currentTab.value === 'overseas') return 'desc-overseas'
  return ''
}

// Toast
const showToast = ref(false)
const toastMessage = ref('')

const showToastMessage = (msg) => {
  toastMessage.value = msg
  showToast.value = true
  setTimeout(() => {
    showToast.value = false
  }, 3000)
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  height: 100%;
  overflow: hidden;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: linear-gradient(135deg, #f5f7fa 0%, #e4edf5 100%);
}

.full-screen-container {
  height: 100vh;
  position: relative;
}

/* 顶部导航 */
.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 70px;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  box-shadow: 0 2px 15px rgba(0, 0, 0, 0.08);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 30px;
  z-index: 100;
}

.logo {
  font-size: 22px;
  font-weight: 700;
  color: #1e40af;
}

.tabs {
  display: flex;
  gap: 15px;
}

.tab-btn {
  padding: 12px 24px;
  border: none;
  border-radius: 50px;
  font-weight: 600;
  font-size: 15px;
  cursor: pointer;
  background: #f0f2f5;
  color: #4b5563;
  transition: all 0.3s ease;
}

.tab-btn.active {
  background: transparent;
  color: #1e40af;
  font-weight: 700;
  position: relative;
}

.tab-btn.active::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 50%;
  transform: translateX(-50%);
  width: 80%;
  height: 3px;
  background: #1e40af;
  border-radius: 3px;
}

/* 内容区域 */
.content-wrapper {
  height: calc(100vh - 70px);
  margin-top: 70px;
}

.screen-container {
  height: 100%;
  width: 100%;
}

.screen-container .swiper {
  height: 100%;
}

.screen-container .swiper-slide {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.screen-content {
  max-width: 900px;
  width: 100%;
  text-align: center;
  padding: 40px;
  background: white;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
}

.violation-content {
  background: #fff8f8 !important;
  border: 1px solid #fee2e2;
}

/* 通用样式 */
.screen-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
}

.tag {
  padding: 8px 20px;
  border-radius: 20px;
  font-weight: 600;
  font-size: 14px;
  color: white;
}

.tag-domestic {
  background: linear-gradient(135deg, #ef4444, #f87171);
}

.tag-overseas {
  background: linear-gradient(135deg, #1e40af, #3b82f6);
}

.tag-violation {
  background: #f87171;
}

.date {
  padding: 4px 15px;
  border-radius: 10px;
  background: #f0f2f5;
  color: #6b7280;
  font-size: 14px;
}

.screen-title {
  font-size: 32px;
  font-weight: 800;
  margin-bottom: 20px;
  line-height: 1.3;
}

.title-domestic,
.title-overseas {
  color: #1e40af;
}

.title-violation {
  color: #f87171;
}

.screen-description {
  font-size: 18px;
  color: #4b5563;
  line-height: 1.6;
  margin-bottom: 30px;
}

.violation-reason,
.violation-penalty {
  font-size: 18px;
  margin-bottom: 20px;
  display: flex;
  gap: 10px;
  justify-content: center;
  align-items: center;
}

.reason-label,
.penalty-label {
  font-weight: 600;
  color: #f87171;
}

.progress-container {
  height: 12px;
  background: #f0f2f5;
  border-radius: 6px;
  width: 80%;
  margin: 20px auto;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(135deg, #f87171, #ef4444);
  border-radius: 6px;
  transition: width 1s ease;
}

.screen-meta {
  display: flex;
  justify-content: center;
  gap: 30px;
  margin: 30px 0;
  font-size: 16px;
  color: #6b7280;
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 8px;
}

.contact-button {
  width: 100%;
  max-width: 400px;
  padding: 16px;
  background: linear-gradient(135deg, #1e40af, #3b82f6);
  color: white;
  border: none;
  border-radius: 12px;
  font-weight: 600;
  font-size: 18px;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 20px;
}

.contact-button:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(30, 64, 175, 0.3);
}

.button-icon {
  margin-left: 8px;
  transition: transform 0.3s ease;
}

.contact-button:hover .button-icon {
  transform: translateX(5px);
}

/* Toast */
.toast {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: rgba(30, 64, 175, 0.95);
  color: white;
  padding: 12px 24px;
  border-radius: 50px;
  font-weight: 500;
  z-index: 1000;
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.3s ease;
}

.toast.active {
  opacity: 1;
  transform: translateY(0);
}

.toast-content {
  display: flex;
  align-items: center;
  gap: 10px;
}

.toast-icon {
  font-size: 20px;
}

.toast-message {
  font-size: 16px;
}

/* 响应式 */
@media (max-width: 768px) {
  .screen-title {
    font-size: 26px;
  }
  .screen-description {
    font-size: 16px;
  }
  .contact-button {
    font-size: 16px;
    padding: 14px;
  }
  .header {
    padding: 0 15px;
  }
  .logo {
    font-size: 18px;
  }
  .tabs {
    gap: 10px;
  }
  .tab-btn {
    padding: 10px 16px;
    font-size: 14px;
  }
}
</style>