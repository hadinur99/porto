<template>
  <section id="experience" class="section">
    <div class="container">
      <h2 class="title is-2 has-text-centered mb-6">Work Experience</h2>
      <div class="timeline">
        <div class="timeline-item" v-for="(job, index) in experiences" :key="index">
          <div class="timeline-marker is-icon">
            <i class="fas fa-briefcase"></i>
          </div>
          <div class="timeline-content">
            <div class="card">
              <div class="card-content">
                <p class="title is-4">{{ job.title }}</p>
                <p class="subtitle is-5">{{ job.company }} - {{ job.location }}</p>
                <p class="has-text-weight-bold">{{ job.period }}</p>
                <div class="content mt-4">
                  <ul>
                    <li v-for="(point, idx) in job.responsibilities" :key="idx">{{ point }}</li>
                  </ul>
                  <div class="mt-4">
                    <span class="tag is-primary mr-2 mb-2" v-for="(tech, idx) in job.techStack" :key="idx">{{ tech }}</span>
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
  name: 'ExperienceSection',
  data() {
    return {
      experiences: [
        {
          title: 'Full-Stack Developer',
          company: 'PT. Trisatria Persada Borneo',
          location: 'Balikpapan (remote)',
          period: 'September 2024 – Present',
          responsibilities: [
            'Architected system designs and data structures from scratch to align with client-specific requirements.',
            'Developed comprehensive quotation management features, enabling seamless CRUD operations and detailed reporting.',
            'Built a robust invoicing module with incoming and outgoing invoice functionalities, alongside summary and tracking features to streamline financial records.'
          ],
          techStack: ['Laravel', 'PHP', 'JavaScript', 'SCSS']
        },
        {
          title: 'Frontend Engineer',
          company: 'Paper.id',
          location: 'Jakarta, Indonesia',
          period: 'April 2022 – January 2024',
          responsibilities: [
            'Handle Medium to Large Enterprises Projects.',
            'Maintain Single and Bulk Stamp e-Meterai.',
            'Custom Document exchange Kopi Kenangan.',
            'Conducted maintenance and bug fixes for web applications.',
            'Develop a landing page for Virtual Credit Cards and a tracker for eligibility transactions on the transaction account.',
            'Collaborating with Product teams to seamlessly execute tasks.',
            'Worked closely with UI/UX and Backend engineer teams to ensure successful task delivery.'
          ],
          techStack: ['Angular', 'Vue', 'Ionic', 'TypeScript']
        },
        {
          title: 'Frontend Engineer',
          company: 'PT.Diesel Utama Indonesia',
          location: 'Jakarta, Indonesia',
          period: 'July 2021 – January 2022',
          responsibilities: [
            'Built Web Apps for internal needed, approach mobile-first design (responsive)',
            'Building stable and maintainable codebase using Angular.',
            'Implementing design by UI/UX team using Angular Material, CSS/SCSS.',
            'Creating new features, functionality and capability on the Apps using Angular TypeScript, GraphQL (apollo), NgRx (state management).',
            'Collaborate with Backend engineer team.',
            'Unit Testing (Karma, Jasmine).',
            'Performing bug fixes and code reviews.'
          ],
          techStack: ['Angular', 'TypeScript', 'GraphQL', 'NgRx', 'CSS/SCSS']
        },
        {
          title: 'Frontend Engineer',
          company: 'PT.Aksa Kirana Bangun Pertiwi',
          location: 'Jakarta, Indonesia',
          period: 'October 2019 – June 2021',
          responsibilities: [
            'Built e-Learning Web apps that support video and live Stream (3rd party) contents',
            'Built SEO friendly Web apps/landing-page for Digital marketing purposes',
            'Responsible to maintenance legacy/existence project',
            'Performing bug fixes and code reviews'
          ],
          techStack: ['PHP', 'Twig Symfony', 'JavaScript', 'VueJs', 'RESTful API']
        }
      ]
    }
  }
}
</script>

<style scoped>
.timeline {
  margin-left: 1rem;
}

.timeline-item {
  padding-left: 2rem;
  position: relative;
}

.timeline-item:not(:last-child) {
  padding-bottom: 2rem;
}

.timeline-item:not(:last-child)::before {
  content: '';
  position: absolute;
  left: 0.75rem;
  top: 2rem;
  bottom: 0;
  width: 2px;
  background-color: var(--border-color);
}

.timeline-marker {
  position: absolute;
  left: 0;
  top: 0.5rem;
}

.timeline-marker.is-icon {
  background-color: var(--primary-color);
  border: 3px solid var(--bg-color);
  border-radius: 50%;
  width: 2rem;
  height: 2rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.timeline-marker i {
  color: white;
  font-size: 0.9rem;
}

.timeline-content {
  padding-top: 0.5rem;
}

@media screen and (max-width: 768px) {
  .timeline {
    margin-left: 0.5rem;
  }
  
  .timeline-item {
    padding-left: 1.5rem;
  }
}
</style>