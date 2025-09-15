<template>
  <section id="contact" class="section">
    <div class="container">
      <h2 class="title is-2 has-text-centered mb-6">Contact Me</h2>
      <div class="columns is-centered">
        <div class="column is-8-tablet is-6-desktop">
          <div class="card">
            <div class="card-content">
              <div class="content">
                <div class="field">
                  <label class="label" style="color: var(--text-color);">Name</label>
                  <div class="control">
                    <input class="input" type="text" placeholder="Your name">
                  </div>
                </div>
                <div class="field">
                  <label class="label" style="color: var(--text-color);">Email</label>
                  <div class="control">
                    <input class="input" type="email" placeholder="Your email">
                  </div>
                </div>
                <div class="field">
                  <label class="label" style="color: var(--text-color);">Message</label>
                  <div class="control">
                    <textarea class="textarea" placeholder="Your message"></textarea>
                  </div>
                </div>
                <div class="field is-grouped">
                  <div class="control">
                    <button class="button is-primary">Send Message</button>
                  </div>
                </div>
              </div>
              <hr>
              <div class="content has-text-centered">
                <p>
                  <strong style="color: var(--text-color);">Direct Contact:</strong>
                </p>
                <p style="color: var(--text-color-light);">
                  <i class="fas fa-envelope mr-2"></i> hadinurdin99@gmail.com
                </p>
                <p style="color: var(--text-color-light);">
                  <i class="fas fa-phone mr-2"></i> 6289698678409
                </p>
                <p style="color: var(--text-color-light);">
                  <i class="fas fa-map-marker-alt mr-2"></i> Padalarang, Bandung Barat
                </p>
                <div class="buttons is-centered mt-4">
                  <a href="https://bit.ly/hadi_linkedin" target="_blank" class="button is-link">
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
  name: 'ContactSection'
}
</script>