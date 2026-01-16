<script setup>
import heroCharacters from '@/assets/images/68407334ccf9aeca71903bab_home-new.webp'
import heroGirl from '@/assets/images/683e0f99bf66ed8e1d55ff2c_Leaning Girl 03 (1).webp'
import heroBoy from '@/assets/images/683dd52d4c9254eada79dd11_Discord Boy.webp'
import wumpus from '@/assets/images/662630272724e61320fb7ee2_WUMPUS.webp'
import leafWumpus from '@/assets/images/66263062e1fb458b0803dbe6_WUMPUS-pl.webp'
import clyde from '@/assets/images/6641da5484ffb72b9ad73f01_Clyde.webp'
import shadow from '@/assets/images/6641da60031c61b5df8ff50b_Clyde-Shadow.webp'
import theCrown from '@/assets/images/67289e5f46184d64b999a971_Set 1 10.webp'
import theCup from '@/assets/images/6728a56d43ac167d70bfb953_Set 1 14.webp'
</script>

<template>
  <section class="hero">
    <div class="hero-container">
      <!-- LEFT: TEXT -->
      <div class="hero-text">
        <h1>
          Group chat<br />
          that’s all<br />
          fun & games
        </h1>

        <p>
          Discord is great for playing games and chilling with friends, or even building a worldwide
          community. Customize your own space to talk, play, and hang out.
        </p>
        <img class="the-crown" :src="theCrown" alt="The Crown" />
      </div>

      <!-- RIGHT: IMAGE -->
      <div class="hero-image">
        <div class="hero-image-container">
          <img class="hero-characters" :src="heroCharacters" alt="Characters" />
          <img class="hero-girl" :src="heroGirl" alt="heroGirl" />

          <img class="hero-wumpus" :src="wumpus" alt="Wumpus" />
          <img class="hero-leaf-wumpus" :src="leafWumpus" alt="Leaf Wumpus" />

          <img class="hero-clyde" :src="clyde" alt="Clyde" />
          <img class="shadow-clyde" :src="shadow" alt="Shadow Clyde" />

          <img class="hero-boy" :src="heroBoy" alt="heroBoy" />

          <img class="the-cup" :src="theCup" alt="The Cup" />
        </div>
      </div>
    </div>
    <div class="hero-actions">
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
        <div>Download for Mac</div>
      </button>

      <button class="btn btn-dark">Open Discord in your browser</button>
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

.hero-image {
  position: relative;
  margin-left: auto;
}

.hero-image-container {
  position: relative; /* MỐC */
  width: fit-content;
}

.hero-characters {
  max-width: 600px;
  height: auto;
  display: block;
}

.hero-girl {
  position: absolute;
  bottom: 10px;
  left: -140px;
  width: 10.5rem;
  z-index: 2;
}
.hero-boy {
  position: absolute;
  bottom: 30px;
  left: 480px;
  width: 10.5rem;
  z-index: 2;
}

.hero-wumpus {
  position: absolute;
  bottom: 5px;
  left: 200px;
  width: 10.5rem;
  z-index: 2;
}

.hero-leaf-wumpus {
  position: absolute;
  bottom: 130px;
  left: 220px;
  width: 140px;
  z-index: 2;
  transform-origin: center center;
  animation: tiltLeft 4s ease-in-out infinite;
  will-change: transform;
}
@keyframes tiltLeft {
  0% {
    transform: rotate(0deg);
  }

  50% {
    transform: rotate(45deg);
  }

  100% {
    transform: rotate(0deg);
  }
}

.hero-clyde {
  position: absolute;
  bottom: 20px;
  left: -10px;
  width: 3.6rem;
  z-index: 2;
  animation: floatClyde 6s ease-in-out infinite;
  will-change: transform;
}

@keyframes floatClyde {
  0% {
    transform: translateY(0) rotate(1deg);
  }
  50% {
    transform: translateY(-15px) rotate(-1deg);
  }
  100% {
    transform: translateY(0) rotate(1deg);
  }
}

.shadow-clyde {
  position: absolute;
  bottom: 10px;
  left: -10px;
  width: 3.6rem;
}
.the-cup {
  position: absolute;
  top: 120px;
  width: 8rem;
  left: 550px;
  animation: floatcrown 6s ease-in-out infinite;
  will-change: transform;
}

.the-crown {
  position: absolute;
  top: 50px;
  width: 13rem;
  left: 550px;
  animation: tiltLeft 6s ease-in-out infinite;
  will-change: transform;
}
@keyframes floatcrown {
  0% {
    transform: translateY(0) rotate(1deg);
  }
  50% {
    transform: translateY(-15px) rotate(-1deg);
  }
  100% {
    transform: translateY(0) rotate(1deg);
  }
}

.hero {
  min-height: 8vh;
  background: radial-gradient(circle at top, #404eed, #1b1fda 40%, #0b0e2a 100%);
  background-image: url(@/assets/images/664c33e0f20d14f69f999b5b_Texture\ Headline.webp);
  color: white;
  /* overflow: hidden; */
  margin-bottom: 10px;
  padding-bottom: 7rem;
}

.hero-container {
  max-width: 1300px;
  margin: 0 auto;
  padding: 10px 50px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 60px;
}

/* LEFT */
.hero-text {
  max-width: 30.7rem;
}

.hero-text h1 {
  font-family: 'Bensons Ginto Nord', Arial, sans-serif;
  font-size: 3rem;
  font-weight: 700;
  text-transform: uppercase;
  line-height: 0.9;
  letter-spacing: -0.02em;
  margin-bottom: 24px;
  color: #fff;
}

.hero-text p {
  /* font-family: 'Bensons Ginto Nord', Arial, sans-serif; */
  font-size: 1.25rem;
  line-height: 1.3;
  margin-bottom: 32px;
}

/* BUTTONS */
.hero-actions {
  display: flex;
  justify-content: center;
  gap: 16px;
  flex-wrap: wrap;
  margin-top: 80px;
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

.btn-dark {
  background: #5865f2;
  color: white;
}

/* RESPONSIVE */
@media (max-width: 1024px) {
  .hero-container {
    flex-direction: column;
    text-align: center;
  }

  .hero-text h1 {
    font-size: 44px;
  }
}
</style>
