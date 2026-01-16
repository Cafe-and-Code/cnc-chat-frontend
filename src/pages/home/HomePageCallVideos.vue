<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

import womanTop from '@/assets/images/6633621b9b5c83e2ee57271f_woman-top.webp'
import menTom from '@/assets/images/663361fab0387e34d5aae65e_Men (1).webp'
import carrot from '@/assets/images/6729d76b04ef7312d3dfd2fd_Set 2 4.webp'
import videos from '@/assets/videos/6257adef93867e50d84d30e2_6763b9f56c9bf69e5e914cd5_Discord_Refresh_Activities_EN-transcode.mp4'

const carrotEl = ref(null)

const handleScroll = () => {
  const rect = carrotEl.value.getBoundingClientRect()
  const offset = (window.innerHeight - rect.top) * 0.15

  carrotEl.value.style.transform = `translateY(${offset}px)`
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
//
</script>

<template>
  <section class="hero">
    <div class="hero-card">
      <!-- LEFT -->
      <div class="hero-left">
        <div class="">
          <video class="videos" autoplay muted loop playsinline>
            <source :src="videos" type="video/mp4" />
          </video>
        </div>
      </div>

      <!-- RIGHT -->
      <div class="hero-right">
        <img class="woman-top" :src="womanTop" alt="WomanTop" />
        <img class="men-top" :src="menTom" alt="menTom" />
        <h1>MAKE YOUR<br />GROUP CHATS<br />MORE FUN</h1>
        <p>
          Use custom emoji, stickers, soundboard effects and more to add your personality to your
          voice, video, or text chat.
        </p>
      </div>
    </div>
    <div>
      <img ref="carrotEl" class="carrot" :src="carrot" alt="Carrot" />
    </div>
  </section>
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

.carrot {
  position: absolute;
  bottom: 90px;
  left: 200px;
  width: 220px;
  will-change: transform;
}

.videos {
  max-width: 45.4375rem;
  min-height: 554px;
  height: auto;
  pointer-events: none; /* không cho click */
  border-radius: 100px;
}

.men-top {
  position: absolute;
  z-index: -1;
  top: -160px;
  width: 240px;
  right: 110px;
}

.woman-top {
  position: absolute;
  z-index: 1;
  top: -123px;
  width: 200px;
  right: 300px;
}

.hero {
  min-height: 100vh;
  background: radial-gradient(circle at 20% 30%, #5865f2, #1e1f6f 60%);
  background-image: url('@/assets/images/664f212d639f390c3db32888_Texture 6.webp');
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  z-index: 100;
  padding-top: 6.7rem;
  padding-bottom: 7rem;
}

.hero-card {
  max-width: 77.5rem;
  height: 620px;
  background: linear-gradient(135deg, #5b63d1, #3a3fa0);
  background-image: url('@/assets/images/6787ce4640564a6c2690d6de_F-bg.png');
  background-repeat: no-repeat;
  background-size: cover;
  border-radius: 120px;
  display: flex;
  position: relative;
  padding: 28px 52px 28px 28px;
}

.hero-left {
  display: flex;
  justify-content: center;
  align-items: center;
  padding-right: 50px;
}

.hero-right {
  color: white;
  max-width: 24rem;
  align-self: center;
  padding-right: 40px;
}

.hero-right h1 {
  font-family: 'Bensons Ginto Nord', Arial, sans-serif;
  font-size: 2rem;
  line-height: 1.1;
  margin-bottom: 10px;
}

.hero-right p {
  font-size: 1.25rem;
  line-height: 1.3;
  max-width: 380px;
  opacity: 0.9;
}
</style>
