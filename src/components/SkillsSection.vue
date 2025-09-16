<template>
  <section id="skills" class="section">
    <div class="container">
      <h2 class="is-2 has-text-centered mb-6 has-text-gradient">Skills</h2>
      <div class="skills-container">
        <div class="skills-grid">
          <div class="skill-card" v-for="(skill, index) in skills" :key="index">
            <div class="skill-icon">
              <i :class="skill.icon"></i>
            </div>
            <h3 class="skill-name">{{ skill.name }}</h3>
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
