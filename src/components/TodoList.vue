<script setup>
import { computed, ref } from 'vue'

const newTodo = ref('')
const todos = ref([
  { id: 1, text: '阅读 src/main.js', done: true },
  { id: 2, text: '修改 App.vue 的标题', done: false },
  { id: 3, text: '给待办列表添加一条任务', done: false }
])

const unfinishedCount = computed(() => {
  return todos.value.filter((todo) => !todo.done).length
})

function addTodo() {
  const text = newTodo.value.trim()

  if (!text) {
    return
  }

  todos.value.push({
    id: Date.now(),
    text,
    done: false
  })

  newTodo.value = ''
}

function removeTodo(id) {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}
</script>

<template>
  <article class="panel">
    <h2>待办列表</h2>
    <p>
      这里演示 `v-model`、`v-for`、`v-if`，以及父模板中常见的事件写法。
    </p>

    <form class="todo-form" @submit.prevent="addTodo">
      <input
        v-model="newTodo"
        type="text"
        placeholder="输入一个学习任务"
        aria-label="输入一个学习任务"
      />
      <button type="submit" class="primary-button">添加</button>
    </form>

    <p v-if="unfinishedCount > 0" class="status">
      还有 {{ unfinishedCount }} 项没有完成
    </p>
    <p v-else class="status success">太棒了，任务都完成了</p>

    <ul class="todo-list">
      <li v-for="todo in todos" :key="todo.id">
        <label>
          <input v-model="todo.done" type="checkbox" />
          <span :class="{ finished: todo.done }">{{ todo.text }}</span>
        </label>
        <button type="button" class="icon-button" @click="removeTodo(todo.id)">
          删除
        </button>
      </li>
    </ul>
  </article>
</template>
