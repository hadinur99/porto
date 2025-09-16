<template>
  <section id="contact" class="section">
    <div class="container">
      <h2 class="title is-2 has-text-centered mb-6 has-text-gradient">Contact Me</h2>
      <div class="columns is-variable is-8">
        <div class="column is-6">
          <div class="contact-form-card">
            <div class="card-header">
              <h3 class="title is-4">Send a Message</h3>
              <p class="subtitle">I'd love to hear from you</p>
            </div>
            <div class="card-content">
              <form @submit.prevent="submitForm">
                <div class="field">
                  <label class="label">Name</label>
                  <div class="control">
                    <input class="input" type="text" placeholder="Your name" v-model="form.name">
                  </div>
                </div>
                <div class="field">
                  <label class="label">Email</label>
                  <div class="control">
                    <input class="input" type="email" placeholder="Your email" v-model="form.email">
                  </div>
                </div>
                <div class="field">
                  <label class="label">Message</label>
                  <div class="control">
                    <textarea class="textarea" placeholder="Your message" v-model="form.message" rows="4"></textarea>
                  </div>
                </div>
                <div class="field">
                  <div class="control">
                    <button type="submit" class="button is-primary is-fullwidth">Send Message</button>
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
        <div class="column is-6">
          <div class="contact-info-card">
            <div class="card-header">
              <h3 class="title is-4">Direct Contact</h3>
              <p class="subtitle">Get in touch directly</p>
            </div>
            <div class="card-content">
              <div class="contact-info">
                <div class="contact-item">
                  <div class="contact-icon">
                    <i class="fas fa-envelope"></i>
                  </div>
                  <div class="contact-details">
                    <div class="contact-label">Email</div>
                    <div class="contact-value">hadinurdin99@gmail.com</div>
                  </div>
                </div>
                <div class="contact-item">
                  <div class="contact-icon">
                    <i class="fas fa-phone"></i>
                  </div>
                  <div class="contact-details">
                    <div class="contact-label">Phone</div>
                    <div class="contact-value">6289698678409</div>
                  </div>
                </div>
                <div class="contact-item">
                  <div class="contact-icon">
                    <i class="fas fa-map-marker-alt"></i>
                  </div>
                  <div class="contact-details">
                    <div class="contact-label">Location</div>
                    <div class="contact-value">Padalarang, Bandung Barat</div>
                  </div>
                </div>
              </div>
              <div class="social-links">
                <h4 class="title is-5 mb-4">Connect with me</h4>
                <div class="buttons is-centered">
                  <a href="https://bit.ly/hadi_linkedin" target="_blank" class="button is-linkedin">
                    <span class="icon">
                      <i class="fab fa-linkedin"></i>
                    </span>
                    <span>LinkedIn</span>
                  </a>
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
  name: 'ContactSection',
  data() {
    return {
      form: {
        name: '',
        email: '',
        message: ''
      }
    }
  },
  methods: {
    submitForm() {
      // In a real application, you would handle form submission here
      alert('Thank you for your message! This is a demo form.');
      this.resetForm();
    },
    resetForm() {
      this.form = {
        name: '',
        email: '',
        message: ''
      };
    }
  }
}
</script>
