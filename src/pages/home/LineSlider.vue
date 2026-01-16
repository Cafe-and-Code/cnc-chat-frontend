<script setup>
import discordMark from '@/assets/images/665786b8a93285bff36e194e_discord-mark-white 2.webp'

const words = ['talk', 'play', 'chat', 'hang out']
</script>

<template>
  <div class="line-wrapper">
    <div class="line-move">
      <!-- track 1 -->
      <div class="line-images">
        <template v-for="(word, index) in words" :key="'a-' + index">
          <img :src="discordMark" class="discord-mark" />
          <div class="line-text">{{ word }}</div>
        </template>
      </div>

      <!-- track 2 (clone) -->
      <div class="line-images">
        <template v-for="(word, index) in words" :key="'b-' + index">
          <img :src="discordMark" class="discord-mark" />
          <div class="line-text">{{ word }}</div>
        </template>
      </div>

      <!-- track 3 (clone) -->
      <div class="line-images">
        <template v-for="(word, index) in words" :key="'b-' + index">
          <img :src="discordMark" class="discord-mark" />
          <div class="line-text">{{ word }}</div>
        </template>
      </div>
    </div>
  </div>
</template>

<style scoped>
@font-face {
  font-family: 'Bensons Ginto Nord';
  src: url('https://db.onlinewebfonts.com/t/1fe2faa40b35f44172345bf6b5550e53.eot');
  src:
    url('https://db.onlinewebfonts.com/t/1fe2faa40b35f44172345bf6b5550e53.eot?#iefix')
      format('embedded-opentype'),
    url('https://db.onlinewebfonts.com/t/1fe2faa40b35f44172345bf6b5550e53.woff2') format('woff2'),
    url('https://db.onlinewebfonts.com/t/1fe2faa40b35f44172345bf6b5550e53.woff') format('woff'),
    url('https://db.onlinewebfonts.com/t/1fe2faa40b35f44172345bf6b5550e53.ttf') format('truetype'),
    url('https://db.onlinewebfonts.com/t/1fe2faa40b35f44172345bf6b5550e53.svg#Bensons Ginto Nord')
      format('svg');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

.line-wrapper {
  background: radial-gradient(circle at center, #5865f2 0%, #5865f2 25%, #1e1f6f 55%, #1e1f6f 100%);
  background-image: url('@/assets/images/678e5155e052593581824839_Featur-card.png');
  grid-row-gap: 2.25rem;
  background-repeat: no-repeat;
  background-size: cover;
  justify-content: flex-start;
  align-items: center;
  height: 8.75rem;
  padding-top: 0;
  padding-bottom: 0;
  display: flex;
  position: relative;
}

.line-move {
  color: #fff;
  letter-spacing: -0.01em;
  text-transform: uppercase;
  line-height: 25px;
  display: flex;
  width: max-content;
  animation: slide-left 20s linear infinite;
}

.line-images {
  display: flex;
  align-items: center;
  gap: 24px;
  padding-right: 40px;
}

.discord-mark {
  width: 36px;
  margin: 25px;
  height: auto;
}

.line-text {
  font-family: 'Bensons Ginto Nord', Arial, sans-serif;
  font-size: 61px;
  font-weight: 700;
  color: white;
  white-space: nowrap;
}

/* animation */
@keyframes slide-left {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}
</style>
