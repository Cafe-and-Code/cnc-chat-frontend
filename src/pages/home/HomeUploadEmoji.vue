<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

import partyVumpus from '@/assets/gifs/6620ec7544fa3849c3cb27fc_party_wumpus.gif'
import egg from '@/assets/images/6729d372eed9e3f4c2da82dc_Egg (1).webp'
import emojis from '@/assets/videos/6257adef93867e50d84d30e2_6787b62a9742f59453ba8919_Discord_Websote_Refresh_Emojis2_EN-transcode.mp4'

const eggEl = ref(null)

const handleScroll = () => {
  const rect = eggEl.value.getBoundingClientRect()
  const offset = (window.innerHeight - rect.top) * 0.15

  eggEl.value.style.transform = `translateY(${offset}px)`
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
        <video class="emoji-video" autoplay muted loop playsinline>
          <source :src="emojis" type="video/mp4" />
        </video>
      </div>

      <!-- RIGHT -->
      <div class="hero-right">
        <img class="party-vumpus" :src="partyVumpus" alt="PartyVumpus" />
        <h1>MAKE YOUR<br />GROUP CHATS<br />MORE FUN</h1>
        <p>
          Use custom emoji, stickers, soundboard effects and more to add your personality to your
          voice, video, or text chat. Set your avatar and a custom status, and write your own
          profile to show up in chat your way.
        </p>
      </div>
      <div>
        <img ref="eggEl" class="egg" :src="egg" alt="Egg" />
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

.hero {
  min-height: 100vh;
  background: radial-gradient(circle at 20% 30%, #20269a00, #1e1f6f 60%);
  background-image: url('@/assets/images/664f212db01d13abd533fda6_Texture 3.webp');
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

.egg {
  position: absolute;
  bottom: -60px;
  left: -120px;
  width: 220px;
  z-index: -1;
}

.emoji-video {
  max-width: 45.4375rem;
  height: auto;
  pointer-events: none; /* không cho click */
  border-radius: 100px;
}

.party-vumpus {
  position: absolute;
  z-index: -1;
  top: -90px;
  width: 150px;
  right: 120px;
}
</style>
