<template>
  <div class="app-container">
    <h1>🎡 Mi Ruleta de la Suerte</h1>

    <div class="roulette-wrapper">
      <div class="pointer">▼</div>
      <div
        class="wheel"
        :style="{
          transform: `rotate(${rotation}deg)`,
          background: wheelBackground
        }"
        @transitionend="onSpinEnd"
      >
        <div
          v-for="(item, index) in items"
          :key="index"
          class="slice"
          :style="{ transform: `rotate(${index * (360 / items.length)}deg)` }"
        >
          <span class="slice-text">{{ item }}</span>
        </div>
      </div>
    </div>

    <button @click="spin" :disabled="isSpinning || items.length < 2" class="spin-btn">
      {{ isSpinning ? 'Girando...' : '¡Girar Ruleta!' }}
    </button>

    <div v-if="winner && !isSpinning" class="winner-alert">
      🎉 ¡El ganador es: <strong>{{ winner }}</strong>! 🎉
    </div>

    <div class="controls">
      <h3>Opciones de la Ruleta</h3>
      <div class="add-item">
        <input 
          v-model="newItem" 
          @keyup.enter="addItem" 
          placeholder="Escribe una nueva opción..." 
        />
        <button @click="addItem" class="add-btn">Agregar</button>
      </div>
      
      <ul class="item-list">
        <li v-for="(item, index) in items" :key="index">
          {{ item }}
          <button @click="removeItem(index)" class="delete-btn">❌</button>
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// Estado reactivo de la aplicación
const items = ref(['Pizza', 'Hamburguesa', 'Tacos', 'Sushi']);
const newItem = ref('');
const rotation = ref(0);
const isSpinning = ref(false);
const winner = ref(null);

// Computado para generar los colores de fondo de la ruleta dinámicamente
const wheelBackground = computed(() => {
  const colors = ['#FF6B6B', '#4ECDC4', '#45B7D1', '#FDCB6E', '#6C5CE7', '#A8E6CF'];
  const sliceAngle = 360 / items.value.length;
  let gradient = 'conic-gradient(';

  items.value.forEach((_, index) => {
    const color = colors[index % colors.length];
    const startAngle = index * sliceAngle;
    const endAngle = (index + 1) * sliceAngle;
    gradient += `${color} ${startAngle}deg ${endAngle}deg, `;
  });

  return gradient.slice(0, -2) + ')';
});

// Funciones
const addItem = () => {
  if (newItem.value.trim() !== '') {
    items.value.push(newItem.value.trim());
    newItem.value = '';
  }
};

const removeItem = (index) => {
  if (items.value.length > 2) {
    items.value.splice(index, 1);
  } else {
    alert('Necesitas al menos 2 opciones para poder jugar.');
  }
};

const spin = () => {
  if (isSpinning.value || items.value.length < 2) return;

  isSpinning.value = true;
  winner.value = null;

  // Calcula vueltas aleatorias (entre 5 y 10) más un grado extra aleatorio
  const spins = Math.floor(Math.random() * 5) + 5; 
  const extraDegrees = Math.floor(Math.random() * 360);
  rotation.value += (spins * 360) + extraDegrees;
};

// Se ejecuta cuando la animación CSS de la ruleta termina
const onSpinEnd = () => {
  isSpinning.value = false;

  const sliceAngle = 360 / items.value.length;
  const currentRotation = rotation.value % 360;

  // Lógica para determinar qué porción quedó bajo el puntero (0 grados / arriba)
  let winningDegree = (360 - currentRotation + (sliceAngle / 2)) % 360;
  const winningIndex = Math.floor(winningDegree / sliceAngle);
  
  winner.value = items.value[winningIndex];
};
</script>

<style scoped>
.app-container {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  text-align: center;
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
  color: #2c3e50;
}

.roulette-wrapper {
  position: relative;
  width: 300px;
  height: 300px;
  margin: 40px auto;
}

.pointer {
  position: absolute;
  top: -25px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 35px;
  color: #e74c3c;
  z-index: 10;
  text-shadow: 0px 2px 4px rgba(0,0,0,0.3);
}

.wheel {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  border: 4px solid #34495e;
  position: relative;
  /* La magia del giro suave: */
  transition: transform 4s cubic-bezier(0.17, 0.67, 0.12, 0.99); 
  overflow: hidden;
  box-shadow: 0 10px 20px rgba(0,0,0,0.15);
}

.slice {
  position: absolute;
  top: 0;
  left: 50%;
  width: 50%;
  height: 50%;
  transform-origin: 0% 100%;
  display: flex;
  align-items: flex-end;
  justify-content: flex-start;
  box-sizing: border-box;
}

.slice-text {
  /* Ajuste visual para centrar el texto en cada rebanada */
  transform: rotate(calc(90deg + 15deg)) translate(20px, -40px);
  color: white;
  font-weight: bold;
  font-size: 14px;
  text-shadow: 1px 1px 2px rgba(0,0,0,0.7);
  white-space: nowrap;
}

.spin-btn {
  padding: 12px 30px;
  font-size: 18px;
  font-weight: bold;
  background-color: #2ecc71;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.3s;
}

.spin-btn:hover:not(:disabled) {
  background-color: #27ae60;
}

.spin-btn:disabled {
  background-color: #bdc3c7;
  cursor: not-allowed;
}

.winner-alert {
  margin-top: 20px;
  padding: 15px;
  background-color: #f1c40f;
  border-radius: 8px;
  font-size: 1.2em;
  animation: popIn 0.5s ease;
}

@keyframes popIn {
  0% { transform: scale(0.8); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}

.controls {
  margin-top: 40px;
  text-align: left;
  background: #f8f9fa;
  padding: 20px;
  border-radius: 8px;
}

.add-item {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.add-item input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.add-btn {
  padding: 10px 15px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.item-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.item-list li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  background: white;
  margin-bottom: 8px;
  border-radius: 4px;
  border: 1px solid #eee;
}

.delete-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 16px;
  transition: transform 0.2s;
}

.delete-btn:hover {
  transform: scale(1.2);
}
</style>
