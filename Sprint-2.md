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

#### 5.1 Risk Inventory

| Code | Risk | Description |
| --- | --- | --- |
| R1 | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| R2 | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| R3 | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| R4 | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| R5 | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |

#### 5.2 Probability and Impact Matrix

| Probability / Impact | Negligible | Marginal | Moderate | Critical | Catastrophic | Risks in This Probability Row |
| --- | --- | --- | --- | --- | --- | --- |
| Certain | Minimal | Low | Moderate | High | Extreme | [TO COMPLETE: brief description of what goes here] |
| Very Likely | Minimal | Low | Moderate | High | Extreme | [TO COMPLETE: brief description of what goes here] |
| Possible | Minimal | Low | Moderate | High | Extreme | [TO COMPLETE: brief description of what goes here] |
| Unlikely | Minimal | Low | Moderate | High | Extreme | [TO COMPLETE: brief description of what goes here] |
| Rare | Minimal | Low | Moderate | High | Extreme | [TO COMPLETE: brief description of what goes here] |

#### 5.3 RACI Matrix

| Activity | Product Owner | Scrum Master | Tech Lead | Stakeholder |
| --- | --- | --- | --- | --- |
| [TO COMPLETE: brief description of what goes here] | A | R | C | I |
| [TO COMPLETE: brief description of what goes here] | R | A | C | I |
| [TO COMPLETE: brief description of what goes here] | C | R | A | I |
| [TO COMPLETE: brief description of what goes here] | I | C | R | A |
| [TO COMPLETE: brief description of what goes here] | A | C | I | R |

#### 5.4 Mitigation Strategies

| Risk Code | Strategy | Owner | Deadline |
| --- | --- | --- | --- |
| R1 | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| R2 | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| R3 | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| R4 | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| R5 | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |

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

### 3.1 Testing Objective

[TO COMPLETE: brief description of what goes here]

### 3.2 Participants

| Profile | Quantity | Selection criteria |
| --- | --- | --- |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |

Target audience: patients aged 25–55, middle-to-upper class.

### 3.3 Tasks to Perform

1. [TO COMPLETE: real user goal]
2. [TO COMPLETE: real user goal]
3. [TO COMPLETE: real user goal]
4. [TO COMPLETE: real user goal]
5. [TO COMPLETE: real user goal]

### 3.4 Hypotheses and Research Questions

| Hypothesis | Research Question | Evaluation Criterion (time / success rate / errors / satisfaction) |
| --- | --- | --- |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |

### 3.5 Success Metrics

| Metric | Expected Value | Measurement Instrument |
| --- | --- | --- |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |
| [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] | [TO COMPLETE: brief description of what goes here] |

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
