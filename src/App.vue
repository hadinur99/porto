<template>
  <div id="app" :class="{ 'dark-theme': isDarkTheme }">
    <Navbar @theme-toggle="toggleTheme" :is-dark-theme="isDarkTheme" />
    <HeroSection />
    <AboutSection />
    <ExperienceSection />
    <SkillsSection />
    <EducationSection />
    <ContactSection />
    <FooterSection />
  </div>
</template>

<script>
import Navbar from "./components/Navbar.vue";
import HeroSection from "./components/HeroSection.vue";
import AboutSection from "./components/AboutSection.vue";
import ExperienceSection from "./components/ExperienceSection.vue";
import SkillsSection from "./components/SkillsSection.vue";
import EducationSection from "./components/EducationSection.vue";
import ContactSection from "./components/ContactSection.vue";
import FooterSection from "./components/FooterSection.vue";

export default {
  name: "App",
  components: {
    Navbar,
    HeroSection,
    AboutSection,
    ExperienceSection,
    SkillsSection,
    EducationSection,
    ContactSection,
    FooterSection,
  },
  data() {
    return {
      isDarkTheme: false,
    };
  },
  methods: {
    toggleTheme() {
      this.isDarkTheme = !this.isDarkTheme;
      localStorage.setItem("darkTheme", this.isDarkTheme);
    },
  },
  mounted() {
    // Check for saved theme preference or respect OS preference
    const savedTheme = localStorage.getItem("darkTheme");
    if (savedTheme !== null) {
      this.isDarkTheme = savedTheme === "true";
    } else {
      this.isDarkTheme =
        window.matchMedia &&
        window.matchMedia("(prefers-color-scheme: dark)").matches;
    }
  },
};
</script>

<style>
:root {
  /* Base colors */
  --bg-color: #ffffff;
  --text-color: #363636;
  --text-color-light: #4a4a4a;
  --text-color-lighter: #7a7a7a;
  --text-color-inverted: #ffffff;
  --card-bg: #f5f5f5;
  --border-color: #dbdbdb;

  /* Theme colors */
  --primary-color: #3273dc;
  --secondary-color: #23d160;
  --accent-color: #ff3860;
  --hero-bg: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);

  /* Layout */
  --section-padding: 3rem 1.5rem;
  --box-shadow: 0 2px 15px rgba(10, 10, 10, 0.1);
}

.dark-theme {
  /* Base colors */
  --bg-color: #1a1a1a;
  --text-color: #f5f5f5;
  --text-color-light: #e1e1e1;
  --text-color-lighter: #b5b5b5;
  --text-color-inverted: #1a1a1a;
  --card-bg: #2d2d2d;
  --border-color: #444444;

  /* Theme colors */
  --primary-color: #4a89dc;
  --secondary-color: #2ecc71;
  --accent-color: #ff6b6b;
  --hero-bg: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
  --box-shadow: 0 2px 15px rgba(0, 0, 0, 0.5);
}

html {
  scroll-behavior: smooth;
}

body {
  background-color: var(--bg-color);
  color: var(--text-color);
  transition: background-color 0.3s, color 0.3s;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  line-height: 1.6;
}

/* Section styling */
section {
  padding: var(--section-padding);
}

section:nth-child(even) {
  background-color: var(--card-bg);
}

/* Card styling with Bulma enhancement */
.card {
  background-color: var(--card-bg);
  border-radius: 8px;
  box-shadow: var(--box-shadow);
  transition: all 0.3s ease;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 25px rgba(10, 10, 10, 0.2);
}

.card-content {
  flex-grow: 1;
}

/* Typography */
.title,
.subtitle {
  color: var(--text-color);
  transition: color 0.3s;
  font-weight: 600;
}

.title.is-spaced + .subtitle {
  margin-top: 1rem;
}

.title:not(.is-spaced) + .subtitle {
  margin-top: 0.5rem;
}

.subtitle {
  color: var(--text-color-light);
}

.content {
  color: var(--text-color);
  transition: color 0.3s;
}

.content p,
.content li {
  color: var(--text-color-light);
}

.content small,
.content .is-size-7 {
  color: var(--text-color-lighter);
}

/* Hero section */
.hero {
  background: var(--hero-bg);
  transition: background 0.3s;
  position: relative;
}

.hero.is-fullheight {
  min-height: 100vh;
}

/* Navigation */
.navbar {
  background-color: var(--card-bg);
  border-bottom: 1px solid var(--border-color);
  transition: all 0.3s ease;
  box-shadow: 0 2px 5px rgba(10, 10, 10, 0.1);
  position: sticky;
  top: 0;
  z-index: 30;
}

.navbar-item,
.navbar-link {
  color: var(--text-color);
  transition: color 0.3s;
  font-weight: 500;
}

.navbar-item:hover {
  color: var(--primary-color);
  background-color: transparent !important;
}

.navbar-burger span {
  background-color: var(--text-color);
}

/* Footer */
.footer {
  background-color: var(--card-bg);
  border-top: 1px solid var(--border-color);
  transition: background-color 0.3s, border-color 0.3s;
  padding: 3rem 1.5rem;
}

/* Links */
a {
  color: var(--primary-color);
  transition: color 0.3s;
}

a:hover {
  color: var(--secondary-color);
}

/* Tags */
.tag {
  background-color: var(--primary-color);
  color: white;
  transition: all 0.3s;
  border-radius: 4px;
  font-weight: 500;
}

.tag:hover {
  background-color: var(--secondary-color);
  transform: scale(1.05);
}

/* Buttons */
.button {
  background-color: var(--primary-color);
  color: var(--text-color-inverted);
  border: none;
  transition: all 0.3s ease;
  border-radius: 4px;
  font-weight: 500;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.button:hover {
  background-color: var(--secondary-color);
  color: var(--text-color-inverted);
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.button.is-outlined {
  background-color: transparent;
  border: 2px solid var(--primary-color);
  color: var(--primary-color);
}

.button.is-outlined:hover {
  background-color: var(--primary-color);
  color: var(--text-color-inverted);
}

.button.is-light {
  background-color: var(--card-bg);
  color: var(--text-color);
}

.button.is-light:hover {
  background-color: var(--border-color);
  color: var(--text-color);
}

/* Container for the app */
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Form elements */
.input,
.textarea,
.select select {
  background-color: var(--bg-color);
  color: var(--text-color);
  border-color: var(--border-color);
  transition: all 0.3s ease;
}

/* Theme toggle button */
.theme-toggle-btn {
  background-color: var(--card-bg);
  color: var(--text-color);
  border: 1px solid var(--border-color);
  transition: all 0.3s ease;
}

.theme-toggle-btn:hover {
  background-color: var(--border-color);
  transform: rotate(15deg);
}

.input:focus,
.textarea:focus,
.select select:focus {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 0.125em rgba(50, 115, 220, 0.25);
}

.input::placeholder,
.textarea::placeholder {
  color: var(--text-color-lighter);
}

.label {
  color: var(--text-color);
}

/* Animation classes */
.fade-in {
  animation: fadeIn 0.8s ease-in-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
