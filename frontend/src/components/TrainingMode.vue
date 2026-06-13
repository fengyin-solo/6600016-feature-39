<template>
  <div class="grid grid-cols-2 gap-4">
    <!-- Quiz Panel -->
    <div class="bg-gray-900 rounded-xl p-4">
      <div class="flex justify-between items-center mb-3">
        <h3 class="text-amber-300 font-bold">听音/看码 猜字符</h3>
        <button v-if="store.quizChar" @click="store.openReferenceWithChar(store.quizChar)"
          class="bg-blue-600 text-white px-3 py-1 rounded text-sm hover:bg-blue-500 flex items-center gap-1">
          📖 查看速查
        </button>
      </div>
      <div v-if="!store.quizChar" class="text-center py-8">
        <button @click="store.generateQuiz()" class="bg-amber-500 text-black px-6 py-3 rounded-lg text-lg hover:bg-amber-400">
          开始训练
        </button>
      </div>
      <div v-else class="flex flex-col items-center gap-4">
        <div class="text-8xl font-bold text-amber-400">{{ store.quizChar }}</div>
        <button @click="store.playMorse(MORSE_TABLE[store.quizChar])" :disabled="store.isPlaying"
          class="bg-green-600 px-4 py-2 rounded hover:bg-green-500 disabled:opacity-50">
          {{ store.isPlaying ? '播放中...' : '🔊 播放音频' }}
        </button>
        <div class="text-2xl font-mono text-green-400">{{ MORSE_TABLE[store.quizChar] }}</div>
        <input v-model="store.userAnswer" @keyup.enter="store.checkAnswer()"
          class="bg-gray-800 rounded px-4 py-2 text-center text-xl w-48" placeholder="输入莫尔斯码" />
        <div class="flex gap-2">
          <button @click="store.checkAnswer()" class="bg-amber-500 text-black px-6 py-2 rounded hover:bg-amber-400">
            确认
          </button>
          <button @click="store.openReferenceWithChar(store.quizChar)"
            class="bg-gray-700 text-gray-200 px-4 py-2 rounded hover:bg-gray-600">
            📖 不会？查速记
          </button>
        </div>
      </div>
    </div>

    <!-- Score & History -->
    <div class="bg-gray-900 rounded-xl p-4 flex flex-col gap-3">
      <div class="flex justify-between items-center">
        <h3 class="text-amber-300 font-bold">训练统计</h3>
        <button @click="store.resetScore()" class="text-red-400 text-sm hover:underline">重置</button>
      </div>
      <div class="grid grid-cols-3 gap-2 text-center">
        <div class="bg-gray-800 rounded p-2">
          <div class="text-2xl font-bold text-green-400">{{ store.score.correct }}</div>
          <div class="text-xs text-gray-400">正确</div>
        </div>
        <div class="bg-gray-800 rounded p-2">
          <div class="text-2xl font-bold text-red-400">{{ store.score.total - store.score.correct }}</div>
          <div class="text-xs text-gray-400">错误</div>
        </div>
        <div class="bg-gray-800 rounded p-2">
          <div class="text-2xl font-bold text-amber-400">
            {{ store.score.total ? Math.round(store.score.correct / store.score.total * 100) : 0 }}%
          </div>
          <div class="text-xs text-gray-400">正确率</div>
        </div>
      </div>
      <div class="flex-1 overflow-y-auto max-h-64">
        <div v-for="h in store.history.slice(0, 20)" :key="h.id"
          class="flex justify-between bg-gray-800 rounded p-2 mb-1 text-sm cursor-pointer hover:bg-gray-700"
          :class="h.correct ? 'border-l-4 border-green-500' : 'border-l-4 border-red-500'"
          @click="store.openReferenceWithChar(h.input)">
          <span>{{ h.input }} → {{ h.output }}</span>
          <span>{{ h.correct ? '✓' : '✗' }}</span>
        </div>
      </div>
      <p class="text-xs text-gray-500 text-center">点击历史记录可快速查看对应速查</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useMorseStore } from '../store/morse'
import { MORSE_TABLE } from '../utils/morse-code'

const store = useMorseStore()
</script>
