<script setup>
import logoLight from '@/assets/images/67ece93be2524af5cf14dc1c_Logo-black-bg.svg'
</script>

<template>
  <!-- FIXED: Logo + Login -->
  <div class="fixed-bar">
    <div class="container fixed-inner">
      <div class="logo">
        <img :src="logoLight" alt="logo" />
      </div>

      <button class="login-btn">Log In</button>
    </div>
  </div>

  <!-- NORMAL HEADER: Menu -->
  <div class="header">
    <div class="container menu-container">
      <ul class="menu">
        <li>Download</li>
        <li>Nitro</li>
        <li>Discover</li>

        <li class="has-dropdown">Safety <span class="arrow">▾</span></li>
        <li class="has-dropdown">Quests <span class="arrow">▾</span></li>
        <li class="has-dropdown">Support <span class="arrow">▾</span></li>
        <li class="has-dropdown">Blog <span class="arrow">▾</span></li>
        <li class="has-dropdown">Developers <span class="arrow">▾</span></li>
        <li class="has-dropdown">Careers <span class="arrow">▾</span></li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
/* ===== FIXED BAR ===== */
.fixed-bar {
  position: fixed;
  top: 0;
  width: 100%;
  height: 100px;
  z-index: 200;
  pointer-events: none;
}

.fixed-inner {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  pointer-events: auto;
}

/* ===== HEADER (MENU ONLY) ===== */
.header {
  height: 100px;
  position: relative;
  z-index: 10;
  color: white;
}

/* ===== CONTAINER ===== */
.container {
  max-width: 1700px;
  margin: 0 auto;
  height: 100%;
  padding: 50px 10px;
}

/* center menu */
.menu-container {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* ===== LOGO ===== */
.logo {
  display: flex;
  align-items: center;
  cursor: pointer;
}

.logo img {
  height: 36px;
}

/* ===== MENU ===== */
.menu {
  display: flex;
  gap: 28px;
  list-style: none;
  font-weight: 500;
  font-size: 16px;
  font-family: Abcgintodiscord, sans-serif;
}

.menu li {
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 4px;
  font-weight: 600;
}

.menu li:hover {
  text-decoration: underline;
}

.arrow {
  font-size: 20px;
}

/* ===== LOGIN ===== */
.login-btn {
  background: white;
  color: #23272a;
  border: none;
  border-radius: 40px;
  padding: 10px 20px;
  font-weight: 900;
  cursor: pointer;
}

.login-btn:hover {
  opacity: 0.9;
}
</style>
