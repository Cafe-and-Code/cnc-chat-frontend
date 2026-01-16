<script setup>
import Header from './components/Header.vue'
import HomeDownload from './pages/home/HomeDownload.vue'
import HomeUploadEmoji from './pages/home/HomeUploadEmoji.vue'
import HomeLiveRoom from './pages/home/HomeLiveRoom.vue'
import HomePageNeedToCall from './pages/home/HomePageNeedToCall.vue'
import LineSlider from './pages/home/LineSlider.vue'
import HomePageAroundToChill from './pages/home/HomePageAroundToChill.vue'
import HomePageCallVideos from './pages/home/HomePageCallVideos.vue'
import HomePageFeatureIntro from './pages/home/HomePageFeatureIntro.vue'
import HomeDownloadForMac from './pages/home/HomeDownloadForMac.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <div class="app-bg">
    <Header />

    <HomeDownload />
    <HomeUploadEmoji />
    <HomeLiveRoom />
    <HomePageNeedToCall />
    <LineSlider />
    <HomePageAroundToChill />
    <HomePageCallVideos />
    <HomePageFeatureIntro />
    <HomeDownloadForMac />
    <Footer />
  </div>
</template>

<style>
.app-bg {
  min-height: 100vh;
  background: linear-gradient(120deg, #06091f 0%, #1b1fda 100%);
  color: white;
  overflow-x: hidden;
  /* position: relative; */
}
</style>
