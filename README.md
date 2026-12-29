<div align="center">

# Sergio Gontardo

**Estudiante de Ingeniería Informática (UCAB) · Desarrollador full-stack con enfoque en backend, nube e IA aplicada**

<p>
  <a href="mailto:sergiogontardo@gmail.com"><img src="https://img.shields.io/badge/Email-sergiogontardo%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/Sgontardo"><img src="https://img.shields.io/badge/GitHub-Sgontardo-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/Caracas-Venezuela-413C40?style=flat-square&logo=googlemaps&logoColor=white" alt="Caracas, Venezuela">
  <img src="https://img.shields.io/badge/%2B58_414--4931968-555555?style=flat-square" alt="+58 414-4931968">
  <!-- Cuando el PDF del CV esté subido a ./cv/Sergio_Gontardo_CV.pdf, reactivar este badge:
  <a href="./cv/Sergio_Gontardo_CV.pdf"><img src="https://img.shields.io/badge/CV-Descargar_PDF-413C40?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="Descargar CV en PDF"></a>
  -->
</p>

</div>

---

## 👋 Sobre mí

Soy estudiante de Ingeniería Informática en la UCAB (7mo semestre). Tengo experiencia dando soporte tecnológico y desarrollando software interno. Construyo soluciones full-stack con enfoque en backend, despliegue en la nube e integración de herramientas de IA para acelerar el desarrollo y automatizar procesos.

Me enfoco en desarrollo backend, gestión de datos e IA aplicada.

---

## 💼 Experiencia

### Tutor de Ingeniería de Software
`2025 – Actualidad · 1 año y medio`

- Año y medio de experiencia dando tutorías de Ingeniería de Software.

### Coordinador del Caracas GameJam 2024
`2024`

<!-- Completar con qué coordinaste y el tamaño del evento -->

---

## 📌 Proyectos destacados

### Cartera de Clientes · PWA local-first para ventas en terreno
`UCAB · Computación en la Nube · 2026 · Repositorio privado del equipo`

- Responsable de **arquitectura y sincronización offline**: endpoints de Zero, queries/mutators, provider, motor de sincronización con IndexedDB/outbox y manejo de conflictos.
- Pruebas E2E (login, clientes y cotizaciones), correcciones de CI (Biome, escaneo de secretos, Coolify) y merges de PRs del equipo.
- **Stack:** TypeScript · Bun · Elysia · React 19 · TanStack Router · Zero · PostgreSQL · Drizzle ORM · Better Auth · Redis · Docker · Coolify · GitHub Actions

### [ASCENSO](https://github.com/Sgontardo/ASCENSO) · Plataforma de Becas y Ayudas Estudiantiles
`UCAB · Desarrollo de Software · 2026`

- API REST en **C# / .NET 8** para la gestión de programas de becas y la evaluación de postulaciones por comités.
- Arquitectura **DDD + hexagonal + CQRS** (MediatR, FluentValidation), bitácora de auditoría, patrón Outbox para eventos de dominio y pruebas unitarias, de integración y de arquitectura (xUnit, EF Core, Keycloak/JWT).
- **Stack:** C# · .NET 8 · ASP.NET Core · Entity Framework Core · MediatR · FluentValidation · Keycloak/JWT · xUnit

### [VitalCore](https://github.com/Sgontardo/proyecto-02-topicos-datos) · Monitoreo de pacientes en tiempo real
`UCAB · Tópicos Especiales para la Gestión de Datos · 2026`

- Arquitectura **NoSQL documental en MongoDB** con esquemas validados e índices para **500 pacientes**, **200.000 lecturas de telemetría** y **~7.000 alertas activas**.
- Dashboard en **Streamlit + Plotly** con seis patrones de acceso: resumen general (KPIs), dashboard por paciente, vista del médico, mapa de alertas, historial clínico y red de referidos.
- **Stack:** Python 3.12 · MongoDB · Streamlit · Plotly · Faker

### [Proyectos de Inteligencia Artificial](https://github.com/Sgontardo/labs-proy-ia) · MLP y CNN
`UCAB · Inteligencia Artificial · 2026 · Proyecto en equipo`

- **Proyecto 1 — Pronóstico de series temporales (Jena Climate):** dos perceptrones multicapa (3→3→3 en NumPy, con backpropagation derivado y verificado por diferencias finitas; 3→16→3 en PyTorch con Adam). Evaluación con split temporal y comparación contra persistencia y regresión lineal (OLS).
- **Proyecto 2 — Clasificación de imágenes (CIFAR-10):** CNN propia en PyTorch con **88,08 % en test** frente a **50,68 %** de un MLP, usando **5,5× menos parámetros** (289.194 vs. 1.578.506); convolución implementada a mano en NumPy, Grad-CAM, t-SNE y matriz de confusión.
- **Extensión:** reentrenamiento de la misma CNN en **10.000 capturas de 10 videojuegos** (**98,33 %** en test desde cero vs. **97,53 %** con fine-tuning) y análisis de olvido catastrófico (CIFAR-10 baja de 88,08 % a 32,36 %).
- **Stack:** Python · NumPy · pandas · scikit-learn · PyTorch · matplotlib

### [Sistema de Gestión Bibliotecaria](https://github.com/Sgontardo/gestion-bibliotecaria) · Aplicación full-stack
`UCAB · Ingeniería de Software · 2025`

- Gestión de usuarios, libros, préstamos, devoluciones, reseñas y amonestaciones con verificación de pagos simulada.
- Backend en **Java 21 + Spring Boot 3.4.5** (API REST, Spring Security, Spring Data JPA, MySQL) y frontend en **Vue 3 + Axios**.
- Documentación de ingeniería: DAS, ERS, diagrama de clases y diagramas de contexto, contenedores y componentes (UML).
- **Stack:** Java · Spring Boot · Spring Security · MySQL · Vue 3 · Axios

### [API de manipulación de imágenes](https://github.com/Sgontardo/proyecto-topicos-api) · API REST
`UCAB · Tópicos Especiales de Programación · 2026 · Proyecto en equipo`

- API REST en **Node.js / TypeScript (Express 5)** con autenticación **JWT** y hash de contraseñas para redimensionar, recortar, rotar, convertir y filtrar imágenes con **Sharp**.
- Carga de imágenes con Multer (límite de 10 MB y validación de MIME), persistencia en **MongoDB/Mongoose**, logs en archivo y MongoDB mediante **Decorator** y **Composite**, y entorno con **Docker Compose**.
- **Stack:** TypeScript · Node.js · Express · JWT · Sharp · MongoDB · Mongoose · Docker Compose

### [CookieBites — SQA y CI/CD](https://github.com/Sgontardo/cookiebites-sqa) · Aseguramiento de calidad
`UCAB · Aseguramiento de Calidad · 2026 · Proyecto en equipo`

- Suite de **28 casos de prueba** (JUnit 5, Spring Boot Test, MockMvc, Selenium y JMeter) sobre datasets de 1.000 y 10.000 registros.
- Pipeline **CI/CD en GitHub Actions** con build Maven, pruebas, cobertura con JaCoCo, análisis con SonarQube, empaquetado en Docker y notificación de fallos a ClickUp.
- **Stack:** Java 17 · Spring Boot · JUnit 5 · MockMvc · Selenium · JMeter · JaCoCo · SonarQube · Docker · GitHub Actions

### Otros proyectos

- [Simulador de planificación de CPU](https://github.com/Sgontardo/proyecto-so) — C++ · Qt · CMake · FCFS, SJF, Prioridades y Round Robin.
- [Cliente HTTP/1.1 con interfaz gráfica](https://github.com/Sgontardo/Navegador-Web-Redes) — Python · Tkinter · GET/HEAD, redirecciones y visualización de headers.

---

## 🛠️ Habilidades

| Área | Tecnologías |
|------|-------------|
| **Lenguajes** | C# · Java · Python · TypeScript · JavaScript · C++ · SQL |
| **Backend** | .NET 8 / ASP.NET Core · Spring Boot · Express · Elysia · APIs REST · JWT / Keycloak · MediatR · FluentValidation |
| **Frontend** | Vue 3 · React · Angular · TanStack Router · HTML5 · CSS3 · Tailwind CSS · Axios |
| **Bases de datos** | PostgreSQL · MySQL · MongoDB · SQLite · Redis · Drizzle ORM · Mongoose |
| **Datos e IA** | NumPy · pandas · scikit-learn · PyTorch · Streamlit · Plotly · Grad-CAM |
| **DevOps** | Git / GitHub · GitHub Actions · Docker / Compose · máquinas virtuales · SonarQube · Coolify · Postman |
| **Pruebas y calidad** | JUnit 5 · MockMvc · xUnit · Selenium · JMeter · JaCoCo · pruebas E2E |
| **Arquitectura** | DDD · Arquitectura hexagonal · CQRS · UML · OpenSpec · desarrollo asistido por IA |
| **Idiomas** | Español (nativo) · Inglés (intermedio) |

---

## 🎓 Formación académica

- **Ingeniería Informática** — Universidad Católica Andrés Bello (UCAB), Caracas · 7mo semestre (en curso)
- **Bachiller en Ciencias** — Unidad Educativa Privada Colegio La Concepción, Maracay · 2017

## 📜 Certificaciones

- Data Fundamentals — IBM SkillsBuild
- Introduction to Data Science — IBM edX
- Web Development Fundamentals — IBM SkillsBuild
- Programming with JavaScript — Meta / Coursera
- HTML and CSS in depth — Meta / Coursera
- Version Control — Meta / Coursera

---

<div align="center">

📫 **Contacto:** sergiogontardo@gmail.com · +58 414-4931968 · Caracas, Venezuela

</div>
