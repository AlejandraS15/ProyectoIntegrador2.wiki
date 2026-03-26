# 🦷 Proyecto Integrador 2 - Business Case

---

## 1. Business Description

Institutional dental website developed with server-side rendering to present key information about the clinic and support customer acquisition.

---

## 1.2. Mission and Vision

### Mission

To develop an institutional website for a dental clinic that presents services, professional staff, and relevant information in a clear and attractive way. Additionally, the goal is to implement an online appointment system that allows users to easily schedule appointments, improving customer experience and optimizing the clinic’s internal organization.

### Vision

To transform the website into a stable, functional, and scalable platform that supports the long-term growth of the dental clinic. It is expected to evolve into a more complete system that includes patient management, appointment administration, and digital tools that strengthen the clinic’s online presence and customer acquisition.

---

## 2. Market Analysis

### 2.1 Market Research

The development of this project is based on the analysis of the dental sector and the growth of medical tourism in Colombia, with a focus on Medellín.

In recent years, Colombia has positioned itself as an attractive destination for international patients due to the quality of its healthcare services and its competitive costs compared to North American countries. In particular, Medellín has gained recognition as an important center for medical tourism, including dental treatments.

Additionally, a growing trend has been identified in the use of digital platforms for searching healthcare services, where users prioritize easy access to information, the ability to schedule appointments online, and the trust conveyed by a strong digital presence.

This context supports the need to develop an institutional website that not only provides clear information about the services offered but also integrates features such as online appointment scheduling, improving user experience and attracting international clients.

---

### 2.2 Market Segmentation

The primary focus is on international patients from North and Central America who visit Medellín for tourism, business, or medical treatments. The clinic’s location in the city allows it to take advantage of the constant flow of foreign visitors.

---

### 2.3 Target Customers

The target customers of the dental clinic are mainly international patients visiting Medellín who are seeking high-quality dental services at competitive prices.

#### Customer Profile

- Tourists from North and Central America  
- Individuals between 25 and 65 years old  
- Middle- to high-income level  
- Patients seeking aesthetic or specialized dental treatments  
- Users who value service quality, professional experience, and trust  

#### Main Needs

- Access to clear and reliable information about treatments  
- Easy online appointment scheduling  
- Fast service during their stay in the city  
- Safety and professional support in procedures  

#### Customer Behavior

Target customers typically search online before making decisions, comparing different available options. They also highly value a professional digital presence, patient reviews, and ease of contact with the clinic.

Additionally, they tend to prefer clinics that have a website, as it generates a sense of trust and security. Therefore, having a website is essential to attract more clients who might otherwise choose competitors that already have an established online presence.

---

## 3. Product / Service

### 3.1 Description

The product consists of an institutional website developed for a dental clinic located in Medellín, aimed at presenting information about the clinic, its services, and its professional team in a clear and professional manner.

The platform is built using technologies such as Express, TypeScript, EJS, and Tailwind CSS, enabling server-side rendering (SSR), which improves performance and search engine optimization (SEO).

#### Main Features

- Display of dental services offered  
- Information about the professional staff  
- Contact and location section  
- SEO-optimized structure  
- Foundation for implementing an online appointment system  

This product addresses the need for a modern, reliable, and accessible digital presence, allowing patients to learn about the clinic and its services before making a decision.

---

### 3.2 Value Proposition

The value proposition of the project focuses on providing a web platform optimized for attracting international patients, offering a clear, reliable, and user-friendly digital experience.

#### Key Benefits

- Quick access to relevant information about treatments and services  
- Easy online appointment scheduling (in future iterations)  
- Increased trust through a professional digital presence  
- Search engine optimization (SEO), making it easier for new patients to find the clinic  
- A user experience tailored to international patients seeking dental services during their stay  

In this sense, the solution not only informs but also acts as a customer acquisition channel, improving the clinic’s visibility and facilitating patient decision-making.

---

## 4. Test Cases

### 4.1 EPIC 1 

#### Hero Section
US-001 — Hero Section

User story

As a new visitor, I want to see an impactful hero section when I land on the site, so that I immediately understand what Dental Expertos is and what it offers me.

Acceptance criteria

* The hero displays the clinic name, a tagline, and a visible "Book appointment" CTA
* The CTA redirects to WhatsApp with a predefined message
* The section is fully responsive (mobile, tablet, desktop)
* The background image or illustration is high quality and loads in under 3 seconds
* Text meets sufficient contrast ratio (WCAG AA minimum)

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/53ab7948-8fd1-4a6f-8423-9e4b1a40429f" />

The hero section works properly and serves its purpose

#### About Us Section

US-002 — About Us Section

User story

As a potential patient, I want to learn about the clinic's history and values, so that I can evaluate whether it is a trustworthy place before booking.

Acceptance criteria

* The section displays the clinic's mission, vision and/or values
* Includes at least one differentiating fact (years of experience, number of patients, etc.)
* The design is consistent with the site's visual identity
* The section is readable on all devices

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/c196c38d-6b71-4fed-b7ad-7e26167705b9" />

The “About Us” section is validated to ensure it properly displays the clinic’s mission and vision, maintains consistency with the site’s visual design, and is readable across different devices.

#### Consistent Visual Identity

US-003 — Consistent Visual Identity

User story

As the clinic owner, I want the entire site to reflect Dental Expertos' brand identity, so that it projects professionalism and coherence.

Acceptance criteria

* The official logo appears in the header and footer
* Colors, typography, and styles are consistent across all sections
* The site favicon uses the official logo
* No visual elements contradict the professional dental image

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0614cb0b-847b-46c2-b9b3-4fef35db6f31" />
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/66c448d4-d2f7-4e74-8099-b8dd66503360" />

The site is validated to ensure a consistent visual identity, including the presence of the official logo in both header and footer, and uniform use of colors, typography, and styles across all sections.

#### Navigation Navbar

US-004 — Navigation Navbar

User story

As a visitor, I want a clear and accessible navigation menu, so that I can easily move between sections of the site.

Acceptance criteria

* The navbar is sticky (remains visible on scroll)
* On mobile a functional hamburger menu is displayed
* Links smoothly anchor to each section (smooth scroll)
* The active item is visually highlighted
* The logo in the navbar takes the user back to the top of the page

<img width="1919" alt="image" src="https://github.com/user-attachments/assets/494426a6-d031-4ce1-8aef-126cedc12cc6" />

The navigation bar is validated to ensure it is clear, accessible, and functional. It remains visible (sticky) during scroll, includes a working hamburger menu on mobile, and allows smooth navigation between sections. The active section is visually highlighted, and the logo redirects users to the top of the page.

### 4.2 EPIC 2

#### Services Catalog

US-005 — Services Catalog

User story

As a potential patient, I want to see all dental services with their descriptions and a way to contact the clinic for each one, so that I know if they cover my need and can act immediately.

Acceptance criteria

* At least 6 services are displayed in card format
* Each card shows: icon, service name, 2-3 line description, and a WhatsApp CTA
* The WhatsApp message for each CTA mentions the specific service
* The language is accessible (not overly technical)
* The grid is responsive: 1 column on mobile, 2 on tablet, 3 on desktop

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/db8d30a2-5bad-4deb-9603-a4ce5dac4e34" />

The services catalog is validated to ensure at least 6 services are displayed in card format, each including an icon, service name, and a clear, accessible description.

#### Highlight Feature Services

US-006 — Highlight Featured Services

User story

As the clinic owner, I want to highlight the most in-demand services, so that patients are guided towards our flagship treatments.

Acceptance criteria

* At least 3 services can be visually marked as "featured" or "most requested"
* Featured services have a distinct visual treatment (badge, border, color)
* Featured content is editable from the project data without touching the template

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/19bf6153-4136-4de3-b4dd-13c9139cec2e" />

The featured services section is validated to ensure that at least 3 services are highlighted as “featured” or “most requested,” with a distinct visual style that differentiates them from others.

### 4.3 EPIC 3

#### Team Profiles With Credentials

US-007 — Team Profiles with Credentials

User story

As a potential patient, I want to learn about the clinic's specialists along with their academic background, so that I feel confident before my first appointment.

Acceptance criteria

* A profile is displayed for each available specialist
* Each profile includes: professional photo, full name, specialty, credentials and academic background
* Photos have a uniform size and crop
* Information has no spelling errors or visibly incomplete data
* The section is responsive and looks good on mobile

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/d27a76df-0bd7-4ce2-9c27-8a7878bc5976" />

The team section is validated to ensure each specialist has a profile including a professional photo, full name, specialty, and description. Images are uniform in size and the design is consistent.

### 4.4 EPIC 4

#### Testimonial Sections With Ratings

US-008 — Testimonials Section with Ratings

User story

As a visitor, I want to read other patients' experiences along with their ratings, so that I can decide with more confidence whether to book an appointment.

Acceptance criteria

* At least 4 patient testimonials are displayed
* Each testimonial includes: name, photo or avatar, star rating (1-5), and text
* Stars are rendered visually (not as plain text)
* Testimonials are displayed in a functional Swiper carousel
* The carousel has arrow and/or dot navigation
* Touch swipe works correctly on mobile devices

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0b8c4c55-859f-4fb7-9584-cf14daad9d20" />

The testimonials section is validated to ensure at least 4 patient reviews are displayed, each including a name, photo or avatar, star rating, and text, within a functional carousel.

### 4.5 EPIC 5

#### Photo Gallery

US-009 — Photo Gallery

User story

As a potential patient, I want to see photos of the facilities, so that I know what the place looks like before visiting.

Acceptance criteria

* The gallery displays at least 6 images of the facilities
* Images are optimized with Nuxt Image (WebP format, lazy loading)
* The gallery has an attractive layout (grid or carousel)
* Images do not distort or pixelate on any device

The photo gallery section is validated to ensure it displays at least 6 images of the facilities in an attractive layout, with optimized images (WebP, lazy loading) and no distortion across devices.

Since this section has not been implemented yet, none of the acceptance criteria can be verified.

#### Expanded Image View

US-010 — Expanded Image View

User story

As a visitor, I want to view photos in full size, so that I can better appreciate the details of the facilities.

Acceptance criteria

* Clicking on an image opens it in a modal or lightbox
* The modal can be closed by clicking outside or using the X button
* Navigation between images inside the modal works correctly
* The modal is keyboard accessible (Escape to close)

It is validated that images can be opened in a full-size view using a modal or lightbox, with options for navigation and closing.

This functionality is not currently implemented on the site.

### 4.6 EPIC 6

#### Contextual Booking CTA

User story

As a patient interested in a specific service, I want to book an appointment related to that service directly from the same section, so that I don't have to search for how to contact them.

Acceptance criteria

* The WhatsApp message includes the name of the service of interest
* Each relevant section (Hero, Services, Team) has at least one visible CTA
* CTAs are consistent in design and behavior
* They work correctly on both mobile (WhatsApp app) and desktop (WhatsApp Web)

<img width="1533" height="929" alt="image" src="https://github.com/user-attachments/assets/2c386bd4-b24b-475b-b8fc-a68c2959a308" />
<img width="1317" height="924" alt="image" src="https://github.com/user-attachments/assets/1d1178aa-2f16-4268-a12d-6ec7fe9260e8" />
It is validated that visible contact buttons are present in key sections and allow users to easily start a WhatsApp conversation.
The site meets these criteria, as CTAs are present, consistent in design, and enable easy contact from different sections.

#### Floating WhatsApp Button

US-011 — Floating WhatsApp Button

User story

As a visitor anywhere on the site, I want quick access to WhatsApp, so that I can book an appointment without having to search for the contact.

Acceptance criteria

* A floating WhatsApp button is visible across all sections
* The button opens WhatsApp with a predefined message: "Hi, I'd like to book an appointment at Dental Expertos"
* The button does not obstruct important content on mobile
* The button has an animation or "active" indicator

<img width="1000" height="924" alt="image" src="https://github.com/user-attachments/assets/d36a0db2-1c02-46c5-a3b7-9b005be8bef5" />
It is validated that a floating WhatsApp button is visible across the site, allowing users to quickly contact the clinic with a predefined message.

Based on the code, this functionality is implemented: the button is present, accessible across sections, and enables quick contact. However, animation or visual activity indicators cannot be fully confirmed from code alone.

#### Visible Contact Information

US-013 — Visible Contact Information

User story

As a patient, I want to easily find the clinic's phone number, address and hours, so that I can contact them or visit without any complications.

Acceptance criteria

* The footer displays: phone number, address, business hours and social media links
* The address has a link to Google Maps
* The phone number is clickable (tel: link) on mobile
* The information is accurate and up to date

<img width="1000" height="927" alt="image" src="https://github.com/user-attachments/assets/26911c38-cf69-456c-a212-489932489592" />

It is validated that contact information is easy to find and includes phone number, address, email, and business hours.

Based on the code, the information is displayed in the footer and is accessible. However, the phone number and Google Maps link are not yet implemented as clickable actions.

### 4.7 EPIC 7

#### Basic SEO Optimization 

US-014 — Basic SEO Optimization

User story

As the clinic owner, I want the site to appear in Google searches related to dentistry in my city, so that I can attract patients organically.

Acceptance criteria

* Each page has a unique and descriptive title and meta description
* Images have descriptive alt attributes
* The site has an automatically generated sitemap.xml
* The robots.txt file is correctly configured
* URLs are clean and semantic

It is validated that the site follows basic SEO best practices, including proper titles and descriptions, image alt attributes, sitemap, robots.txt, and clean URLs.

Based on the code, these elements are correctly implemented.

#### Performance & Fast Load

US-015 — Performance & Fast Load

User story

As a visitor, I want the site to load quickly on my phone, so that I don't abandon it due to slowness.

Acceptance criteria

* Lighthouse Performance score is ≥ 85
* Images use WebP format and have lazy loading
* No render-blocking resources in above-the-fold content
* LCP (Largest Contentful Paint) is under 2.5 seconds

It is validated that the site loads quickly and efficiently, optimizing images, avoiding render-blocking resources, and meeting good performance metrics.

Based on the code and real testing performed, the site meets the defined performance criteria.

#### Full Responsive Design

US-016 — Full Responsive Design

User story

As a patient browsing from their phone, I want the site to look and work perfectly on my device, so that I have a good experience regardless of screen size.

Acceptance criteria

* The site is fully functional at: 375px (iPhone SE), 768px (tablet) and 1280px (desktop)
* No horizontal scroll at any breakpoint
* Text is readable without zooming
* Buttons and touch elements have a minimum 44×44px touch area

It is validated that the site provides a fully responsive experience across different screen sizes, ensuring proper functionality, readability, and usability on mobile, tablet, and desktop devices.

Based on the code and real testing performed, the site adapts correctly to different breakpoints, maintains readability, avoids horizontal scrolling, and provides adequately sized touch elements.

#### Analytics & Monitoring

US-017 — Analytics & Monitoring

User story

As the clinic owner, I want to know how many people visit the site and which sections they view the most, so that I can make decisions about content and featured services.

Acceptance criteria

* Google Analytics 4 is configured and receiving data
* Microsoft Clarity is active with session recordings enabled
* Key events are tracked: WhatsApp click, services view, team view
* The analytics script does not drop the performance score below 85

It is validated that the site includes analytics and monitoring tools to track user behavior, including visits, most viewed sections, and key events.

Based on the implementation and testing performed, Google Analytics 4 and Microsoft Clarity are properly configured, key events are tracked, and site performance is not affected.

### 4.8 EPIC 8

#### Appointment Request Form

US-018 — Appointment Request Form

User story

As a patient, I want to fill out a form to request an appointment, so that I can do it in an organized way without needing to open WhatsApp.

Acceptance criteria

* The form includes: full name, phone number, email, service of interest, preferred date and optional message
* All required fields are clearly marked
* Validation runs in real time using VeeValidate + Zod
* The submit button is disabled while the request is being processed
* A clear confirmation message is shown upon successful submission

It is validated that the site includes an appointment request form with all required fields, clear validation, and proper user feedback during and after submission.

Based on the current implementation, this functionality is not present, so none of the acceptance criteria can be verified.

#### Form Field Validation

US-019 — Form Field Validation

User story

As a visitor, I want to receive clear error messages if I fill out the form incorrectly, so that I can fix it easily without frustration.

Acceptance criteria

* Each field shows its specific error below (not a generic message)
* Email validates correct format in real time
* Phone number accepts only valid numeric format
* Date field does not allow past dates or non-business days
* The form cannot be submitted with required fields empty

It is validated that the form provides clear and specific error messages for each field, with real-time validation and proper restrictions to prevent incorrect submissions.

Since the form has not been implemented yet, these criteria cannot be verified.

#### Email Notification System

US-020 — Email Notification System

User story

As the clinic owner and as a patient, we both want to receive an email confirmation when an appointment is requested, so that both parties are informed throughout the process.

Acceptance criteria

* The clinic receives an email with all patient data (name, service, date, contact)
* The patient receives a confirmation email with a summary of their request and estimated response time
* Both emails are sent via Resend
* Email design is consistent with Dental Expertos' visual identity
* If sending fails, the system shows a friendly error and invites the user to contact via WhatsApp

It is validated that the system sends email notifications to both the clinic and the patient when an appointment is requested, including all relevant information and proper feedback in case of failure.

Since the appointment form is not implemented, this functionality cannot be verified.

### 4.9 EPIC 9

#### AI Powered Virtual Assistant

US-021 — Chat Widget on the Site

User story

As a visitor with questions, I want access to a virtual assistant on the site, so that I can get answers without having to call or wait for a response.

Acceptance criteria

* The chat widget is visible as a floating button on all pages
* Clicking it opens a chat window without leaving the site
* The widget design is consistent with Dental Expertos' visual identity
* The widget does not interfere with the WhatsApp button or other floating elements
* It is fully functional on mobile

It is validated that the site includes a chat widget accessible through a floating button, allowing users to interact without leaving the page and maintaining consistency with the site’s design.

Based on the current implementation, this functionality is not present, so the acceptance criteria cannot be verified.