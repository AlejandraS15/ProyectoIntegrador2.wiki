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
Glossary of terms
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

# 2 Architecture Design

The system follows a layered architecture that separates presentation, business logic, and data management.  
This approach improves maintainability, scalability, and clarity of responsibilities within the application.

---


# Competitive Analysis

Identify platforms and digital solutions that offer functionalities similar to those contemplated in the **DENTAL EXPERTOS** project, in order to analyze the current market and define the differentiating factor of our proposal.

---

## [Doctoralia](https://www.doctoralia.com.co)

**Company:** Docplanner Group

**Description:**  
Doctoralia is a digital platform that allows patients to search for healthcare professionals, read reviews, view medical profiles, and book appointments online.

### Main Features

- Search for specialists by city and specialty  
- Professional profile with photo and academic information  
- Review and rating system  
- Online appointment booking  

### Differentiation Compared to Our Solution

- Doctoralia is a multi-specialty platform, while our solution focuses exclusively on the DENTAL EXPERTOS clinic.  
- Our platform strengthens the clinic’s own brand identity.  
- Direct contact via WhatsApp is prioritized, generating more personalized communication.  
- No dependency on an external platform for visibility.  

---

## [SimplyBook.me](https://simplybook.me)
 

**Company:** SimplyBook.me  
**Cost:** Free plan available; paid subscription plans with advanced features (pricing varies depending on selected plan).

**Description:**  
SimplyBook.me is an online appointment scheduling platform designed for service-based businesses, including dental clinics. It allows clinics to create a branded booking page, manage staff availability, and automate appointment confirmations and reminders via email or SMS.

### Main Features:
- 24/7 online appointment booking  
- Customizable booking website with clinic branding  
- Automated email and SMS reminders  
- Staff and multi-location management  
- Pre-appointment intake forms  
- Integration with external tools and payment systems  

### Differentiation Compared to Our Solution:

- SimplyBook.me is a third-party booking platform focused on full appointment management, while our solution is a dedicated website built exclusively for **DENTAL EXPERTOS**.
- Our platform strengthens the clinic’s brand identity without relying on external scheduling systems.
- Instead of complex booking systems, we prioritize fast and direct communication through WhatsApp.
- Our solution focuses on usability, modern design, and immediate patient conversion.

---

## [Example Local Dental Clinic](https://www.clinicadentalsonrie.com)


**Company:** Independent private clinic

**Description:**  
Informative website presenting dental services, specialists, and contact information.

### Main Features

- Service information  
- Specialist profiles  
- Image gallery  
- Contact form  

### Differentiation Compared to Our Solution

- Our proposal prioritizes a modern and minimalist user experience.  
- Direct WhatsApp integration through a floating button.  
- Design based on customized mockups.  
- Strategic focus on conversion and ease of navigation.  

---

# Architecture Design

The system follows a layered architecture that separates presentation, business logic, and data management.

This approach improves maintainability, scalability, and clarity of responsibilities within the application.

---

# 3 Application Interface Mockups

The following mockups represent the main screens of the application, ordered according to the user navigation flow.



## 3.1 Home
Main landing page where users are introduced to the clinic and can navigate to the main sections.

![Home Mockup](https://github.com/user-attachments/assets/9a19245c-f394-4ea7-99c6-20dd9b43e5ba)



## 3.2 Services
Section displaying the dental services offered, with clear descriptions and visual support.

![Services Mockup](https://github.com/user-attachments/assets/2d791eac-5649-4b6d-abfc-993017767961)



## 3.3 Technology
Screen highlighting the technology and tools used by the clinic to provide high-quality treatments.

![Technology Mockup](https://github.com/user-attachments/assets/1dab44f0-399a-4bee-a846-3483da9c19f4)

---

## 3.4 Specialist Team
Page presenting the dental specialists, including their experience and areas of expertise.

![Specialist Team Mockup](https://github.com/user-attachments/assets/316f7863-90dd-4024-afef-df739132f65f)



## 3.5 Testimonials
Section where patients can read reviews and testimonials about their experience with the clinic.

![Testimonials Mockup](https://github.com/user-attachments/assets/38522168-6d9b-460d-88fb-92897d57fae7)



## 3.6 Gallery
Visual gallery showcasing the clinic’s facilities, equipment, and environment.

![Gallery Mockup](https://github.com/user-attachments/assets/18f9805f-0552-435d-89b1-cf26a9f9bf1e)

![Gallery Mockup - Additional View](https://github.com/user-attachments/assets/72efb732-e2e2-496a-90b4-9bec4c3e825b)
