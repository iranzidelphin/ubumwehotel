<script setup>
import { ref } from 'vue'

const formData = ref({
  name: '',
  email: '',
  message: ''
})

const submitForm = () => {
  alert('Thank you for your message! Our hotel team will get back to you shortly.')
  formData.value = { name: '', email: '', message: '' }
}
</script>

<template>
  <div class="contact">
    <div class="contact-content">
      <h1>Contact Ubumwe Hotel</h1>
      <p class="intro">Have questions about your reservation or need assistance? We're here to help make your stay perfect.</p>
      
      <div class="contact-grid">
        <div class="contact-info">
          <h3>Hotel Information</h3>
          <div class="info-item">
            <strong>Reservations:</strong>
            <p>0787061095</p>
          </div>
          <div class="info-item">
            <strong>Front Desk:</strong>
            <p>0787061095</p>
          </div>
          <div class="info-item">
            <strong>Email:</strong>
            <p>uwinezajemima9@gmail.com</p>
          </div>
          <div class="info-item">
            <strong>Address:</strong>
            <p>Rubavu Gisenyi</p>
          </div>
        </div>
        
        <div class="contact-form">
          <h3>Send Us a Message</h3>
          <form @submit.prevent="submitForm">
            <div class="form-group">
              <label for="name">Your Name</label>
              <input type="text" id="name" v-model="formData.name" required placeholder="Enter your name">
            </div>
            <div class="form-group">
              <label for="email">Email Address</label>
              <input type="email" id="email" v-model="formData.email" required placeholder="Enter your email">
            </div>
            <div class="form-group">
              <label for="message">Your Message</label>
              <textarea id="message" v-model="formData.message" required placeholder="How can we help you?" rows="5"></textarea>
            </div>
            <button type="submit" class="btn">Send Message</button>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.contact {
  max-width: 1200px;
  margin: 0 auto;
}

.contact-content {
  background: white;
  padding: 50px;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.contact h1 {
  text-align: center;
  margin-bottom: 20px;
  font-size: 2.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.intro {
  text-align: center;
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 40px;
  max-width: 800px;
  margin-left: auto;
  margin-right: auto;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 50px;
}

.contact-info h3,
.contact-form h3 {
  color: #667eea;
  margin-bottom: 25px;
  font-size: 1.5rem;
}

.info-item {
  margin-bottom: 20px;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 10px;
  border-left: 4px solid #667eea;
}

.info-item strong {
  display: block;
  color: #2c3e50;
  margin-bottom: 5px;
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.info-item p {
  color: #555;
  margin: 0;
  font-size: 1.1rem;
}

.contact-form form {
  display: flex;
  flex-direction: column;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  color: #2c3e50;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 12px 15px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
  font-family: inherit;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.form-group textarea {
  resize: vertical;
  min-height: 120px;
}

.btn {
  display: inline-block;
  padding: 12px 30px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  text-decoration: none;
  border-radius: 25px;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
  border: none;
  cursor: pointer;
  font-size: 1rem;
  align-self: flex-start;
  margin-top: 10px;
}

.btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.6);
}

@media (max-width: 768px) {
  .contact-content {
    padding: 30px 20px;
  }
  
  .contact h1 {
    font-size: 2rem;
  }
  
  .contact-grid {
    grid-template-columns: 1fr;
    gap: 30px;
  }
}
</style>
