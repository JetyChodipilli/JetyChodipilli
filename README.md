<p>
<picture>
  <source media="(max-width: 700px)" srcset="./assets/profile/compact.svg">
  <img src="./assets/profile/cover.svg" width="100%" alt="Jety Chodipilli — Java Backend Developer in Hyderabad, India">
</picture>
</p>

I'm **Jety**, a Java developer at **Brainserve Groups**. I build Spring Boot APIs and test what happens when two people try to book the same seat, someone retries a payment, or a visitor checks in twice.

**Open to Java backend roles** · Hyderabad, India

<p>
  <a href="https://res.cloudinary.com/dtl11fi8q/image/upload/v1790238840/Jety_Chodipilli_Java_Backend_Developer_eyd961.pdf"><img src="./assets/profile/resume.svg" width="118" alt="Résumé (PDF)"></a>
  <a href="https://www.linkedin.com/in/jetychodipilli"><img src="./assets/profile/linkedin.svg" width="118" alt="LinkedIn"></a>
  <a href="https://jetychportfolio.netlify.app/"><img src="./assets/profile/portfolio.svg" width="118" alt="Portfolio website"></a>
  <a href="mailto:jetychodipilli@gmail.com"><img src="./assets/profile/email.svg" width="118" alt="Email Jety"></a>
</p>

## Selected work

### <picture><img src="./assets/profile/visitor.svg" width="28" align="middle" alt=""></picture> BrainServe Connect

**Visitor access and approvals** · Java 21, Spring Boot, PostgreSQL

At Brainserve, I work on the handoff between the people who approve a visit and the reception team that checks visitors in. In the public implementation, one transaction assigns a badge, saves the visit, records the audit entry and queues a check-in event.

[**Try the demo**](https://brain-serve-connect-vercel-demo.vercel.app/) · [Check-in code](https://github.com/JetyChodipilli/V2_Brainserve_Connect_gstack/blob/main/backend/src/main/java/com/brainserve/appointment/reception/application/ReceptionService.java) · [Appointment tests](https://github.com/JetyChodipilli/V2_Brainserve_Connect_gstack/blob/main/backend/src/test/java/com/brainserve/appointment/appointment/AppointmentStatusTest.java)

<details>
<summary>Explore the visitor journey</summary>

In the [live demo](https://brain-serve-connect-vercel-demo.vercel.app/), choose **Reception** to see how staff register visitors. Switch to **Security** to compare what each role can do. The demo uses sample data and requires no sign-in. [View the demo source](https://github.com/JetyChodipilli/Brainserve-Connect-client-demo).

The [public Spring Boot implementation](https://github.com/JetyChodipilli/V2_Brainserve_Connect_gstack) shows a separate appointment workflow. A host reviews the request, reception verifies the visitor and assigns a badge, and checkout frees the badge. The tests cover repeated check-in and attempts to reopen a completed appointment.

</details>

### <picture><img src="./assets/profile/ticket.svg" width="28" align="middle" alt=""></picture> SeatSure

**Movie ticket booking** · Spring Boot, Redis, MySQL, Kafka

Two customers can pick the same seat. I built three ways to handle competing holds using Redis, optimistic locking or pessimistic locking. If a customer retries a confirmed booking with the same key, the service returns the original booking without calling payments again.

[**Repository**](https://github.com/JetyChodipilli/SeatEngine) · [Locking strategies](https://github.com/JetyChodipilli/SeatEngine/blob/main/booking-service/src/main/java/com/seatsure/booking/LockStrategies.java) · [Payment retry test](https://github.com/JetyChodipilli/SeatEngine/blob/main/booking-service/src/test/java/com/seatsure/booking/BookingServiceTest.java)

### <picture><img src="./assets/profile/workflow.svg" width="28" align="middle" alt=""></picture> Client Onboarding

**Versioned workflows** · Spring Boot, PostgreSQL, Next.js

A client halfway through onboarding should keep the steps they started with. I save a snapshot of the published workflow and its steps in one transaction. Teams can then revise the template for future clients without changing active projects.

[**Repository**](https://github.com/JetyChodipilli/Client-Onboarding) · [Workflow design](https://github.com/JetyChodipilli/Client-Onboarding/blob/main/docs/adr/0008-versioned-workflow-snapshots.md) · [Tenant isolation](https://github.com/JetyChodipilli/Client-Onboarding/blob/main/docs/adr/0004-tenant-isolation.md)

### <picture><img src="./assets/profile/chat.svg" width="28" align="middle" alt=""></picture> getLancer

**Team workspaces** · Project chat and file sharing

I worked on separate chat rooms for clients and internal teams. The server checks membership on each request, and a team member cannot reference a private file in a client chat.

[**Repository**](https://github.com/JetyChodipilli/getLancer) · [Chat and file permissions](https://github.com/JetyChodipilli/getLancer/blob/main/docs/PROJECT_CHAT.md)

## Experience

**Brainserve Groups** · Junior Java Developer<br>
I work on BrainServe Connect and test role permissions, approval flows and notifications across releases.

**Quick Bitz Tech** · Java Backend Developer Intern<br>
I used AWS SES for customer and vendor emails and Spring Scheduler to update purchase order status.

## Tools I use

- **APIs and security** · Java 17/21, Spring Boot, Spring Security, REST, JWT, gRPC
- **Data and messaging** · PostgreSQL, MySQL, Spring Data JPA, Flyway, Redis, Kafka
- **Testing and delivery** · JUnit, Mockito, Testcontainers, Maven, Docker, GitHub Actions

<details>
<summary><strong>Six more backend projects</strong></summary>

- [Patient management](https://github.com/JetyChodipilli/Healthcare-Patient-Management-System-Microservice) · gRPC for billing calls and Kafka for analytics
- [Payment processing](https://github.com/JetyChodipilli/Payment-Processing-Microservice-with-Stripe-and-MySQL) · Stripe and MySQL
- [Email delivery](https://github.com/JetyChodipilli/AWS-SES-EmailSend-SpringBoot) · AWS SES and Spring Boot
- [Employee management](https://github.com/JetyChodipilli/EmployeeManagementSystem) · Records, uploads and reports
- [Batch processing](https://github.com/JetyChodipilli/Spring-Batch-Processing) · Spring Batch jobs
- [File processing](https://github.com/JetyChodipilli/Spring-Boot-File-Processing-API) · Spring Boot file APIs

</details>

<details>
<summary><strong>GitHub contribution animation</strong></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JetyChodipilli/JetyChodipilli/output/github-contribution-grid-snake-dark.svg">
  <img width="100%" alt="Animated GitHub contribution grid" src="https://raw.githubusercontent.com/JetyChodipilli/JetyChodipilli/output/github-contribution-grid-snake.svg">
</picture>

</details>

---

**Get in touch** · [jetychodipilli@gmail.com](mailto:jetychodipilli@gmail.com) · [Engineering notes](https://jetychportfolio.netlify.app/#blog) · [ORCID](https://orcid.org/0009-0008-8585-051X)
