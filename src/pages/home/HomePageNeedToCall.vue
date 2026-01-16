<script setup>
import boxImage from '@/assets/images/6729d519a38959fc5dcc329a_Box.webp'
import videos from '@/assets/videos/6257adef93867e50d84d30e2_683a317f73a44ea577535c09_Homepage_Hop-In_EN-transcode.mp4'
</script>

<template>
  <section class="hero">
    <div class="hero-card">
      <!-- LEFT -->
      <div class="hero-left">
        <video class="videos" autoplay muted loop playsinline>
          <source :src="videos" type="video/mp4" />
        </video>
      </div>

      <!-- RIGHT -->
      <div class="hero-right">
        <img class="box-image" :src="boxImage" alt="boxImage" />
        <h1>
          Hop in when<br />you're free,<br />no need to <br />
          call
        </h1>
        <p>
          Easily hop in and out of voice or text chats without having to call or invite anyone, so
          your party chat lasts before, during, and after your game session.
        </p>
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

.box-image {
  position: absolute;
  z-index: 1;
  top: -120px;
  width: 200px;
  right: 50px;
}

.hero {
  min-height: 100vh;
  background: radial-gradient(circle at 20% 30%, #5865f2, #1e1f6f 60%);
  background-image: url('@/assets/images/664f212b3ca3cdd172c0e940_Texture 4.webp');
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
  text-transform: uppercase;
}

.hero-right p {
  font-size: 1.25rem;
  line-height: 1.3;
  max-width: 380px;
  opacity: 0.9;
}
</style>
