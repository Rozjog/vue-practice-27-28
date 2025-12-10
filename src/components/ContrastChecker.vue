<template>
  <div class="contrast-checker">
    <h3>🔍 Проверка контрастности (WCAG)</h3>

    <!-- <div class="color-selectors">
      <div class="color-selector">
        <label>Фон:</label>
        <input type="color" v-model="backgroundColor" class="color-input" />
        <span class="color-value">{{ backgroundColor }}</span>
      </div>

      <div class="color-selector">
        <label>Текст:</label>
        <input type="color" v-model="textColor" class="color-input" />
        <span class="color-value">{{ textColor }}</span>
      </div>

      <button @click="swapColors" class="swap-btn" title="Поменять цвета местами">⇄</button>
    </div>

    <div class="contrast-results" v-if="contrastRatio">
      <div class="ratio-display">
        <h4>Коэффициент контрастности:</h4>
        <div class="ratio-value">{{ contrastRatio }}:1</div>
      </div>

      <div class="accessibility-level" :style="{ color: accessibility.color }">
        <strong>Уровень WCAG: {{ accessibility.level }}</strong>
        <div class="level-desc">{{ accessibility.text }}</div>
      </div>

      <div class="visual-example">
        <h4>Визуальный пример:</h4>
        <div
          class="example-box"
          :style="{
            backgroundColor: backgroundColor,
            color: textColor,
          }"
        >
          <p class="example-text-large">Крупный текст 24px</p>
          <p class="example-text-normal">Обычный текст 16px</p>
          <p class="example-text-small">Мелкий текст 12px</p>
        </div>
      </div> -->

    <!-- <div class="recommendations" v-if="accessibility.level !== 'AAA'">
      <h4>Рекомендации:</h4>
      <ul>
        <li v-if="contrastRatio < 4.5">
          • Используйте для крупного текста (≥ 24px) или графических элементов
        </li>
        <li v-if="contrastRatio < 3">• Не рекомендуется для текста любого размера</li>
        <li>• Попробуйте сделать фон темнее или текст светлее</li>
      </ul>
    </div> -->
    <div class="palette-checks" v-if="palette.length > 0">
      <h4>Проверка контрастов в палитре:</h4>
      <div class="contrast-grid">
        <div class="grid-header">
          <div class="header-cell"></div>
          <div
            v-for="(color, index) in palette"
            :key="'header-' + index"
            class="header-cell"
            :style="{ backgroundColor: color.hex }"
          >
            Цвет {{ index + 1 }}
          </div>
        </div>

        <div v-for="(rowColor, rowIndex) in palette" :key="'row-' + rowIndex" class="grid-row">
          <div class="row-header" :style="{ backgroundColor: rowColor.hex }">
            Цвет {{ rowIndex + 1 }}
          </div>

          <div
            v-for="(colColor, colIndex) in palette"
            :key="'cell-' + rowIndex + '-' + colIndex"
            class="grid-cell"
            :style="{
              backgroundColor: rowColor.hex,
              color: colColor.hex,
            }"
            :title="`${rowColor.hex} на ${colColor.hex}`"
          >
            {{ calculateContrastRatio(rowColor.hex, colColor.hex).toFixed(1) }}
          </div>
        </div>
      </div>

      <div class="contrast-legend">
        <div class="legend-item">
          <span class="legend-color good"></span>
          <span>≥ 4.5 (AA)</span>
        </div>
        <div class="legend-item">
          <span class="legend-color warning"></span>
          <span>3.0 - 4.4</span>
        </div>
        <div class="legend-item">
          <span class="legend-color poor"></span>
          <span>&lt; 3.0</span>
        </div>
      </div>
    </div>
  </div>

  <!-- </div> -->
</template>

<script>
import { ref, computed, watch } from 'vue'

export default {
  name: 'ContrastChecker',
  props: {
    palette: {
      type: Array,
      required: true,
    },
  },

  setup(props) {
    const backgroundColor = ref('#ffffff')
    const textColor = ref('#000000')

    const calculateContrastRatio = (hex1, hex2) => {
      const getLuminance = (hex) => {
        hex = hex.replace('#', '')
        const r = parseInt(hex.substring(0, 2), 16) / 255
        const g = parseInt(hex.substring(2, 4), 16) / 255
        const b = parseInt(hex.substring(4, 6), 16) / 255

        const rsrgb = r <= 0.03928 ? r / 12.92 : Math.pow((r + 0.055) / 1.055, 2.4)
        const gsrgb = g <= 0.03928 ? g / 12.92 : Math.pow((g + 0.055) / 1.055, 2.4)
        const bsrgb = b <= 0.03928 ? b / 12.92 : Math.pow((b + 0.055) / 1.055, 2.4)

        return 0.2126 * rsrgb + 0.7152 * gsrgb + 0.0722 * bsrgb
      }

      const luminance1 = getLuminance(hex1)
      const luminance2 = getLuminance(hex2)

      const lighter = Math.max(luminance1, luminance2)
      const darker = Math.min(luminance1, luminance2)

      const ratio = (lighter + 0.05) / (darker + 0.05)
      return Math.round(ratio * 100) / 100
    }

    const getAccessibilityLevel = (ratio) => {
      if (ratio >= 7) {
        return { level: 'AAA', color: '#28a745', text: 'Отличная доступность' }
      } else if (ratio >= 4.5) {
        return { level: 'AA', color: '#ffc107', text: 'Хорошая доступность' }
      } else if (ratio >= 3) {
        return { level: 'A', color: '#fd7e14', text: 'Минимальная доступность' }
      } else {
        return { level: 'Недостаточно', color: '#dc3545', text: 'Не соответствует стандартам' }
      }
    }

    const contrastRatio = computed(() => {
      return calculateContrastRatio(backgroundColor.value, textColor.value)
    })

    const accessibility = computed(() => {
      return getAccessibilityLevel(contrastRatio.value)
    })

    const swapColors = () => {
      const temp = backgroundColor.value
      backgroundColor.value = textColor.value
      textColor.value = temp
    }

    watch(
      () => props.palette,
      (newPalette) => {
        if (newPalette.length >= 2) {
          backgroundColor.value = newPalette[0].hex
          textColor.value = newPalette[1].hex
        }
      },
      { immediate: true },
    )

    return {
      backgroundColor,
      textColor,
      contrastRatio,
      accessibility,
      calculateContrastRatio,
      swapColors,
    }
  },
}
</script>

<style scoped>
.contrast-checker {
  background: white;
  padding: 25px;
  border-radius: 12px;
  margin: 30px 0;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
}

.contrast-checker h3 {
  margin-bottom: 25px;
  color: #333;
  text-align: center;
  padding-bottom: 10px;
}

.color-selectors {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 30px;
  flex-wrap: wrap;
  justify-content: center;
}

.color-selector {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.color-input {
  width: 60px;
  height: 60px;
  border: 3px solid #ddd;
  border-radius: 10px;
  cursor: pointer;
  padding: 0;
}

.color-value {
  font-family: 'Courier New', monospace;
  font-weight: bold;
  background: #f5f5f5;
  padding: 8px 12px;
  border-radius: 6px;
  font-size: 14px;
}

.swap-btn {
  padding: 15px;
  background-color: #667eea;
  color: white;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  font-size: 18px;
  width: 50px;
  height: 50px;
  align-self: center;
}

.swap-btn:hover {
  background-color: #764ba2;
  transform: rotate(180deg);
  transition: transform 0.3s ease;
}

.contrast-results {
  background: #f8f9fa;
  padding: 20px;
  border-radius: 10px;
  margin-top: 20px;
}

.ratio-display {
  text-align: center;
  margin-bottom: 20px;
}

.ratio-value {
  font-size: 2.5rem;
  font-weight: bold;
  color: #333;
  margin: 10px 0;
}

.accessibility-level {
  text-align: center;
  padding: 15px;
  background: white;
  border-radius: 8px;
  margin: 20px 0;
  border-left: 5px solid v-bind('accessibility.color');
}

.level-desc {
  margin-top: 5px;
  color: #666;
  font-size: 14px;
}

.visual-example {
  margin: 25px 0;
}

.example-box {
  padding: 25px;
  border-radius: 8px;
  margin-top: 15px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.example-text-large {
  font-size: 24px;
  font-weight: bold;
  margin: 10px 0;
}

.example-text-normal {
  font-size: 16px;
  margin: 10px 0;
}

.example-text-small {
  font-size: 12px;
  margin: 10px 0;
}

.recommendations {
  background: #fff3cd;
  border: 1px solid #ffeaa7;
  border-radius: 8px;
  padding: 15px;
  margin-top: 20px;
}

.recommendations ul {
  margin: 10px 0 0 20px;
  color: #856404;
}

.recommendations li {
  margin: 5px 0;
}

.palette-checks {
  margin-top: 40px;
  padding-top: 25px;
  border-top: 2px solid #eee;
}

.contrast-grid {
  display: inline-block;
  border: 1px solid #ddd;
  border-radius: 8px;
  overflow: hidden;
  margin: 20px auto;
}

.grid-header {
  display: flex;
}

.header-cell {
  width: 100px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 12px;
  color: white;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
  border-right: 1px solid #ddd;
  border-bottom: 1px solid #ddd;
}

.grid-row {
  display: flex;
}

.row-header {
  width: 100px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 12px;
  color: white;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
  border-right: 1px solid #ddd;
  border-bottom: 1px solid #ddd;
}

.grid-cell {
  width: 100px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 14px;
  border-right: 1px solid #ddd;
  border-bottom: 1px solid #ddd;
  cursor: pointer;
  transition: transform 0.2s;
}

.grid-cell:hover {
  transform: scale(1.1);
  z-index: 2;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
}

.contrast-legend {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 20px;
  flex-wrap: wrap;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 8px;
}

.legend-color {
  width: 20px;
  height: 20px;
  border-radius: 4px;
  border: 1px solid #ddd;
}

.legend-color.good {
  background-color: #28a745;
}

.legend-color.warning {
  background-color: #ffc107;
}

.legend-color.poor {
  background-color: #dc3545;
}
</style>
