<script>
export default {
  data() {
    return {
      newTask: '',
      tasks: [],
      showAll: true,
      showActive: false,
      showCompleted: false
    }
  },
  methods: {
    addTask() {
      if (this.newTask !== '') {
        this.tasks.push({
          id: Date.now(),
          text: this.newTask,
          completed: false
        })
        this.newTask = ''
      }
    },
    deleteTask(id) {
      this.tasks = this.tasks.filter(task => task.id !== id)
    },
    toggleTask(task) {
      task.completed = !task.completed
    },
    showAllTasks() {
      this.showAll = true
      this.showActive = false
      this.showCompleted = false
    },
    showActiveTasks() {
      this.showAll = false
      this.showActive = true
      this.showCompleted = false
    },
    showCompletedTasks() {
      this.showAll = false
      this.showActive = false
      this.showCompleted = true
    }
  },
  computed: {
    filteredTasks() {
      if (this.showActive) {
        return this.tasks.filter(task => !task.completed)
      } else if (this.showCompleted) {
        return this.tasks.filter(task => task.completed)
      } else {
        return this.tasks
      }
    },
    remainingTasks() {
      let count = 0
      for (let i = 0; i < this.tasks.length; i++) {
        if (!this.tasks[i].completed) {
          count = count + 1
        }
      }
      return count
    }
  }
}
</script>

<template>
  <div style="max-width: 500px; margin: 0 auto; padding: 20px;">
    <h1>Мой список дел</h1>
    
    <!-- Добавление задачи -->
    <div style="display: flex; gap: 10px; margin-bottom: 20px;">
      <input 
        v-model="newTask" 
        @keyup.enter="addTask"
        placeholder="Напиши задачу..."
        style="flex: 1; padding: 8px; font-size: 16px;"
      >
      <button @click="addTask" style="padding: 8px 16px; background: green; color: white; border: none;">
        Добавить
      </button>
    </div>

    <!-- Кнопки фильтров -->
    <div style="display: flex; gap: 10px; margin-bottom: 20px;">
      <button 
        @click="showAllTasks" 
        :style="{ background: showAll ? 'blue' : 'gray', color: 'white', padding: '5px 10px', border: 'none' }"
      >
        Все
      </button>
      <button 
        @click="showActiveTasks" 
        :style="{ background: showActive ? 'blue' : 'gray', color: 'white', padding: '5px 10px', border: 'none' }"
      >
        Активные
      </button>
      <button 
        @click="showCompletedTasks" 
        :style="{ background: showCompleted ? 'blue' : 'gray', color: 'white', padding: '5px 10px', border: 'none' }"
      >
        Выполненные
      </button>
    </div>

    <!-- Сообщение если нет задач -->
    <div v-if="tasks.length === 0" style="text-align: center; color: gray; padding: 40px;">
      Список дел пуст
    </div>

    <!-- Список задач -->
    <div v-else>
      <div 
        v-for="task in filteredTasks" 
        :key="task.id"
        style="display: flex; align-items: center; gap: 10px; padding: 10px; border-bottom: 1px solid #eee;"
      >
        <input 
          type="checkbox" 
          :checked="task.completed"
          @change="toggleTask(task)"
        >
        <span 
          :style="{ 
            flex: 1, 
            textDecoration: task.completed ? 'line-through' : 'none',
            color: task.completed ? 'gray' : 'black'
          }"
        >
          {{ task.text }}
        </span>
        <button @click="deleteTask(task.id)" style="background: none; border: none; cursor: pointer;">
          ❌
        </button>
      </div>
    </div>

    <!-- Подвал со счетчиком -->
    <div v-if="tasks.length > 0" style="margin-top: 20px; color: gray;">
      Осталось сделать: {{ remainingTasks }}
    </div>
  </div>
</template>