<template>
  <section id="skills" class="section">
    <div class="container">
      <h2 class="title is-2 has-text-centered mb-6">Skills</h2>
      <div class="columns is-multiline">
        <div class="column is-6-tablet is-4-desktop" v-for="(skill, index) in skills" :key="index">
          <div class="card h-100">
            <div class="card-content">
              <div class="has-text-centered">
                <span class="icon is-large">
                  <i :class="skill.icon"></i>
                </span>
                <h3 class="title is-5 mt-3">{{ skill.name }}</h3>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'SkillsSection',
  data() {
    return {
      skills: [
        { name: 'Angular', icon: 'fab fa-angular fa-3x' },
        { name: 'VueJs', icon: 'fab fa-vuejs fa-3x' },
        { name: 'React', icon: 'fab fa-react fa-3x' },
        { name: 'TypeScript', icon: 'fab fa-js-square fa-3x' },
        { name: 'JavaScript ES6', icon: 'fab fa-js fa-3x' },
        { name: 'CSS/SCSS/Tailwind', icon: 'fab fa-css3-alt fa-3x' },
        { name: 'GraphQL', icon: 'fas fa-project-diagram fa-3x' },
        { name: 'RESTful API', icon: 'fas fa-code fa-3x' },
        { name: 'GIT', icon: 'fab fa-git-alt fa-3x' },
        { name: 'Clear Communication', icon: 'fas fa-comments fa-3x' },
        { name: 'Innovative problem-solving', icon: 'fas fa-lightbulb fa-3x' },
        { name: 'PHP', icon: 'fab fa-php fa-3x' }
      ]
    }
  }
}
</script>

<style scoped>
.h-100 {
  height: 100%;
}
</style>