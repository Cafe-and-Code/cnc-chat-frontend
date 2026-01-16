<script setup>
import vumpus from '@/assets/images/6729dc6215aff5ed59997842_Wumpus — копия-p-500.webp'
import leaf from '@/assets/images/66263062e1fb458b0803dbe6_WUMPUS-pl.webp'
import caeFooter from '@/assets/images/675005dc03927e9683fcaaee_Footer.webp'
import bodyRobot from '@/assets/images/download.png'
import headerRobot from '@/assets/images/download (1).png'
</script>

<template>
  <section class="hero">
    <!-- background stars -->
    <div class="stars"></div>

    <!-- content -->
    <div class="hero-content">
      <h1>
        YOU CAN'T SCROLL ANYMORE.<br />
        BETTER GO CHAT.
      </h1>
    </div>
    <button class="btn btn-white">
      <svg width="24" height="24" viewBox="0 0 24 24" class="icon-2tQ9Jt">
        <g fill="currentColor">
          <path
            d="M17.707 10.708L16.293 9.29398L13 12.587V2.00098H11V12.587L7.70697 9.29398L6.29297 10.708L12 16.415L17.707 10.708Z"
          ></path>
          <path
            d="M18 18.001V20.001H6V18.001H4V20.001C4 21.103 4.897 22.001 6 22.001H18C19.104 22.001 20 21.103 20 20.001V18.001H18Z"
          ></path>
        </g>
      </svg>
      Download for Mac
    </button>

    <!-- characters -->
    <div class="hero-characters">
      <img class="caeFooter" :src="caeFooter" alt="CaeFooter" />
      <img class="vumpus" :src="vumpus" alt="Vumpus" />
      <img class="leaf" :src="leaf" alt="Leaf" />

      <img class="header-robot" :src="headerRobot" alt="HeaderRobot" />
      <img class="body-robot" :src="bodyRobot" alt="BodyRobot" />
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
  min-height: 10vh;
  background: radial-gradient(circle at 20% 30%, #5865f2, #1e1f6f 60%);
  background-image: url('@/assets/images/664f212db4cf28be9d091295_Texture 7.webp');
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  position: relative;
  overflow: visible;
}
.hero-content {
  font-family: 'Bensons Ginto Nord', Arial, sans-serif;
  z-index: 1;
  font-size: 1.5rem;
  line-height: 60px;
  font-weight: 700;
  margin-bottom: 50px;
}

.caeFooter {
  position: relative;
  z-index: 1;
  min-height: 325px;
  max-width: 64rem;
  top: 25px;
  margin-top: 70px;
}
.vumpus {
  position: absolute;
  z-index: 100;
  width: 21.5rem;
  top: 610px;
  right: 680px;
}

.leaf {
  position: absolute;
  z-index: 100;
  width: 21.5rem;
  top: 560px;
  right: 680px;
  animation: leafFloat 6s ease-in-out infinite;
}

.body-robot {
  position: absolute;
  z-index: 100;
  width: 8rem;
  bottom: 10px;
  left: 430px;
  transform: scaleX(-1);
}

.header-robot {
  position: absolute;
  z-index: 100;
  width: 8rem;
  bottom: 90px;
  left: 430px;
  transform: scaleX(-1);
}

@keyframes leafFloat {
  0% {
    transform: translateY(0) rotate(0deg);
  }

  25% {
    transform: translateY(-15px) rotate(25deg);
  }

  50% {
    transform: translateY(0) rotate(0deg);
  }
}

.btn {
  min-width: 262px;
  min-height: 65px;
  padding-top: 15px;
  padding-bottom: 15px;
  line-height: 26px;
  border-radius: 12px;
  padding: 14px 24px;
  font-size: 20px;
  font-weight: 900;
  border: none;
  cursor: pointer;
}

.btn-white {
  background: white;
  color: #23272a;
  display: flex;
  align-items: center;
}
.btn-white svg {
  margin-right: 8px;
}
</style>
