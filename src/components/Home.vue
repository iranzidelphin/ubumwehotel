<script setup>
import { ref } from 'vue'
</script>

<template>
<marquee><h1>Welcome to Ubumwe Hotel - Your Perfect Stay Awaits</h1></marquee>
  <div class="home">
    <div class="hero">
      <h1>Welcome to Ubumwe Hotel</h1>
      <p class="hero-text">Experience luxury, comfort, and exceptional hospitality in the heart of the city</p>
      <router-link to="/about" class="btn">Discover More</router-link>
    </div>
    
    <div class="features">
      <div class="feature-card">
        <h3>Luxury Accommodations</h3>
        <p>Elegantly designed rooms and suites with premium amenities for your ultimate comfort and relaxation.</p>
      </div>
      <div class="feature-card">
        <h3>Fine Dining</h3>
        <p>Savor exquisite cuisine at our award-winning restaurants, featuring local and international delicacies.</p>
      </div>
      <div class="feature-card">
        <h3>World-Class Service</h3>
        <p>Our dedicated staff provides personalized attention to ensure every moment of your stay is memorable.</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.home {
  max-width: 1200px;
  margin: 0 auto;
}

marquee {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 10px;
  margin-bottom: 20px;
  border-radius: 10px;
}

marquee h1 {
  margin: 0;
  font-size: 1.5rem;
}

.hero {
  text-align: center;
  padding: 60px 20px;
  background: white;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  margin-bottom: 40px;
}

.hero h1 {
  font-size: 3rem;
  margin-bottom: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-text {
  font-size: 1.3rem;
  color: #666;
  margin-bottom: 30px;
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
}

.btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.6);
}

.features {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.feature-card {
  border: 2px solid #e0e0e0;
  border-radius: 15px;
  padding: 30px;
  height: 200px;
  background: white;
  transition: all 0.3s ease;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
}

.feature-card:hover {
  border-color: #667eea;
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(102, 126, 234, 0.2);
}

.feature-card h3 {
  color: #667eea;
  margin-bottom: 15px;
  font-size: 1.4rem;
}

.feature-card p {
  color: #555;
  line-height: 1.6;
  margin: 0;
}

@media (max-width: 768px) {
  .features {
    grid-template-columns: 1fr;
  }
  
  .hero h1 {
    font-size: 2rem;
  }
}
</style>
