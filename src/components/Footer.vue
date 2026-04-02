<script setup>
import { ref } from 'vue'
</script>

<template>
  <footer>
    <div class="footer-content">
      <div class="footer-section">
        <h4>Ubumwe Hotel</h4>
        <p>Experience luxury, comfort, and exceptional hospitality. Your perfect stay awaits at Ubumwe Hotel.</p>
      </div>
      <div class="footer-sec">
        <h4>Quick Links</h4>
        <router-link to="/">Home</router-link> <br>
        <router-link to="/about">About Us</router-link> <br>
        <router-link to="/contact">Contact</router-link> <br>
        <router-link to="/registration">Register</router-link>
      </div>
      <div class="foo">
        <h4>Connect With Us</h4>
        <div class="social-links">
          <a href="https://facebook.com" target="_blank" class="social-link">Facebook</a> <br>
          <a href="https://instagram.com" target="_blank" class="social-link">Instagram</a> <br>
          <a href="https://twitter.com" target="_blank" class="social-link">Twitter</a> <br>
          <a href="https://linkedin.com" target="_blank" class="social-link">LinkedIn</a>
        </div>
      </div>
    </div>
    <div class="footer-bottom">
      <p>&copy; 2024 Ubumwe Hotel. All rights reserved.</p>
    </div>
  </footer>
</template>

<style scoped>
footer {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 60px 40px 30px;
  color: white;
  margin-top: auto;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 40px;
  margin-bottom: 40px;
}

.footer-section h4,
.footer-sec h4,
.foo h4 {
  font-size: 1.3rem;
  margin-bottom: 20px;
  color: white;
  position: relative;
  padding-bottom: 10px;
}

.footer-section h4::after,
.footer-sec h4::after,
.foo h4::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: 0;
  width: 50px;
  height: 3px;
  background: rgba(255, 255, 255, 0.5);
  border-radius: 2px;
}

.footer-section p {
  color: rgba(255, 255, 255, 0.9);
  line-height: 1.6;
  margin: 0;
}

.footer-sec a,
.foo a {
  color: rgba(255, 255, 255, 0.9);
  text-decoration: none;
  display: inline-block;
  margin-bottom: 10px;
  transition: all 0.3s ease;
  padding: 5px 0;
}

.footer-sec a:hover,
.foo a:hover {
  color: white;
  transform: translateX(5px);
}

.social-links {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.social-link {
  display: inline-block;
  padding: 8px 15px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  transition: all 0.3s ease;
}

.social-link:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateX(5px);
}

.footer-bottom {
  border-top: 1px solid rgba(255, 255, 255, 0.2);
  padding-top: 30px;
  text-align: center;
}

.footer-bottom p {
  color: rgba(255, 255, 255, 0.8);
  margin: 0;
  font-size: 0.9rem;
}

@media (max-width: 768px) {
  footer {
    padding: 40px 20px 20px;
  }
  
  .footer-content {
    grid-template-columns: 1fr;
    gap: 30px;
    text-align: center;
  }
  
  .footer-section h4::after,
  .footer-sec h4::after,
  .foo h4::after {
    left: 50%;
    transform: translateX(-50%);
  }
  
  .social-links {
    align-items: center;
  }
}
</style>
