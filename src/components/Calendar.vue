<template>
  <div class="bg-white rounded-2xl shadow-2xl p-6 max-w-md w-full">
    <div class="flex items-center justify-between mb-6">
      <button
        @click="previousMonth"
        class="p-2 hover:bg-primary/10 rounded-lg transition-colors"
      >
        <svg class="w-6 h-6 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
        </svg>
      </button>

      <div class="text-xl font-semibold text-primary">
        {{ currentMonthName }} {{ currentYear }}
      </div>

      <button
        @click="nextMonth"
        class="p-2 hover:bg-primary/10 rounded-lg transition-colors"
      >
        <svg class="w-6 h-6 text-primary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
        </svg>
      </button>
    </div>

    <div class="grid grid-cols-7 gap-2 mb-2">
      <div
        v-for="day in weekDays"
        :key="day"
        class="text-center text-sm font-semibold text-primary py-2"
      >
        {{ day }}
      </div>
    </div>

    <div class="grid grid-cols-7 gap-2">
      <div
        v-for="(day, index) in calendarDays"
        :key="index"
        class="aspect-square"
      >
        <button
          v-if="day"
          @click="selectDate(day)"
          :class="[
            'w-full h-full rounded-lg transition-all',
            'hover:bg-primary/10 hover:scale-105',
            'flex items-center justify-center font-medium',
            isSelected(day)
              ? 'bg-primary border-2 border-primary hover:bg-primary/90'
              : isToday(day) && !selectedDate
                ? 'border-2 border-primary text-primary'
                : 'text-primary'
          ]"
        >
          {{ day.getDate() }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'

const props = defineProps({
  modelValue: {
    type: String,
    default: null
  },
  locale: {
    type: String,
    default: 'ru'
  }
})

const emit = defineEmits(['update:modelValue', 'date-select'])

const locales = {
  en: {
    months: ['January', 'February', 'March', 'April', 'May', 'June',
             'July', 'August', 'September', 'October', 'November', 'December'],
    weekDays: ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat']
  },
  ru: {
    months: ['Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь',
             'Июль', 'Август', 'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь'],
    weekDays: ['Вс', 'Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб']
  }
}

const currentDate = ref(new Date())
const selectedDate = ref(null)

const currentYear = computed(() => currentDate.value.getFullYear())
const currentMonth = computed(() => currentDate.value.getMonth())
const currentMonthName = computed(() => locales[props.locale].months[currentMonth.value])
const weekDays = computed(() => locales[props.locale].weekDays)

const calendarDays = computed(() => {
  const year = currentYear.value
  const month = currentMonth.value

  const firstDay = new Date(year, month, 1)
  const firstDayWeek = firstDay.getDay()

  const lastDay = new Date(year, month + 1, 0)
  const lastDate = lastDay.getDate()

  const days = []

  for (let i = 0; i < firstDayWeek; i++) {
    days.push(null)
  }

  for (let i = 1; i <= lastDate; i++) {
    days.push(new Date(year, month, i))
  }

  return days
})

const previousMonth = () => {
  currentDate.value = new Date(currentYear.value, currentMonth.value - 1, 1)
}

const nextMonth = () => {
  currentDate.value = new Date(currentYear.value, currentMonth.value + 1, 1)
}

const selectDate = (day) => {
  selectedDate.value = day

  const year = day.getFullYear()
  const month = String(day.getMonth() + 1).padStart(2, '0')
  const date = String(day.getDate()).padStart(2, '0')
  const formattedDate = `${year}-${month}-${date}`

  if ((day.getDate() === 4 && (day.getMonth() + 1) === 2) ||
      (day.getDate() === 2 && (day.getMonth() + 1) === 4)) {
    alert("The answer to life, the universe and everything is… 42.");
  }

  emit('update:modelValue', formattedDate)
  emit('date-select', formattedDate)
}

const isToday = (day) => {
  if (!day) return false
  const today = new Date()
  return day.getDate() === today.getDate() &&
         day.getMonth() === today.getMonth() &&
         day.getFullYear() === today.getFullYear()
}

const isSelected = (day) => {
  if (!day || !selectedDate.value) return false
  return day.getDate() === selectedDate.value.getDate() &&
         day.getMonth() === selectedDate.value.getMonth() &&
         day.getFullYear() === selectedDate.value.getFullYear()
}

const parseDate = (dateString) => {
  if (!dateString) {
    const today = new Date()
    selectedDate.value = today
    currentDate.value = new Date(today.getFullYear(), today.getMonth(), 1)
    return
  }

  const [year, month, day] = dateString.split('-').map(Number)
  const date = new Date(year, month - 1, day)

  selectedDate.value = date
  currentDate.value = new Date(year, month - 1, 1)
}

watch(() => props.modelValue, (newValue) => {
  if (newValue) parseDate(newValue)
})

onMounted(() => {
  parseDate(props.modelValue)
})
</script>
