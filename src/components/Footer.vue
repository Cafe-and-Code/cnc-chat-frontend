<script setup>
import wordmark from '@/assets/images/67ac9b4644222140ae614b06_Wordmark.svg'
import logo from '@/assets/images/665786b8a93285bff36e194e_discord-mark-white 2.webp'
</script>

<template>
  <div class="discord-footer">
    <div class="footer-top">
      <!-- LEFT -->
      <div class="footer-left">
        <div class="logo">
          <img class="logo" :src="logo" alt="Logo" />
        </div>

        <div class="language">
          <p>Language</p>
          <select>
            <option>English</option>
            <option>Vietnamese</option>
          </select>
        </div>

        <div class="social">
          <p>Social</p>

          <div class="social-icons">
            <a href="#" aria-label="X">
              <img src="@/assets/images/65a4fe4237b6a1c4fa714f76_x.svg" alt="X" />
            </a>

            <a href="#" aria-label="Instagram">
              <img src="@/assets/images/65a4fe42d907d27f3dead7a0_instagram.svg" alt="Instagram" />
            </a>

            <a href="#" aria-label="Facebook">
              <img src="@/assets/images/65a4fe4173c1df8be608c8a2_facebook.svg" alt="Facebook" />
            </a>

            <a href="#" aria-label="YouTube">
              <img src="@/assets/images/65a4fe42d907d27f3dead7ad_youtube.svg" alt="YouTube" />
            </a>

            <a href="#" aria-label="TikTok">
              <img src="@/assets/images/65a4fe4152ae5860036dadf1_tiktok.svg" alt="TikTok" />
            </a>
          </div>
        </div>
      </div>

      <!-- RIGHT -->
      <div class="footer-links">
        <div class="col">
          <h4>Product</h4>
          <a>Download</a>
          <a>Nitro</a>
          <a>Status</a>
          <a>App Directory</a>
        </div>

        <div class="col">
          <h4>Company</h4>
          <a>About</a>
          <a>Jobs</a>
          <a>Brand</a>
          <a>Newsroom</a>
        </div>

        <div class="col">
          <h4>Resources</h4>
          <a>Support</a>
          <a>Safety</a>
          <a>Blog</a>
          <a>Creators</a>
          <a>Community</a>
          <a>Developers</a>
          <a>Quests</a>
          <a>Official 3rd Party Merch</a>
          <a>Feedback</a>
        </div>

        <div class="col">
          <h4>Policies</h4>
          <a>Terms</a>
          <a>Privacy</a>
          <a>Cookie Settings</a>
          <a>Guidelines</a>
          <a>Acknowledgements</a>
          <a>Licenses</a>
          <a>Company Information</a>
        </div>
      </div>
    </div>
    <div class="footer-brand">
      <img class="wordmark" :src="wordmark" alt="Wordmark" />
    </div>
  </div>
</template>

<style scoped>
@import url('https://fonts.cdnfonts.com/css/gg-sans-2');

.discord-footer {
  position: relative;
  background: linear-gradient(180deg, #404eed, #5865f2);
  background-image: url('@/assets/images/66ed4cf5fef3aff44b9269d0_Background (1).png');
  background-repeat: no-repeat;
  background-size: cover;
  color: #fff;
  display: flex;
  flex-flow: column;
  position: relative;
  padding-top: 80px;
  padding-left: 40px;
  padding-right: 40px;
}

/* TOP */
.footer-top {
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 64px;
}

/* LEFT */
.footer-left {
  grid-column: 1 / span 4;
}
.footer-left .logo img {
  width: 50px;
  margin-bottom: 20px;
}
.language select {
  width: 40%;
  padding: 20px 44px 20px 14px; /* chừa chỗ cho icon */
  border-radius: 18px;
  border: none;
  outline: none;
  background-color: rgba(255, 255, 255, 0.15);
  color: #fff;

  /* Ẩn icon mặc định của trình duyệt */
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;

  /* ICON */
  background-image: url('@/assets/images/66e2c5a476e29535c2465b24_Chevron Down.svg');
  background-repeat: no-repeat;
  background-position: right 14px center;
  background-size: 14px;
}

.language option {
  color: #000;
}

.language p {
  margin-bottom: 8px;
}

.social {
  margin-top: 20px;
}
.social p {
  margin-bottom: 8px;
}
.social-icons {
  display: flex;
  gap: 25px;
}

/* LINKS */
.footer-links {
  grid-column: 5 / span 8;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 80px;
}

.footer-links .col h4 {
  color: #b9bbff;
  margin-bottom: 16px;
  font-size: 16px;
  font-weight: 600;
}

.footer-links .col a {
  font-family: 'gg sans SemiBold', sans-serif;
  display: block;
  margin-bottom: 10px;
  font-size: 16px;
  cursor: pointer;
  opacity: 0.9;
  /* white-space: nowrap; */
}

.footer-links .col a:hover {
  text-decoration: underline;
}

.wordmark {
  margin-top: 40px;
  padding: 76px 40px 40px;
  max-width: 100%;
}
</style>
