<template>
  <div class="snake-game">
    <h1>贪吃蛇游戏</h1>
    <div class="game-info">
      <span>分数: {{ score }}</span>
      <span>最高分: {{ highScore }}</span>
    </div>
    <canvas 
      ref="gameCanvas" 
      :width="canvasWidth" 
      :height="canvasHeight"
      @keydown="handleKeyDown"
      tabindex="0"
    ></canvas>
    <div class="controls">
      <button @click="startGame" v-if="!isPlaying && !isGameOver">开始游戏</button>
      <button @click="pauseGame" v-if="isPlaying">暂停</button>
      <button @click="resumeGame" v-if="isPaused">继续</button>
      <button @click="resetGame" v-if="isGameOver">重新开始</button>
    </div>
    <div class="game-over" v-if="isGameOver">
      <h2>游戏结束!</h2>
      <p>最终分数: {{ score }}</p>
    </div>
    <div class="instructions">
      <p>使用方向键或 WASD 控制蛇的移动</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'

// 游戏配置
const gridSize = 20
const canvasWidth = 400
const canvasHeight = 400
const initialSpeed = 150

// 响应式状态
const score = ref(0)
const highScore = ref(0)
const isPlaying = ref(false)
const isPaused = ref(false)
const isGameOver = ref(false)
const gameCanvas = ref(null)

// 游戏状态
let snake = []
let food = {}
let direction = 'right'
let nextDirection = 'right'
let gameLoop = null
let currentSpeed = initialSpeed

// 初始化游戏
const initGame = () => {
  snake = [
    { x: 5 * gridSize, y: 10 * gridSize },
    { x: 4 * gridSize, y: 10 * gridSize },
    { x: 3 * gridSize, y: 10 * gridSize }
  ]
  direction = 'right'
  nextDirection = 'right'
  score.value = 0
  currentSpeed = initialSpeed
  generateFood()
}

// 生成食物
const generateFood = () => {
  let newFood
  do {
    newFood = {
      x: Math.floor(Math.random() * (canvasWidth / gridSize)) * gridSize,
      y: Math.floor(Math.random() * (canvasHeight / gridSize)) * gridSize
    }
  } while (snake.some(segment => segment.x === newFood.x && segment.y === newFood.y))
  food = newFood
}

// 绘制游戏
const draw = () => {
  const canvas = gameCanvas.value
  if (!canvas) return
  
  const ctx = canvas.getContext('2d')
  
  // 清空画布
  ctx.fillStyle = '#1a1a2e'
  ctx.fillRect(0, 0, canvasWidth, canvasHeight)
  
  // 绘制网格
  ctx.strokeStyle = '#16213e'
  for (let i = 0; i <= canvasWidth; i += gridSize) {
    ctx.beginPath()
    ctx.moveTo(i, 0)
    ctx.lineTo(i, canvasHeight)
    ctx.stroke()
  }
  for (let i = 0; i <= canvasHeight; i += gridSize) {
    ctx.beginPath()
    ctx.moveTo(0, i)
    ctx.lineTo(canvasWidth, i)
    ctx.stroke()
  }
  
  // 绘制蛇
  snake.forEach((segment, index) => {
    if (index === 0) {
      // 蛇头
      ctx.fillStyle = '#00ff88'
    } else {
      // 蛇身 - 渐变效果
      const gradient = 1 - (index / snake.length) * 0.5
      ctx.fillStyle = `rgba(0, 255, 136, ${gradient})`
    }
    
    ctx.fillRect(
      segment.x + 1,
      segment.y + 1,
      gridSize - 2,
      gridSize - 2
    )
    
    // 蛇眼
    if (index === 0) {
      ctx.fillStyle = '#000'
      const eyeSize = 3
      const eyeOffset = 5
      
      if (direction === 'right' || direction === 'left') {
        ctx.fillRect(segment.x + eyeOffset, segment.y + 5, eyeSize, eyeSize)
        ctx.fillRect(segment.x + eyeOffset, segment.y + gridSize - 8, eyeSize, eyeSize)
      } else {
        ctx.fillRect(segment.x + 5, segment.y + eyeOffset, eyeSize, eyeSize)
        ctx.fillRect(segment.x + gridSize - 8, segment.y + eyeOffset, eyeSize, eyeSize)
      }
    }
  })
  
  // 绘制食物
  ctx.fillStyle = '#ff6b6b'
  ctx.beginPath()
  ctx.arc(
    food.x + gridSize / 2,
    food.y + gridSize / 2,
    gridSize / 2 - 2,
    0,
    Math.PI * 2
  )
  ctx.fill()
  
  // 食物光晕效果
  ctx.shadowColor = '#ff6b6b'
  ctx.shadowBlur = 10
  ctx.fill()
  ctx.shadowBlur = 0
}

// 移动蛇
const moveSnake = () => {
  direction = nextDirection
  
  const head = { ...snake[0] }
  
  switch (direction) {
    case 'up':
      head.y -= gridSize
      break
    case 'down':
      head.y += gridSize
      break
    case 'left':
      head.x -= gridSize
      break
    case 'right':
      head.x += gridSize
      break
  }
  
  // 检查碰撞
  if (
    head.x < 0 ||
    head.x >= canvasWidth ||
    head.y < 0 ||
    head.y >= canvasHeight ||
    snake.some(segment => segment.x === head.x && segment.y === head.y)
  ) {
    gameOver()
    return
  }
  
  snake.unshift(head)
  
  // 检查是否吃到食物
  if (head.x === food.x && head.y === food.y) {
    score.value += 10
    if (score.value > highScore.value) {
      highScore.value = score.value
    }
    generateFood()
    // 加速
    if (currentSpeed > 50) {
      currentSpeed -= 2
      restartGameLoop()
    }
  } else {
    snake.pop()
  }
}

// 游戏循环
const restartGameLoop = () => {
  if (gameLoop) {
    clearInterval(gameLoop)
  }
  gameLoop = setInterval(() => {
    if (!isPaused.value) {
      moveSnake()
      draw()
    }
  }, currentSpeed)
}

// 开始游戏
const startGame = () => {
  initGame()
  isPlaying.value = true
  isGameOver.value = false
  isPaused.value = false
  restartGameLoop()
  draw()
  
  // 聚焦到 canvas 以接收键盘事件
  setTimeout(() => {
    gameCanvas.value?.focus()
  }, 100)
}

// 暂停游戏
const pauseGame = () => {
  isPaused.value = true
}

// 继续游戏
const resumeGame = () => {
  isPaused.value = false
}

// 重置游戏
const resetGame = () => {
  if (gameLoop) {
    clearInterval(gameLoop)
  }
  isPlaying.value = false
  isPaused.value = false
  isGameOver.value = false
  initGame()
  draw()
}

// 游戏结束
const gameOver = () => {
  isGameOver.value = true
  isPlaying.value = false
  if (gameLoop) {
    clearInterval(gameLoop)
  }
}

// 键盘控制
const handleKeyDown = (e) => {
  if (!isPlaying.value || isPaused.value) return
  
  const key = e.key.toLowerCase()
  
  switch (key) {
    case 'arrowup':
    case 'w':
      if (direction !== 'down') {
        nextDirection = 'up'
      }
      e.preventDefault()
      break
    case 'arrowdown':
    case 's':
      if (direction !== 'up') {
        nextDirection = 'down'
      }
      e.preventDefault()
      break
    case 'arrowleft':
    case 'a':
      if (direction !== 'right') {
        nextDirection = 'left'
      }
      e.preventDefault()
      break
    case 'arrowright':
    case 'd':
      if (direction !== 'left') {
        nextDirection = 'right'
      }
      e.preventDefault()
      break
    case ' ':
      // 空格键暂停/继续
      if (isPaused.value) {
        resumeGame()
      } else {
        pauseGame()
      }
      e.preventDefault()
      break
  }
}

// 生命周期钩子
onMounted(() => {
  initGame()
  draw()
  
  // 从本地存储加载最高分
  const savedHighScore = localStorage.getItem('snakeHighScore')
  if (savedHighScore) {
    highScore.value = parseInt(savedHighScore)
  }
})

onUnmounted(() => {
  if (gameLoop) {
    clearInterval(gameLoop)
  }
})

// 监听最高分变化并保存
watch(highScore, (newScore) => {
  localStorage.setItem('snakeHighScore', newScore.toString())
})
</script>

<style scoped>
.snake-game {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  font-family: 'Arial', sans-serif;
  padding: 20px;
}

h1 {
  color: #fff;
  font-size: 2.5rem;
  margin-bottom: 20px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.game-info {
  display: flex;
  gap: 30px;
  margin-bottom: 20px;
  color: #fff;
  font-size: 1.2rem;
}

canvas {
  border: 3px solid #fff;
  border-radius: 10px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  outline: none;
}

.controls {
  margin-top: 20px;
  display: flex;
  gap: 10px;
}

button {
  padding: 12px 24px;
  font-size: 1rem;
  border: none;
  border-radius: 5px;
  background: linear-gradient(135deg, #00ff88, #00cc6a);
  color: #1a1a2e;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: bold;
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 255, 136, 0.4);
}

button:active {
  transform: translateY(0);
}

.game-over {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: rgba(0, 0, 0, 0.9);
  padding: 40px;
  border-radius: 10px;
  text-align: center;
  color: #fff;
  z-index: 10;
}

.game-over h2 {
  color: #ff6b6b;
  font-size: 2rem;
  margin-bottom: 10px;
}

.instructions {
  margin-top: 20px;
  color: #fff;
  text-align: center;
  opacity: 0.8;
}
</style>
