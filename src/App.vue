<template>
  <div class="app">
    <div class="card">
      <h2 class="title">Task Manager</h2>

      <form class="task-form" @submit.prevent="addTask">
        <input v-model="newTask" type="text" placeholder="Add a new task..." class="task-input" />
        <button type="submit" class="add-btn">Add</button>
      </form>

      <ul class="task-list">
        <li v-for="(task, index) in tasks" :key="index" class="task-item">
          <label class="task-check">
            <input type="checkbox" v-model="task.done" />
            <span :class="{ done: task.done }">{{ task.text }}</span>
          </label>

          <button class="delete-btn" @click="deleteTask(index)">✕</button>
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      newTask: '',
      tasks: [],
    }
  },
  methods: {
    addTask() {
      if (!this.newTask.trim()) return
      this.tasks.push({ text: this.newTask, done: false })
      this.newTask = ''
    },
    deleteTask(index) {
      this.tasks.splice(index, 1)
    },
  },
}
</script>
