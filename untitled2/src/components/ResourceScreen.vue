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

    <!-- 动态内容区域 -->
    <Teleport to="body">
      <Toast v-model="showToast" :message="toastMessage" />
    </Teleport>

    <div class="content-wrapper">
      <Swiper
          :direction="'vertical'"
          :mousewheel="true"
          :loop="false"
          :modules="[Mousewheel]"
          @slideChange="onSlideChange"
          class="screen-container"
      >
        <!-- 国内资源 -->
        <SwiperSlide v-for="(item, index) in domesticResources" :key="item.id">
          <DomesticScreen :resource="item" @contact="showToast('已为您联系平台获取资源！')"/>
        </SwiperSlide>

        <!-- 国外货源 -->
        <SwiperSlide v-for="(item, index) in overseasResources" :key="item.id">
          <OverseasScreen :resource="item" @contact="showToast('已为您联系平台获取资源！')"/>
        </SwiperSlide>

        <!-- 违规警示 -->
        <SwiperSlide v-for="(item, index) in violations" :key="item.id">
          <ViolationScreen :resource="item" @contact="showToast('已为您联系平台获取资源！')"/>
        </SwiperSlide>
      </Swiper>
    </div>

    <!-- 微信悬浮按钮 -->
    <Teleport to="body">
      <WechatModal v-model="showWechatModal" />
    </Teleport>

  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { Swiper, SwiperSlide, Mousewheel } from 'swiper/vue'
import SwiperCore, { Mousewheel } from 'swiper/core'
import 'swiper/css'
import 'swiper/css/mousewheel'
import 'swiper/css/effect-fade'

// 引入子组件
import DomesticScreen from './DomesticScreen.vue'
import OverseasScreen from './OverseasScreen.vue'
import ViolationScreen from './ViolationScreen.vue'
import WechatModal from './WechatModal.vue'
import Toast from './Toast.vue'

// 标签页状态
const currentTab = ref('domestic')
const currentSlide = ref(0)

// 数据源
const domesticResources = ref([
  {
    id: 1,
    type: 'domestic',
    tag: '求服务',
    date: '2026-01-03',
    title: '抖音小店全托管运营团队',
    description: '类目：家居日用。需要有起号经验，能做短视频+直播，要求稳定不掉线',
    budget: '底薪+佣金，面议',
    time: '1天前'
  },
  {
    id: 2,
    type: 'domestic',
    tag: '求服务',
    date: '2026-01-02',
    title: '拼多多防关联浏览器',
    description: '支持多开账号，IP隔离，自动去重，已服务3000+商家',
    budget: '500元/月',
    time: '2天前'
  }
])

const overseasResources = ref([
  {
    id: 3,
    type: 'overseas',
    tag: '求货源',
    date: '2026-01-01',
    title: '美国美妆品牌代运营',
    description: '支持亚马逊/独立站运营，需有FDA认证经验',
    budget: '3000美元/月',
    time: '3天前'
  },
  {
    id: 4,
    type: 'overseas',
    tag: '求货源',
    date: '2025-12-30',
    title: '欧洲家居用品直供',
    description: '支持DHL/海运，需提供原产地证明',
    budget: '10000欧元/月',
    time: '5天前'
  }
])

const violations = ref([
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
])

// 显示状态
const showWechatModal = ref(false)
const showToast = ref(false)
const toastMessage = ref('')

// 动态筛选数据
const currentResources = computed(() => {
  switch (currentTab.value) {
    case 'domestic': return domesticResources.value
    case 'overseas': return overseasResources.value
    default: return violations.value
  }
})

// 标签切换
const switchTab = (tab) => {
  currentTab.value = tab
  // 重置滑动位置
  currentSlide.value = 0
  // 强制更新Swiper
  if (swiper.value) {
    swiper.value.api滑动到(0)
  }
}

// 滑动变化监听
const onSlideChange = (e) => {
  currentSlide.value = e.target.activeIndex
}

// Swiper实例引用
const swiper = ref(null)

// Toast提示
const showToastMessage = (message) => {
  toastMessage.value = message
  showToast.value = true
  // 3秒后自动消失
  setTimeout(() => {
    showToast.value = false
  }, 3000)
}

// 监听标签页变化，重置滑动位置
watch(currentTab, (newTab) => {
  if (swiper.value) {
    // 获取当前标签页的数据数量
    const totalSlides = currentResources.value.length
    // 重置到第一个屏幕
    天鹅.value.api滑动到(0)
    // 更新当前屏幕索引
    currentSlide.value = 0
  }
})

</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  touch-action: manipulation;
  overflow: hidden;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: linear-gradient(135deg, #f5f7fa 0%, #e4edf5 100%);
  color: #333;
  line-height: 1.6;
  overflow: hidden;
  height: 100vh;
}

.full-screen-container {
  height: 100vh;
  overflow: hidden;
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
  box-shadow: 0 2px 15px rgba(0, 0, 0, 0.08);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 30px;
  z-index: 100;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
}

.logo {
  font-size: 22px;
  font-weight: 700;
  color: #1e40af;
  display: flex;
  align-items: center;
  gap: 10px;
}

logo::before {
  content: "🔍";
  font-size: 24px;
}

tabs {
  display: flex;
  gap: 15px;
}

tab-btn {
  padding: 12px 24px;
  border: none;
  border-radius: 50px;
  font-weight: 600;
  font-size: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  background: #f0f2f5;
  color: #4b5563;
  position: relative;
  overflow: hidden;
}

tab-btn::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #1e40af 0%, #3b82f6 100%);
  opacity: 0;
  transition: opacity 0.3s ease;
  z-index: -1;
}

tab-btn.active {
  background: transparent;
  color: #1e40af;
  font-weight: 700;
}

tab-btn.active::after {
  opacity: 0.1;
}

/* 屏幕容器 */
.content-wrapper {
  height: calc(100vh - 70px);
  position: relative;
  overflow: hidden;
}

屏-container {
  height: 100%;
  width: 100%;
  position: relative;
}

/* Swiper样式 */
屏-container .swiper {
  height: 100%;
  width: 100%;
}

屏-container .swiper-slide {
  height: 100vh;
  width: 100%;
  background: white;
  padding: 50px 20px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  position: relative;
  overflow: hidden;
}

屏-container .swiper-slide .screen-content {
  max-width: 1000px;
  width: 100%;
  text-align: center;
  padding: 30px;
  box-sizing: border-box;
}

/* 动画优化 */
屏-container .swiper-slide {
  will-change: transform;
  transform: translateZ(0);
}

屏-container .swiper-wrapper {
  transition: transform 0.5s ease;
}

/* 微信悬浮按钮 */
浮窗按钮 {
  position: fixed;
  right: 30px;
  bottom: 30px;
  width: 70px;
  height: 70px;
  background: linear-gradient(135deg, #25d366 0%, #128c7e 100%);
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  box-shadow: 0 6px 20px rgba(37, 211, 102, 0.4);
  cursor: pointer;
  z-index: 99;
  transition: all 0.3s ease;
  overflow: hidden;
}

浮窗按钮:hover {
  transform: scale(1.1);
  box-shadow: 0 8px 25px rgba(37, 211, 102, 0.6);
}

浮窗按钮 div {
  font-size: 24px;
  margin-bottom: 4px;
  transition: all 0.3s ease;
}

/* 微信模态框 */
模态框 {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  transition: all 0.3s ease;
}

模态框 .模态框内容 {
  background: white;
  border-radius: 16px;
  width: 90%;
  max-width: 400px;
  padding: 30px;
  text-align: center;
  position: relative;
}

模态框 .标题 {
  font-size: 20px;
  font-weight: 700;
  margin-bottom: 20px;
}

模态框 .二维码容器 {
  width: 180px;
  height: 180px;
  background: #f0f2f5;
  border-radius: 12px;
  margin: 25px auto;
  display: flex;
  align-items: center;
  justify-content: center;
}

模态框 .二维码容器 .二维码 {
  width: 120px;
  height: 120px;
  background: #000;
  border-radius: 8px;
  position: relative;
  overflow: hidden;
}

模态框 .二维码容器 .二维码::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(45deg, transparent 25%, rgba(255,255,255,0.2) 25%, rgba(255,255,255,0.2) 50%, transparent 50%, transparent 75%, rgba(255,255,255,0.2) 75%);
  background-size: 20px 20px;
  animation: qrAnim 2s infinite linear;
}

模态框 .二维码容器 .二维码::after {
  content: '微信客服';
  position: absolute;
  bottom: 20px;
  left: 0;
  right: 0;
  text-align: center;
  color: #6b7280;
  font-size: 14px;
}

@keyframes qrAnim {
  0% { background-position: 0 0; }
  100% { background-position: 20px 20px; }
}

模态框 .关闭按钮 {
  position: absolute;
  top: 15px;
  right: 15px;
  width: 30px;
  height: 30px;
  background: none;
  border: none;
  cursor: pointer;
  z-index: 1001;
}

模态框 .关闭按钮 span {
  position: absolute;
  top: 13px;
  left: 8px;
  width: 14px;
  height: 2px;
  background: #6b7280;
  transform: rotate(45deg);
}

模态框 .关闭按钮 span::after {
  content: '';
  position: absolute;
  top: -12px;
  left: 0;
  width: 14px;
  height: 2px;
  background: #6b7280;
  transform: rotate(-90deg);
}

/* Toast提示 */
吐司 {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: rgba(30, 64, 175, 0.9);
  color: white;
  padding: 12px 24px;
  border-radius: 50px;
  font-weight: 500;
  z-index: 1000;
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.3s ease;
}

吐司.active {
  opacity: 1;
  transform: translateY(0);
}

/* 过渡动画 */
屏-container .screen {
  transition: transform 0.5s ease;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .logo {
    font-size: 18px;
  }

  .logo::before {
    font-size: 20px;
  }

  .screen-container .screen-content {
    padding: 20px;
  }
}
</style>