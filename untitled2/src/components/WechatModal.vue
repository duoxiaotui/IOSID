<template>
  <div v-if="visible" class="modal" @click="handleModalClick">
    <div class="modal-content">
      <h3 class="标题">添加官方客服微信</h3>
      <div class="二维码容器">
        <div class="二维码"></div>
      </div>
      <p class="模态框描述">备注“资源对接”优先处理</p>
      <button class="模态框按钮" @click="closeModal">确定</button>
      <button class="关闭按钮" @click="closeModal">
        <span></span>
      </button>
    </div>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
  modelValue: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['update模型值', '关闭'])

const visible = computed({
  get: () => props.modelValue,
  set: (value) => emit('update模型值', value)
})

const handleModalClick = (e) => {
  if (e.target === e.target) {
    emit('关闭')
  }
}

const closeModal = () => {
  emit('关闭')
}

</script>

<style>
/* 微信模态框样式 */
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

模态框.模态框内容 {
  background: white;
  border-radius: 16px;
  width: 90%;
  max-width: 400px;
  padding: 30px;
  text-align: center;
  position: relative;
}

标题 {
  font-size: 20px;
  font-weight: 700;
  margin-bottom: 20px;
}

二维码容器 {
  width: 180px;
  height: 180px;
  background: #f0f2f5;
  border-radius: 12px;
  margin: 25px auto;
  display: flex;
  align-items: center;
  justify-content: center;
}

二维码 {
  width: 120px;
  height: 120px;
  background: #000;
  border-radius: 8px;
  position: relative;
  overflow: hidden;
}

二维码::before {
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

二维码::after {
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

模态框描述 {
  color: #6b7280;
  margin: 15px 0;
  font-size: 14px;
}

模态框按钮 {
  padding: 14px 30px;
  background: linear-gradient(135deg, #1e40af 0%, #3b82f6 100%);
  color: white;
  border: none;
  border-radius: 12px;
  font-weight: 600;
  font-size: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  margin-top: 25px;
}

模态框按钮:hover {
  background: linear-gradient(135deg, #1d4ed8 0%, #2563eb 100%);
  transform: translateY(-2px);
}

关闭按钮 {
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

关闭按钮 span {
  position: absolute;
  top: 13px;
  left: 8px;
  width: 14px;
  height: 2px;
  background: #6b7280;
  transform: rotate(45deg);
}

关闭按钮 span::after {
  content: '';
  position: absolute;
  top: -12px;
  left: 0;
  width: 14px;
  height: 2px;
  background: #6b7280;
  transform: rotate(-90deg);
}

/* 响应式设计 */
@media (max-width: 768px) {
  模态框内容 {
    padding: 20px;
  }

  二维码容器 {
    width: 150px;
    height: 150px;
  }

  二维码 {
    width: 100px;
    height: 100px;
  }
}
</style>