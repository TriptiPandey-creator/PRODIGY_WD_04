# PRODIGY_WD_04
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tripti Pandey | Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:'Poppins',sans-serif;
  scroll-behavior:smooth;
}

body{
  background: linear-gradient(135deg, #fdfcff, #e8f0ff);
  color:#333;
  position:relative;
  overflow-x:hidden;
}

/* Background glowing blobs */
body::before,
body::after{
  content:"";
  position:absolute;
  width:400px;
  height:400px;
  border-radius:50%;
  filter:blur(120px);
  z-index:-1;
}

body::before{
  background:#c7d2fe;
  top:-100px;
  left:-100px;
}

body::after{
  background:#fbcfe8;
  bottom:-100px;
  right:-100px;
}

/* Navbar */
nav{
  position:fixed;
  width:100%;
  padding:20px 60px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  background:rgba(255,255,255,0.7);
  backdrop-filter:blur(10px);
  box-shadow:0 5px 25px rgba(0,0,0,0.05);
  z-index:1000;
}

nav h2{
  font-weight:700;
  color:#444;
}

nav ul{
  list-style:none;
  display:flex;
  gap:30px;
}

nav a{
  text-decoration:none;
  color:#555;
  font-weight:500;
  transition:0.3s;
}

nav a:hover{
  color:#0A66C2;
}

/* Sections */
section{
  min-height:100vh;
  padding:120px 20px 80px;
  display:flex;
  justify-content:center;
  align-items:center;
}

.container{
  max-width:1100px;
  width:90%;
  text-align:center;
}

/* Home */
.home img{
  width:170px;
  height:170px;
  border-radius:50%;
  object-fit:cover;
  box-shadow:0 15px 40px rgba(0,0,0,0.1);
  margin-bottom:25px;
}

.home h1{
  font-size:42px;
  margin-bottom:10px;
  color:#222;
}

.home h3{
  color:#0A66C2;
  font-weight:500;
  margin-bottom:20px;
}

.home p{
  max-width:600px;
  margin:auto;
  line-height:1.8;
  color:#555;
}

/* Buttons */
.btn{
  display:inline-block;
  margin-top:30px;
  padding:12px 28px;
  border-radius:30px;
  text-decoration:none;
  font-weight:600;
  transition:0.3s;
  margin-right:10px;
}

.github{
  background:#24292e;
  color:white;
}

.github:hover{
  background:black;
  transform:translateY(-4px);
}

.linkedin{
  background:#0A66C2;
  color:white;
}

.linkedin:hover{
  background:#004182;
  transform:translateY(-4px);
}

/* Glass Cards */
.card{
  background:rgba(255,255,255,0.75);
  backdrop-filter:blur(12px);
  padding:50px;
  border-radius:20px;
  box-shadow:0 20px 50px rgba(0,0,0,0.08);
}

.card h2{
  margin-bottom:20px;
  font-size:30px;
  color:#222;
}

/* Skills */
.skills-list{
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:20px;
  margin-top:30px;
}

.skill{
  padding:12px 25px;
  border-radius:30px;
  background:#f1f3f6;
  transition:0.3s;
}

.skill:hover{
  background:#0A66C2;
  color:white;
  transform:scale(1.1);
}

/* Projects */
.projects{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:30px;
  margin-top:40px;
}

.project-card{
  padding:25px;
  border-radius:15px;
  background:white;
  transition:0.3s;
  box-shadow:0 10px 30px rgba(0,0,0,0.05);
}

.project-card:hover{
  transform:translateY(-8px);
  box-shadow:0 20px 40px rgba(0,0,0,0.1);
}

.project-card h4{
  margin-bottom:10px;
  color:#0A66C2;
}

footer{
  text-align:center;
  padding:25px;
  background:rgba(255,255,255,0.7);
  backdrop-filter:blur(10px);
  box-shadow:0 -5px 20px rgba(0,0,0,0.05);
}

@media(max-width:768px){
  nav{
    padding:20px;
  }
  .home h1{
    font-size:30px;
  }
}
</style>
</head>

<body>

<nav>
  <h2>Tripti</h2>
  <ul>
    <li><a href="#home">Home</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="https://www.linkedin.com/in/tripti-pandey-intern-at-prodigy-infotech-web-development-bb0469335/" target="_blank">LinkedIn</a></li>
  </ul>
</nav>

<section id="home" class="home">
  <div class="container">
    <img src="your-photo.png" alt="Tripti">
    <h1>Tripti Pandey</h1>
    <h3>CS Engineering Student</h3>
    <p>
      Passionate web developer building responsive and interactive web applications.
      I love creating clean UI designs and smooth user experiences.
    </p>

    <a href="https://github.com/TriptiPandey-creator" target="_blank" class="btn github">GitHub</a>
    <a href="https://www.linkedin.com/in/tripti-pandey-intern-at-prodigy-infotech-web-development-bb0469335/" target="_blank" class="btn linkedin">LinkedIn</a>
  </div>
</section>

<section id="about">
  <div class="container card">
    <h2>About Me</h2>
    <p>
      I am a Computer Science Engineering student with strong interest in Web Development.
      During my internship, I developed interactive projects including a navigation menu,
      stopwatch application, and tic-tac-toe game.
    </p>
  </div>
</section>

<section id="skills">
  <div class="container card">
    <h2>Skills</h2>
    <div class="skills-list">
      <div class="skill">Java</div>
      <div class="skill">HTML</div>
      <div class="skill">CSS</div>
      <div class="skill">JavaScript</div>
    </div>
  </div>
</section>

<section id="projects">
  <div class="container card">
    <h2>Projects</h2>
    <div class="projects">
      <div class="project-card">
        <h4>Interactive Navigation Menu</h4>
        <p>Responsive navigation with hover and scroll effects.</p>
      </div>
      <div class="project-card">
        <h4>Stopwatch Web App</h4>
        <p>Functional stopwatch with start, pause, reset, and lap tracking.</p>
      </div>
      <div class="project-card">
        <h4>Tic Tac Toe Game</h4>
        <p>Interactive two-player game with win logic.</p>
      </div>
    </div>
  </div>
</section>

<footer>
  © 2026 Tripti Pandey | Designed with ❤️
</footer>

</body>
</html>
