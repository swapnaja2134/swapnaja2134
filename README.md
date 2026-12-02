<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:064e3b,50:0f766e,100:14b8a6&height=220&section=header&text=Swapnaja%20Khemkar&fontSize=48&fontColor=ffffff&fontAlignY=40&desc=Full%20Stack%20Developer%20%C2%B7%20Java%20(Spring%20Boot)%20%26%20MERN&descAlignY=62&descSize=18&animation=fadeIn" width="100%" />

![Open to Work](https://img.shields.io/badge/Open_to_Work-Full_Stack_%2F_Software_Developer-0f766e?style=for-the-badge)
![Location](https://img.shields.io/badge/Pune-India-064e3b?style=for-the-badge&logo=googlemaps&logoColor=white)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/swapnaja-surendra-khemkar-363329372/)
[![Email](https://img.shields.io/badge/Email-swapnajakhemkar21%40gmail.com-0f766e?style=flat-square&logo=gmail&logoColor=white)](mailto:swapnajakhemkar21@gmail.com)
[![GitHub](https://img.shields.io/badge/Repositories-View_All-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/swapnaja2134?tab=repositories)

</div>

## 👋 Hello, World

```java
public class Swapnaja extends FullStackDeveloper {

    String location    = "Pune, India";
    String backend     = "Java · Spring Boot · Node/Express";
    String frontend    = "React.js · Tailwind CSS";
    String databases   = "MySQL · MongoDB";
    String security    = "JWT · BCrypt · Role-Based Access";
    String aiTools     = "Gemini API · Groq API";
    String currently   = "Building IntelliHire, an AI-powered ATS";

    boolean openToWork = true;   // entry-level Full Stack / Software Engineer
}
```

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>⚙️ Backend & Security</h4>
      REST APIs with Spring Boot & Node/Express, stateless JWT auth, BCrypt hashing and role-based access control.
    </td>
    <td width="33%" valign="top">
      <h4>🗄️ Data & Testing</h4>
      MySQL (Spring Data JPA, Hibernate, JPQL), MongoDB (Mongoose) and automated tests with JUnit 5 & Mockito.
    </td>
    <td width="33%" valign="top">
      <h4>🤖 AI & Deployment</h4>
      Structured JSON pipelines with Gemini & Groq, Docker containers and cloud hosting on Render.
    </td>
  </tr>
</table>

---

## 🚀 Shipped Projects

### 📚 Library Management System
![Status](https://img.shields.io/badge/Status-Live-22c55e?style=flat-square)

`Java` `Spring Boot` `JWT` `Hibernate` `MySQL` `React.js` `Tailwind CSS` `Gemini API` `Docker`

<div align="center">
  <img width="620" alt="Library Management System" src="https://github.com/user-attachments/assets/32e28eec-f8a6-4ad6-a1e5-9fe196ed8561" />
  <br/>
  <sub>Full-stack library platform with role-based access and AI-powered natural-language book search.</sub>
</div>

<details>
<summary><b>✨ Key features</b></summary>
<br/>

- **Admin, Librarian and Member** roles protected with JWT authentication and BCrypt hashing
- Borrow/return workflow with duplicate-borrow prevention, overdue detection and fine calculation
- Natural-language book search powered by the **Gemini API**, with automatic title-search fallback
- **19 JUnit 5 / Mockito tests**, Dockerised and deployed on Render

</details>

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_App-0f766e?style=for-the-badge&logo=render&logoColor=white)](https://library-frontend-h1jx.onrender.com)
[![Backend](https://img.shields.io/badge/Backend-Code-181717?style=for-the-badge&logo=github)](https://github.com/swapnaja2134/Library-Management-Spring-Boot)
[![Frontend](https://img.shields.io/badge/Frontend-Code-181717?style=for-the-badge&logo=github)](https://github.com/swapnaja2134/library-frontend)

---

### 🎬 JobReels
![Status](https://img.shields.io/badge/Status-Live-22c55e?style=flat-square)

A web app with a built-in **Resume Builder** that generates a full resume as a downloadable PDF.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_App-0f766e?style=for-the-badge&logo=render&logoColor=white)](https://jobreels-web.onrender.com)

<sub>⏳ Both live demos run on Render's free tier, so the first load can take 30–60 seconds.</sub>

---

### 🔍 CodeLens AI: Code Reviewer & Test Generator
![Status](https://img.shields.io/badge/Status-Completed-22c55e?style=flat-square)

`MongoDB` `Express.js` `React.js` `Node.js` `Mongoose` `Gemini API` `Vite`

<div align="center">
  <img width="620" alt="CodeLens AI" src="https://github.com/user-attachments/assets/9cc616b5-940d-416d-9848-07ae4891103a" />
  <br/>
  <sub>MERN productivity tool for multi-language code reviews, complexity optimisation and unit test generation.</sub>
</div>

<details>
<summary><b>✨ Key features</b></summary>
<br/>

- **4 AI modes:** Bug Review & Fix, Big-O Optimisation, Step-by-Step Explanation and Unit Test Generation (Jest, JUnit 5, PyTest, GoogleTest) across JavaScript, Java, Python and C++
- **Gemini API** (`gemini-3.5-flash-lite`) with automatic retry and fallback handling
- Persistent review history with **MongoDB + Mongoose** (`GET /ai/history`, `DELETE /ai/history/:id`) and a dark-mode split-pane UI

</details>

[![Code](https://img.shields.io/badge/Code-View_Repo-181717?style=for-the-badge&logo=github)](https://github.com/swapnaja2134/codelens-ai)

---

## 🚧 Currently Building

### 🤖 IntelliHire: AI-Powered Applicant Tracking System
![Status](https://img.shields.io/badge/Status-In_Progress-f59e0b?style=flat-square)

`Java` `Spring Boot` `Spring Security` `JWT` `MySQL` `Apache PDFBox` `Groq API` `React.js`

```mermaid
flowchart LR
    A["📄 PDF Resume"] --> B["Apache PDFBox<br/>text extraction"]
    B --> C["Groq · Llama 3.3 70B<br/>structured profile"]
    C --> D[("MySQL")]
    C --> E["ATS match score<br/>vs job description"]
    E --> F["👩‍💼 Recruiter dashboard"]
```

- Parses structured candidate profiles with **Groq Cloud API** (`llama-3.3-70b-versatile`)
- Calculates ATS match percentage and supports candidate filtering with parameterised JPQL queries
- Secured with stateless **JWT**, BCrypt hashing and recruiter role-based access

[![Backend](https://img.shields.io/badge/Backend-View_Code-181717?style=for-the-badge&logo=github)](https://github.com/swapnaja2134/intellihire-backend)

---

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,hibernate,maven,mysql,mongodb,nodejs,express,react,js,html,css,tailwind,git,docker,postman&perline=8" />

</div>

`REST APIs` · `Spring Security` · `JWT` · `Spring Data JPA` · `Mongoose` · `JUnit 5 & Mockito` · `DSA` · `Gemini & Groq APIs`

---

## 🧭 My Journey

| | Role / Degree | Where | When |
| :-: | :--- | :--- | :--- |
| 🚀 | **Full Stack Development Program** (Java, Spring Boot, React.js, MySQL) | Edu Plus Now, Pune | Jul 2026 – Present |
| 💻 | **Frontend Web Development Intern** | Intern Certify (Remote) | Dec 2024 – Jan 2025 |
| 🎓 | **B.E. Electrical Engineering** | Savitribai Phule Pune University | 2022 – 2026 |
| 📜 | **Certifications:** DSA (Completion) · NPTEL Soft Skills & Personality Development | | 2025 – 2026 |

---

<div align="center">

### 💚 Let's build something together

I'm looking for my first full-stack role. If you're hiring, I'd love to talk.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/swapnaja-surendra-khemkar-363329372/)
[![Email](https://img.shields.io/badge/Email-Contact_Me-0f766e?style=for-the-badge&logo=gmail&logoColor=white)](mailto:swapnajakhemkar21@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14b8a6,50:0f766e,100:064e3b&height=90&section=footer" width="100%" />

</div>
