<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

// --- ÉTAT (STATE) ---
const score = ref(0);
const sprites = ref([]);
let isGameActive = true;
let spawnTimeout = null;
let animationFrameId = null; // Pour stocker l'ID de la boucle d'animation

// --- CONFIGURATION ---
// Vitesse de déplacement (plus le chiffre est haut, plus ça va vite)
const SPEED_FACTOR = 0.3;
// Taille approximative du sprite en % pour gérer les bords (lié au CSS width: 60px)
const SPRITE_SIZE_PERCENT = 8;
const MAX_POS = 100 - SPRITE_SIZE_PERCENT;

// --- LOGIQUE ---

// Fonction pour générer un sprite avec vitesse
const spawnSprite = () => {
  if (!isGameActive) return;

  const id = Date.now() + Math.random();
  // Position de départ aléatoire (on évite les bords extrêmes au départ)
  const x = Math.random() * (MAX_POS - 10) + 5;
  const y = Math.random() * (MAX_POS - 10) + 5;

  // --- NOUVEAU : Vitesse aléatoire (Vecteur) ---
  // Math.random() - 0.5 donne un nombre entre -0.5 et 0.5 (donc gauche/droite ou haut/bas)
  const vx = (Math.random() - 0.5) * SPEED_FACTOR;
  const vy = (Math.random() - 0.5) * SPEED_FACTOR;

  sprites.value.push({ id, x, y, vx, vy });

  // --- NOUVEAU TEMPS ALÉATOIRE (Beaucoup plus lent) ---
  // Délai entre 2 secondes (2000ms) et 5 secondes (5000ms)
  // Math.random() * 3000 donne de 0 à 3000. + 2000 donne de 2000 à 5000.
  const randomDelay = Math.random() * 30000 + 20000;
  spawnTimeout = setTimeout(spawnSprite, randomDelay);
};


// --- NOUVEAU : BOUCLE DE JEU PRINCIPALE (Pour le mouvement) ---
const gameLoop = () => {
  if (!isGameActive) return;

  // On parcourt chaque sprite pour mettre à jour sa position
  for (let i = sprites.value.length - 1; i >= 0; i--) {
    const sprite = sprites.value[i];

    // 1. Mouvement
    sprite.x += sprite.vx;
    sprite.y += sprite.vy;

    // 2. Vérification Sortie d'écran
    // On prend une marge large (-10 à 110) pour que le sprite disparaisse complètement avant d'être supprimé
    if (sprite.x < -5 || sprite.x > 105 || sprite.y < -10 || sprite.y > 105) {
      // LE SPRITE EST SORTI !
      sprites.value.splice(i, 1); // On le retire du tableau
      if (score > 0) {
        score.value--; // On incrémente le compteur "Ratés"
      }
    }
  };

  // On demande au navigateur de rappeler cette fonction à la prochaine frame (~60fps)
  animationFrameId = requestAnimationFrame(gameLoop);
};


const removeSprite = (id) => {
  sprites.value = sprites.value.filter(sprite => sprite.id !== id);
  score.value++;
};

// --- CYCLE DE VIE ---
onMounted(() => {
  spawnSprite();
  // Démarrage de la boucle de mouvement
  gameLoop();
});

onUnmounted(() => {
  isGameActive = false;
  clearTimeout(spawnTimeout);
  // IMPORTANT : Arrêter la boucle d'animation quand on quitte
  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId);
  }
});
</script>

<template>
  <main class="game-container">
    <div class="ui-panel">
      <p class="score">Score : <strong>{{ score }}</strong></p>
    </div>

    <div class="play-area">
      <button class="logo-btn">
        <a href="/nird.html"></a>
      </button>
      <transition-group name="pop">
        <button v-for="sprite in sprites" :key="sprite.id" class="sprite-btn"
          :style="{ top: sprite.y + '%', left: sprite.x + '%' }" @click="removeSprite(sprite.id)">
        </button>
      </transition-group>
    </div>
  </main>
</template>

<style scoped>
/* (Le CSS est quasiment identique au précédent) */
.game-container {
  height: 100vh;
  width: 100vw;
  font-family: sans-serif;
  overflow: hidden;
}

.ui-panel {
  text-align: right;
  color: lightcyan;
}

.score {
  font-size: 1.5rem;
  margin: 10px 0;
}

.logo-btn > a {
  width: 124px;
  height: 124px;
  background-color: transparent;
  border-color: transparent;
  position:absolute;
  top: 200px;
  left: 630px;
  cursor: pointer;
}

.sprite-btn {
  position: absolute;
  /* J'ai réduit un peu la taille pour faciliter le mouvement */
  width: 124px;
  height: 124px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  user-select: none;
  /* WILL-CHANGE est important pour les perfs d'animation fluides */
  will-change: top, left, transform;
  background: center / cover url(./assets/Romain_Microsoft.png);
  border-color: transparent;
  border-radius: 15px;
}

.sprite-btn:hover {
  border-color: red;
}

/* Animations Vue */
.pop-enter-active,
.pop-leave-active {
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  /* Effet de rebond à l'apparition */
}

.pop-enter-from {
  opacity: 0;
  transform: scale(0) rotate(-180deg);
}

.pop-leave-to {
  opacity: 0;
  transform: scale(1.5);
  /* Explosion en disparaissant */
  filter: blur(10px);
}
</style>