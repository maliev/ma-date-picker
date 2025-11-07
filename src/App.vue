<template>
  <div class="container mx-auto py-8 px-4">
    <div class="max-w-4xl mx-auto">
      <div class="text-center mb-8">
        <h1 class="text-4xl font-bold" style="color:#283466; margin-bottom:0.5rem">
          Календарь "Рабочие руки"
        </h1>
      </div>

      <div class="bg-white bg-opacity-10 backdrop-blur-lg rounded-3xl p-8">
        <div class="grid md:grid-cols-2 gap-8">
          <div class="flex justify-center">
            <Calendar
              v-model="selectedDate"
              :locale="currentLocale"
              @date-select="onDateSelect"
            />
          </div>

          <div class="space-y-6">
            <div class="bg-white rounded-xl p-6 shadow-lg">
              <h3 class="text-lg font-semibold text-primary mb-4">
                Язык
              </h3>
              <div class="flex gap-3">
                <button
                  @click="currentLocale = 'ru'"
                  :class="[
                    'flex-1 py-3 px-4 rounded-lg font-medium transition-all border-2',
                    currentLocale === 'ru'
                      ? 'bg-primary/10 border-primary text-primary'
                      : 'bg-gray-100 border-transparent text-primary hover:bg-primary/10'
                  ]"
                >
                  RU
                </button>
                <button
                  @click="currentLocale = 'en'"
                  :class="[
                    'flex-1 py-3 px-4 rounded-lg font-medium transition-all border-2',
                    currentLocale === 'en'
                      ? 'bg-primary/10 border-primary text-primary'
                      : 'bg-gray-100 border-transparent text-primary hover:bg-primary/10'
                  ]"
                >
                  EN
                </button>
              </div>
            </div>

            <div class="bg-white rounded-xl p-6 shadow-lg">
              <h3 class="text-lg font-semibold text-primary mb-3">
                Выбранная дата
              </h3>
              <div class="bg-primary/10 rounded-lg p-4">
                <p class="text-2xl font-bold text-primary">
                  {{ selectedDate || 'Не выбрана' }}
                </p>
              </div>
            </div>

            <div class="bg-white rounded-xl p-6 shadow-lg">
              <h3 class="text-lg font-semibold text-primary mb-4">
                Задать дату
              </h3>
              <div class="space-y-3">
                <input
                  v-model="dateInput"
                  type="date"
                  class="w-full px-4 py-3 border-2 border-primary rounded-lg focus:border-primary focus:outline-none"
                />
                <button
                  @click="applyDate"
                  class="w-full bg-gray-200 hover:bg-primary/80 font-medium py-3 px-4 rounded-lg transition-colors"
                >
                  Применить
                </button>
                <button
                  @click="setToday"
                  class="w-full bg-gray-200 hover:bg-primary/10 text-primary font-medium py-3 px-4 rounded-lg transition-colors"
                >
                  Сегодня
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Calendar from './components/Calendar.vue'

const selectedDate = ref(null)
const currentLocale = ref('ru')
const dateInput = ref('')
const eventLog = ref([])

const onDateSelect = (date) => {
  eventLog.value.unshift({
    date,
    time: new Date().toLocaleTimeString()
  })
  
  if (eventLog.value.length > 5) {
    eventLog.value = eventLog.value.slice(0, 5)
  }
}

const applyDate = () => {
  if (dateInput.value) {
    selectedDate.value = dateInput.value
  }
}

const setToday = () => {
  const today = new Date()
  const formatted = `${today.getFullYear()}-${String(today.getMonth() + 1).padStart(2, '0')}-${String(today.getDate()).padStart(2, '0')}`
  selectedDate.value = formatted
  dateInput.value = formatted
}
</script>
