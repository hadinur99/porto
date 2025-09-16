<template>
  <div id="app">
    <Navbar />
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
    // ContactSection,
    FooterSection,
  },
};
</script>

<style>
/* Import the external CSS file */
@import './assets/styles.css';
</style>
