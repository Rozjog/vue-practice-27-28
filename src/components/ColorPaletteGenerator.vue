<template>
  <div class="page">
    <div class="header">
      <h1>🎨 Генератор цветовых палитр</h1>

      <div class="color-picker-row">
        <label>Базовый цвет:</label>
        <input
          type="color"
          v-model="baseColor"
          class="color-picker"
          @change="generateFromBaseColor"
        />
        <span class="color-hex">{{ baseColor }}</span>
        <button @click="generateRandomPalette" class="random-color-btn">🎲 Случайный</button>
      </div>
    </div>

    <div class="control-group">
      <label>Тип палитры:</label>
      <div class="palette-type-buttons">
        <button
          @click="((paletteType = 'analogous'), generateFromBaseColor())"
          :class="{ active: paletteType === 'analogous' }"
          class="type-btn"
        >
          Аналогичная
        </button>
        <button
          @click="((paletteType = 'monochromatic'), generateFromBaseColor())"
          :class="{ active: paletteType === 'monochromatic' }"
          class="type-btn"
        >
          Монохромная
        </button>
        <button
          @click="((paletteType = 'triadic'), generateFromBaseColor())"
          :class="{ active: paletteType === 'triadic' }"
          class="type-btn"
        >
          Триада
        </button>
        <button
          @click="((paletteType = 'complementary'), generateFromBaseColor())"
          :class="{ active: paletteType === 'complementary' }"
          class="type-btn"
        >
          Комплементарная
        </button>
      </div>
    </div>

    <div class="control-group">
      <label>Количество цветов:</label>
      <select v-model="colorCount" class="select-input" @change="generateFromBaseColor">
        <option value="3">3</option>
        <option value="5">5</option>
        <option value="7">7</option>
      </select>
      <label>Формат:</label>
      <div class="format-switch">
        <button
          @click="colorFormat = 'hex'"
          :class="{ active: colorFormat === 'hex' }"
          class="format-btn"
        >
          HEX
        </button>
        <button
          @click="colorFormat = 'rgb'"
          :class="{ active: colorFormat === 'rgb' }"
          class="format-btn"
        >
          RGB
        </button>
      </div>
    </div>

    <div class="control-group">
      <label>Настроение палитры:</label>
      <div class="mood-buttons">
        <button
          @click="setMood('calm')"
          :class="{ active: currentMood === 'calm' }"
          class="mood-btn calm"
          title="Спокойные, мягкие, пастельные цвета"
        >
          🌿 Спокойные
        </button>
        <button
          @click="setMood('energetic')"
          :class="{ active: currentMood === 'energetic' }"
          class="mood-btn energetic"
          title="Яркие, контрастные, насыщенные цвета"
        >
          ⚡ Энергичные
        </button>
        <button
          @click="setMood('professional')"
          :class="{ active: currentMood === 'professional' }"
          class="mood-btn professional"
          title="Сдержанные, деловые, нейтральные цвета"
        >
          💼 Профессиональные
        </button>
      </div>
    </div>

    <div class="palette-generator">
      <div v-if="palette.length > 0" class="palette-display">
        <div
          v-for="(color, index) in palette"
          :key="index"
          class="color-card"
          :style="{ backgroundColor: color.hex }"
        >
          <div class="color-info">
            <span class="color-value">
              {{ getColorValue(color) }}
            </span>
            <button
              @click.stop="toggleLockColor(index)"
              class="lock-button"
              :class="{ locked: color.locked }"
            >
              {{ color.locked ? '🔐' : '🔓' }}
            </button>
          </div>

          <div class="click-to-copy" @click="copyToClipboard(color)">
            <div v-if="color.copied" class="copied-notice">✅ Скопировано!</div>
            <div v-else class="copy-hint">📋 Кликните, чтобы скопировать</div>
          </div>
        </div>
      </div>

      <div v-else>
        <p>Нажмите кнопку, чтобы сгенерировать палитру</p>
      </div>
    </div>

    <div class="preview-section" :class="{ dark: darkMode }">
      <button class="theme-button" @click="toggleDarkMode">
        {{ darkMode ? 'Светлый фон' : 'Темный фон' }}
      </button>
      <div class="mockup">
        <div class="mockup-header" :style="{ backgroundColor: palette[0]?.hex || '#667eea' }">
          <h4 :style="{ color: palette[1]?.hex || '#ffffff' }">Заголовок</h4>
        </div>

        <div class="mockup-body" :style="{ backgroundColor: palette[2]?.hex || '#ffffff' }">
          <button
            class="mockup-button"
            :style="{
              backgroundColor: palette[3]?.hex || '#764ba2',
              color: palette[4]?.hex || '#ffffff',
            }"
          >
            Кнопка
          </button>

          <div
            class="mockup-card"
            :style="{
              backgroundColor: palette[5]?.hex || '#f5f5f5',
            }"
          >
            <p :style="{ color: palette[6]?.hex || '#dddddd' }">Текст на карточке</p>
          </div>
        </div>
      </div>
    </div>
    <ColorCollections
      :current-palette="palette"
      :palette-type="paletteType"
      :current-mood="currentMood"
      @collection-loaded="handleCollectionLoaded"
      @color-copied="handleColorCopied"
      @tag-filtered="handleTagFiltered"
    />
    <PaletteExporter
      :palette="palette"
      :palette-name="paletteName"
      @export-generated="handleExportGenerated"
      @share-link-created="handleShareLinkCreated"
    />

    <ContrastChecker :palette="palette" />
    <ColorWheel
      :palette="palette"
      :base-color="baseColor"
      @color-selected="handleColorSelected"
      @copy-color="copyToClipboard"
    />
  </div>
</template>

<script>
import { ref, onMounted } from 'vue'
import ContrastChecker from './ContrastChecker.vue'
import ColorWheel from './ColorWheel.vue'
import ColorCollections from './ColorCollections.vue'
import PaletteExporter from './PaletteExporter.vue'

export default {
  name: 'ColorPaletteGenerator',
  components: {
    ContrastChecker,
    ColorWheel,
    ColorCollections,
    PaletteExporter,
  },

  setup() {
    const palette = ref([])
    const colorCount = ref(5)
    const colorFormat = ref('hex')
    const darkMode = ref(false)
    const baseColor = ref('#667eea')
    const paletteType = ref('analogous')
    const currentMood = ref(null)

    const handleColorSelected = (color) => {
      console.log('Выбран цвет из круга:', color.hex)
    }

    const generateCalmPalette = () => {
      const newPalette = []

      for (let i = 0; i < colorCount.value; i++) {
        const existingColor = palette.value[i]

        if (existingColor && existingColor.locked) {
          newPalette.push({ ...existingColor })
        } else {
          let hex = generateRandomColor().replace('#', '')

          let r = parseInt(hex.substring(0, 2), 16)
          let g = parseInt(hex.substring(2, 4), 16)
          let b = parseInt(hex.substring(4, 6), 16)

          r = Math.min(255, r + 80)
          g = Math.min(255, g + 80)
          b = Math.min(255, b + 80)

          const toHex = (x) => {
            const hex = x.toString(16)
            return hex.length === 1 ? '0' + hex : hex
          }

          hex = `#${toHex(r)}${toHex(g)}${toHex(b)}`.toUpperCase()

          newPalette.push({
            hex,
            rgb: hexToRgb(hex),
            locked: false,
            copied: false,
          })
        }
      }

      palette.value = newPalette
      saveToLocalStorage()
    }

    const generateEnergeticPalette = () => {
      const newPalette = []

      const brightColors = [
        '#FF0000',
        '#00FF00',
        '#0000FF',
        '#FFFF00',
        '#FF00FF',
        '#00FFFF',
        '#FF9900',
        '#9900FF',
      ]

      for (let i = 0; i < colorCount.value; i++) {
        const existingColor = palette.value[i]

        if (existingColor && existingColor.locked) {
          newPalette.push({ ...existingColor })
        } else {
          const colorIndex = i % brightColors.length
          let hex = brightColors[colorIndex]

          if (i > brightColors.length) {
            hex = adjustBrightness(hex, (i % 3) * 10)
          }

          newPalette.push({
            hex,
            rgb: hexToRgb(hex),
            locked: false,
            copied: false,
          })
        }
      }

      palette.value = newPalette
      saveToLocalStorage()
    }

    const generateProfessionalPalette = () => {
      const newPalette = []

      const professionalColors = [
        '#003366',
        '#336699',
        '#6699CC',
        '#999999',
        '#666666',
        '#CCCCCC',
        '#003333',
        '#663300',
      ]

      for (let i = 0; i < colorCount.value; i++) {
        const existingColor = palette.value[i]

        if (existingColor && existingColor.locked) {
          newPalette.push({ ...existingColor })
        } else {
          const colorIndex = i % professionalColors.length
          let hex = professionalColors[colorIndex]

          if (i > professionalColors.length) {
            hex = adjustBrightness(hex, (i % 3) * -5)
          }

          newPalette.push({
            hex,
            rgb: hexToRgb(hex),
            locked: false,
            copied: false,
          })
        }
      }

      palette.value = newPalette
      saveToLocalStorage()
    }

    const setMood = (mood) => {
      currentMood.value = mood

      switch (mood) {
        case 'calm':
          generateCalmPalette()
          break
        case 'energetic':
          generateEnergeticPalette()
          break
        case 'professional':
          generateProfessionalPalette()
          break
      }
    }

    const hexToRgb = (hex) => {
      hex = hex.replace('#', '')
      const r = parseInt(hex.substring(0, 2), 16)
      const g = parseInt(hex.substring(2, 4), 16)
      const b = parseInt(hex.substring(4, 6), 16)
      return `rgb(${r}, ${g}, ${b})`
    }

    const generateRandomColor = () => {
      const letters = '0123456789ABCDEF'
      let color = '#'
      for (let i = 0; i < 6; i++) {
        color += letters[Math.floor(Math.random() * 16)]
      }
      return color
    }

    const adjustBrightness = (hex, percent) => {
      hex = hex.replace('#', '')

      let r = parseInt(hex.substring(0, 2), 16)
      let g = parseInt(hex.substring(2, 4), 16)
      let b = parseInt(hex.substring(4, 6), 16)

      const factor = 1 + percent / 100
      r = Math.min(255, Math.max(0, Math.round(r * factor)))
      g = Math.min(255, Math.max(0, Math.round(g * factor)))
      b = Math.min(255, Math.max(0, Math.round(b * factor)))

      const toHex = (x) => {
        const hex = x.toString(16)
        return hex.length === 1 ? '0' + hex : hex
      }

      return `#${toHex(r)}${toHex(g)}${toHex(b)}`.toUpperCase()
    }

    const shiftColor = (hex, redShift, greenShift, blueShift) => {
      hex = hex.replace('#', '')

      let r = parseInt(hex.substring(0, 2), 16)
      let g = parseInt(hex.substring(2, 4), 16)
      let b = parseInt(hex.substring(4, 6), 16)

      r = Math.min(255, Math.max(0, r + redShift))
      g = Math.min(255, Math.max(0, g + greenShift))
      b = Math.min(255, Math.max(0, b + blueShift))

      const toHex = (x) => {
        const hex = x.toString(16)
        return hex.length === 1 ? '0' + hex : hex
      }

      return `#${toHex(r)}${toHex(g)}${toHex(b)}`.toUpperCase()
    }

    const generateFromBaseColor = () => {
      currentMood.value = null
      if (!baseColor.value) return

      const newPalette = []

      for (let i = 0; i < colorCount.value; i++) {
        const existingColor = palette.value[i]

        if (existingColor && existingColor.locked) {
          newPalette.push({ ...existingColor })
        } else {
          let newColor

          switch (paletteType.value) {
            case 'analogous':
              newColor = shiftColor(baseColor.value, i * 10, -i * 5, i * 15)
              break

            case 'monochromatic':
              const brightness = -30 + i * 20
              newColor = adjustBrightness(baseColor.value, brightness)
              break

            case 'triadic':
              if (i % 3 === 0) newColor = baseColor.value
              else if (i % 3 === 1) newColor = shiftColor(baseColor.value, 80, -30, -30)
              else newColor = shiftColor(baseColor.value, -30, 80, -30)
              break

            case 'complementary':
              if (i === 0) {
                newColor = baseColor.value
              } else if (i === 1) {
                const hex = baseColor.value.replace('#', '')
                const r = 255 - parseInt(hex.substring(0, 2), 16)
                const g = 255 - parseInt(hex.substring(2, 4), 16)
                const b = 255 - parseInt(hex.substring(4, 6), 16)
                const toHex = (x) => {
                  const hex = x.toString(16)
                  return hex.length === 1 ? '0' + hex : hex
                }
                newColor = `#${toHex(r)}${toHex(g)}${toHex(b)}`.toUpperCase()
              } else {
                const useBaseColor = i % 2 === 0
                const baseHex = baseColor.value.replace('#', '')

                let r, g, b
                if (useBaseColor) {
                  r = parseInt(baseHex.substring(0, 2), 16)
                  g = parseInt(baseHex.substring(2, 4), 16)
                  b = parseInt(baseHex.substring(4, 6), 16)
                } else {
                  r = 255 - parseInt(baseHex.substring(0, 2), 16)
                  g = 255 - parseInt(baseHex.substring(2, 4), 16)
                  b = 255 - parseInt(baseHex.substring(4, 6), 16)
                }

                const brightnessFactor = 0.7 + Math.floor(i / 2) * 0.15
                r = Math.min(255, Math.max(0, Math.round(r * brightnessFactor)))
                g = Math.min(255, Math.max(0, Math.round(g * brightnessFactor)))
                b = Math.min(255, Math.max(0, Math.round(b * brightnessFactor)))

                const toHex = (x) => {
                  const hex = x.toString(16)
                  return hex.length === 1 ? '0' + hex : hex
                }
                newColor = `#${toHex(r)}${toHex(g)}${toHex(b)}`.toUpperCase()
              }
              break

            default:
              newColor = generateRandomColor()
          }

          newPalette.push({
            hex: newColor,
            rgb: hexToRgb(newColor),
            locked: false,
            copied: false,
          })
        }
      }

      palette.value = newPalette
      saveToLocalStorage()
    }

    const generateRandomPalette = () => {
      currentMood.value = null
      const randomHex = generateRandomColor()
      baseColor.value = randomHex
      generateFromBaseColor()
    }

    const getColorValue = (color) => {
      if (colorFormat.value === 'hex') {
        return color.hex
      } else {
        return color.rgb || hexToRgb(color.hex)
      }
    }

    const copyToClipboard = (color) => {
      const textToCopy = getColorValue(color)

      navigator.clipboard
        .writeText(textToCopy)
        .then(() => {
          color.copied = true
          setTimeout(() => {
            color.copied = false
          }, 2000)
        })
        .catch((err) => {
          console.error('Ошибка копирования: ', err)

          const textArea = document.createElement('textarea')
          textArea.value = textToCopy
          document.body.appendChild(textArea)
          textArea.select()
          document.execCommand('copy')
          document.body.removeChild(textArea)

          color.copied = true
          setTimeout(() => {
            color.copied = false
          }, 2000)
        })
    }

    const toggleLockColor = (index) => {
      palette.value[index].locked = !palette.value[index].locked
      saveToLocalStorage()
    }

    const saveToLocalStorage = () => {
      const dataToSave = {
        palette: palette.value,
        colorCount: colorCount.value,
        colorFormat: colorFormat.value,
        baseColor: baseColor.value,
        paletteType: paletteType.value,
        currentMood: currentMood.value,
      }
      localStorage.setItem('colorPalette', JSON.stringify(dataToSave))
    }

    const loadFromLocalStorage = () => {
      const savedData = localStorage.getItem('colorPalette')
      if (savedData) {
        try {
          const parsedData = JSON.parse(savedData)
          palette.value = parsedData.palette || []
          colorCount.value = parsedData.colorCount || 5
          colorFormat.value = parsedData.colorFormat || 'hex'
          baseColor.value = parsedData.baseColor || '#667eea'
          paletteType.value = parsedData.paletteType || 'analogous'
          currentMood.value = parsedData.currentMood || null
        } catch (error) {
          console.error('Ошибка загрузки:', error)
          generateRandomPalette()
        }
      } else {
        generateRandomPalette()
      }
    }

    const toggleDarkMode = () => {
      darkMode.value = !darkMode.value
    }

    onMounted(() => {
      loadFromLocalStorage()
    })

    return {
      palette,
      colorCount,
      colorFormat,
      darkMode,
      baseColor,
      paletteType,
      currentMood,
      generateRandomPalette,
      generateFromBaseColor,
      copyToClipboard,
      toggleLockColor,
      toggleDarkMode,
      getColorValue,
      setMood,
      handleColorSelected,
    }
  },
}
</script>

<style>
.page {
  display: flex;
  justify-content: center;
  flex-direction: column;
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.header {
  text-align: center;
  margin-bottom: 30px;
}

.header h1 {
  margin-bottom: 20px;
  color: #333;
}

.color-picker-row {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 15px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.color-picker {
  width: 50px;
  height: 50px;
  border: 2px solid #ddd;
  border-radius: 8px;
  cursor: pointer;
  padding: 0;
}

.color-picker::-webkit-color-swatch-wrapper {
  padding: 0;
}

.color-picker::-webkit-color-swatch {
  border: none;
  border-radius: 6px;
}

.color-hex {
  font-family: 'Courier New', monospace;
  font-weight: bold;
  background: #f0f0f0;
  padding: 8px 12px;
  border-radius: 4px;
  min-width: 90px;
  text-align: center;
}

.random-color-btn {
  padding: 10px 20px;
  background-color: #667eea;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.random-color-btn:hover {
  background-color: #764ba2;
}

.control-group {
  background: white;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 20px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.palette-type-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 10px;
}

.type-btn {
  padding: 10px 20px;
  background-color: #f0f0f0;
  color: #333;
  border: 2px solid #ddd;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s ease;
  flex: 1;
  min-width: 120px;
}

.type-btn:hover {
  background-color: #e0e0e0;
  border-color: #667eea;
}

.type-btn.active {
  background-color: #667eea;
  color: white;
  border-color: #667eea;
  font-weight: bold;
}

.palette-generator {
  padding: 20px;
  text-align: center;
}

.palette-display {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-top: 20px;
  flex-wrap: wrap;
}

.color-card {
  width: 180px;
  height: 200px;
  border-radius: 10px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 15px;
  position: relative;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.15);
  cursor: default;
  transition: transform 0.3s ease;
}

.color-card:hover {
  transform: translateY(-5px);
}

.color-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: rgba(255, 255, 255, 0.85);
  padding: 8px 10px;
  border-radius: 5px;
}

.color-value {
  font-family: 'Courier New', monospace;
  font-weight: bold;
  font-size: 0.85rem;
  color: #000;
}

.lock-button {
  background: none;
  border: none;
  font-size: 1.2rem;
  cursor: pointer;
  padding: 5px;
}

.lock-button.locked {
  color: #ffc107;
}

.click-to-copy {
  background-color: rgba(255, 255, 255, 0.85);
  padding: 8px;
  border-radius: 5px;
  cursor: pointer;
  text-align: center;
  font-size: 12px;
  transition: background-color 0.2s;
}

.click-to-copy:hover {
  background-color: rgba(255, 255, 255, 0.95);
}

.copy-hint {
  color: #666;
}

.copied-notice {
  color: #28a745;
  font-weight: bold;
}

.select-input {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 5px;
  background-color: white;
  margin: 0 15px 0 5px;
}

.format-switch {
  display: flex;
  gap: 10px;
  margin-left: 15px;
}

.format-btn {
  padding: 8px 16px;
  border: 2px solid #667eea;
  background-color: white;
  color: #667eea;
  border-radius: 5px;
  cursor: pointer;
  font-size: 14px;
}

.format-btn.active {
  background-color: #667eea;
  color: white;
  font-weight: bold;
}

.preview-section {
  margin: 30px 0;
  padding: 25px;
  background: #f8f9fa;
  border-radius: 10px;
}

.preview-section.dark {
  background-color: #333;
  color: white;
}

.mockup {
  border: 1px solid #ccc;
  border-radius: 8px;
  margin-top: 15px;
  overflow: hidden;
}

.mockup-header {
  padding: 25px;
  text-align: center;
}

.mockup-body {
  padding: 25px;
  display: flex;
  gap: 20px;
  background: white;
}

.mockup-button {
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  font-weight: bold;
  cursor: default;
  min-width: 100px;
}

.mockup-card {
  padding: 20px;
  border-radius: 6px;
  flex: 1;
}

button {
  cursor: pointer;
}

label {
  font-weight: 600;
  color: #333;
  margin-right: 10px;
}

.mood-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 10px;
}

.mood-btn {
  padding: 12px 20px;
  border: 2px solid #ddd;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  transition: all 0.3s ease;
  flex: 1;
  min-width: 140px;
}

.mood-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.mood-btn.active {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  border-width: 3px;
}

.mood-btn.calm {
  background-color: #e8f5e9;
  color: #2e7d32;
  border-color: #a5d6a7;
}

.mood-btn.calm.active {
  background-color: #c8e6c9;
  border-color: #4caf50;
}

.mood-btn.energetic {
  background-color: #fff3e0;
  color: #ef6c00;
  border-color: #ffcc80;
}

.mood-btn.energetic.active {
  background-color: #ffe0b2;
  border-color: #ff9800;
}

.mood-btn.professional {
  background-color: #e8eaf6;
  color: #283593;
  border-color: #9fa8da;
}

.mood-btn.professional.active {
  background-color: #c5cae9;
  border-color: #3f51b5;
}

.theme-button {
  border-radius: 5px;
  background-color: azure;
}
</style>
