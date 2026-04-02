<script setup>
import { ref } from 'vue'
</script>

<template>
  <div class="about">
    <div class="about-content">
      <h1>About Ubumwe Hotel</h1>
      <p class="intro">Welcome to Ubumwe Hotel, where luxury meets exceptional hospitality. We are dedicated to providing our guests with unforgettable experiences.</p>
      
      <div class="about-grid">
        <div class="about-card">
          <h3>Our Story</h3>
          <p>Established with a vision to redefine hospitality, Ubumwe Hotel has been a beacon of luxury and comfort for travelers from around the world.</p>
        </div>
        <div class="about-card">
          <h3>Our Mission</h3>
          <p>To provide exceptional service, luxurious accommodations, and memorable experiences that exceed our guests' expectations.</p>
        </div>
        <div class="about-card">
          <h3>Our Promise</h3>
          <p>Every detail is carefully curated to ensure your stay is perfect, from our elegant rooms to our world-class dining and spa services.</p>
        </div>
      </div>
      
      <div class="team-section">
        <h2>Our Team</h2>
        <p>Meet our dedicated staff committed to making your stay extraordinary.</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.about {
  max-width: 1200px;
  margin: 0 auto;
}

.about-content {
  background: white;
  padding: 50px;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.about h1 {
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

.about-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
  margin-bottom: 50px;
}

.about-card {
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  padding: 30px;
  border-radius: 15px;
  transition: transform 0.3s ease;
  border: 2px solid transparent;
}

.about-card:hover {
  transform: translateY(-5px);
  border-color: #667eea;
  box-shadow: 0 10px 30px rgba(102, 126, 234, 0.2);
}

.about-card h3 {
  color: #667eea;
  margin-bottom: 15px;
  font-size: 1.5rem;
}

.about-card p {
  color: #555;
  line-height: 1.6;
  margin: 0;
}

.team-section {
  text-align: center;
  padding: 40px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15px;
  color: white;
}

.team-section h2 {
  color: white;
  margin-bottom: 15px;
  font-size: 2rem;
}

.team-section p {
  color: rgba(255, 255, 255, 0.9);
  font-size: 1.1rem;
  margin: 0;
}

@media (max-width: 768px) {
  .about-content {
    padding: 30px 20px;
  }
  
  .about h1 {
    font-size: 2rem;
  }
  
  .about-grid {
    grid-template-columns: 1fr;
  }
}
</style>
