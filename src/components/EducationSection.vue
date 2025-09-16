<template>
  <section id="education" class="section">
    <div class="container">
      <h2 class="is-2 has-text-centered mb-6 has-text-gradient">Education & Certifications</h2>
      <div class="columns is-variable is-8">
        <div class="column is-6">
          <div class="education-card">
            <div class="card-header">
              <div class="card-icon">
                <i class="fas fa-graduation-cap"></i>
              </div>
              <h3 class=" is-4">Education</h3>
            </div>
            <div class="card-content">
              <div class="education-item">
                <div class="school-name">UNIVERSITAS KOMPUTER INDONESIA</div>
                <div class="education-period">2014 - 2019</div>
                <div class="degree">Bachelor of Informatics Engineering</div>
                <div class="gpa">GPA: 3.11</div>
              </div>
            </div>
          </div>
        </div>
        <div class="column is-6">
          <div class="certification-card">
            <div class="card-header">
              <div class="card-icon">
                <i class="fas fa-certificate"></i>
              </div>
              <h3 class=" is-4">Certifications</h3>
            </div>
            <div class="card-content">
              <div class="certification-list">
                <div class="certification-item">
                  <div class="cert-name">Docker Fundamental</div>
                  <div class="cert-year">2018</div>
                </div>
                <div class="certification-item">
                  <div class="cert-name">Oracle SQL Fundamental</div>
                  <div class="cert-year">2018</div>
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
  name: 'EducationSection'
}
</script>
