<template>
  <div class="screen-content">
    <div class="screen-header">
      <div class="标签" :class="`tag-overseas`">
        <i class="icon">🌍</i>
        {{ resource.tag }}
      </div>
      <div class="日期">
        <i class="icon">📅</i>
        {{ resource.date }}
      </div>
    </div>
    <h1 class="屏幕标题" :class="`title-overseas`">
      {{ resource.title }}
    </h1>
    <p class="屏幕描述" :class="`desc-overseas`">
      {{ resource.description }}
    </p>
    <div class="屏幕元数据">
      <span class="元数据项目">
        <i class="icon">💰</i>
        预算: {{ resource.budget }}
      </span>
      <span class="元数据项目">
        <i class="icon">⏰</i>
        发布时间: {{ resource.time }}
      </span>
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
/* 国外货源样式 */
标签 {
  padding: 8px 20px;
  border-radius: 20px;
  font-weight: 600;
  font-size: 14px;
  color: white;
  background: linear-gradient(135deg, #1e40af 0%, #3b82f6 100%);
}

屏幕标题 {
  font-size: 36px;
  font-weight: 800;
  color: #1e40af;
  line-height: 1.2;
}

屏幕描述 {
  font-size: 18px;
  color: #4b5563;
  line-height: 1.6;
  max-width: 800px;
  margin: 0 auto;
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

/* 违规警示样式 */
屏幕标题 {
  color: #1e40af;
}

/* 响应式设计 */
@media (max-width: 768px) {
  屏幕标题 {
    font-size: 28px;
  }

  屏幕描述 {
    font-size: 16px;
  }

  联系按钮 {
    font-size: 16px;
    padding: 14px;
  }
}
</style>