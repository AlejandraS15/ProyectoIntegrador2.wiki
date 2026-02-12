# 1. Product Definition

## 1.1 Problem Description

The Dental Expertos dental clinic currently has a presence mainly on social media (e.g., Instagram). However, a significant portion of its target audience is foreign clients, who have expressed that they have greater confidence in a clinic that has an official website with clear and comprehensive information. This lack of a formal website reduces the perception of credibility, limits the amount of information that can be displayed in a structured manner, and may decrease the acquisition of new patients.

The application focuses on usability, clear information presentation, and a modern, friendly interface for patients. The product consists of the development of a website for the prestigious dental clinic DENTAL EXPERTOS, designed to strengthen its digital presence and facilitate communication with current and potential patients.

---

## 1.2 Proposed Software Solution

A web application (website) will be developed for the Dental Expertos clinic, focused on presenting a professional, clear, and visually appealing image, with organized information about the clinic and its services.

In the first version, the site will be primarily informational and will aim to guide the user to make direct contact to schedule an appointment by redirecting them to WhatsApp with a predefined message. In the future, the project may evolve to incorporate features such as a guided chat within the site and/or an appointment scheduling module.

---

## 1.3 Project People and Roles

Table link: https://docs.google.com/spreadsheets/d/1RlNXxjCdx0irsYCwNzl1M1JntSopUaRpx3amD9k_Tv0/edit?usp=sharing

---

## 1.4 Target Audience

- Clients/patients looking for a reliable dental clinic.
- **Primary focus:** foreigners who prioritize more formal channels (website) when deciding which clinic to trust.
- **Secondary focus:** local audience (Medellín) interested in services such as orthodontics and cosmetic dental procedures.

---

## 1.5 Context

- The clinic is located in Medellín, Colombia.
- The website will be bilingual (Spanish and English) to cater to both foreign and local audiences.
- Expected access: mainly from mobile devices and also from computers.
- External interaction system (first version): WhatsApp for contact and scheduling.
- Future development: guided chat and/or internal appointment schedule.

---

## 1.6 Description of the Interaction Process (by User Type)

### User Type 1: Client/Patient (mainly foreign)

1. Accesses the website from a search engine or link (in Spanish or English).
2. Browses the sections: Home, Services, Cosmetic Procedures, Orthodontics, About Us, Testimonials, Location, and Contact.
3. Learns about treatments and builds trust with the clinic's information.
4. Decides to request information or schedule an appointment.
5. Presses the "Contact/Schedule via WhatsApp" button.
6. The system opens WhatsApp with a predefined message to facilitate contact.
7. The user sends the message and continues the conversation with the clinic to schedule the appointment.

### User Type 2: Clinic Staff (indirect interaction via external channel)

1. Receives the user's message on WhatsApp.
2. Answers questions, guides the patient, and coordinates the appointment/assessment.
3. Records or manages patient information in accordance with the clinic's internal process.

### Suggested Predefined Message (bilingual)

- **Spanish:** "Hola, soy ___. Me gustaría agendar una valoración/cita en Dental Expertos. ¿Qué disponibilidad tienen esta semana?"
- **English:** "Hello, my name is ___. I would like to schedule an appointment/consultation at Dental Expertos. What availability do you have this week?"

---

## 1.7 Glossary of Terms

| Term | Definition |
|------|------------|
| **Appointment** | Scheduled meeting between the patient and the clinic for care or review. |
| **Assessment** | Initial consultation where the patient's case is evaluated and an initial plan is defined. |
| **Treatment** | Set of procedures necessary to address a dental condition or need. |
| **Schedule** | Calendar where appointments and availability are organized. |
| **Specialist** | Clinic professional with training in a specific area (e.g., orthodontics or aesthetics). |
| **Diagnosis** | Result of the clinical evaluation that determines the patient's condition and needs. |
| **Laboratories** | External entities or technical processes that support the production of parts or supplies (depending on the treatment). |
| **Orthodontics** | Treatment aimed at correcting dental alignment and/or bite. |
| **Cosmetic procedures** | Treatments to improve dental appearance (e.g., smile design). |
| **Testimonials** | Comments or experiences from patients that support confidence in the clinic. |
| **Redirection to WhatsApp** | Website feature that opens WhatsApp to start an immediate conversation. |
| **Bilingual website** | Platform with content available in Spanish and English to expand reach. |

---

# 2. Determination of Needs

## 2.1 Functional Requirements

---

### 🔵 EPIC 1 — Corporate Identity & Presentation

> **Goal:** Communicate who we are and build trust from the first interaction.
> **Phase:** 1 — MVP

---

#### US-001 — Hero Section

**User story**
> As a new visitor, I want to see an impactful hero section when I land on the site, so that I immediately understand what Dental Expertos is and what it offers me.

**Acceptance criteria**
- [ ] The hero displays the clinic name, a tagline, and a visible "Book appointment" CTA
- [ ] The CTA redirects to WhatsApp with a predefined message
- [ ] The section is fully responsive (mobile, tablet, desktop)
- [ ] The background image or illustration is high quality and loads in under 3 seconds
- [ ] Text meets sufficient contrast ratio (WCAG AA minimum)

---

#### US-002 — About Us Section

**User story**
> As a potential patient, I want to learn about the clinic's history and values, so that I can evaluate whether it is a trustworthy place before booking.

**Acceptance criteria**
- [ ] The section displays the clinic's mission, vision and/or values
- [ ] Includes at least one differentiating fact (years of experience, number of patients, etc.)
- [ ] The design is consistent with the site's visual identity
- [ ] The section is readable on all devices

---

#### US-003 — Consistent Visual Identity

**User story**
> As the clinic owner, I want the entire site to reflect Dental Expertos' brand identity, so that it projects professionalism and coherence.

**Acceptance criteria**
- [ ] The official logo appears in the header and footer
- [ ] Colors, typography, and styles are consistent across all sections
- [ ] The site favicon uses the official logo
- [ ] No visual elements contradict the professional dental image

---

#### US-004 — Navigation Navbar

**User story**
> As a visitor, I want a clear and accessible navigation menu, so that I can easily move between sections of the site.

**Acceptance criteria**
- [ ] The navbar is sticky (remains visible on scroll)
- [ ] On mobile a functional hamburger menu is displayed
- [ ] Links smoothly anchor to each section (smooth scroll)
- [ ] The active item is visually highlighted
- [ ] The logo in the navbar takes the user back to the top of the page

---

### 🟢 EPIC 2 — Dental Services Catalog

> **Goal:** Clearly inform visitors about all available treatments.
> **Phase:** 1 — MVP

---

#### US-005 — Services Catalog

**User story**
> As a potential patient, I want to see all dental services with their descriptions and a way to contact the clinic for each one, so that I know if they cover my need and can act immediately.

**Acceptance criteria**
- [ ] At least 6 services are displayed in card format
- [ ] Each card shows: icon, service name, 2-3 line description, and a WhatsApp CTA
- [ ] The WhatsApp message for each CTA mentions the specific service
- [ ] The language is accessible (not overly technical)
- [ ] The grid is responsive: 1 column on mobile, 2 on tablet, 3 on desktop

---

#### US-006 — Highlight Featured Services

**User story**
> As the clinic owner, I want to highlight the most in-demand services, so that patients are guided towards our flagship treatments.

**Acceptance criteria**
- [ ] At least 3 services can be visually marked as "featured" or "most requested"
- [ ] Featured services have a distinct visual treatment (badge, border, color)
- [ ] Featured content is editable from the project data without touching the template

---

### 🟣 EPIC 3 — Professional Team

> **Goal:** Humanize the clinic and build trust through the team.
> **Phase:** 1 — MVP

---

#### US-007 — Team Profiles with Credentials

**User story**
> As a potential patient, I want to learn about the clinic's specialists along with their academic background, so that I feel confident before my first appointment.

**Acceptance criteria**
- [ ] A profile is displayed for each available specialist
- [ ] Each profile includes: professional photo, full name, specialty, credentials and academic background
- [ ] Photos have a uniform size and crop
- [ ] Information has no spelling errors or visibly incomplete data
- [ ] The section is responsive and looks good on mobile

---

### 🟡 EPIC 4 — Trust & Social Proof

> **Goal:** Reduce friction for new patients through real testimonials.
> **Phase:** 1 — MVP

---

#### US-008 — Testimonials Section with Ratings

**User story**
> As a visitor, I want to read other patients' experiences along with their ratings, so that I can decide with more confidence whether to book an appointment.

**Acceptance criteria**
- [ ] At least 4 patient testimonials are displayed
- [ ] Each testimonial includes: name, photo or avatar, star rating (1-5), and text
- [ ] Stars are rendered visually (not as plain text)
- [ ] Testimonials are displayed in a functional Swiper carousel
- [ ] The carousel has arrow and/or dot navigation
- [ ] Touch swipe works correctly on mobile devices

---

### 🟠 EPIC 5 — Facilities Gallery

> **Goal:** Show the clinic's physical environment to build confidence in the patient.
> **Phase:** 1 — MVP

---

#### US-009 — Photo Gallery

**User story**
> As a potential patient, I want to see photos of the facilities, so that I know what the place looks like before visiting.

**Acceptance criteria**
- [ ] The gallery displays at least 6 images of the facilities
- [ ] Images are optimized with Nuxt Image (WebP format, lazy loading)
- [ ] The gallery has an attractive layout (grid or carousel)
- [ ] Images do not distort or pixelate on any device

---

#### US-010 — Expanded Image View

**User story**
> As a visitor, I want to view photos in full size, so that I can better appreciate the details of the facilities.

**Acceptance criteria**
- [ ] Clicking on an image opens it in a modal or lightbox
- [ ] The modal can be closed by clicking outside or using the X button
- [ ] Navigation between images inside the modal works correctly
- [ ] The modal is keyboard accessible (Escape to close)

---

### 🔴 EPIC 6 — Appointment Booking via WhatsApp

> **Goal:** Convert visitors into patients with the least possible friction.
> **Phase:** 1 — MVP

---

#### US-011 — Floating WhatsApp Button

**User story**
> As a visitor anywhere on the site, I want quick access to WhatsApp, so that I can book an appointment without having to search for the contact.

**Acceptance criteria**
- [ ] A floating WhatsApp button is visible across all sections
- [ ] The button opens WhatsApp with a predefined message: *"Hi, I'd like to book an appointment at Dental Expertos"*
- [ ] The button does not obstruct important content on mobile
- [ ] The button has an animation or "active" indicator

---

#### US-012 — Contextual Booking CTA

**User story**
> As a patient interested in a specific service, I want to book an appointment related to that service directly from the same section, so that I don't have to search for how to contact them.

**Acceptance criteria**
- [ ] The WhatsApp message includes the name of the service of interest
- [ ] Each relevant section (Hero, Services, Team) has at least one visible CTA
- [ ] CTAs are consistent in design and behavior
- [ ] They work correctly on both mobile (WhatsApp app) and desktop (WhatsApp Web)

---

#### US-013 — Visible Contact Information

**User story**
> As a patient, I want to easily find the clinic's phone number, address and hours, so that I can contact them or visit without any complications.

**Acceptance criteria**
- [ ] The footer displays: phone number, address, business hours and social media links
- [ ] The address has a link to Google Maps
- [ ] The phone number is clickable (`tel:` link) on mobile
- [ ] The information is accurate and up to date

---

### ⚫ EPIC 7 — SEO, Performance & Accessibility

> **Goal:** Ensure the site is discoverable on Google, loads fast, and is usable by everyone.
> **Phase:** 1 — MVP

---

#### US-014 — Basic SEO Optimization

**User story**
> As the clinic owner, I want the site to appear in Google searches related to dentistry in my city, so that I can attract patients organically.

**Acceptance criteria**
- [ ] Each page has a unique and descriptive title and meta description
- [ ] Images have descriptive `alt` attributes
- [ ] The site has an automatically generated `sitemap.xml`
- [ ] The `robots.txt` file is correctly configured
- [ ] URLs are clean and semantic

---

#### US-015 — Performance & Fast Load

**User story**
> As a visitor, I want the site to load quickly on my phone, so that I don't abandon it due to slowness.

**Acceptance criteria**
- [ ] Lighthouse Performance score is ≥ 85
- [ ] Images use WebP format and have lazy loading
- [ ] No render-blocking resources in above-the-fold content
- [ ] LCP (Largest Contentful Paint) is under 2.5 seconds

---

#### US-016 — Full Responsive Design

**User story**
> As a patient browsing from their phone, I want the site to look and work perfectly on my device, so that I have a good experience regardless of screen size.

**Acceptance criteria**
- [ ] The site is fully functional at: 375px (iPhone SE), 768px (tablet) and 1280px (desktop)
- [ ] No horizontal scroll at any breakpoint
- [ ] Text is readable without zooming
- [ ] Buttons and touch elements have a minimum 44×44px touch area

---

#### US-017 — Analytics & Monitoring

**User story**
> As the clinic owner, I want to know how many people visit the site and which sections they view the most, so that I can make decisions about content and featured services.

**Acceptance criteria**
- [ ] Google Analytics 4 is configured and receiving data
- [ ] Microsoft Clarity is active with session recordings enabled
- [ ] Key events are tracked: WhatsApp click, services view, team view
- [ ] The analytics script does not drop the performance score below 85

---

### 🟤 EPIC 8 — Contact & Appointment Form

> **Goal:** Offer a structured alternative to WhatsApp for requesting appointments.
> **Phase:** 2

---

#### US-018 — Appointment Request Form

**User story**
> As a patient, I want to fill out a form to request an appointment, so that I can do it in an organized way without needing to open WhatsApp.

**Acceptance criteria**
- [ ] The form includes: full name, phone number, email, service of interest, preferred date and optional message
- [ ] All required fields are clearly marked
- [ ] Validation runs in real time using VeeValidate + Zod
- [ ] The submit button is disabled while the request is being processed
- [ ] A clear confirmation message is shown upon successful submission

---

#### US-019 — Form Field Validation

**User story**
> As a visitor, I want to receive clear error messages if I fill out the form incorrectly, so that I can fix it easily without frustration.

**Acceptance criteria**
- [ ] Each field shows its specific error below (not a generic message)
- [ ] Email validates correct format in real time
- [ ] Phone number accepts only valid numeric format
- [ ] Date field does not allow past dates or non-business days
- [ ] The form cannot be submitted with required fields empty

---

#### US-020 — Email Notification System

**User story**
> As the clinic owner and as a patient, we both want to receive an email confirmation when an appointment is requested, so that both parties are informed throughout the process.

**Acceptance criteria**
- [ ] The clinic receives an email with all patient data (name, service, date, contact)
- [ ] The patient receives a confirmation email with a summary of their request and estimated response time
- [ ] Both emails are sent via Resend
- [ ] Email design is consistent with Dental Expertos' visual identity
- [ ] If sending fails, the system shows a friendly error and invites the user to contact via WhatsApp

---

#### US-021 — Service Selection in the Form

**User story**
> As a patient, I want to select the treatment I'm interested in from the form, so that the clinic knows in advance what I need.

**Acceptance criteria**
- [ ] The service field is a dropdown with all services from the catalog
- [ ] The dropdown is fed from the same data source as the services section
- [ ] If the patient arrives from a service-specific CTA, that service is pre-selected
- [ ] The option "I'm not sure / I need guidance" is available

---

#### US-022 — Form Anti-Spam Protection

**User story**
> As the clinic owner, I want the form to have basic bot protection, so that I don't receive fake appointment requests.

**Acceptance criteria**
- [ ] The form implements a honeypot or invisible reCAPTCHA
- [ ] Suspicious requests are rejected without affecting the legitimate user's experience
- [ ] The form endpoint is not publicly accessible without validation

---

### 🤖 EPIC 9 — AI-Powered Virtual Assistant

> **Goal:** Automatically resolve frequent patient questions 24/7.
> **Phase:** 2

---

#### US-023 — Chat Widget on the Site

**User story**
> As a visitor with questions, I want access to a virtual assistant on the site, so that I can get answers without having to call or wait for a response.

**Acceptance criteria**
- [ ] The chat widget is visible as a floating button on all pages
- [ ] Clicking it opens a chat window without leaving the site
- [ ] The widget design is consistent with Dental Expertos' visual identity
- [ ] The widget does not interfere with the WhatsApp button or other floating elements
- [ ] It is fully functional on mobile

---

## 2.2 Competitive Analysis

Identify platforms and digital solutions that offer functionalities similar to those contemplated in the **DENTAL EXPERTOS** project, in order to analyze the current market and define the differentiating factor of our proposal.

---

### 2.2.1 [Doctoralia](https://www.doctoralia.com.co)

**Company:** Docplanner Group

**Description:**
Doctoralia is a digital platform that allows patients to search for healthcare professionals, read reviews, view medical profiles, and book appointments online.

**Main Features**
- Search for specialists by city and specialty
- Professional profile with photo and academic information
- Review and rating system
- Online appointment booking

**Differentiation Compared to Our Solution**
- Doctoralia is a multi-specialty platform, while our solution focuses exclusively on the DENTAL EXPERTOS clinic.
- Our platform strengthens the clinic's own brand identity.
- Direct contact via WhatsApp is prioritized, generating more personalized communication.
- No dependency on an external platform for visibility.

---

### 2.2.2 [SimplyBook.me](https://simplybook.me)

**Company:** SimplyBook.me
**Cost:** Free plan available; paid subscription plans with advanced features (pricing varies depending on selected plan).

**Description:**
SimplyBook.me is an online appointment scheduling platform designed for service-based businesses, including dental clinics. It allows clinics to create a branded booking page, manage staff availability, and automate appointment confirmations and reminders via email or SMS.

**Main Features**
- 24/7 online appointment booking
- Customizable booking website with clinic branding
- Automated email and SMS reminders
- Staff and multi-location management
- Pre-appointment intake forms
- Integration with external tools and payment systems

**Differentiation Compared to Our Solution**
- SimplyBook.me is a third-party booking platform focused on full appointment management, while our solution is a dedicated website built exclusively for **DENTAL EXPERTOS**.
- Our platform strengthens the clinic's brand identity without relying on external scheduling systems.
- Instead of complex booking systems, we prioritize fast and direct communication through WhatsApp.
- Our solution focuses on usability, modern design, and immediate patient conversion.

---

### 2.2.3 [Example Local Dental Clinic](https://www.clinicadentalsonrie.com)

**Company:** Independent private clinic

**Description:**
Informative website presenting dental services, specialists, and contact information.

**Main Features**
- Service information
- Specialist profiles
- Image gallery
- Contact form

**Differentiation Compared to Our Solution**
- Our proposal prioritizes a modern and minimalist user experience.
- Direct WhatsApp integration through a floating button.
- Design based on customized mockups.
- Strategic focus on conversion and ease of navigation.

---

# 3. User Story Mapping and Product Backlog

## 3.1 Story Mapping

[Link here](https://1drv.ms/x/c/ae97eb0ad4ad7e67/IQDCm-43NKrCSaLtc8uTJz_xAe5y6tQ2dZBjElZ1353TWU8?e=pDkyQj)

---

## 3.2 Backlog

---

## 3.3 Sprint 1 Planning

[Link here](https://1drv.ms/x/c/ae97eb0ad4ad7e67/IQDCm-43NKrCSaLtc8uTJz_xAe5y6tQ2dZBjElZ1353TWU8?e=pDkyQj)

---

# 4. Architectural Design

The system follows a layered architecture that separates presentation, business logic, and data management. This approach improves maintainability, scalability, and clarity of responsibilities within the application.

## 4.1 Scope

MVP Scope (first version)

Objective: launch the informational website for the clinic and enable a guided WhatsApp booking flow with confirmation and internal record keeping.

Includes:

Public website: Home, “About Us,” services, promotions, location, business hours, contact.

CTA “Book via WhatsApp” (button visible throughout the site).

WhatsApp booking flow (semi-automated):

- Collection of minimum required data: name, service, desired date/time, location/professional (if applicable).

- Availability validation against the schedule.

- Appointment confirmation + reminder (with option to reschedule/cancel).

Internal dashboard (basic):

- View appointments, status, patient details.

- Create/edit/cancel appointments.

- Block time slots (unavailable).

Notifications: confirmation and reminder via WhatsApp.


## 4.2 System Dimensions and Non-Functional Requirements

Expected Dimensions (reasonable estimates)

Web traffic: 20–200 visits/day (campaign-driven peaks).

Bookings: 10–50/day.

WhatsApp messages: 50–100/day (depending on the bot and reminders).

Concurrency: low to medium (1–20 simultaneous web users; 1–5 admins in the dashboard).

Non-Functional Requirements (priority)

Performance

- Public website: LCP < 2.5s on mobile (image optimization, CDN, SSR/SSG).

- Admin panel: responses < 500ms for common operations.

Availability

- MVP target: 99.5% monthly uptime.

- Critical components: API + DB + WhatsApp webhook.

Security

- Mandatory HTTPS, HSTS.

- Authentication/Authorization for admin (secure JWT/cookies, simple RBAC).

- OWASP protections: CSRF (if applicable), rate limiting, input validation, security headers.

- Encryption at rest for the database (provider-managed).

- Basic auditing (who created/canceled appointments).

Privacy and Compliance

- Data minimization: only necessary data for booking.

- Defined retention policy (e.g., messages retained 6–12 months according to policy).

- Consent for notifications/reminders.

Scalability

- Stateless API design + centralized database.

- Isolate “WhatsApp messaging” as a module/service (to expand to other channels later).

Observability

- Structured logs, basic tracing.

- Alerts for webhook failures and 5xx errors.

Usability/Accessibility

- Informational website following best practices (contrast, mobile navigation, SEO).

- Clear, short booking flow with human fallback option.

## 4.3 Domain modeling

Main Entities

Patient: name, phone number, consent, basic notes.

Service: name, estimated duration, reference price, description.

Professional/Dentist: name, specialty, schedule (if applicable).

Availability / Schedule Block: available/unavailable time slots.

Appointment (Booking): date/time, status (pending/confirmed/canceled/no-show), service, patient, channel (WhatsApp/Web), notes.

WhatsApp Conversation: flow status, latest messages, correlation with patient/appointment.

Admin User: roles (admin/receptionist).


![WhatsApp Image 2026-02-11 at 12 05 58 AM](https://github.com/user-attachments/assets/b1b7543b-c686-4207-b2d8-1c3bde1910fa)


## 4.4 Architecture Diagram

The following diagram shows a microservices architecture diagram where it is possible to see all the technologies that are going to be used during the development of the project.


## 🛠 Tech Stack

| Category         | Technology / Tool          |
|------------------|----------------------------|
| Framework        | Nuxt 3 + Vue 3             |
| Styling          | Tailwind CSS               |
| Images           | Nuxt Image                 |
| UI Components    | Headless UI                |
| Carousel         | Swiper                     |
| Icons            | Heroicons                  |
| Utilities        | VueUse                     |
| Database         | Supabase                   |
| AI               | Claude API + Vercel AI SDK |
| Email            | Resend                     |
| WhatsApp         | URL Scheme                 |
| Forms            | VeeValidate + Zod          |
| Hosting          | Vercel                     |
| Analytics        | GA4 + Clarity              |
| Error Tracking   | Sentry                     |
| Blog CMS         | Nuxt Content               |
| Package Manager  | pnpm                       |
| Editor           | Cursor                     |
| Linting          | ESLint + Prettier          |


                           ┌─────────────────────────┐
                           │        👤 USER          │
                           │   Browser / Mobile      │
                           └─────────────┬───────────┘
                                         │
                                         ▼
                     ┌──────────────────────────────────┐
                     │        🌐 FRONTEND (Vercel)      │
                     │  Nuxt 3 + Vue 3 (SSR/SSG)        │
                     │  Tailwind + Headless UI          │
                     └─────────────┬────────────────────┘
                                   │
                                   ▼
                     ┌──────────────────────────────────┐
                     │        ⚡ API LAYER               │
                     │  Server Routes / Edge Functions  │
                     │  Stateless                       │
                     └───────┬───────────┬──────────────┘
                             │           │
        ─────────────────────┼───────────┼─────────────────────
                             │           │
                             ▼           ▼
                 ┌────────────────┐  ┌────────────────┐
                 │ 📅 Booking     │  │ 💬 WhatsApp    │
                 │ Service        │  │ Service        │
                 └───────┬────────┘  └───────┬────────┘
                         │                   │
                         └──────────┬────────┘
                                    ▼
                        ┌─────────────────────┐
                        │ 🗄 Supabase DB      │
                        │ PostgreSQL          │
                        └─────────────────────┘


     Additional Microservices:
     ┌───────────────────────────────┐
     │ 🤖 AI Service (Claude API)    │
     │ 📧 Email Service (Resend)     │
     │ 🔐 Auth Service (Supabase)    │
     └───────────────────────────────┘


     Observability:
     ┌───────────────────────────────┐
     │ 📊 GA4 + Clarity              │
     │ 🚨 Sentry                     │
     └───────────────────────────────┘




# 5. Interface Design

The following mockups represent the main screens of the application, ordered according to the user navigation flow.

---

## 5.1 Home

Main landing page where users are introduced to the clinic and can navigate to the main sections.

![Home Mockup](https://github.com/user-attachments/assets/9a19245c-f394-4ea7-99c6-20dd9b43e5ba)

---

## 5.2 Services

Section displaying the dental services offered, with clear descriptions and visual support.

![Services Mockup](https://github.com/user-attachments/assets/2d791eac-5649-4b6d-abfc-993017767961)

---

## 5.3 Technology

Screen highlighting the technology and tools used by the clinic to provide high-quality treatments.

![Technology Mockup](https://github.com/user-attachments/assets/1dab44f0-399a-4bee-a846-3483da9c19f4)

---

## 5.4 Specialist Team

Page presenting the dental specialists, including their experience and areas of expertise.

![Specialist Team Mockup](https://github.com/user-attachments/assets/316f7863-90dd-4024-afef-df739132f65f)

---

## 5.5 Testimonials

Section where patients can read reviews and testimonials about their experience with the clinic.

![Testimonials Mockup](https://github.com/user-attachments/assets/38522168-6d9b-460d-88fb-92897d57fae7)

---

## 5.6 Gallery

Visual gallery showcasing the clinic's facilities, equipment, and environment.

![Gallery Mockup](https://github.com/user-attachments/assets/18f9805f-0552-435d-89b1-cf26a9f9bf1e)

![Gallery Mockup - Additional View](https://github.com/user-attachments/assets/72efb732-e2e2-496a-90b4-9bec4c3e825b)
