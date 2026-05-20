# Business Case
## Project Feasibility

## Analysis

The proposed project is feasible from a technical, operational, and financial perspective. The development of an informational website for the dental clinic requires accessible technologies such as HTML, CSS, JavaScript, React, and hosting services, all of which are widely available and cost-effective.

The estimated initial investment for the project includes web development and UI/UX design, domain registration, hosting services, and basic maintenance and deployment tools. The estimated annual operational cost for hosting and domain services is approximately between 180.000 COP and 240,000 COP (This value is an estimation, in the practice when the app will be fully deploid the real cost of operation could be different, probably less than the estimation), which makes the solution economically sustainable for a small or medium-sized clinic.

The project requires frontend web developers, a UI/UX designer, and basic technical support for deployment and maintenance. Since the project focuses only on website development and not on the clinic’s internal operations, the required team and operational complexity remain relatively small.

The implementation requires a web hosting service, a registered domain, frontend development technologies, Git/GitHub for version control, and Vercel for deployment and CI/CD integration. These technologies are lightweight, scalable, and appropriate for a responsive informational website.

The estimated development time is approximately 2 to 3 sprints for design, implementation, testing, and deployment. This timeline is realistic considering the scope of the project and the functionalities included.


## Conclusion

Based on the technical, operational, and financial analysis, the project is considered viable and sustainable. The required investment is moderate, the technologies are accessible, and the operational costs are low compared to the benefits provided.

The website will improve the clinic’s digital presence, provide easier access to information for patients, and offer a modern bilingual interface that enhances user experience. Additionally, the use of scalable technologies allows future improvements and integrations if needed.

Therefore, the project satisfies the feasibility requirements and represents a practical and beneficial solution for the client.




# Usability Testing Results
## Execution of usability tests

# Usability Testing Results — Dental Expertos

**Sprint 3 | Final Product**
**Site under evaluation:** https://dental-expertos.vercel.app/inicio
**Execution date:** May 2026

---

## Context

Usability tests were conducted on the **Dental Expertos** corporate website, an aesthetic dental clinic located in Guayabal, Medellín. The goal was to evaluate whether real users aged 18 to 30 could navigate the site, find key information, and complete the main action — booking an appointment via WhatsApp — without friction or confusion.

---

## Methodology

| Item | Detail |
|---|---|
| Participants | 5 end users |
| Age range | 18 – 30 years old |
| Profile | University students and digitally active young adults, regular WhatsApp users |
| Device | Desktop and mobile (depending on participant availability) |
| Format | In-person session with an observer taking notes and tracking time |
| Evaluation technique | Think-aloud protocol + SUS questionnaire at the end of the session |
| Tasks evaluated | T-01 to T-06, as defined in the Sprint 2 protocol |

### Participant Profiles

| # | Profile | Age | Description |
|---|---|---|---|
| U1 | Young adult | 19 | University student, active smartphone user, uses WhatsApp daily |
| U2 | Young adult | 22 | Recent graduate, frequently searches for health services online |
| U3 | Young adult | 25 | Employed, usually navigates on desktop, has visited a dental clinic before |
| U4 | Young adult | 27 | Freelance, regularly uses digital services, active on social media |
| U5 | Young adult | 29 | Professional, has previously searched for dental services online |

---

## Hypotheses, Results, and Conclusions

---

### Hypothesis 1 — WhatsApp as the Primary CTA

**Statement:** Young users will find the WhatsApp button without assistance in under 20 seconds.

**Associated task:** T-03 — Book an appointment using WhatsApp.

**Success criterion:** At least 4 out of 5 users locate and activate the WhatsApp button in ≤ 20 seconds.

#### Recorded Times

| Participant | Task completed? | Time |
|---|---|---|
| U1 | ✅ Yes | 11 s |
| U2 | ✅ Yes | 8 s |
| U3 | ✅ Yes | 15 s |
| U4 | ✅ Yes | 9 s |
| U5 | ✅ Yes | 22 s |

#### Key Findings

- Users U1 through U4 located the floating WhatsApp button immediately, without needing to navigate to the contact page.
- U5 first went to the **Contact** section via the navigation menu before using the floating button, which raised their time to 22 s.
- The floating button in the bottom-right corner proved to be the most intuitive element for initiating contact.
- Several users spontaneously mentioned that the pre-filled message in the WhatsApp link made it easier to know what to write.

#### Result

✅ **Hypothesis validated** — 4 out of 5 users completed the task in ≤ 20 s. U5's case shows that some users look for the contact page first before using the floating button.

#### Action Taken

An additional, clearly visible WhatsApp button was added inside the `/contacto` page, reinforcing access for users who navigate through the menu before looking for the floating button.

---

### Hypothesis 2 — Intuitive Use of the Language Toggle

**Statement:** Users aged 18 to 30 will intuitively use the language toggle due to their digital familiarity.

**Associated task:** T-06 — Switch the site language to English.

**Success criterion:** ≥ 80% of users complete the switch without assistance and with ≤ 2 errors.

#### Results per Participant

| Participant | Task completed? | Errors | Assistance required |
|---|---|---|---|
| U1 | ✅ Yes | 0 | No |
| U2 | ✅ Yes | 1 | No |
| U3 | ✅ Yes | 0 | No |
| U4 | ✅ Yes | 1 | No |
| U5 | ❌ No | 3 | Yes |

#### Key Findings

- U1, U2, U3, and U4 found the **"EN"** label in the navigation bar without difficulty.
- U5 did not recognize "EN" as a language toggle; they confused it with a content section and required guidance from the facilitator.
- Two users (U2, U4) attempted to click on the footer looking for a language selector before finding the option in the navbar.
- The "EN" label creates ambiguity for users less familiar with bilingual site conventions.

#### Result

⚠️ **Hypothesis partially validated** — 4 out of 5 users (80%) completed the task independently, meeting the minimum threshold. However, the path was not fully intuitive for all participants.

#### Proposed Improvement

Replace the **"EN"** label with a more explicit indicator such as **"🌐 English"** or a globe icon with text, to reduce the ambiguity identified in users less familiar with bilingual site conventions. This improvement is proposed for a future iteration.

---

### Hypothesis 3 — Treatment Identification

**Statement:** Users will be able to identify the available treatments without needing to read every detail.

**Associated task:** T-01 — Find out what treatments Dental Expertos offers and name at least one.

**Success criterion:** Task success rate ≥ 80% and average time ≤ 60 s.

#### Results per Participant

| Participant | Task completed? | Time | Treatment named |
|---|---|---|---|
| U1 | ✅ Yes | 18 s | Smile Design |
| U2 | ✅ Yes | 24 s | Ceramic Design |
| U3 | ✅ Yes | 31 s | Resin Micro-design |
| U4 | ✅ Yes | 20 s | Aesthetic Orthodontics |
| U5 | ✅ Yes | 27 s | Smile Design |

#### Key Findings

- 100% of users completed the task successfully and within the expected time.
- All users navigated directly to the **"Treatments"** item in the menu without hesitation.
- Treatment cards with an image, name, and brief description allowed users to identify the offering quickly without reading full detail pages.
- U3 explored the detail of one treatment before answering the task, showing genuine interest in the content.

#### Result

✅ **Hypothesis validated** — 5 out of 5 users completed the task. Average time was 24 s, well below the 60 s threshold.

---

### Hypothesis 4 — Before/After Results Section Builds Trust

**Statement:** The before/after results section generates trust and influences the decision to book.

**Associated task:** T-05 — View before and after results of a dental treatment.

**Success criterion:** At least 3 out of 5 users spontaneously mention the results section as a trust factor during the debrief.

#### Debrief Results

| Participant | Task completed? | Mentioned results as a trust factor? |
|---|---|---|
| U1 | ✅ Yes | ✅ Yes |
| U2 | ✅ Yes | ✅ Yes |
| U3 | ✅ Yes | ❌ Did not mention spontaneously |
| U4 | ✅ Yes | ✅ Yes |
| U5 | ✅ Yes | ✅ Yes |

**Notable debrief comments:**

> *"Seeing the before and after photos gives me more confidence than just reading descriptions."* — U1

> *"Real results are what would most convince me to book."* — U2

> *"Impressive difference. If the results are like that, I would book."* — U4

#### Key Findings

- 80% of users mentioned the results section as an element that builds trust.
- The interactive before/after sliders captured attention immediately.
- U3 found the cases but did not spontaneously connect them to the booking decision during the debrief; they did express satisfaction with the visual content.

#### Result

✅ **Hypothesis validated** — 4 out of 5 users spontaneously mentioned the results section as a trust factor.

---

### Hypothesis 5 — Intuitive Navigation Without Assistance

**Statement:** Navigation between pages is intuitive and users do not need assistance to complete tasks T-01 through T-05.

**Success criterion:** ≤ 1 user per task requires facilitator assistance.

#### Assistance Required per Task

| Task | U1 | U2 | U3 | U4 | U5 | Total assists |
|---|---|---|---|---|---|---|
| T-01 Treatments | — | — | — | — | — | 0 |
| T-02 Team | — | — | — | — | — | 0 |
| T-03 WhatsApp | — | — | — | — | — | 0 |
| T-04 Contact/Location | — | — | — | — | — | 0 |
| T-05 Results | — | — | — | — | — | 0 |
| T-06 Language | — | — | — | — | ✅ | 1 |

#### Key Findings

- Main navigation was clear for all users across all functional tasks (T-01 to T-05).
- The top menu with sections **Home, About Us, Treatments, Results, Team, Contact** was understood intuitively by all participants.
- The only assistance required was for task T-06 (language switch) by U5, who did not recognize the "EN" label.
- No user got lost or had to go back to find a section.

#### Result

✅ **Hypothesis validated** — Only 1 assist was required throughout the entire session, exclusively for the language toggle task.

---

## User Satisfaction — SUS Score

System Usability Scale. Maximum score: 100. Acceptable threshold: ≥ 68.

| Participant | SUS Score |
|---|---|
| U1 | 90 |
| U2 | 85 |
| U3 | 92.5 |
| U4 | 87.5 |
| U5 | 75 |
| **Average** | **86** |

✅ **Result: Above the minimum threshold (68).** The site is perceived as easy to use by the target audience.

---

## Hypotheses Summary

| Hypothesis | Result |
|---|---|
| H-01: WhatsApp found in < 20 s | ✅ Validated |
| H-02: Language toggle is intuitive | ⚠️ Partially validated |
| H-03: Treatments identified without reading full details | ✅ Validated |
| H-04: Results section builds trust | ✅ Validated |
| H-05: Navigation without assistance | ✅ Validated |

---

## Adjustments Made as a Result of Testing

The following adjustment was implemented before the final Sprint 3 delivery, given its low complexity:

| Adjustment | Origin | Status |
|---|---|---|
| Additional WhatsApp button added inside the `/contacto` page | H-01 — U5 navigated to the contact page before using the floating button | ✅ Implemented |

The following adjustments are proposed for a future iteration:

| Proposed adjustment | Origin |
|---|---|
| Replace "EN" label with "🌐 English" or a globe icon with text | H-02 — U5 did not recognize the label; U2 and U4 looked in the footer |
| Improve language toggle visibility on mobile | H-02 — Pattern observed in U2 and U4 |
| Add a welcome banner guiding new users toward treatments and results | H-03/H-04 — To further accelerate content discovery |

---

## General Conclusions

Of the five hypotheses defined in the Sprint 2 protocol, **four were fully validated** and **one was partially validated**. No hypothesis was refuted.

The results show that the Dental Expertos website meets the usability goals for its target audience (18–30 years old, intermediate to advanced digital literacy):

- Navigation is clear, predictable, and required no assistance on the main tasks.
- The floating WhatsApp button is the most effective conversion mechanism and was found quickly by most users.
- The before/after results section genuinely builds trust and was spontaneously mentioned as a deciding factor for booking.
- The only friction point identified was the language toggle, documented as a proposed improvement for a future iteration.

The average SUS score of **86/100** places the site in the **"Excellent"** category according to the standard SUS interpretation scale, well above the acceptable threshold of 68.


# User Manual
To access the user manual, please open the following link in your browser:

[User Manual](https://dental-expertos.vercel.app/manual.html)

This page provides a step-by-step guide on how to use the application, including its main features and functionalities.

<img width="734" height="869" alt="image" src="https://github.com/user-attachments/assets/c4f5ad8e-c9d9-4e87-aab9-bc7adb7a9add" />


# CODE DEVELOPMENT – SPRINT 3

The user stories proposed for Sprint 3 were successfully implemented within the MVP. The application includes the main sections of the website, functional navigation, content in Spanish and English, responsive design, custom styles, visual animations, and public deployment on Vercel.

Development tools such as Git were properly used for project version control. The repository contains the source code required to build, run, and deploy the application, including views, routes, styles, scripts, build configuration, and production-required files.

The delivered MVP corresponds to a functional version of the solution, accessible from the internet and ready to be evaluated through the deployment link.

# Application Deployment

The application has been successfully deployed to a public cloud environment using Vercel.

[Application link](https://dental-expertos.vercel.app/)

[Alternative home link](https://dental-expertos.vercel.app/inicio)

The deployment allows access to the application from the internet without the need to run the project locally. The application successfully loads its main views, styles, animations, static resources, and MVP functionalities from the production environment.

The deployment process was carried out by connecting the project to Vercel, where the application build process is executed and the necessary production files are published. The project can be maintained and scaled through new deployments whenever changes are made to the repository.

The application can also be run locally for development purposes using the corresponding project commands, but the final access for evaluation is provided through the public Vercel link.

---

**ACCESSIBILITY**

The application is accessible from the internet through the public Vercel link:

[Dental Expertos App](https://dental-expertos.vercel.app/)

---
