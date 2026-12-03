## Hola, soy Máximo Volpe

**Desarrollador Full Stack (Java/Spring y React)** · Estudiante de 3.er año de Ingeniería en Sistemas de Información (UTN FRC) · Córdoba, Argentina

- Hago la práctica profesional en **EPAM Latam** (Java React Campus): Java 21, Spring Boot, seguridad con JWT, mensajería y testing.
- Hago sistemas para **clientes reales** como freelance.
- **Desarrollo con IA (Claude Code)**: escribo la especificación antes del código, reviso lo que genera y lo verifico con tests.

---

### Proyectos

#### Gym Platform: monolito + microservicio con mensajería · [Repo](https://github.com/maxivolpe/gym-crm)

Lo hice solo en la práctica de EPAM: una API REST que fui llevando de monolito a plataforma con un microservicio. Seguridad con JWT (revocación, bloqueo atómico por intentos fallidos), aviso al microservicio por ActiveMQ con consumidor idempotente y dead letter queue, métricas y Docker Compose.
**Java 21 · Spring Boot · Spring Security · JPA · MongoDB · ActiveMQ · Docker** · ~1.400 tests con CI, 98,9 % de cobertura de líneas.

#### Asistente de restaurante con LLM · [Repo](https://github.com/maxivolpe/restaurant-chat-llm)

Ejercicio del curso de IA de EPAM: chatbot que responde sobre platos y alérgenos y arma pedidos. Prompt de sistema con datos en contexto, memoria de conversación y **tool calling**; modelo local con Ollama u OpenAI.
**Java 21 · Spring Boot · LangChain4j · Ollama**

#### Sistema de gestión para una pollería · [Demo](https://polleria-demo-qaj9.onrender.com) · [Repo](https://github.com/maxivolpe/polleria-demo)

Producción, stock por sucursal, punto de venta, caja con arqueo ciego, reportes y auditoría para una planta y dos locales. Equipo de 3, cliente real; los dueños lo probaron en el local y no llegó a producción.
**Node.js · TypeScript · Fastify · Prisma · PostgreSQL · React · PWA** · 333 tests con CI, incluidos tests de concurrencia (cobros e idempotencia).

#### Sistema de tasaciones inmobiliarias · [Demo](https://merry-dolphin-55e016.netlify.app) · [Repo](https://github.com/maxivolpe/tasaciones-demo)

Reemplaza la planilla de Excel de una corredora: método comparativo con las mismas fórmulas, historial e informe en PDF. **La corredora lo usa en su trabajo diario.** La demo tiene datos ficticios.
**React · TypeScript · Supabase · @react-pdf** · tests del motor de cálculo.

#### TecniHogar: microservicios para técnicos a domicilio · [Repo](https://github.com/maxivolpe/tecnihogar)

Funciona como un Uber de técnicos: la solicitud se ofrece a los técnicos cercanos y el primero que acepta queda asignado. Trabajo práctico integrador de Backend de Aplicaciones (UTN), en grupo; mi parte fue Flyway, Docker, los perfiles de Spring y el refactor al módulo común.
**Java 21 · Spring Boot · Spring Cloud Gateway · Keycloak · MySQL · Docker · OpenStreetMap (Nominatim + OSRM)** · 93 tests con CI.

---

### Stack

**Backend:** Java 21, Spring Boot, Spring Security, JPA/Hibernate, Node.js, TypeScript, Fastify, Express, Prisma
**Frontend:** React, TypeScript, Tailwind CSS
**Datos:** PostgreSQL, MySQL, MongoDB, H2
**Testing:** JUnit 5, Mockito, MockMvc, Cucumber, Vitest
**Infra y herramientas:** Docker, GitHub Actions, Git, Maven, Postman

---

### Contacto

[LinkedIn](https://www.linkedin.com/in/m%C3%A1ximo-volpe-5398932b2/) · [maxivolpe127@gmail.com](mailto:maxivolpe127@gmail.com)
