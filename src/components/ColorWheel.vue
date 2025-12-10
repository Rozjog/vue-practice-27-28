<template>
  <div class="simple-color-wheel">
    <h3>🎨 Цветовой круг палитры ({{ palette.length }} цвета)</h3>
    <div class="simple-wheel" :style="wheelStyle"></div>
    <div class="simple-legend">
      <div v-for="(color, index) in palette" :key="index" class="simple-legend-item">
        <span class="simple-color" :style="{ backgroundColor: color.hex }"></span>
        <span>Цвет {{ index + 1 }}: {{ color.hex }}</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SimpleColorWheel',
  props: {
    palette: {
      type: Array,
      required: true,
    },
  },
  computed: {
    wheelStyle() {
      const gradients = []
      const step = 360 / this.palette.length

      for (let i = 0; i < this.palette.length; i++) {
        const color = this.palette[i].hex
        const startAngle = i * step
        const endAngle = (i + 1) * step
        gradients.push(`${color} ${startAngle}deg ${endAngle}deg`)
      }

      return {
        background: `conic-gradient(${gradients.join(', ')})`,
      }
    },
  },
}
</script>

<style scoped>
.simple-color-wheel {
  text-align: center;
  padding: 20px;
  background: white;
  border-radius: 10px;
  margin: 20px 0;
}

.simple-wheel {
  width: 250px;
  height: 250px;
  margin: 0 auto;
  border-radius: 50%;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.simple-legend {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
  margin-top: 20px;
}

.simple-legend-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 5px 10px;
  background: #f5f5f5;
  border-radius: 5px;
}

.simple-color {
  width: 20px;
  height: 20px;
  border-radius: 4px;
  border: 1px solid #ddd;
}
</style>
