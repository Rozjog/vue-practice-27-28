<template>
  <div class="palette-exporter">
    <h3>📤 Экспорт палитры</h3>

    <div class="format-tabs">
      <button
        v-for="format in exportFormats"
        :key="format.id"
        @click="selectedFormat = format.id"
        :class="{ active: selectedFormat === format.id }"
        class="format-tab"
      >
        {{ format.icon }} {{ format.name }}
      </button>
    </div>

    <div class="code-container">
      <div class="code-header">
        <h4>{{ getCurrentFormat().name }}</h4>
        <div class="code-actions">
          <button @click="copyToClipboard" class="action-btn copy">📋 Копировать</button>
          <button @click="downloadFile" class="action-btn download">⬇️ Скачать</button>
        </div>
      </div>

      <pre class="export-code" :class="getCurrentFormat().language">{{ formattedCode }}</pre>
    </div>

    <div v-if="showCopied" class="copied-notice">✅ Код скопирован в буфер обмена!</div>
  </div>
</template>

<script>
import { ref, computed } from 'vue'

export default {
  name: 'PaletteExporter',

  props: {
    palette: {
      type: Array,
      required: true,
      default: () => [],
    },
    paletteName: {
      type: String,
      default: 'My Palette',
    },
  },

  setup(props) {
    const selectedFormat = ref('css')
    const showCopied = ref(false)

    const exportFormats = [
      {
        id: 'css',
        name: 'CSS Variables',
        icon: '💎',
        language: 'language-css',
      },
      {
        id: 'scss',
        name: 'SCSS Variables',
        icon: '⚡',
        language: 'language-scss',
      },
      {
        id: 'tailwind',
        name: 'Tailwind Config',
        icon: '🌊',
        language: 'language-js',
      },
    ]

    const formattedCode = computed(() => {
      switch (selectedFormat.value) {
        case 'css':
          return generateCSSVariables()
        case 'scss':
          return generateSCSSVariables()
        case 'tailwind':
          return generateTailwindConfig()
        default:
          return generateCSSVariables()
      }
    })

    const getCurrentFormat = () => {
      return exportFormats.find((f) => f.id === selectedFormat.value) || exportFormats[0]
    }

    const generateCSSVariables = () => {
      const varName = props.paletteName.toLowerCase().replace(/\s+/g, '-')

      let code = `/* CSS Variables for ${props.paletteName} */\n`
      code += `/* Generated: ${new Date().toLocaleDateString()} */\n\n`
      code += `:root {\n`

      props.palette.forEach((color, index) => {
        const varNameFull = `--${varName}-color-${index + 1}`
        code += `    ${varNameFull}: ${color.hex}; /* ${color.hex} */\n`
      })

      code += `}\n`

      return code
    }

    const generateSCSSVariables = () => {
      const varName = props.paletteName.toLowerCase().replace(/\s+/g, '-')

      let code = `// SCSS Variables for ${props.paletteName}\n`
      code += `// Generated: ${new Date().toLocaleDateString()}\n\n`

      props.palette.forEach((color, index) => {
        const varNameFull = `$${varName}-color-${index + 1}`
        code += `${varNameFull}: ${color.hex}; // ${color.hex}\n`
      })

      code += `\n// Color map\n`
      code += `$${varName}-colors: (\n`
      props.palette.forEach((color, index) => {
        code += `    "color-${index + 1}": $${varName}-color-${index + 1},\n`
      })
      code += `);\n`

      return code
    }

    const generateTailwindConfig = () => {
      const varName = props.paletteName.toLowerCase().replace(/\s+/g, '-')

      let code = `// Tailwind CSS config for ${props.paletteName}\n`
      code += `// Add this to your tailwind.config.js\n\n`
      code += `module.exports = {\n`
      code += `  theme: {\n`
      code += `    extend: {\n`
      code += `      colors: {\n`
      code += `        '${varName}': {\n`

      props.palette.forEach((color, index) => {
        code += `          ${index + 1}: '${color.hex}', // ${color.hex}\n`
      })

      code += `        },\n`
      code += `      },\n`
      code += `    },\n`
      code += `  },\n`
      code += `}\n`

      return code
    }

    const copyToClipboard = async () => {
      try {
        await navigator.clipboard.writeText(formattedCode.value)
        showCopied.value = true
        setTimeout(() => {
          showCopied.value = false
        }, 2000)
      } catch (err) {
        const textArea = document.createElement('textarea')
        textArea.value = formattedCode.value
        document.body.appendChild(textArea)
        textArea.select()
        document.execCommand('copy')
        document.body.removeChild(textArea)
        showCopied.value = true
        setTimeout(() => {
          showCopied.value = false
        }, 2000)
      }
    }

    const downloadFile = () => {
      const format = getCurrentFormat()
      const extension = format.id === 'css' ? 'css' : format.id === 'scss' ? 'scss' : 'js'
      const filename = `${props.paletteName.replace(/\s+/g, '_')}.${extension}`

      const blob = new Blob([formattedCode.value], { type: 'text/plain' })
      const url = URL.createObjectURL(blob)
      const a = document.createElement('a')
      a.href = url
      a.download = filename
      document.body.appendChild(a)
      a.click()
      document.body.removeChild(a)
      URL.revokeObjectURL(url)
    }

    return {
      selectedFormat,
      showCopied,
      exportFormats,
      formattedCode,
      getCurrentFormat,
      copyToClipboard,
      downloadFile,
    }
  },
}
</script>

<style scoped>
.palette-exporter {
  background: white;
  padding: 20px;
  border-radius: 10px;
  margin: 20px 0;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
}

.palette-exporter h3 {
  margin-top: 0;
  margin-bottom: 20px;
  color: #333;
  text-align: center;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
}

.format-tabs {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  justify-content: center;
  flex-wrap: wrap;
}

.format-tab {
  padding: 12px 20px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  background: white;
  cursor: pointer;
  font-weight: 500;
  font-size: 14px;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  gap: 8px;
}

.format-tab:hover {
  border-color: #667eea;
  transform: translateY(-2px);
}

.format-tab.active {
  background: #667eea;
  color: white;
  border-color: #667eea;
}

.code-container {
  background: #f8f9fa;
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 10px;
}

.code-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  background: #e9ecef;
  border-bottom: 1px solid #dee2e6;
}

.code-header h4 {
  margin: 0;
  color: #333;
  font-size: 16px;
}

.code-actions {
  display: flex;
  gap: 10px;
}

.action-btn {
  padding: 8px 15px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
  font-size: 14px;
  transition: all 0.2s;
}

.action-btn.copy {
  background: #28a745;
  color: white;
}

.action-btn.download {
  background: #17a2b8;
  color: white;
}

.action-btn:hover {
  opacity: 0.9;
  transform: translateY(-1px);
}

.export-code {
  margin: 0;
  padding: 20px;
  background: #2d2d2d;
  color: #f8f8f2;
  font-family: 'Courier New', monospace;
  font-size: 14px;
  line-height: 1.5;
  overflow-x: auto;
  max-height: 300px;
  overflow-y: auto;
}

.language-css {
  color: #66d9ef;
}
.language-scss {
  color: #f92672;
}
.language-js {
  color: #f8f8f2;
}

.copied-notice {
  background: #28a745;
  color: white;
  padding: 10px;
  border-radius: 6px;
  text-align: center;
  font-weight: 500;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@media (max-width: 768px) {
  .format-tabs {
    flex-direction: column;
  }

  .format-tab {
    width: 100%;
    justify-content: center;
  }

  .code-header {
    flex-direction: column;
    gap: 10px;
    align-items: flex-start;
  }

  .code-actions {
    width: 100%;
    justify-content: flex-end;
  }
}
</style>
