<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

import thepan from '@/assets/images/6729d84197169276c6426a4b_Set 3 4.webp'
import videos from '@/assets/videos/6257adef93867e50d84d30e2_6763ba683086419cf7bfb7fb_Discord_Refresh_Platforms-transcode.mp4'

const thepanEl = ref(null)

const handleScroll = () => {
  const rect = thepanEl.value.getBoundingClientRect()
  const offset = (window.innerHeight - rect.top) * 0.15

  thepanEl.value.style.transform = `translateY(${offset}px)`
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

//
</script>

<template>
  <section class="hero">
    <div class="hero-card">
      <!-- LEFT -->
      <div class="hero-left">
        <img ref="thepanEl" class="the-pan" :src="thepan" alt="Thepan" />

        <h1>wherever YOU<br />GAME, HANG OUT<br />HERE</h1>
        <p>
          On your PC, phone, or console, you can still hang out on Discord. Easily switch between
          devices and use tools to manage multiple group chats with friends.
        </p>
      </div>

      <!-- RIGHT -->
      <div class="hero-right">
        <div class="">
          <video class="videos" autoplay muted loop playsinline>
            <source :src="videos" type="video/mp4" />
          </video>
        </div>
      </div>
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

.videos {
  max-width: 45.4375rem;
  min-height: 554px;
  height: auto;
  pointer-events: none; /* không cho click */
  border-radius: 100px;
}

.the-pan {
  position: absolute;
  z-index: -1;
  top: -250px;
  width: 18.3125rem;
  right: 10px;
}

.hero {
  min-height: 100vh;
  background: radial-gradient(circle at 20% 30%, #5865f2, #1e1f6f 60%);
  background-image: url('@/assets/images/664f212db4cf28be9d091295_Texture 7.webp');
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  z-index: 100;
  padding-top: 7rem;
  padding-bottom: 7rem;
}

.hero-card {
  max-width: 77.5rem;
  height: 620px;
  background: linear-gradient(135deg, #5b63d1, #3a3fa0);
  background-image: url('@/assets/images/678e5155e052593581824839_Featur-card.png');
  background-repeat: no-repeat;
  background-size: cover;
  border-radius: 120px;
  display: flex;
  position: relative;
  padding: 28px 28px 28px 50px;
}

.hero-right {
  display: flex;
  justify-content: center;
  align-items: center;
}

.hero-left {
  color: white;
  max-width: 24rem;
  align-self: center;
  margin-right: 50px;
}

.hero-left h1 {
  font-family: 'Bensons Ginto Nord', Arial, sans-serif;
  font-size: 2rem;
  line-height: 1.1;
  margin-bottom: 10px;
  text-transform: uppercase;
}

.hero-left p {
  font-size: 1.25rem;
  line-height: 1.3;
  max-width: 380px;
  opacity: 0.9;
}
</style>
