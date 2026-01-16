<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import cube from '@/assets/images/6729d594f586de43b73bfdf9_Clyde Cube.webp'
import video from '@/assets/videos/6257adef93867e50d84d30e2_6763b611120b46189e164b4a_Discord_Website_Refresh_EN-transcode.mp4'

const cubeEl = ref(null)

const handleScroll = () => {
  const rect = cubeEl.value.getBoundingClientRect()
  const offset = (window.innerHeight - rect.top) * 0.15

  cubeEl.value.style.transform = `translateY(${offset}px)`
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
        <h1>stream like<br />you’re in the<br />same room</h1>
        <p>
          High quality and low latency streaming makes it feel like you're hanging out on the couch
          with friends while playing a game, watching shows, looking at photos, or idk doing
          homework or something.
        </p>
      </div>

      <!-- RIGHT -->
      <div class="hero-right">
        <div class="">
          <video class="video" autoplay muted loop playsinline>
            <source :src="video" type="video/mp4" />
          </video>
        </div>
      </div>
    </div>
    <div>
      <img ref="cubeEl" class="cube" :src="cube" alt="Cube" />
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

.hero {
  min-height: 100vh;
  background: radial-gradient(circle at 20% 30%, #5865f2, #1e1f6f 60%);
  background-image: url('@/assets/images/664f212b9e15d13d199dd448_Texture 2.webp');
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

.cube {
  position: absolute;
  bottom: 0;
  left: 300px;
  width: 300px;
  z-index: -1;
  will-change: transform;
}

.video {
  max-width: 45.4375rem;
  height: auto;
  pointer-events: none;
  border-radius: 100px;
}
</style>
