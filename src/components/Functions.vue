<script>
// Экспортируем функции
export const calculateContrastRatio = (hex1, hex2) => {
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

export const getAccessibilityLevel = (ratio) => {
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

export const hexToRgb = (hex) => {
  hex = hex.replace('#', '')
  const r = parseInt(hex.substring(0, 2), 16)
  const g = parseInt(hex.substring(2, 4), 16)
  const b = parseInt(hex.substring(4, 6), 16)
  return `rgb(${r}, ${g}, ${b})`
}

// Опционально: экспорт компонента по умолчанию
export default {
  name: 'Functions',
  // компонент может быть пустым или содержать что-то еще
}
</script>

<template>
  <!-- Этот компонент может быть пустым или содержать что-то -->
  <div v-if="false"></div>
</template>
