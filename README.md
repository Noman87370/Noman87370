<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Abdullah Al Noman | Medical AI &amp; Computer Vision</title>
<meta name="description" content="Portfolio of Abdullah Al Noman, M.Sc. Medical Engineering (Medical Robotics) at FAU Erlangen-Nürnberg. Computer vision, deep learning, medical imaging.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
<script>
try{var s=localStorage.getItem("theme")}catch(e){}
document.documentElement.dataset.theme=s||(matchMedia("(prefers-color-scheme:dark)").matches?"dark":"light");
</script>
<style>
:root{--bg:#fff;--fg:#111827;--mut:#4b5563;--card:#f3f4f6;--line:#e5e7eb;--acc:#006b57}
:root[data-theme=dark]{--bg:#0b1411;--fg:#e8efec;--mut:#9fb3ab;--card:#14211c;--line:#25362f;--acc:#4fd1b0}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:70px}
body{margin:0;font-family:Inter,system-ui,-apple-system,"Segoe UI",sans-serif;background:var(--bg);color:var(--fg);line-height:1.6}
a{color:var(--acc)}
a:focus-visible,button:focus-visible{outline:3px solid #f5b942;outline-offset:2px}
header{position:sticky;top:0;z-index:10;display:flex;align-items:center;justify-content:space-between;gap:16px;padding:0 24px;height:64px;background:var(--bg);border-bottom:1px solid var(--line)}
.brand{font-weight:700;font-size:1.25rem;color:var(--fg);text-decoration:none;white-space:nowrap}
nav{display:flex;gap:22px;overflow-x:auto}
nav a{color:var(--fg);text-decoration:none;font-weight:500;white-space:nowrap}
nav a:hover{color:var(--acc)}
#t{background:none;border:0;color:var(--fg);font-size:1.3rem;cursor:pointer;width:40px;height:40px}
.hero{position:relative;overflow:hidden;color:#fff;background:linear-gradient(#012d22,#00574a)}
.hero:before,.hero:after{content:"";position:absolute;inset:0}
.hero:before{background:rgba(255,255,255,.05);clip-path:polygon(0 55%,25% 30%,55% 50%,100% 20%,100% 100%,0 100%)}
.hero:after{background:rgba(0,0,0,.14);clip-path:polygon(0 80%,30% 62%,60% 75%,100% 50%,100% 100%,0 100%)}
.wrap{position:relative;z-index:1;max-width:1100px;margin:auto;padding:64px 24px}
.hero .wrap{display:grid;grid-template-columns:260px 1fr;gap:48px}
aside{text-align:center}
.av{position:relative;width:190px;height:190px;margin:0 auto 16px;border-radius:50%;border:3px solid rgba(255,255,255,.35);background:#0a8a72;display:grid;place-items:center;font-size:3rem;font-weight:700;overflow:hidden}
.av img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
aside h1{margin:0;font-size:1.3rem}
aside p{margin:4px 0}
.role{font-weight:700;font-size:1.1rem}
.soc{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-top:16px}
.soc a,.btn{color:#fff;text-decoration:none;border:1px solid rgba(255,255,255,.45);border-radius:999px;padding:4px 14px;font-size:.9rem;background:rgba(0,0,0,.2)}
.soc a:hover,.btn:hover{background:rgba(255,255,255,.2)}
.btn{display:inline-block;border-radius:8px;padding:10px 20px;font-size:1rem;margin:8px 0 28px}
.hero h2{font-size:1.9rem;margin:0 0 16px}
.hero h3{font-size:1.2rem;margin:0 0 10px}
.about p{max-width:70ch;font-size:1.08rem}
.cols{display:grid;grid-template-columns:1fr 1fr;gap:32px}
.hero ul{margin:0;padding-left:20px}
.hero li{margin-bottom:6px}
.edu{margin-bottom:12px}.edu small{display:block;opacity:.85}
section.s{max-width:1100px;margin:auto;padding:56px 24px}
.s h2{font-size:1.7rem;margin:0 0 24px}
.paper,.job{border-left:4px solid var(--acc);padding:2px 0 2px 18px;margin-bottom:24px}
.paper small,.job small{color:var(--acc);font-weight:700}
.paper h3,.job h3{margin:2px 0 4px;font-size:1.05rem}
.paper p,.job p,.job ul{margin:0;color:var(--mut)}
.job ul{padding-left:18px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:16px}
.card{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:16px}
.card h3{margin:0 0 4px;font-size:1rem}.card p{margin:0;color:var(--mut);font-size:.92rem}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin:6px 0 22px}
.chips span{background:var(--card);border:1px solid var(--line);border-radius:999px;padding:3px 12px;font-size:.9rem}
.s h3.g{margin:0;font-size:1rem}
.ct a{display:inline-block;margin:0 10px 10px 0;padding:8px 18px;border:1px solid var(--acc);border-radius:8px;text-decoration:none;font-weight:500}
.ct a:hover{background:var(--acc);color:var(--bg)}
footer{text-align:center;color:var(--mut);padding:32px 24px;border-top:1px solid var(--line);font-size:.9rem}
@media(max-width:800px){.hero .wrap{grid-template-columns:1fr;gap:32px}.cols{grid-template-columns:1fr}.brand{font-size:1rem}header{padding:0 12px}}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>
<header>
  <a class="brand" href="#bio">Abdullah Al Noman</a>
  <nav><a href="#bio">Bio</a><a href="#papers">Papers</a><a href="#experience">Experience</a><a href="#projects">Projects</a><a href="#skills">Skills</a><a href="#contact">Contact</a></nav>
  <button id="t" aria-label="Toggle dark mode">☾</button>
</header>

<section class="hero" id="bio"><div class="wrap">
  <aside>
    <!-- Put your photo next to this file as avatar.jpg; initials show until then -->
    <div class="av">AN<img src="avatar.jpg" alt="Abdullah Al Noman" onerror="this.remove()"></div>
    <h1>Abdullah Al Noman</h1>
    <p class="role">M.Sc. Student, Medical Robotics</p>
    <p>FAU Erlangen-Nürnberg, Germany</p>
    <div class="soc">
      <a href="mailto:Abdullahnomanal9@gmail.com">Email</a>
      <a href="https://github.com/Noman87370">GitHub</a>
      <a href="https://www.linkedin.com/in/a-al-noman">LinkedIn</a>
      <a href="https://orcid.org/0009-0002-8844-1830">ORCID</a>
    </div>
  </aside>
  <div class="about">
    <h2>About Me</h2>
    <p>I am a Master’s student in Medical Engineering (Medical Robotics) at Friedrich-Alexander-Universität Erlangen-Nürnberg, with a Bachelor’s degree in Computer and Communication Engineering. My research focuses on deep learning for computer vision, medical image analysis and object detection.</p>
    <p>I have contributed to 9 peer-reviewed publications across IEEE, Springer, Wiley and MDPI, including one MRI brain tumor classifier that reached 98.83% accuracy. I want to build reliable, real-time AI for healthcare, surgical robotics and image-guided interventions.</p>
    <a class="btn" href="cv.pdf" download>Download CV</a>
    <div class="cols">
      <div><h3>Interests</h3><ul>
        <li>AI-driven medical imaging</li><li>Computer vision and deep learning</li><li>Medical and surgical robotics</li>
        <li>Image-guided interventions</li><li>Object detection and YOLO</li><li>LLMs and agentic AI</li></ul></div>
      <div><h3>Education</h3>
        <div class="edu">M.Sc. Medical Engineering (Medical Robotics)<small>FAU Erlangen-Nürnberg, 2026–2028</small></div>
        <div class="edu">B.Sc. Computer and Communication Engineering<small>IIUC, 2021–2025, CGPA 3.72/4.00</small></div></div>
    </div>
    <p style="margin-top:24px;font-size:.95rem">Open to Werkstudent, HiWi and research assistant roles, and to collaborations in AI, computer vision and medical imaging.</p>
  </div>
</div></section>

<section class="s" id="papers"><h2>Selected Papers</h2><div id="P"></div></section>
<section class="s" id="experience"><h2>Experience</h2><div id="E"></div></section>
<section class="s" id="projects"><h2>Projects</h2><div class="grid" id="J"></div></section>
<section class="s" id="skills"><h2>Skills</h2><div id="K"></div>
  <p class="job" style="margin-top:8px"><small>Certifications</small><br>IELTS, Machine Learning in Python Environment, Data Science, Learn Python 3</p></section>
<section class="s" id="contact"><h2>Let’s collaborate</h2>
  <p style="max-width:60ch;color:var(--mut)">I’m interested in research collaborations and projects at the intersection of AI, medical imaging, computer vision and medical robotics.</p>
  <div class="ct"><a href="mailto:Abdullahnomanal9@gmail.com">Email</a><a href="https://www.linkedin.com/in/a-al-noman">LinkedIn</a><a href="https://orcid.org/0009-0002-8844-1830">ORCID</a><a href="https://github.com/Noman87370">GitHub</a></div></section>
<footer>© <span id="y"></span> Abdullah Al Noman</footer>

<script>
const $=id=>document.getElementById(id);
const papers=[
["Deepfake detection","A YOLO Enhanced Deep Learning Model for Efficient and Scalable Deepfake Detection for Real-Time Facial Forgery Recognition in Digital Media","YOLO-based deep learning for efficient facial forgery detection."],
["Brain tumor classification","A Hybrid Res-BRNet Architecture for Efficient and Accurate Brain Tumor Classification","MRI-based classification reaching 98.83% accuracy."],
["Intrusion detection","A Novel CNN-BiLSTM Model with MultiHead Attention for Efficient Intrusion Detection","Network intrusion detection with deep learning and attention mechanisms."],
["IoT, smart grid","Design and Implementation IoT-Driven Distribution Transformer Health Monitoring System for the Smart Power Grid","Engineering Proceedings, 2025."],
["IoT, smart city","Design and Implement IoT-Based Intelligent Manageable Smart Street Lighting Systems for Future Smart City","Engineering Proceedings, 2023."],
["Face recognition","Face Recognition Using Pre-Trained CNN Embeddings and a Custom Deep Neural Network","Facial feature extraction with a custom deep neural network."]];
const jobs=[
["Nov 2024 – Mar 2026","Independent Researcher",["Research in machine learning, computer vision and IoT systems.","9 peer-reviewed publications in 2025–2026 (IEEE, Springer, Wiley, MDPI), first author on 2.","Built and evaluated deep learning models for detection and classification, including medical imaging and cybersecurity."]],
["Mar 2024 – Oct 2024","Undergraduate Researcher, IIUC",["Built object detection and image analysis pipelines in Python, C/C++ and MATLAB.","Ran structured experiments and iterated on model performance."]],
["Mar 2024 – Oct 2024","Teaching Assistant, IIUC",["Assisted in Basic Electronics, Fiber Optic Communication and Machine Learning.","Supported labs for 45+ undergraduates, designed exercises and graded assessments."]],
["Jan 2023 – Jun 2024","CCE Club, IIUC",["Finance Secretary (2024), Member Secretary (2023), Member (early 2023)."]]];
const projs=[
["YOLO-based deepfake detection","Python, YOLO, deep learning"],["MRI brain tumor classification","CNN, Res-BRNet"],
["Diabetic retinopathy diagnosis","YOLOv10, computer vision"],["Intelligent intrusion detection","CNN-BiLSTM, attention"],
["Smart street lighting","IoT, NodeMCU"],["Transformer health monitoring","IoT, sensors"],
["Smart blind stick","ESP32, NodeMCU"],["Obstacle avoiding car","Embedded systems"]];
const skills=[
["Languages","Python,C/C++,Java,MATLAB"],
["AI and deep learning","PyTorch,TensorFlow,OpenCV,CNN,CNN-BiLSTM,Attention,YOLOv8–v11,Medical image analysis"],
["Data and tools","NumPy,Pandas,Matplotlib,Scikit-learn,Roboflow,Colab,Jupyter,Git,GitHub,Docker,Linux"],
["IoT and embedded","ESP32,NodeMCU,Arduino,Raspberry Pi,Blynk"]];
$("P").innerHTML=papers.map(p=>`<div class="paper"><small>${p[0]}</small><h3>${p[1]}</h3><p>${p[2]}</p></div>`).join("");
$("E").innerHTML=jobs.map(j=>`<div class="job"><small>${j[0]}</small><h3>${j[1]}</h3><ul>${j[2].map(x=>`<li>${x}</li>`).join("")}</ul></div>`).join("");
$("J").innerHTML=projs.map(p=>`<div class="card"><h3>${p[0]}</h3><p>${p[1]}</p></div>`).join("");
$("K").innerHTML=skills.map(s=>`<h3 class="g">${s[0]}</h3><div class="chips">${s[1].split(",").map(x=>`<span>${x}</span>`).join("")}</div>`).join("");
$("y").textContent=new Date().getFullYear();
const root=document.documentElement,t=$("t");
const sync=()=>t.textContent=root.dataset.theme==="dark"?"☀":"☾";sync();
t.onclick=()=>{const n=root.dataset.theme==="dark"?"light":"dark";root.dataset.theme=n;try{localStorage.setItem("theme",n)}catch(e){}sync()};
</script>
</body>
</html>
