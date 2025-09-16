<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <div class="footer-brand">
          <div class="brand-name">HN</div>
          <div class="brand-tagline">Full Stack Developer</div>
        </div>
        <div class="footer-links">
          <div class="footer-section">
            <h4 class="footer-title">Quick Links</h4>
            <ul class="footer-menu">
              <li><a href="#hero" class="footer-link">Home</a></li>
              <li><a href="#about" class="footer-link">About</a></li>
              <li><a href="#experience" class="footer-link">Experience</a></li>
              <li><a href="#skills" class="footer-link">Skills</a></li>
              <li><a href="#contact" class="footer-link">Contact</a></li>
            </ul>
          </div>
          <div class="footer-section">
            <h4 class="footer-title">Connect</h4>
            <div class="social-icons">
              <a href="https://bit.ly/hadi_nurdin" target="_blank" class="social-icon">
                <i class="fab fa-linkedin"></i>
              </a>
            </div>
          </div>
        </div>
      </div>
      <div class="footer-bottom">
        <div class="copyright">
          © {{ new Date().getFullYear() }} Hadi Nurdin. All rights reserved.
        </div>
        <div class="made-with">
          Made with <i class="fas fa-heart heart-icon"></i> using Vue.js
        </div>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'FooterSection'
}
</script>
