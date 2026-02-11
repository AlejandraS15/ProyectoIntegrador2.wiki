# 1 Product Definition

## 1.1 Problem description
The Dental Expertos dental clinic currently has a presence mainly on social media (e.g., Instagram). However, a significant portion of its target audience is foreign clients, who have expressed that they have greater confidence in a clinic that has an official website with clear and comprehensive information. This lack of a formal website reduces the perception of credibility, limits the amount of information that can be displayed in a structured manner, and may decrease the acquisition of new patients.

The application focuses on usability, clear information presentation, and a modern, friendly interface for patients.
The product consists of the development of a website for the prestigious dental clinic DENTAL EXPERTOS, designed to strengthen its digital presence and facilitate communication with current and potential patients.

## 1.2 Proposed software solution
A web application (website) will be developed for the Dental Expertos clinic, focused on presenting a professional, clear, and visually appealing image, with organized information about the clinic and its services.
In the first version, the site will be primarily informational and will aim to guide the user to make direct contact to schedule an appointment by redirecting them to WhatsApp with a predefined message.
In the future, the project may evolve to incorporate features such as a guided chat within the site and/or an appointment scheduling module.

## 1.3 Project people and roles
Table link: https://docs.google.com/spreadsheets/d/1RlNXxjCdx0irsYCwNzl1M1JntSopUaRpx3amD9k_Tv0/edit?usp=sharing

## 1.4 Target audience
- Clients/patients looking for a reliable dental clinic.
- Primary focus: foreigners who prioritize more formal channels (website) when deciding which clinic to trust.
- Secondary focus: local audience (Medellín) interested in services such as: Orthodontics and cosmetic dental procedures.

## 1.5 Context
- The clinic is located in Medellín, Colombia.
- The website will be bilingual (Spanish and English) to cater to both foreign and local audiences.
- Expected access: mainly from mobile devices and also from computers.
- External interaction system (first version): WhatsApp for contact and scheduling.
- Future development: guided chat and/or internal appointment schedule.

## 1.6 Description of the interaction process (by user type)

User type 1: Client/Patient (mainly foreign)
1. Accesses the website from a search engine or link (in Spanish or English).
2. Browse the sections: Home, Services, Cosmetic Procedures, Orthodontics, About Us, Testimonials, Location, and Contact.
3. Learn about treatments and build trust with the clinic's information.
4. Decide to request information or schedule an appointment.
5. Press the “Contact/Schedule via WhatsApp” button.
6. The system opens WhatsApp with a predefined message to facilitate contact.
7. The user sends the message and continues the conversation with the clinic to schedule the appointment.

User type 2: Clinic staff (indirect interaction via external channel)
1. Receives the user's message on WhatsApp.
2. Answers questions, guides the patient, and coordinates the appointment/assessment.
3. Records or manages patient information in accordance with the clinic's internal process.

Suggested predefined message (bilingual)
- Spanish: “Hola, soy ___. Me gustaría agendar una valoración/cita en Dental Expertos. ¿Qué disponibilidad tienen esta semana?”
- English: “Hello, my name is ___. I would like to schedule an appointment/consultation at Dental Expertos. What availability do you have this week?”


## 1.7 Glossary of terms
- Appointment: scheduled meeting between the patient and the clinic for care or review.
- Assessment: initial consultation where the patient's case is evaluated and an initial plan is defined.
- Treatment: set of procedures necessary to address a dental condition or need.
- Schedule: calendar where appointments and availability are organized.
- Specialist: clinic professional with training in a specific area (e.g., orthodontics or aesthetics).
- Diagnosis: result of the clinical evaluation that determines the patient's condition and needs.
- Laboratories: external entities or technical processes that support the production of parts or supplies (depending on the treatment).
- Orthodontics: treatment aimed at correcting dental alignment and/or bite.
- Cosmetic procedures: treatments to improve dental appearance (e.g., smile design).
- Testimonials: comments or experiences from patients that support confidence in the clinic.
- Redirection to WhatsApp: website feature that opens WhatsApp to start an immediate conversation.
- Bilingual website: platform with content available in Spanish and English to expand reach.

---

# 2 Determination of needs
## 2.1 Functional Requirements

## 2.2 Competitive Analysis

Identify platforms and digital solutions that offer functionalities similar to those contemplated in the **DENTAL EXPERTOS** project, in order to analyze the current market and define the differentiating factor of our proposal.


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
- Our platform strengthens the clinic’s own brand identity.  
- Direct contact via WhatsApp is prioritized, generating more personalized communication.  
- No dependency on an external platform for visibility.  

---

### 2.2.2 [SimplyBook.me](https://simplybook.me)

**Company:** SimplyBook.me  
**Cost:** Free plan available; paid subscription plans with advanced features (pricing varies depending on selected plan).

**Description:**  
SimplyBook.me is an online appointment scheduling platform designed for service-based businesses, including dental clinics. It allows clinics to create a branded booking page, manage staff availability, and automate appointment confirmations and reminders via email or SMS.

**Main Features:**
- 24/7 online appointment booking  
- Customizable booking website with clinic branding  
- Automated email and SMS reminders  
- Staff and multi-location management  
- Pre-appointment intake forms  
- Integration with external tools and payment systems  

**Differentiation Compared to Our Solution:**
- SimplyBook.me is a third-party booking platform focused on full appointment management, while our solution is a dedicated website built exclusively for **DENTAL EXPERTOS**.
- Our platform strengthens the clinic’s brand identity without relying on external scheduling systems.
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

# 3 User Story Mapping and Product Backlog
## 3.1 Story Mapping
[Enlace aquí](https://1drv.ms/x/c/ae97eb0ad4ad7e67/IQDCm-43NKrCSaLtc8uTJz_xAe5y6tQ2dZBjElZ1353TWU8?e=pDkyQj)
## 3.2 Backlog
## 🔵 ÉPICA 1 — Identidad y Presentación Corporativa

> **Objetivo:** Comunicar quiénes somos y generar confianza desde el primer contacto.
> **Fase:** 1 — MVP

---

### US-001 — Hero Section

**Historia de usuario**
> Como visitante nuevo, quiero ver una sección principal impactante al entrar al sitio, para entender de inmediato qué es Dental Expertos y qué me ofrece.

**Criterios de aceptación**
- [ ] El hero muestra el nombre de la clínica, un tagline y un CTA visible de "Agendar cita"
- [ ] El CTA redirige directamente a WhatsApp con mensaje predefinido
- [ ] La sección es completamente responsive (móvil, tablet, desktop)
- [ ] La imagen de fondo o ilustración es de alta calidad y carga en menos de 3 segundos
- [ ] El texto tiene contraste suficiente (WCAG AA mínimo)

---

### US-002 — Sección Nosotros

**Historia de usuario**
> Como paciente potencial, quiero conocer la historia y valores de la clínica, para evaluar si es un lugar confiable antes de agendar.

**Criterios de aceptación**
- [ ] Se muestra misión, visión y/o valores de la clínica
- [ ] Incluye al menos un dato diferenciador (años de experiencia, número de pacientes, etc.)
- [ ] El diseño es coherente con la identidad visual del sitio
- [ ] La sección es legible en todos los dispositivos

---

### US-003 — Identidad Visual Consistente

**Historia de usuario**
> Como dueño de la clínica, quiero que todo el sitio refleje la identidad de marca de Dental Expertos, para proyectar profesionalismo y coherencia.

**Criterios de aceptación**
- [ ] El logo oficial aparece en header y footer
- [ ] Los colores, tipografías y estilos son consistentes en todas las secciones
- [ ] El favicon del sitio usa el logo oficial
- [ ] No hay elementos visuales que contradigan la imagen odontológica profesional

---

### US-004 — Navbar de Navegación

**Historia de usuario**
> Como visitante, quiero un menú de navegación claro y accesible, para desplazarme fácilmente entre las secciones del sitio.

**Criterios de aceptación**
- [ ] El navbar es sticky (se mantiene visible al hacer scroll)
- [ ] En móvil se muestra un menú hamburguesa funcional
- [ ] Los links anclan suavemente a cada sección (smooth scroll)
- [ ] El ítem activo se resalta visualmente
- [ ] El logo en el navbar lleva al inicio de la página

---

## 🟢 ÉPICA 2 — Catálogo de Servicios Odontológicos

> **Objetivo:** Informar claramente sobre todos los tratamientos disponibles.
> **Fase:** 1 — MVP

---

### US-005 — Catálogo de Servicios

**Historia de usuario**
> Como paciente potencial, quiero ver todos los servicios dentales con su descripción y cómo contactar para cada uno, para saber si atienden mi necesidad y actuar de inmediato.

**Criterios de aceptación**
- [ ] Se muestran mínimo 6 servicios en formato de tarjetas (cards)
- [ ] Cada tarjeta muestra: icono, nombre, descripción de 2-3 líneas y CTA a WhatsApp
- [ ] El mensaje de WhatsApp de cada CTA menciona el servicio específico
- [ ] El lenguaje es accesible (no excesivamente técnico)
- [ ] El grid es responsive: 1 columna en móvil, 2 en tablet, 3 en desktop

---

### US-006 — Destacar Servicios Principales

**Historia de usuario**
> Como dueño de la clínica, quiero resaltar los servicios más demandados, para orientar al paciente hacia nuestros tratamientos estrella.

**Criterios de aceptación**
- [ ] Al menos 3 servicios pueden marcarse visualmente como "destacados" o "más solicitados"
- [ ] Los servicios destacados tienen un tratamiento visual diferente (badge, borde, color)
- [ ] El contenido destacado es editable desde los datos del proyecto sin tocar el template

---

## 🟣 ÉPICA 3 — Equipo Profesional

> **Objetivo:** Humanizar la clínica y generar confianza a través del equipo.
> **Fase:** 1 — MVP

---

### US-007 — Perfiles del Equipo con Credenciales

**Historia de usuario**
> Como paciente potencial, quiero conocer a los especialistas de la clínica junto con su formación académica, para sentir confianza antes de mi primera cita.

**Criterios de aceptación**
- [ ] Se muestra el perfil de cada especialista disponible
- [ ] Cada perfil incluye: foto profesional, nombre completo, especialidad, credenciales y formación académica
- [ ] Las fotos tienen tamaño y recorte uniforme
- [ ] La información no tiene errores ortográficos ni datos incompletos visibles
- [ ] La sección es responsive y se ve bien en móvil

---

## 🟡 ÉPICA 4 — Confianza y Prueba Social

> **Objetivo:** Reducir la fricción de nuevos pacientes mediante testimonios reales.
> **Fase:** 1 — MVP

---

### US-008 — Sección de Testimonios con Calificaciones

**Historia de usuario**
> Como visitante, quiero leer experiencias de otros pacientes con su calificación, para decidir con más confianza si agendo una cita.

**Criterios de aceptación**
- [ ] Se muestran mínimo 4 testimonios de pacientes
- [ ] Cada testimonio incluye: nombre, foto o avatar, calificación en estrellas (1-5) y texto
- [ ] Las estrellas se renderizan visualmente (no como texto)
- [ ] Los testimonios están en un carousel funcional con Swiper
- [ ] El carousel tiene navegación con flechas y/o dots
- [ ] Es funcional en touch (swipe) en dispositivos móviles

---

## 🟠 ÉPICA 5 — Galería de Instalaciones

> **Objetivo:** Mostrar el ambiente físico de la clínica para generar seguridad en el paciente.
> **Fase:** 1 — MVP

---

### US-009 — Galería Fotográfica

**Historia de usuario**
> Como paciente potencial, quiero ver fotos de las instalaciones, para saber cómo es el lugar antes de visitarlo.

**Criterios de aceptación**
- [ ] La galería muestra mínimo 6 imágenes de las instalaciones
- [ ] Las imágenes están optimizadas con Nuxt Image (formato WebP, lazy loading)
- [ ] La galería tiene un layout atractivo (grid o carousel)
- [ ] Las imágenes no distorsionan ni se pixelan en ningún dispositivo

---

### US-010 — Visualización Ampliada de Imágenes

**Historia de usuario**
> Como visitante, quiero poder ver las fotos en tamaño grande, para apreciar mejor los detalles de las instalaciones.

**Criterios de aceptación**
- [ ] Al hacer clic en una imagen se abre en un modal o lightbox
- [ ] El modal permite cerrar con clic fuera o con botón X
- [ ] La navegación entre imágenes dentro del modal funciona correctamente
- [ ] El modal es accesible con teclado (Escape para cerrar)

---

## 🔴 ÉPICA 6 — Agendamiento vía WhatsApp

> **Objetivo:** Convertir visitantes en pacientes con la menor fricción posible.
> **Fase:** 1 — MVP

---

### US-011 — Botón Flotante de WhatsApp

**Historia de usuario**
> Como visitante en cualquier parte del sitio, quiero tener acceso rápido a WhatsApp, para agendar una cita sin tener que buscar el contacto.

**Criterios de aceptación**
- [ ] Existe un botón flotante de WhatsApp visible en todas las secciones
- [ ] El botón abre WhatsApp con un mensaje predefinido: *"Hola, quiero agendar una cita en Dental Expertos"*
- [ ] El botón no obstruye contenido importante en móvil
- [ ] El botón tiene animación o indicador de "activo"

---

### US-012 — CTA de Agendamiento Contextual

**Historia de usuario**
> Como paciente interesado en un servicio específico, quiero agendar una cita relacionada a ese servicio desde la misma sección, para no tener que buscar cómo contactarlos.

**Criterios de aceptación**
- [ ] El mensaje de WhatsApp incluye el nombre del servicio de interés
- [ ] Cada sección relevante (Hero, Servicios, Equipo) tiene al menos un CTA visible
- [ ] Los CTAs son consistentes en diseño y comportamiento
- [ ] Funcionan correctamente tanto en móvil (app WhatsApp) como en desktop (WhatsApp Web)

---

### US-013 — Información de Contacto Visible

**Historia de usuario**
> Como paciente, quiero encontrar fácilmente el número de teléfono, dirección y horarios de la clínica, para contactarlos o visitarlos sin complicaciones.

**Criterios de aceptación**
- [ ] El footer muestra: teléfono, dirección, horarios de atención y redes sociales
- [ ] La dirección tiene un enlace a Google Maps
- [ ] El teléfono es clickeable (`tel:` link) en móvil
- [ ] La información es precisa y está actualizada

---

## ⚫ ÉPICA 7 — SEO, Performance y Accesibilidad

> **Objetivo:** Que el sitio sea encontrado en Google, cargue rápido y sea usable por todos.
> **Fase:** 1 — MVP

---

### US-014 — Optimización SEO Básica

**Historia de usuario**
> Como dueño de la clínica, quiero que el sitio aparezca en búsquedas de Google relacionadas con odontología en mi ciudad, para atraer pacientes orgánicamente.

**Criterios de aceptación**
- [ ] Cada página tiene title y meta description únicos y descriptivos
- [ ] Las imágenes tienen atributo `alt` descriptivo
- [ ] El sitio tiene `sitemap.xml` generado automáticamente
- [ ] El archivo `robots.txt` está configurado correctamente
- [ ] Las URLs son limpias y semánticas

---

### US-015 — Performance y Carga Rápida

**Historia de usuario**
> Como visitante, quiero que el sitio cargue rápidamente desde mi celular, para no abandonarlo por lentitud.

**Criterios de aceptación**
- [ ] El score de Lighthouse en Performance es ≥ 85
- [ ] Las imágenes usan formato WebP y tienen lazy loading
- [ ] No hay recursos bloqueantes del render en above-the-fold
- [ ] El LCP (Largest Contentful Paint) es menor a 2.5 segundos

---

### US-016 — Diseño Responsive Completo

**Historia de usuario**
> Como paciente que navega desde su celular, quiero que el sitio se vea y funcione perfectamente en mi dispositivo, para tener una buena experiencia sin importar la pantalla.

**Criterios de aceptación**
- [ ] El sitio es completamente funcional en: 375px (iPhone SE), 768px (tablet) y 1280px (desktop)
- [ ] No hay scroll horizontal en ningún breakpoint
- [ ] Los textos son legibles sin hacer zoom
- [ ] Los botones y elementos táctiles tienen mínimo 44×44px de área de toque

---

### US-017 — Analítica y Monitoreo

**Historia de usuario**
> Como dueño de la clínica, quiero saber cuántas personas visitan el sitio y qué secciones consultan más, para tomar decisiones sobre el contenido y los servicios destacados.

**Criterios de aceptación**
- [ ] Google Analytics 4 está configurado y recibiendo datos
- [ ] Microsoft Clarity está activo con grabaciones de sesión habilitadas
- [ ] Los eventos clave están trackeados: clic en WhatsApp, vista de servicios, vista de equipo
- [ ] El script de analítica no impacta el score de performance por debajo de 85

---

## 🟤 ÉPICA 8 — Formulario de Contacto y Agendamiento

> **Objetivo:** Ofrecer una alternativa estructurada a WhatsApp para solicitar citas.
> **Fase:** 2

---

### US-018 — Formulario de Agendamiento de Cita

**Historia de usuario**
> Como paciente, quiero completar un formulario para solicitar una cita, para hacerlo de forma ordenada sin necesidad de abrir WhatsApp.

**Criterios de aceptación**
- [ ] El formulario incluye: nombre completo, teléfono, correo electrónico, servicio de interés, fecha preferida y mensaje opcional
- [ ] Todos los campos obligatorios están claramente marcados
- [ ] La validación se ejecuta en tiempo real con VeeValidate + Zod
- [ ] El botón de envío se deshabilita mientras se procesa la solicitud
- [ ] Al enviar exitosamente se muestra un mensaje de confirmación claro

---

### US-019 — Validación de Campos del Formulario

**Historia de usuario**
> Como visitante, quiero recibir mensajes de error claros si lleno mal el formulario, para corregirlo fácilmente sin frustraciones.

**Criterios de aceptación**
- [ ] Cada campo muestra su error específico debajo (no un mensaje genérico)
- [ ] El email valida formato correcto en tiempo real
- [ ] El teléfono acepta solo formato numérico válido
- [ ] La fecha no permite seleccionar días pasados ni días no laborables
- [ ] No se puede enviar el formulario con campos obligatorios vacíos

---

### US-020 — Sistema de Notificaciones por Email

**Historia de usuario**
> Como dueño de la clínica y como paciente, queremos recibir confirmación por email al momento de solicitar una cita, para que ambas partes estén informadas del proceso.

**Criterios de aceptación**
- [ ] La clínica recibe un email con todos los datos del paciente (nombre, servicio, fecha, contacto)
- [ ] El paciente recibe un email de confirmación con el resumen de su solicitud y tiempo estimado de respuesta
- [ ] Ambos emails se envían vía Resend
- [ ] El diseño de los emails es coherente con la identidad visual de Dental Expertos
- [ ] Si el envío falla, el sistema muestra un error amigable e invita a contactar por WhatsApp

---

### US-021 — Selección de Servicio en el Formulario

**Historia de usuario**
> Como paciente, quiero seleccionar el tratamiento de mi interés desde el formulario, para que la clínica sepa de antemano qué necesito.

**Criterios de aceptación**
- [ ] El campo de servicio es un dropdown con todos los servicios del catálogo
- [ ] El dropdown se alimenta desde la misma fuente de datos que la sección de servicios
- [ ] Si el paciente llega desde un CTA de servicio específico, ese servicio aparece preseleccionado
- [ ] La opción "No sé / necesito orientación" está disponible

---

### US-022 — Protección Anti-Spam del Formulario

**Historia de usuario**
> Como dueño de la clínica, quiero que el formulario tenga protección básica contra bots, para no recibir solicitudes falsas.

**Criterios de aceptación**
- [ ] El formulario implementa honeypot o reCAPTCHA invisible
- [ ] Las solicitudes sospechosas son rechazadas sin afectar la experiencia del usuario legítimo
- [ ] El endpoint del formulario no es accesible públicamente sin validación

---

## 🤖 ÉPICA 9 — Asesor Virtual con Inteligencia Artificial

> **Objetivo:** Resolver dudas frecuentes de pacientes de forma automática, 24/7.
> **Fase:** 2

---

### US-023 — Chat Widget Visible en el Sitio

**Historia de usuario**
> Como visitante con dudas, quiero tener acceso a un asistente virtual en el sitio, para resolver mis preguntas sin tener que llamar o esperar respuesta.

**Criterios de aceptación**
- [ ] El widget del chat es visible como botón flotante en todas las páginas
- [ ] Al hacer clic se abre una ventana de chat sin abandonar el sitio
- [ ] El diseño del widget es coherente con la identidad visual de Dental Expertos
- [ ] El widget no interfiere con el botón de WhatsApp ni con otros elementos flotantes
- [ ] Es completamente funcional en móvil

---
## 3.3 Sprint 1 Planning
[Enlace aquí](https://1drv.ms/x/c/ae97eb0ad4ad7e67/IQDCm-43NKrCSaLtc8uTJz_xAe5y6tQ2dZBjElZ1353TWU8?e=pDkyQj)

# 4 Architectural Design



The system follows a layered architecture that separates presentation, business logic, and data management.

This approach improves maintainability, scalability, and clarity of responsibilities within the application.

## 4.1 Arquitecture diagram

the following diagram shows a high level arquitecture diagram where is possible to see all the tecnologies that are going to be used during the development of the project.


<img width="1536" height="1024" alt="Image 11 feb 2026, 13_08_13" src="https://github.com/user-attachments/assets/cef2f43a-d9a3-4d4a-8321-b07d57c39c40" />

---

# 5 Interface Design

The following mockups represent the main screens of the application, ordered according to the user navigation flow.



## 5.1 Home
Main landing page where users are introduced to the clinic and can navigate to the main sections.

![Home Mockup](https://github.com/user-attachments/assets/9a19245c-f394-4ea7-99c6-20dd9b43e5ba)



## 5.2 Services
Section displaying the dental services offered, with clear descriptions and visual support.

![Services Mockup](https://github.com/user-attachments/assets/2d791eac-5649-4b6d-abfc-993017767961)



## 5.3 Technology
Screen highlighting the technology and tools used by the clinic to provide high-quality treatments.

![Technology Mockup](https://github.com/user-attachments/assets/1dab44f0-399a-4bee-a846-3483da9c19f4)

---

## 5.4 Specialist Team
Page presenting the dental specialists, including their experience and areas of expertise.

![Specialist Team Mockup](https://github.com/user-attachments/assets/316f7863-90dd-4024-afef-df739132f65f)



## 5.5 Testimonials
Section where patients can read reviews and testimonials about their experience with the clinic.

![Testimonials Mockup](https://github.com/user-attachments/assets/38522168-6d9b-460d-88fb-92897d57fae7)



## 5.6 Gallery
Visual gallery showcasing the clinic’s facilities, equipment, and environment.

![Gallery Mockup](https://github.com/user-attachments/assets/18f9805f-0552-435d-89b1-cf26a9f9bf1e)

![Gallery Mockup - Additional View](https://github.com/user-attachments/assets/72efb732-e2e2-496a-90b4-9bec4c3e825b)






