<style>
/* 🌐 Responsive Layout for AI Portfolio */
.portfolio-container {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
  min-height: 90vh;
}

/* 🧠 Left Content */
.portfolio-text {
  flex: 1;
  padding-right: 30px;
  min-width: 280px;
}

/* 🖼️ Right Image */
.portfolio-image {
  flex: 0 0 220px;
  text-align: right;
  position: sticky;
  top: 0;
  min-width: 180px;
}

.portfolio-image img {
  border-radius: 50%;
  width: 200px;
  box-shadow: 0px 4px 10px rgba(0,0,0,0.25);
  transition: transform 0.3s ease;
}

.portfolio-image img:hover {
  transform: scale(1.05);
}

/* 📱 Mobile Responsive */
@media (max-width: 768px) {
  .portfolio-container {
    flex-direction: column-reverse;
    align-items: center;
    text-align: center;
  }

  .portfolio-text {
    padding-right: 0;
  }

  .portfolio-image {
    position: static;
    text-align: center;
    margin-bottom: 20px;
  }

  .portfolio-image img {
    width: 160px;
  }
}

/* 🎨 Brand Colors */
.fa-github { color: #181717; }
.fa-linkedin { color: #0A66C2; }
.fa-kaggle { color: #20BEFF; }
.fa-facebook { color: #1877F2; }
.fa-youtube { color: #FF0000; }

/* 🔗 Social Links Layout (EXPLICIT TWO COLUMNS) */
.social-container {
  display: flex;
  gap: 40px;
}

.social-column {
  list-style: none;
  padding-left: 0;
}

.social-column li {
  font-size: 1.05rem;
  margin-bottom: 12px;
}

.social-column li i {
  font-size: 1.3rem;
  margin-right: 10px;
  vertical-align: middle;
}

.social-column li a {
  text-decoration: none;
}

/* 📱 Stack columns on mobile */
@media (max-width: 480px) {
  .social-container {
    flex-direction: column;
    align-items: center;
  }
}

</style>

<!-- Font Awesome CDN -->
<link
  rel="stylesheet"
  href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
/>

<div class="portfolio-container">

<!-- Left Side Content -->
<div class="portfolio-text">

<h1>👋 Hi, I'm <strong>Hussnain Ali</strong></h1>
<h3>🧬 Data Scientist | 🤖 AI Developer | 🌱 Researcher in Sustainable Agriculture</h3>

<p>
Welcome to my <strong>AI Portfolio</strong> — where technology meets sustainability.<br>
I design and develop intelligent systems using <strong>Machine Learning</strong>, <strong>Data Science</strong>, and <strong>Generative AI</strong> to create data-driven solutions that make a real-world impact.
</p>

<p>✨ 
🚀 <strong>Passionate about:</strong> Building models that learn from data and improve lives.</p>

<hr>

<h3>🔗 Quick Links</h3>

<div class="social-container">

  <!-- Column 1 -->
  <ul class="social-column">
    <li><i class="fa-brands fa-github"></i>
      <a href="https://github.com/Hussnainaliresearcher" target="_blank"><strong>GitHub</strong></a>
    </li>

    <li><i class="fa-brands fa-linkedin"></i>
      <a href="https://www.linkedin.com/in/hussnain-ali-7162b2344/" target="_blank"><strong>LinkedIn</strong></a>
    </li>

    <li><i class="fa-brands fa-kaggle"></i>
      <a href="https://www.kaggle.com/hussnainali92" target="_blank"><strong>Kaggle</strong></a>
    </li>
  </ul>

  <!-- Column 2 -->
  <ul class="social-column">
    <li><i class="fa-brands fa-facebook"></i>
      <a href="https://www.facebook.com/profile.php?id=61565773621321" target="_blank"><strong>Facebook</strong></a>
    </li>

    <li><i class="fa-brands fa-youtube"></i>
      <a href="https://www.youtube.com/@HussnainAliReasearcher" target="_blank"><strong>YouTube</strong></a>
    </li>
  </ul>

</div>

</div>

<!-- Right Side Image -->
<div class="portfolio-image">
  <img src="assets/images/profile.png" alt="My Photo">
</div>

</div>
