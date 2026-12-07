# BackPocket

A student-built, mobile-first support prototype for BYU student-teacher interns. BackPocket offers quick, situation-specific teaching tips without turning support into another required course or task list.

**[Open the live prototype](https://burnettsar00-lab.github.io/backpocket-prototype/)** · [Deployment repository](https://github.com/burnettsar00-lab/backpocket-prototype) · [Course project folder](https://github.com/bricecolby/IPT660/tree/Sarah_working/Back%20Pocket)

Created by Sarah Burnett for IP&T 660, Intermediate E-Learning, and as an early prototype for a master's design project. Documentation reflects the implementation and testing reported on December 7, 2026.

> This is a course prototype, not an official BYU service or a production-ready student support system. Use made-up information when testing. Do not enter student names, identifying details, confidential school information, or sensitive personal information.

## What the prototype does

- Loads four topic areas and twelve quick tips from Supabase: classroom management, planning and workload, communication, and well-being and support.
- Offers a six-question, optional self-report check-in that recommends up to two starting topics. It is not graded, has no right or wrong answers, and does not provide a clinical diagnosis.
- Provides an optional **Try it and reflect** activity: choose a tip, try it when appropriate, and write a private note about what happened. A note can be marked Helped, Not yet, or Needs adjustment.
- Supports email-and-password accounts, email confirmation, sign-in, and sign-out. Password-reset and confirmation-resend interfaces are also implemented; see the testing limitations below.
- Saves account notes and progress between visits. Each learner can keep one editable note per tip; this is not a multi-entry journal or revision history.
- Shows a personal dashboard with visited tips, answered or skipped questions, suggested topics, saved-note counts, and a way to resume.
- Displays simple interaction counts for the current session/page. These counts are not a measure of teaching quality and are not uploaded as an analytics event stream.
- Opens linked BYU resources in a separate browser tab. Those services are not embedded in BackPocket.

## Try it

1. Open the live prototype. No installation or Live Server is needed for the hosted version.
2. Browse Tips as a guest, search for a situation, or try the optional Check-in.
3. To test saving between visits, sign in with an existing test account. Create or edit a made-up note, click **Save note to my account**, and wait for the saving status to finish.
4. Sign out and back in. The saved note and progress should return.

**Sign-up limitation:** Supabase's built-in test email service only sends to project organization team members and currently allows two authentication emails per hour across the project. Public browsing works, but unrestricted public account registration is not configured. Do not add ordinary learners as Supabase organization members to enable sign-up: organization membership is administrative access, not an app account. Wider registration needs an appropriate email delivery setup and further review. See [Supabase's email documentation](https://supabase.com/docs/guides/auth/auth-smtp).

No passwords, session tokens, or test account credentials are included in this README. A reviewer who needs account access should arrange a separate test account privately with the project owner rather than use the owner's personal account.

## Architecture

The frontend is a single `index.html` containing HTML, CSS, and plain JavaScript. GitHub Pages serves the file; JavaScript runs in the learner's browser. Supabase supplies managed Authentication, a REST Data API, and PostgreSQL storage. There is no custom application server.

Shared instructional content now comes from Supabase, not an embedded JSON bank. The browser validates a complete content batch before using it. If an initial content request fails, personal-history loading and writing are paused so an empty interface cannot overwrite saved history. If a later refresh fails, the app explicitly retains the last successfully loaded content for that open page.

### Updated C4 diagrams

| View | What it explains | Files |
| --- | --- | --- |
| Level 1: System context | Learners, the product, maintenance, and external services | [PNG](diagrams/backpocket-level-1-context.png) · [SVG](diagrams/backpocket-level-1-context.svg) |
| Level 2: Containers | Browser frontend, managed authentication, REST API, and database | [PNG](diagrams/backpocket-level-2-containers.png) · [SVG](diagrams/backpocket-level-2-containers.svg) |
| Level 3: Components | Logical responsibilities inside the browser app | [PNG](diagrams/backpocket-level-3-components.png) · [SVG](diagrams/backpocket-level-3-components.svg) |

The component boxes describe logical groups of existing functions, not separate modules or services that have already been implemented as separate files. Editable SVGs are included for all three diagrams; Levels 1 and 2 also include Graphviz `.dot` sources. Level 3 uses a manually routed layout to keep the labels clear. The diagrams follow the scope distinctions described by the [C4 model](https://c4model.com/diagrams).

### Database responsibilities

| Table | Purpose | App access |
| --- | --- | --- |
| `tip_topics` | Topic titles, descriptions, visual tone, and display order | Public read only |
| `tips` | Short tips, steps, cautions, read times, and outbound resource links | Public read only |
| `checkin_questions` | Question IDs, prompts, ordered answer/topic pairs, weights, and display order | Public read only |
| `content_settings` | Learning outcomes, reflection prompt, check-in title, and introduction | Public read only |
| `private_notes` | Note text and optional outcome, keyed by learner and tip | Signed-in owner only through the app/API |
| `learner_progress` | Visited tip IDs, check-in answers/position, and the place to resume | Signed-in owner only through the app/API |

Supabase also manages its own authentication records. Passwords are handled by Supabase Authentication, not stored in BackPocket's content or notes tables.

Shared content is maintained through the Supabase Dashboard/SQL Editor. There is no in-app content editor or staff dashboard. A shared-content migration is available in the [course project folder](https://github.com/bricecolby/IPT660/tree/Sarah_working/Back%20Pocket); that migration alone does not recreate all authentication and private-data setup in a new Supabase project.

### Privacy and persistence

| Information | Guest | Signed-in learner |
| --- | --- | --- |
| Saved notes | This tab's `sessionStorage` only | Supabase after an explicit successful Save note action |
| Visited tips, check-in answers, resume position | This tab's `sessionStorage` only | Automatically saved to the learner's Supabase account |
| Unsubmitted note draft | This tab's session storage | Memory in the open page only; not uploaded or restored after refresh |
| Interaction event names, IDs, timestamps, and counts | Session storage, up to 500 recent events | Memory in the open page only, up to 500 recent events; not uploaded |
| Sign-in session | None | Supabase client maintains a browser sign-in token; use Sign out on shared devices |

Guest activity is not automatically merged into an account. The app warns before a user signs in from an active guest session, and that tab's guest activity is cleared after switching into an account. Copy any guest notes you want to retain before doing so. Signing out clears the current account history from the interface, but does not delete saved database records.

Database grants and Row Level Security policies restrict learner records to their account owner through the app/API. This is **not** end-to-end encryption: the project owner and authorized database administrators can access the database. There are no faculty, supervisor, or administrator reports in the app. The interface does not send notes or answers to linked external resource websites, which have their own privacy practices.

The frontend intentionally includes a browser-safe Supabase **publishable** key. Never add a secret key, `service_role` key, database password, or account credentials to the HTML, README, or public repository. A publishable key is not a substitute for database grants and owner-only security policies.

## Course requirement mapping

| Requirement | Implementation |
| --- | --- |
| Structured instructional content with outcomes | Topic-based tip library; outcomes available in About these tips |
| Assignment/application activity | Optional Try it and reflect prompt and tip-linked note form |
| Quiz and feedback | Six self-report questions, immediate acknowledgment, and topic-based suggestions; not a scored knowledge test |
| Progress tracking | Visited tips, check-in responses/position, and resume state; account persistence extends the original session-only version |
| Interaction metrics | Local event records and simple action counts; no remote event reporting |
| Visualization | Learner-only My Progress dashboard with progress bars and interaction counts |

## Testing evidence and remaining checks

The project owner reported successful manual checks during development:

- A changed tip summary in Supabase appeared after reloading the app's content.
- A saved note returned after sign-out and sign-in.
- Visited tips and check-in progress returned after sign-out and sign-in.
- Signing out removed account notes and progress from the visible guest interface.
- Two test accounts displayed separate note/progress histories in the UI.
- After the content migration, the connection banner showed 4 topics, 12 tips, and 6 questions, and existing history still loaded.
- A temporary edit to the database check-in introduction appeared in the app and was reverted.
- The GitHub Pages site opened publicly, and an existing account could sign in there and retrieve its notes and progress.

Automated development checks used simulated account responses and actual public content-response fixtures to exercise validation, owner-scoped requests, saved-state restoration, failed-load guards, failed saves, retries, stale-response handling, and HTML escaping. Anonymous reads of personal-data tables were also denied in read-only live checks. These checks are not a complete independent security audit, and no automated live-user account isolation test suite is installed in this repository.

**Still to verify or improve:** fresh confirmation and password-reset emails returning to the live URL; wider email delivery; adversarial two-account API/RLS tests; keyboard and screen-reader behavior; mobile-device usability; content review with interns/mentors; and production privacy/security requirements. Functional two-account UI testing is useful evidence, not proof against every possible cross-account request.

## Running and updating the prototype

- **Hosted:** open the live link above. GitHub Pages publishes `main` from `/ (root)` in this deployment repository.
- **Local:** open the project folder in VS Code and serve its app file with Live Server. The app still needs internet access to Supabase and the pinned Supabase JavaScript client CDN.
- **Database content:** edit shared content in the Supabase Dashboard and select **Reload content** in the app. Do not rename existing tip/question IDs or reorder options on questions with saved responses: those identifiers and option positions give existing history its meaning. Changing wording is different from changing an answer's meaning.
- **Frontend code:** update this deployment repository's root `index.html` and commit it to `main`; GitHub Pages then republishes it. The class branch is a separate copy, not an automatic deployment source. As of this documentation date, its newest app file is named `index-latest.html`; use the verified current version when copying changes between repositories.
- **Authentication URLs:** the Supabase Site URL is the live root URL. Allowed redirects include the live root, its `/index.html` version, and the local development address. An email link returns to the address configured for that request; local testing and hosted testing use different browser origins.

Current live addresses:

```text
https://burnettsar00-lab.github.io/backpocket-prototype/
https://burnettsar00-lab.github.io/backpocket-prototype/index.html
```

Existing local development address:

```text
http://127.0.0.1:5500/Back%20Pocket/index.html
```

The hosted app is already connected to its configured Supabase project. Reusing it unchanged uses that existing backend; creating an independent installation requires a new project, tables, policies, content, URL configuration, and the new project's publishable configuration. No database credentials should be shared to accomplish this.

## Deliberate scope limits

No BYU single sign-on, official university integration, required teacher coursework, staff analytics, messaging, notifications, social sharing, automatic clinical assessment, or production rollout. Notes do not become shared tips automatically. There is no custom SMTP configuration, comprehensive account-management portal, content moderation workflow, or formal accessibility/security certification. Content is sample material for review, not a validated intervention or a substitute for school, university, professional, or emergency support.

The prototype was built without a dedicated project budget, using available tools and hosting. Free-service limits and external service availability still apply; it is not a promise of unlimited or guaranteed no-cost operation.
