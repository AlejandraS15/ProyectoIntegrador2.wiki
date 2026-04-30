# Sprint 2

## Section 1 — Business Case (Sprint 2)

### Sub-section 4: Finances

#### 4.1 Pre-Operation Budget

| ITEMS | UNIT | UNIT COST | QUANTITY | SUBTOTAL |
| --- | --- | --- | --- | --- |
| Personnel | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| Equipment | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| Licenses | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| Digital Assets | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| Transportation | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| Intellectual Property Registration | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| Advertising | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| TOTAL | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |

#### 4.2 Operation Budget

##### Fixed Costs

| Item | Monthly Value |
| --- | --- |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |

##### Variable Costs

| Item | Value per unit or client |
| --- | --- |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |

### Sub-section 5: Risks

[Click here](https://eafit-my.sharepoint.com/:w:/g/personal/lhoyosp1_eafit_edu_co/IQCl0WCzPa9wSYhW0QEFzQ6YAYEdOjpUNU6a--SqZ5d8PZY?e=HY5r2i)

## Section 2 — Automated Software Testing

Note: This section documents the planned testing strategy. Implementation takes place during Sprint 2 development. All features must have at least 2 tests: one for the happy path and one for an alternative flow.

### Testing stack

| Layer | Tool | Scope |
| --- | --- | --- |
| Unit | Vitest | Pure logic in src/data/ and src/services/ |
| Integration | Vitest + Supertest | HTTP routes, controllers, status codes, rendered HTML |
| E2E | Playwright | Complete user flows in the browser |

### Test plan by layer

#### Layer 1 — Unit tests (Vitest)

| ID | Feature under test | File | Test type | Happy path | Alternative flow | Justification |
| --- | --- | --- | --- | --- | --- | --- |
| UT-01 | Get all treatments by language | src/data/treatments.ts — getTreatmentDetails(lang) | Unit | Returns full array for es | Returns full array for en | Core data function used by every treatment page render |
| UT-02 | Find treatment by slug | src/data/treatments.ts — findTreatmentBySlug(slug, lang) | Unit | Returns correct treatment for valid slug | Returns undefined for unknown slug | Drives the detail page and the 404 logic |
| UT-03 | Get result cases by language | src/data/results.ts — getResultCases(lang) | Unit | Returns array with correct localized text for es | Returns array with correct localized text for en | All before/after content depends on this function |
| UT-04 | ResultsService wrapper | src/services/resultsService.ts — getPageData(lang) | Unit | Returns same data as getResultCases for es | Returns same data as getResultCases for en | Service layer abstraction must not lose or transform data |
| UT-05 | WhatsApp URL generation | src/config/i18n.ts — whatsappUrl(message) | Unit | Returns valid wa.me URL with encoded message | Returns valid URL when message contains special characters | WhatsApp redirect is the primary CTA of the entire site |

#### Layer 2 — Integration tests (Vitest + Supertest)

| ID | Route | Test type | Happy path | Alternative flow | Justification |
| --- | --- | --- | --- | --- | --- |
| IT-01 | GET / | Integration | Returns HTTP 200 and HTML contains clinic name | Request with Accept-Language: en header renders English content | Home page is the main entry point |
| IT-02 | GET /tratamientos | Integration | Returns HTTP 200 and HTML contains treatment list | /en/treatments returns same list in English | Treatments listing must work in both languages |
| IT-03 | GET /tratamientos/:slug | Integration | Returns HTTP 200 for a valid slug | Returns HTTP 404 for an unknown slug | Detail page depends on slug resolution — 404 handling is critical |
| IT-04 | GET /contacto | Integration | Returns HTTP 200 and HTML contains WhatsApp link (wa.me) | /en/contact returns same page in English | Contact page must always expose the WhatsApp CTA |
| IT-05 | GET /resultados | Integration | Returns HTTP 200 and HTML contains before/after cases | /en/results returns localized content | Results page depends on the full data → service → controller → view chain |
| IT-06 | GET /en/* localized routes | Integration | All /en/ prefixed routes return HTTP 200 | Unknown /en/ route returns HTTP 404 | i18n routing must not break any page |

#### Layer 3 — E2E tests (Playwright)

| ID | User flow | Happy path | Alternative flow | Justification |
| --- | --- | --- | --- | --- |
| E2E-01 | WhatsApp redirect | User clicks the floating WhatsApp button → browser navigates to a URL starting with https://wa.me/ | User clicks the WhatsApp link inside /contacto → same redirect occurs | WhatsApp is the only conversion mechanism on the site |
| E2E-02 | Navigation between pages | User clicks each nav link from the home page → each page loads with HTTP 200 and correct heading | User navigates directly by URL to each page → same result | Full navigation chain must work end to end |
| E2E-03 | Treatment detail flow | User goes to /tratamientos, clicks a treatment card → detail page loads with correct title and content | User manually enters /tratamientos/invalid-slug → 404 page is shown | The listing-to-detail flow is the most complex user journey on the site |
| E2E-04 | Language switch | User on /nosotros clicks the language toggle → redirected to /en/about with English content | User navigates directly to /en/about without using the toggle → same English content shown | Bilingual support must work both through the UI and via direct URL |

## Section 3 — Usability Testing Protocol

> NOTE: Only planned in Sprint 2. Execution takes place in Sprint 3.

### Context

The usability tests will be conducted on the DENTAL EXPERTOS corporate website. The goal is to evaluate whether real users can navigate the site, find key information, and complete the main action (booking an appointment via WhatsApp) without friction or confusion.

### 3.1 Testing Objective

Evaluate the ease of use, clarity of navigation, and effectiveness of the WhatsApp booking flow for young users aged 18–30, with intermediate to advanced digital literacy.

### 3.2 Participants

| # | Profile | Quantity | Selection criteria |
| --- | --- | --- | --- |
| 1 | Young adult, 18–22 years old | [TO COMPLETE: number] | University student or recent graduate, smartphone user, active WhatsApp user |
| 2 | Young adult, 23–26 years old | [TO COMPLETE: number] | Employed or freelance, uses digital services regularly, has searched for health services online |
| 3 | Young adult, 27–30 years old | [TO COMPLETE: number] | Has visited a dental clinic at least once, comfortable navigating websites on mobile and desktop |

Total participants: [TO COMPLETE] — Recommended minimum: 5 users

### 3.3 Tasks to Perform

Each task must be given to the user as a realistic goal, without telling them where to find the answer or which button to click.

| # | Task | Success criteria |
| --- | --- | --- |
| T-01 | Find out what dental treatments DENTAL EXPERTOS offers | User reaches the treatments page and can name at least one treatment |
| T-02 | Find the professional team and identify at least one specialist | User reaches the staff page and reads a specialist's name or credentials |
| T-03 | Book an appointment using WhatsApp | User clicks the WhatsApp button or link and the redirect to wa.me is triggered |
| T-04 | Find the clinic's location or contact information | User reaches the contact page or finds the address/map in the footer |
| T-05 | View before and after results of a dental treatment | User reaches the results or media page and views at least one before/after case |
| T-06 | Switch the site language to English | User finds and uses the language toggle and confirms the content changed |

### 3.4 Hypotheses and Research Questions

| # | Hypothesis | Research question | Evaluation criterion |
| --- | --- | --- | --- |
| H-01 | Young users will find the WhatsApp button without assistance in under 20 seconds | How long does it take a user to locate and click the WhatsApp CTA? | Time to first click (seconds) |
| H-02 | Users aged 18–30 will intuitively use the language toggle due to their digital familiarity | Do young users notice and use the language switch without assistance? | Success rate (%) + number of errors |
| H-03 | Users can identify the available treatments without reading every detail | Can users name at least one treatment after browsing the treatments page? | Task success rate (%) |
| H-04 | The before/after results section generates trust and influences the decision to book | Do users spontaneously mention the results section as a trust factor? | Qualitative response during debrief |
| H-05 | Navigation between pages is intuitive and requires no explanation | How many users complete T-01 through T-05 without asking for help? | Number of assists needed per task |

### 3.5 Success Metrics

| Metric | Expected value | Measurement instrument |
| --- | --- | --- |
| Task success rate | ≥ 80% per task | Observer checklist during session |
| Average time per task | ≤ 60 seconds for T-01, T-03, T-04 | Stopwatch or screen recording timestamp |
| Number of errors per task | ≤ 2 per user per task | Observer error log |
| User satisfaction score | ≥ 4 out of 5 | Post-session SUS (System Usability Scale) questionnaire |
| Number of users requiring assistance | ≤ 1 out of total participants per task | Observer assistance log |

### 3.6 Session Structure

| Phase | Duration | Description |
| --- | --- | --- |
| Introduction | 5 min | Explain the purpose of the session, obtain consent, clarify that the site is being tested not the user |
| Warm-up | 5 min | Ask the user about their experience with dental clinics and websites |
| Task execution | 20–30 min | User performs tasks T-01 to T-06 while thinking aloud |
| Debrief | 10 min | Open questions about overall impression, confusing elements, and suggestions |
| SUS questionnaire | 5 min | User fills out the satisfaction questionnaire |

### 3.7 Materials Needed

- Device for the test (desktop or mobile — [TO COMPLETE: specify which])
- Screen recording tool ([TO COMPLETE: specify which, e.g. Loom, OBS])
- Printed or digital task cards (one per task, no hints)
- Observer notes template (one sheet per participant)
- SUS questionnaire printed or in Google Forms
- Consent form signed by each participant

### 3.8 Roles During the Session

| Role | Responsible | Description |
| --- | --- | --- |
| Facilitator | [TO COMPLETE] | Reads tasks, guides the session, does not help the user |
| Observer | [TO COMPLETE] | Takes notes, logs errors and assists, does not intervene |
| Participant | Real user | Performs tasks and thinks aloud |

## Section 4 — MVP V2 Development

### 4.1 Sprint Goal

[TO COMPLETE: concrete Sprint 2 objective in one sentence]

### 4.2 Committed User Stories

| ID | User Story | Acceptance Criteria | Status |
| --- | --- | --- | --- |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | ❌ Pending |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | ❌ Pending |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | ❌ Pending |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | ❌ Pending |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | ❌ Pending |

### 4.3 Technical Debt or Pending Items from Sprint 1

- [TO COMPLETE: brief description of what goes here]
- [TO COMPLETE: brief description of what goes here]
- [TO COMPLETE: brief description of what goes here]

### 4.4 Repository Management

- Branching strategy used: [TO COMPLETE: brief description of what goes here]
- Number of merged PRs: [TO COMPLETE: brief description of what goes here]
- Number of commits: [TO COMPLETE: brief description of what goes here]
- Repository link: [TO COMPLETE: brief description of what goes here]

## Section 5 — Ceremony Evidence

> All ceremonies must have attached evidence (recording, photo or meeting notes).

| Ceremony | Date | Participants | Evidence | Link |
| --- | --- | --- | --- | --- |
| Sprint Planning | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| Daily Scrum | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| Daily Scrum | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| Sprint Review | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| Sprint Retrospective | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
