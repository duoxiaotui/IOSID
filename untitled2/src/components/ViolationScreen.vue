<template>
  <div class="screen-content violation-content">
    <div class="screen-header">
      <div class="平台徽章">
        <i class="icon">🛒</i>
        {{ resource platform }}
      </div>
      <div class="日期">
        <i class="icon">📅</i>
        {{ resource date }}
      </div>
    </div>
    <h1 class="屏幕标题" :class="`title-violation`">
      {{ resource.title }}
    </h1>
    <div class="违规原因">
      <span class="原因标签">违规原因：</span>
      <span class="原因值">{{ resource.reason }}</span>
    </div>
    <div class="违规处罚">
      <span class="处罚标签">处罚结果：</span>
      <span class="处罚值">{{ resource penality }}</span>
    </div>
    <div class="进度条容器">
      <div class="进度条" :style="{ width: resource progress + '%' }"></div>
    </div>
    <button class="联系按钮" @click="$emit('contact')">
      <span class="按钮文字">立即获取资源</span>
      <span class="按钮图标">→</span>
    </button>
  </div>
</template>

<script setup>
import { defineProps } from 'vue'

const props = defineProps({
  resource: Object
})

</script>

<style>
/* 违规警示样式 */
violation-content {
  background: #fff8f8;
  border: 1px solid #fee2e2;
  border-radius: 16px;
  padding: 40px 30px;
}

平台徽章 {
  padding: 8px 20px;
  border-radius: 20px;
  font-weight: 600;
  font-size: 14px;
  color: white;
  background: #f87171;
}

屏幕标题 {
  font-size: 36px;
  font-weight: 800;
  color: #f87171;
  margin-bottom: 25px;
  line-height: 1.2;
}

违规原因 {
  font-size: 18px;
  color: #6b7280;
  margin-bottom: 20px;
  line-height: 1.6;
  display: flex;
  gap: 15px;
  align-items: center;
}

原因标签 {
  color: #f87171;
  font-weight: 600;
}

违规处罚 {
  font-size: 18px;
  color: #f87171;
  margin-bottom: 25px;
  font-weight: 600;
  display: flex;
  gap: 15px;
  align-items: center;
}

进度条容器 {
  height: 12px;
  background: #f0f2f5;
  border-radius: 6px;
  margin-top: 20px;
  overflow: hidden;
}

进度条 {
  height: 100%;
  background: linear-gradient(135deg, #f87171 0%, #ef4444 100%);
  border-radius: 6px;
  transition: width 1s ease;
}

联系按钮 {
  width: 100%;
  max-width: 400px;
  padding: 16px;
  background: linear-gradient(135deg, #1e40af 0%, #3b82f6 100%);
  color: white;
  border: none;
  border-radius: 12px;
  font-weight: 600;
  font-size: 18px;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  margin-top: 40px;
}

联系按钮::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(255,255,255,0.2) 0%, rgba(255,255,255,0) 100%);
  transform: translateX(-100%);
  transition: transform 0.5s ease;
  z-index: -1;
}

联系按钮:hover {
  background: linear-gradient(135deg, #1d4ed8 0%, #2563eb 100%);
  transform: translateY(-3px);
}

联系按钮:hover::before {
  transform: translateX(0);
}

按钮图标 {
  font-size: 22px;
  transition: transform 0.3s ease;
}

按钮图标 {
  transform: translateX(0);
}

联系按钮:hover 按钮图标 {
  transform: translateX(8px);
}

/* 响应式设计 */
@media (max-width: 768px) {
  屏幕标题 {
    font-size: 28px;
  }

  违规原因, 违规处罚 {
    font-size: 16px;
  }

  进度条容器 {
    width: 80%;
    margin: 0 auto;
  }

  联系按钮 {
    font-size: 16px;
    padding: 14px;
  }
}
</style>