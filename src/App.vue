<script setup>
import { ref, computed, onUnmounted } from 'vue'

// Timer modes
const modes = {
  pomodoro: 25 * 60,
  shortBreak: 5 * 60,
  longBreak: 15 * 60
}

const currentMode = ref('pomodoro')
const timeLeft = ref(modes.pomodoro)
const isRunning = ref(false)
const intervalId = ref(null)
const completedPomodoros = ref(0)

const minutes = computed(() => Math.floor(timeLeft.value / 60))
const seconds = computed(() => timeLeft.value % 60)

const formattedTime = computed(() => {
  const m = String(minutes.value).padStart(2, '0')
  const s = String(seconds.value).padStart(2, '0')
  return `${m}:${s}`
})

function setMode(mode) {
  if (isRunning.value) return
  currentMode.value = mode
  timeLeft.value = modes[mode]
}

function toggleTimer() {
  if (isRunning.value) {
    clearInterval(intervalId.value)
    isRunning.value = false
  } else {
    isRunning.value = true
    intervalId.value = setInterval(() => {
      if (timeLeft.value > 0) {
        timeLeft.value--
      } else {
        completeTimer()
      }
    }, 1000)
  }
}

function completeTimer() {
  clearInterval(intervalId.value)
  isRunning.value = false
  
  if (currentMode.value === 'pomodoro') {
    completedPomodoros.value++
    // Auto-switch to break
    if (completedPomodoros.value % 4 === 0) {
      setMode('longBreak')
    } else {
      setMode('shortBreak')
    }
  } else {
    setMode('pomodoro')
  }
  
  // Play notification sound
  playNotification()
}

function resetTimer() {
  clearInterval(intervalId.value)
  isRunning.value = false
  timeLeft.value = modes[currentMode.value]
}

function playNotification() {
  // Simple audio notification
  const audioContext = new (window.AudioContext || window.webkitAudioContext)()
  const oscillator = audioContext.createOscillator()
  const gainNode = audioContext.createGain()
  
  oscillator.connect(gainNode)
  gainNode.connect(audioContext.destination)
  
  oscillator.frequency.value = 800
  oscillator.type = 'sine'
  
  gainNode.gain.setValueAtTime(0.3, audioContext.currentTime)
  gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.5)
  
  oscillator.start(audioContext.currentTime)
  oscillator.stop(audioContext.currentTime + 0.5)
}

onUnmounted(() => {
  if (intervalId.value) {
    clearInterval(intervalId.value)
  }
})
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-red-400 via-red-500 to-red-600 flex items-center justify-center p-4">
    <div class="w-full max-w-md">
      <!-- Main Card -->
      <div class="bg-white/90 backdrop-blur rounded-3xl shadow-2xl p-8">
        <!-- Mode Selector -->
        <div class="flex gap-2 mb-8">
          <button
            @click="setMode('pomodoro')"
            :class="[
              'flex-1 py-2 px-4 rounded-lg font-semibold transition-all',
              currentMode === 'pomodoro'
                ? 'bg-red-500 text-white shadow-lg'
                : 'bg-gray-200 text-gray-700 hover:bg-gray-300'
            ]"
            :disabled="isRunning"
          >
            Pomodoro
          </button>
          <button
            @click="setMode('shortBreak')"
            :class="[
              'flex-1 py-2 px-4 rounded-lg font-semibold transition-all',
              currentMode === 'shortBreak'
                ? 'bg-red-500 text-white shadow-lg'
                : 'bg-gray-200 text-gray-700 hover:bg-gray-300'
            ]"
            :disabled="isRunning"
          >
            Short Break
          </button>
          <button
            @click="setMode('longBreak')"
            :class="[
              'flex-1 py-2 px-4 rounded-lg font-semibold transition-all',
              currentMode === 'longBreak'
                ? 'bg-red-500 text-white shadow-lg'
                : 'bg-gray-200 text-gray-700 hover:bg-gray-300'
            ]"
            :disabled="isRunning"
          >
            Long Break
          </button>
        </div>

        <!-- Timer Display -->
        <div class="text-center mb-8">
          <div class="text-8xl font-bold text-gray-800 mb-4 font-mono">
            {{ formattedTime }}
          </div>
          
          <!-- Progress Ring -->
          <div class="flex justify-center mb-6">
            <svg class="w-48 h-48 transform -rotate-90">
              <circle
                cx="96"
                cy="96"
                r="88"
                stroke="currentColor"
                stroke-width="8"
                fill="none"
                class="text-gray-200"
              />
              <circle
                cx="96"
                cy="96"
                r="88"
                stroke="currentColor"
                stroke-width="8"
                fill="none"
                class="text-red-500 transition-all duration-1000"
                :stroke-dasharray="552.92"
                :stroke-dashoffset="552.92 * (timeLeft / modes[currentMode])"
                stroke-linecap="round"
              />
            </svg>
          </div>
        </div>

        <!-- Controls -->
        <div class="flex gap-4 justify-center mb-6">
          <button
            @click="toggleTimer"
            class="px-12 py-4 bg-red-500 hover:bg-red-600 text-white font-bold text-xl rounded-full shadow-lg transition-all transform hover:scale-105 active:scale-95"
          >
            {{ isRunning ? 'PAUSE' : 'START' }}
          </button>
          <button
            @click="resetTimer"
            class="px-8 py-4 bg-gray-300 hover:bg-gray-400 text-gray-800 font-bold text-xl rounded-full shadow-lg transition-all transform hover:scale-105 active:scale-95"
          >
            RESET
          </button>
        </div>

        <!-- Stats -->
        <div class="text-center">
          <div class="inline-flex items-center gap-2 bg-red-100 px-6 py-3 rounded-full">
            <span class="text-2xl">🍅</span>
            <span class="text-lg font-semibold text-gray-700">
              {{ completedPomodoros }} completed
            </span>
          </div>
        </div>
      </div>

      <!-- Info -->
      <div class="text-center mt-6 text-white/80 text-sm">
        <p>Stay focused and productive with the Pomodoro Technique</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>
