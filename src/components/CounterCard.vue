<script setup>
import { computed, ref } from 'vue'

const count = ref(0)

const countLabel = computed(() => {
  if (count.value === 0) {
    return '还没有点击'
  }

  return `已经点击 ${count.value} 次`
})

function increase() {
  count.value += 1
}

function reset() {
  count.value = 0
}
</script>

<template>
  <article class="panel">
    <h2>响应式计数器</h2>
    <p>
      `ref` 创建响应式数据。点击按钮改变 `count` 后，模板会自动刷新。
    </p>

    <div class="counter-value">{{ count }}</div>
    <p class="status">{{ countLabel }}</p>

    <div class="button-row">
      <button type="button" class="primary-button" @click="increase">
        加 1
      </button>
      <button type="button" class="ghost-button" @click="reset">
        重置
      </button>
    </div>
  </article>
</template>
