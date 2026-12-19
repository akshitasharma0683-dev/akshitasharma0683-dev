<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Akshita%20Sharma&fontSize=50&fontAlignY=35&desc=Java%20Full-Stack%20Developer&descAlignY=55&descSize=20" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1200&color=7C3AED&center=true&vCenter=true&width=600&lines=Java+Full-Stack+Developer;Spring+Boot+%7C+PostgreSQL+%7C+Docker;Open+to+work+%E2%80%93+let's+talk" alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open_to_work-Java_%7C_Full--Stack-brightgreen?style=for-the-badge" />
  <a href="mailto:akshitasharma0683@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/akshita-sharma-188773219/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" /></a>
  <a href="https://akshitasharma0683-dev.github.io/Akshita_Sharma_Portfolio_website/"><img src="https://img.shields.io/badge/Portfolio-View-7C3AED?style=for-the-badge" /></a>
</p>

---

## 👋 Hi, I'm Akshita

I'm a Java and full-stack developer who likes the parts of an app users never see but always depend on: the APIs, the authentication, and the database queries that have to stay fast and correct.

I spent about a year maintaining publishing websites, then moved into Java and worked on Spring Boot APIs at Ypsilon IT Solutions. I've also built my own projects end to end, from PDF generation to JWT security to Docker deployment. I'm now looking for my first full-time role.

**📍 Based in:** Indore, India · open to relocating to Pune or Bengaluru, and to remote roles · available to join immediately
**📬 Reach me:** akshitasharma0683@gmail.com · [LinkedIn](https://www.linkedin.com/in/akshita-sharma-188773219/) · [Portfolio](https://akshitasharma0683-dev.github.io/Akshita_Sharma_Portfolio_website/)

---

## 💼 Experience

**Full Stack Java Intern · Ypsilon IT Solutions** *(Sep 2025 – Jun 2026)*
- Developed and deployed RESTful APIs using Java (Spring Boot) and ORM tools (Hibernate/JPA) to enable efficient data access
and robust CRUD operations across relational databases.
- Enhanced search and data retrieval performance by optimizing queries and integrating custom filtering mechanisms within a
high-traffic operational insights platform.
- Maintained high code quality through peer code reviews, adherence to clean code principles, and implementation of comprehensive
- unit and integration tests using JUnit and Mockito.

**Web Application Developer · Granthaalayah Publications and Printers** *(Jun 2024 – Aug 2025)*
- Built a 25-page WordPress site and improved its speed using Google PageSpeed Insights, PHP/JavaScript fixes and plugin configuration.
- Supported approximately 8 live Open Journal Systems (OJS) journal websites, diagnosing workflow and configuration problems.
- Built and maintained 50+ automated email workflows (registration, manuscript submission, reviewer notifications, editorial assignments).
- Developed 2 research-support websites with a senior developer, for plagiarism checking and manuscript eligibility checks.

---

## 🚀 Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📜 Smoly</h3>
      <img src="https://raw.githubusercontent.com/akshitasharma0683-dev/Akshita_Sharma_Portfolio_website/main/assets/portfolioimage/smoly2.PNG" alt="Smoly screenshot" />
      <p><b>Certificate automation with QR verification.</b> I built it to replace a manual workflow that handled roughly 300 certificates a month. It turns form inputs into downloadable PDF certificates, each with a QR code anyone can scan to verify it.</p>
      <ul>
        <li>JWT auth with Spring Security</li>
        <li>PDF generation with Apache PDFBox, QR codes with ZXing</li>
        <li>PostgreSQL persistence via JPA/Hibernate</li>
        <li>Dockerized and deployed</li>
      </ul>
      <p><code>Java 21</code> <code>Spring Boot</code> <code>PostgreSQL</code> <code>Docker</code></p>
      <a href="https://smoly.onrender.com/">Live demo</a> · <a href="https://github.com/akshitasharma0683-dev/smoly">Code</a>
      <br/><sub>Free hosting, so the first load can take about a minute to wake up.</sub>
    </td>
        <td width="50%" valign="top">
      <h3>💰 PaisaLekha: full-stack finance app</h3>
      <img src="https://raw.githubusercontent.com/akshitasharma0683-dev/paisalekha-frontend/main/docs/screenshots/dashboard.PNG" alt="PaisaLekha dashboard" />
      <p><b>A secure personal finance app.</b> A Spring Boot API with JWT security and a React frontend. Track income and expenses by category and see your balance on a dashboard.</p>
      <ul>
        <li>JWT, BCrypt, and per-user data isolation (ownership checked against the authenticated user)</li>
        <li>Dashboard API with income, expense and balance totals</li>
        <li>React (Vite) frontend: login, dashboard, income, expenses, categories</li>
        <li>Swagger docs and JUnit 5 tests for calculations and validation</li>
      </ul>
      <p><code>Java 21</code> <code>Spring Boot</code> <code>PostgreSQL</code> <code>React</code></p>
      <a href="https://github.com/akshitasharma0683-dev/paisalekha">Backend</a> · <a href="https://github.com/akshitasharma0683-dev/paisalekha-frontend">Frontend</a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧭 Yagyasena: journey and SOS backend</h3>
      <p><b>A REST backend for journey tracking and emergency SOS.</b> Users record journeys and GPS history, keep emergency contacts, and trigger SOS events that are never lost, even if the journey is deleted.</p>
      <ul>
        <li>Business rules in the service layer: one active journey per user, GPS updates only on active journeys</li>
        <li>Append-only location history, so each journey keeps a real trail</li>
        <li>SOS records survive journey deletion, handled in one transaction</li>
        <li>Ownership checks and centralized exception handling</li>
        <li>Spring Security and JWT: in progress</li>
      </ul>
      <p><code>Java 21</code> <code>Spring Boot</code> <code>PostgreSQL</code> <code>Hibernate</code></p>
      <a href="https://github.com/akshitasharma0683-dev/yagyasena">Code</a>
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ Yagyasenna: safety web app</h3>
      <img src="https://raw.githubusercontent.com/akshitasharma0683-dev/Akshita_Sharma_Portfolio_website/main/assets/portfolioimage/yagyasena.png" alt="Yagyasenna screenshot" />
      <p>The frontend prototype: SOS assistance, trusted contacts, a journey mode, a safety journal, and live maps. It runs entirely in the browser.</p>
      <p><code>JavaScript</code> <code>Leaflet.js</code> <code>Geolocation API</code></p>
      <a href="https://akshitasharma0683-dev.github.io/yagyasenna/">Live demo</a> · <a href="https://github.com/akshitasharma0683-dev/yagyasenna">Code</a>
    </td>
  </tr>
</table>

---

## 🧱 How Smoly works

```mermaid
flowchart LR
    U[User] -->|form| API[Spring Boot REST API]
    API --> Sec[Spring Security + JWT]
    API --> PDF[PDFBox: certificate PDF]
    API --> QR[ZXing: QR code]
    API --> DB[(PostgreSQL)]
    V[Anyone scanning the QR] -->|verify| API
```

---

## 🛠️ Tech I work with

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,docker,git,maven&theme=dark" />
</p>
<p align="center"><sub>Also used on projects:</sub> <img src="https://skillicons.dev/icons?i=mysql,react,js,html,css&theme=dark" height="24" /></p>

**Day to day:** Java 21 · Spring Boot · Spring Security (JWT) · Hibernate/JPA · PostgreSQL · REST APIs
**Comfortable with:** JUnit 5 · Mockito · Postman · Docker · Git · Maven
**Also:** React · MySQL · JavaScript · HTML/CSS

---

## 📚 What I'm working on right now

- Adding Spring Security and JWT authentication to Yagyasena
- Building a React frontend for ExpenseFlow
- Learning CI/CD, and adding API documentation and more tests to my projects

---

## 📊 Languages I use most

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=akshitasharma0683-dev&layout=compact&theme=tokyonight&hide_border=true&hide=html,css,shell,batchfile" />
</p>

---

## 🤝 Let's talk

If you're hiring for a Java, full-stack, or backend role, or just want to talk about something I've built, email me at **akshitasharma0683@gmail.com** or message me on [LinkedIn](https://www.linkedin.com/in/akshita-sharma-188773219/).
