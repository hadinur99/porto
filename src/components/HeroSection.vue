<template>
  <section id="hero" class="hero is-fullheight">
    <div class="hero-body">
      <div class="container has-text-centered">
        <figure class="image is-inline-block mb-5">
          <img class="hero-image" src="/public/img/hadi.jpg" alt="Profile Picture">
        </figure>
        <h1 class="title is-1 has-text-white">Hadi Nurdin</h1>
        <h2 class="subtitle is-3 has-text-white">Software Engineer</h2>
        <p class="has-text-white mb-5">Padalarang, Bandung Barat</p>
        <div class="buttons is-centered">
          <a href="#contact" class="button is-primary is-large">Contact Me</a>
          <a href="https://bit.ly/hadi_linkedin" target="_blank" class="button is-light is-large">
            <span class="icon">
              <i class="fab fa-linkedin"></i>
            </span>
            <span>LinkedIn</span>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero-image {
  width: 300px;
  height: 300px;
  object-fit: cover;
  border-radius: 50%;
}
</style>

<script>
export default {
  name: 'HeroSection'
}
</script>