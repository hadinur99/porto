<template>
  <nav class="navbar is-fixed-top" role="navigation" aria-label="main navigation">
    <div class="navbar-brand">
      <a class="navbar-item" href="#hero">
        <strong>Hadi Nurdin</strong>
      </a>
      <a role="button" class="navbar-burger" aria-label="menu" aria-expanded="false" @click="toggleMenu">
        <span aria-hidden="true"></span>
        <span aria-hidden="true"></span>
        <span aria-hidden="true"></span>
      </a>
    </div>
    
    <div class="navbar-menu" :class="{ 'is-active': isMenuActive }">
      <div class="navbar-start">
        <a class="navbar-item" href="#about">About</a>
        <a class="navbar-item" href="#experience">Experience</a>
        <a class="navbar-item" href="#skills">Skills</a>
        <a class="navbar-item" href="#education">Education</a>
        <a class="navbar-item" href="#contact">Contact</a>
      </div>
      
      <div class="navbar-end">
        <div class="navbar-item">
          <div class="buttons">
            <button class="button is-light theme-toggle-btn" @click="$emit('theme-toggle')">
              <i :class="isDarkTheme ? 'fas fa-sun' : 'fas fa-moon'" style="color: var(--text-color);"></i>
            </button>
          </div>
        </div>
      </div>
    </div>
  </nav>
</template>

<script>
export default {
  name: 'Navbar',
  props: {
    isDarkTheme: Boolean
  },
  data() {
    return {
      isMenuActive: false
    }
  },
  methods: {
    toggleMenu() {
      this.isMenuActive = !this.isMenuActive
    },
    closeMenu() {
      this.isMenuActive = false
    }
  },
  mounted() {
    // Close menu when clicking on a link
    document.querySelectorAll('.navbar-item').forEach(link => {
      link.addEventListener('click', this.closeMenu)
    })
  },
  beforeUnmount() {
    document.querySelectorAll('.navbar-item').forEach(link => {
      link.removeEventListener('click', this.closeMenu)
    })
  }
}
</script>