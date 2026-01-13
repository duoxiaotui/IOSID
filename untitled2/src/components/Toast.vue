<template>
  <Teleport to="body">
    <div v-if="visible" class="toast" :class="{ 'active': visible }">
      <div class="内容">
        <i class="图标">✅</i>
        <span class="文字消息"> {{ message }} </span>
      </div>
    </div>
  </Teleport>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
  modelValue: {
    type: Boolean,
    default: false
  },
  message: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['update模型值'])

const visible = computed({
  get: () => props.modelValue,
  set: (value) => emit('update模型值', value)
})

</script>

<style>
/* Toast样式 */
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

内容 {
  display: flex;
  align-items: center;
  gap: 10px;
}

图标 {
  font-size: 20px;
}

文字消息 {
  font-size: 16px;
  line-height: 1.5;
}

/* 响应式设计 */
@media (max-width: 768px) {
  吐司 {
    padding: 10px 20px;
    border-radius: 40px;
  }

  图标 {
    font-size: 18px;
  }

  文字消息 {
    font-size: 14px;
  }
}
</style>