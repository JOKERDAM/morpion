<template>
  <div class="morpion-enhanced">
    <!-- Effet de particules en arrière-plan -->
    <div class="particles-container">
      <div 
        v-for="(particle, index) in particles" 
        :key="index"
        class="particle"
        :style="{
          left: particle.left,
          top: particle.top,
          animationDelay: particle.animationDelay,
          width: particle.size,
          height: particle.size
        }"
      ></div>
    </div>
    
    <div class="morpion-container">
      <!-- Titre avec animation -->
      <h1 class="game-title animated-title">
        <span class="title-letter" v-for="(letter, index) in 'MORPION'" :key="index" :style="{ animationDelay: `${index * 0.1}s` }">
          {{ letter }}
        </span>
      </h1>
      
      <!-- Informations du jeu avec animations -->
      <div class="game-info">
        <div class="player-turn">
          <span class="turn-label">Tour du joueur:</span>
          <span class="player-indicator" :class="[currentPlayer, { pulse: isPlayerTurnActive }]">
            {{ currentPlayer }}
          </span>
        </div>
        <div class="score-display">
          <span class="score-x">{{ score.X }}</span>
          <span class="vs">-</span>
          <span class="score-o">{{ score.O }}</span>
        </div>
      </div>
      
      <!-- Plateau de jeu avec effets 3D -->
      <div class="game-board-3d">
        <div 
          v-for="(cell, index) in board" 
          :key="index"
          class="cell-3d"
          :class="{
            'winning-cell': winningCells.includes(index),
            'hover-effect': !cell && !gameStatus,
            'placed-x': cell === 'X',
            'placed-o': cell === 'O'
          }"
          @click="makeMove(index)"
          @mouseenter="hoverCell(index)"
          @mouseleave="resetHover"
        >
          <div class="cell-content">
            <transition name="symbol-pop" mode="out-in">
              <span v-if="cell" :class="cell" class="game-symbol">
                {{ cell }}
              </span>
              <div v-else class="hover-preview">
                {{ hoverPreview }}
              </div>
            </transition>
          </div>
          
          <!-- Effet de glow pour les cases gagnantes -->
          <div v-if="winningCells.includes(index)" class="win-glow"></div>
        </div>
      </div>
      
      <!-- Contrôles avec animations -->
      <div class="game-controls-enhanced">
        <button 
          @click="resetGame" 
          class="reset-btn-glow"
          :class="{ 'pulse-button': gameStatus }"
        >
          <span class="btn-text">Recommencer</span>
          <span class="btn-glow"></span>
        </button>
        
        <transition name="status-slide">
          <div v-if="gameStatus" class="game-status-enhanced">
            <div class="status-content">
              <div class="confetti-container">
                <div 
                  v-for="(confetti, index) in confettis" 
                  :key="index"
                  class="confetti"
                  :style="{
                    left: confetti.left,
                    backgroundColor: confetti.backgroundColor,
                    animationDelay: confetti.animationDelay,
                    transform: confetti.transform
                  }"
                ></div>
              </div>
              <span class="status-text">{{ gameStatus }}</span>
            </div>
          </div>
        </transition>
      </div>
    </div>

    <!-- Animation de victoire (en dehors du conteneur principal) -->
    <transition name="victory-overlay">
      <div v-if="gameStatus && gameStatus !== 'Match nul!'" class="victory-animation">
        <div class="victory-text">Victoire!</div>
        <div class="fireworks">
          <div class="firework" v-for="n in 5" :key="n" :style="getFireworkStyle(n)"></div>
        </div>
        <!-- Bouton de nouvelle partie dans l'overlay de victoire -->
        <button @click="resetGame" class="victory-reset-btn">
          <span class="btn-text">Nouvelle partie</span>
          <span class="btn-glow"></span>
        </button>
      </div>
    </transition>
  </div>
</template>

<script setup>
// État du jeu
const board = ref(Array(9).fill(''));
const currentPlayer = ref('X');
const gameStatus = ref('');
const winningCells = ref([]);
const score = ref({ X: 0, O: 0 });
const hoverPreview = ref('');
const isPlayerTurnActive = ref(false);

// Effets visuels
const particles = ref([]);
const confettis = ref([]);

// Initialiser les particules d'arrière-plan
const initParticles = () => {
  particles.value = Array.from({ length: 15 }, (_, _i) => ({
    left: `${Math.random() * 100}%`,
    top: `${Math.random() * 100}%`,
    animationDelay: `${Math.random() * 5}s`,
    size: `${Math.random() * 3 + 1}px`,
  }));
};

// Générer des confettis
const generateConfetti = () => {
  confettis.value = Array.from({ length: 30 }, (_, _i) => ({
    left: `${Math.random() * 100}%`,
    backgroundColor: `hsl(${Math.random() * 360}, 100%, 50%)`,
    animationDelay: `${Math.random() * 1}s`,
    transform: `rotate(${Math.random() * 360}deg)`,
  }));
};

// Hover sur une cellule
const hoverCell = (index) => {
  if (!board.value[index] && !gameStatus.value) {
    hoverPreview.value = currentPlayer.value;
  }
};

const resetHover = () => {
  hoverPreview.value = '';
};

// Vérifier s'il y a un gagnant
const checkWinner = () => {
  const winPatterns = [
    [0, 1, 2], [3, 4, 5], [6, 7, 8], // Lignes
    [0, 3, 6], [1, 4, 7], [2, 5, 8], // Colonnes
    [0, 4, 8], [2, 4, 6] // Diagonales
  ];

  for (const pattern of winPatterns) {
    const [a, b, c] = pattern;
    if (board.value[a] && board.value[a] === board.value[b] && board.value[a] === board.value[c]) {
      winningCells.value = pattern;
      return board.value[a];
    }
  }

  // Vérifier s'il y a match nul
  if (!board.value.includes('')) {
    return 'tie';
  }

  return null;
};

// Faire un mouvement
const makeMove = (index) => {
  if (board.value[index] || gameStatus.value) return;

  // Animation du tour du joueur
  isPlayerTurnActive.value = true;
  setTimeout(() => {
    isPlayerTurnActive.value = false;
  }, 300);

  board.value[index] = currentPlayer.value;

  const winner = checkWinner();

  if (winner) {
    if (winner === 'tie') {
      gameStatus.value = 'Match nul!';
    } else {
      gameStatus.value = `Le joueur ${winner} a gagné!`;
      score.value[winner]++;
      generateConfetti();
    }
  } else {
    currentPlayer.value = currentPlayer.value === 'X' ? 'O' : 'X';
  }
};

// Style des feux d'artifice
const getFireworkStyle = (n) => ({
  left: `${20 + (n-1) * 15}%`,
  animationDelay: `${n * 0.2}s`
});

// Réinitialiser le jeu
const resetGame = () => {
  board.value = Array(9).fill('');
  currentPlayer.value = 'X';
  gameStatus.value = '';
  winningCells.value = [];
  confettis.value = [];
};

// Initialiser les effets
onMounted(() => {
  initParticles();
});
</script>

<style scoped>
.morpion-enhanced {
  position: relative;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  padding: 20px;
}

/* Particules d'arrière-plan */
.particles-container {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.particle {
  position: absolute;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 50%;
  animation: float 6s infinite ease-in-out;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(180deg); }
}

.morpion-container {
  position: relative;
  z-index: 10;
  max-width: 500px;
  width: 100%;
  padding: 30px;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
  backdrop-filter: blur(10px);
}

/* Titre animé */
.animated-title {
  text-align: center;
  margin-bottom: 30px;
  font-size: 3rem;
  font-weight: 800;
  color: #2c3e50;
}

.title-letter {
  display: inline-block;
  animation: bounceIn 0.6s ease both;
}

@keyframes bounceIn {
  0% { transform: scale(0); opacity: 0; }
  60% { transform: scale(1.1); opacity: 1; }
  100% { transform: scale(1); }
}

/* Informations du jeu */
.game-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding: 15px;
  background: rgba(44, 62, 80, 0.1);
  border-radius: 10px;
  flex-wrap: wrap;
  gap: 10px;
}

.player-indicator {
  font-size: 1.5rem;
  font-weight: bold;
  padding: 1px 8px;
  margin-left: 5px;
  border-radius: 25px;
  transition: all 0.3s ease;
}

.player-indicator.X {
  background: linear-gradient(45deg, #ff6b6b, #ee5a52);
  color: white;
  box-shadow: 0 4px 15px rgba(255, 107, 107, 0.4);
}

.player-indicator.O {
  background: linear-gradient(45deg, #48dbfb, #0abde3);
  color: white;
  box-shadow: 0 4px 15px rgba(72, 219, 251, 0.4);
}

.pulse {
  animation: pulse 1s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.05); }
  100% { transform: scale(1); }
}

.score-display {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 1.3rem;
  font-weight: bold;
}

.score-x { color: #ff6b6b; }
.score-o { color: #48dbfb; }
.vs { color: #7f8c8d; }

/* Plateau de jeu 3D */
.game-board-3d {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  margin-bottom: 30px;
  perspective: 1000px;
}

.cell-3d {
  aspect-ratio: 1;
  background: white;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3rem;
  font-weight: bold;
  cursor: pointer;
  position: relative;
  transition: all 0.3s ease;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  transform-style: preserve-3d;
  min-height: 100px;
}

.cell-3d:hover {
  transform: translateY(-5px) rotateX(5deg);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
}

.cell-3d.hover-effect:hover {
  background: linear-gradient(135deg, #f6f9fc, #e3f2fd);
}

.cell-content {
  position: relative;
  z-index: 2;
}

.game-symbol {
  font-size: 3.5rem;
  font-weight: 800;
}

.game-symbol.X {
  color: #ff6b6b;
  text-shadow: 0 2px 4px rgba(255, 107, 107, 0.3);
}

.game-symbol.O {
  color: #48dbfb;
  text-shadow: 0 2px 4px rgba(72, 219, 251, 0.3);
}

.hover-preview {
  opacity: 0.3;
  font-size: 2.5rem;
  font-weight: 800;
}

.win-glow {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  border-radius: 12px;
  animation: glow 1.5s ease-in-out infinite alternate;
  z-index: 1;
}

@keyframes glow {
  from { box-shadow: 0 0 5px #f1c40f, 0 0 10px #f1c40f, 0 0 15px #f1c40f; }
  to { box-shadow: 0 0 10px #f1c40f, 0 0 20px #f1c40f, 0 0 30px #f1c40f; }
}

/* Animations des symboles */
.symbol-pop-enter-active {
  animation: popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.symbol-pop-leave-active {
  animation: popOut 0.2s ease;
}

@keyframes popIn {
  0% { transform: scale(0); opacity: 0; }
  70% { transform: scale(1.1); opacity: 1; }
  100% { transform: scale(1); }
}

@keyframes popOut {
  0% { transform: scale(1); opacity: 1; }
  100% { transform: scale(0); opacity: 0; }
}

/* Bouton avec effet glow */
.reset-btn-glow {
  position: relative;
  padding: 12px 30px;
  background: linear-gradient(45deg, #2c3e50, #34495e);
  color: white;
  border: none;
  border-radius: 25px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s ease;
  width: 100%;
  max-width: 200px;
}

.reset-btn-glow:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(44, 62, 80, 0.3);
}

.btn-glow {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
  transition: left 0.5s;
}

.reset-btn-glow:hover .btn-glow {
  left: 100%;
}

.pulse-button {
  animation: pulse 1s infinite;
}

/* Statut de jeu amélioré */
.game-status-enhanced {
  margin-top: 20px;
  padding: 15px;
  background: linear-gradient(45deg, #27ae60, #2ecc71);
  color: white;
  border-radius: 10px;
  font-size: 1.2rem;
  font-weight: 600;
  position: relative;
  overflow: hidden;
}

.status-slide-enter-active {
  animation: slideDown 0.5s ease;
}

.status-slide-leave-active {
  animation: slideUp 0.3s ease;
}

@keyframes slideDown {
  from { transform: translateY(-20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

@keyframes slideUp {
  from { transform: translateY(0); opacity: 1; }
  to { transform: translateY(-20px); opacity: 0; }
}

/* Confettis */
.confetti-container {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.confetti {
  position: absolute;
  width: 10px;
  height: 10px;
  animation: confettiFall 3s ease-in forwards;
}

@keyframes confettiFall {
  0% { transform: translateY(-100px) rotate(0deg); opacity: 1; }
  100% { transform: translateY(500px) rotate(360deg); opacity: 0; }
}

/* Animation de victoire CORRIGÉE */
.victory-animation {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.85);
  z-index: 100;
  pointer-events: auto;
}

.victory-text {
  font-size: 4rem;
  font-weight: 800;
  color: white;
  text-shadow: 0 0 20px rgba(255, 255, 255, 0.8);
  animation: zoomIn 0.8s ease;
  margin-bottom: 30px;
}

@keyframes zoomIn {
  from { transform: scale(0); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

.fireworks {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.firework {
  position: absolute;
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: white;
  animation: firework 1s ease-out forwards;
  pointer-events: none;
}

@keyframes firework {
  0% { transform: translateY(0) scale(1); opacity: 1; }
  100% { transform: translateY(-100px) scale(0); opacity: 0; }
}

/* Bouton de nouvelle partie dans l'overlay de victoire */
.victory-reset-btn {
  position: relative;
  padding: 15px 40px;
  background: linear-gradient(45deg, #e74c3c, #c0392b);
  color: white;
  border: none;
  border-radius: 30px;
  font-size: 1.3rem;
  font-weight: 600;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s ease;
  z-index: 101;
  margin-top: 20px;
}

.victory-reset-btn:hover {
  transform: translateY(-3px) scale(1.05);
  box-shadow: 0 15px 30px rgba(231, 76, 60, 0.4);
}

.victory-overlay-enter-active {
  animation: fadeIn 0.5s ease;
}

.victory-overlay-leave-active {
  animation: fadeOut 0.3s ease;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes fadeOut {
  from { opacity: 1; }
  to { opacity: 0; }
}

/* Responsive */
@media (max-width: 600px) {
  .morpion-container {
    padding: 20px;
    margin: 10px;
  }
  
  .animated-title {
    font-size: 2.5rem;
  }
  
  .game-info {
    flex-direction: column;
    gap: 15px;
    text-align: center;
  }
  
  .cell-3d {
    min-height: 80px;
  }
  
  .game-symbol {
    font-size: 2.5rem;
  }
  
  .victory-text {
    font-size: 3rem;
    text-align: center;
    padding: 0 20px;
  }
  
  .victory-reset-btn {
    padding: 12px 30px;
    font-size: 1.1rem;
  }
}
</style>