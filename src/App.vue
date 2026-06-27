<script setup>
import CounterCard from './components/CounterCard.vue'
import TodoList from './components/TodoList.vue'
</script>

<template>
  <main class="app-shell">
    <section class="intro">
      <p class="eyebrow">Vue 3 入门项目</p>
      <h1>从一个小页面理解 Vue 的基本用法</h1>
      <p>
        这个示例包含组件拆分、响应式数据、事件处理、条件渲染和列表渲染。
        你可以直接修改代码，观察页面如何自动更新。
      </p>
    </section>

    <section class="demo-grid" aria-label="Vue 示例">
      <CounterCard />
      <TodoList />
    </section>
  </main>
</template>
