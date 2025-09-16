<template>
  <section id="about" class="section">
    <div class="container">
      <h2 class=" has-text-centered mb-6 has-text-gradient">About Me</h2>
      <div class="columns is-variable is-8">
        <div class="column is-5">
          <div class="about-image-container">
            <figure class="image">
              <img src="/public/img/hadi.jpg" alt="Profile Picture" class="about-image">
            </figure>
          </div>
        </div>
        <div class="column is-7">
          <div class="card about-card">
            <div class="card-content">
              <div class="content">
                <div class="about-text">
                  <p class="about-paragraph">
                    <span class="highlight">Versatile Full Stack Developer</span> with 5 years of experience delivering robust and scalable web solutions for a range of industries. Skilled in both frontend and backend development, I specialize in building complete applications from concept to deployment.
                  </p>
                  <p class="about-paragraph">
                    Experienced in managing Medium to Large Enterprise projects, I thrive in cross-functional teams, collaborating closely with UI/UX designers and backend engineers to create seamless, high-performance digital products.
                  </p>
                  <p class="about-paragraph">
                    Passionate about writing clean, maintainable code and delivering user-centric, impactful web applications.
                  </p>
                </div>
                <div class="about-highlights">
                  <div class="highlight-item">
                    <span class="icon">
                      <i class="fas fa-code"></i>
                    </span>
                    <span>Clean Code</span>
                  </div>
                  <div class="highlight-item">
                    <span class="icon">
                      <i class="fas fa-users"></i>
                    </span>
                    <span>Team Player</span>
                  </div>
                  <div class="highlight-item">
                    <span class="icon">
                      <i class="fas fa-lightbulb"></i>
                    </span>
                    <span>Problem Solver</span>
                  </div>
                </div>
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
  name: 'AboutSection'
}
</script>