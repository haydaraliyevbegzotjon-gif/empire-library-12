# IMPERIYA ACADEMY — Product Blueprint
Version: 1.0
Date: 2026-12-26
Status: Active project specification

## 1. Product decisions

- Product name: Imperiya Academy
- Learning level: Advanced (with a structured foundation path for beginners)
- Languages: Uzbek (uz), Russian (ru), English (en)
- Access model: Personal learning first; architected for a future public/commercial version
- Primary experience: Mobile-first Progressive Web App (PWA), installable on Android and usable in a browser
- Long-term mission: Teach the financial, commercial, leadership, strategic and operational capabilities needed to build and responsibly manage a large business group.
- Ambition reference: a $500 billion business empire. This is an aspirational learning goal, not a promised outcome.

## 2. Learning architecture

The initial academy contains 15 learning schools:

1. Personal Finance and Money Management
2. Investing and Capital Markets
3. Entrepreneurship and Business Building
4. Sales, Negotiation and Trading Skills
5. Human Psychology and Behaviour
6. Leadership, People Management and Organisation Design
7. Marketing, Branding and Customer Growth
8. Strategic Thinking and Competitive Advantage
9. Real Estate and Physical Assets
10. Holding Companies and Corporate Governance
11. Accounting, Financial Statements and Corporate Finance
12. Economics and Global Markets
13. Business Law, Compliance and Risk
14. Personal Development, Discipline and Productivity
15. Technology, AI and Business Automation

Each school starts with a curated collection of at least 10 books or learning references (target: 150 initial titles). The catalogue must distinguish original books, public-domain works, licensed texts, and Academy-authored study guides.

## 3. Standard book/course structure

Every book or course should include:

1. Bibliographic record: title, author, original language, publisher/year where known, rights status and source.
2. Learning outcomes and prerequisite knowledge.
3. Chapter-by-chapter study guide written in original language.
4. Clear explanations of key concepts, with examples and diagrams where useful.
5. Glossary of important terms.
6. Practical exercises connected to real personal-finance or business situations.
7. Retrieval practice: short review questions after each chapter.
8. Quizzes with answer explanations, not just answer keys.
9. A cumulative final assessment.
10. A practical project or case study.
11. Progress tracking and spaced review reminders.
12. Language versions in Uzbek, Russian and English, with consistent terminology.

## 4. Copyright and content integrity

- Do not reproduce complete copyrighted books or substantial portions without permission.
- Full text may be included only when public-domain status is verified for the relevant jurisdiction, an open licence permits the intended use, or written permission has been obtained.
- For copyrighted works, create original summaries, explanations, commentary, exercises and assessments. Use only brief quotations where legally permitted and properly attributed.
- User-uploaded photographs or scans can help identify a book and support study of limited excerpts; uploading a book does not itself grant reproduction rights.
- Record sources and rights status for every title before publishing it to other users.

## 5. Assessment and mastery model

- Chapter review: 3–7 questions.
- Chapter quiz: normally 5–10 questions with explanations.
- Course final: 20–30 questions plus a practical task.
- Suggested mastery threshold: 80%; allow retries and show explanations.
- Track accuracy, completed lessons, practical tasks and review due dates separately.
- Do not equate quiz scores with real-world business competence; practical projects and evidence of execution matter.

## 6. Product modules

### Phase 1 — Learning foundation
- Home dashboard and learning schools
- Search and category filters
- Book/course catalogue
- Lesson reader
- Chapter review and quizzes
- Practical tasks and progress tracking
- Uzbek/Russian/English language selector
- PWA installation and offline access to cached learning materials

### Phase 2 — Personal learning system
- User accounts and cloud synchronisation
- Learning plans and spaced repetition
- Bookmarks and personal notes
- Certificates for completed courses
- More detailed analytics and learning history

### Phase 3 — Academy intelligence
- AI tutor grounded in approved Academy materials
- Case-study and business simulation modules
- Sales, negotiation and leadership practice simulations
- Investment and business finance calculators/simulators (educational, not brokerage services)

### Phase 4 — Public and commercial platform
- Public registration and learner profiles
- Free and paid course access
- Subscription/payment integration after legal and security review
- Admin/content management panel
- Instructor and reviewer workflows
- Privacy, terms, moderation, support and accessibility processes

## 7. Quality standards

- Mobile-first, readable and accessible interface.
- Never invent book quotations, sources, facts or financial performance.
- Clearly label assumptions, examples and educational simulations.
- Financial content must explain risk, fees, taxes, liquidity and uncertainty.
- Psychology and leadership content must teach ethical influence, consent, fair management and respect; no coercion or manipulation.
- Legal, tax and regulatory material must identify jurisdiction and review date.
- Every course must have a named author/editor, sources and a last-reviewed date.
- Keep the app usable without requiring payment or an AI service in Phase 1.

## 8. Initial delivery plan

1. Preserve and audit the current PWA before major changes.
2. Build the 15-school navigation and three-language content model.
3. Add a reusable course format with lessons, review questions, quizzes and practical projects.
4. Pilot one complete course in Personal Finance and one in Entrepreneurship.
5. Test on Android mobile browsers and installed PWA.
6. Expand to 10 quality-controlled titles per school.
7. Add accounts, AI tutor and commercial functions only after the learning foundation is stable.

## 9. Current repository baseline (2026-12-26)

Repository: `haydaraliyevbegzotjon-gif/empire-library-12`
Default branch: `main`
Existing app files inspected:
- `index.html` — current learning dashboard and 11 topic areas
- `books.html` — current book-guide catalogue (16 guides identified in source)
- `manifest.json` — PWA manifest
- `sw.js` — service worker and offline cache

Important: preserve the working app and learner progress during future migrations. Before replacing existing files, fetch the latest version and verify the current blob SHA. Update the service-worker cache version whenever cached application assets change.


## 10. First curated book collection (2026-12-27)

- Added a 10-title curated collection to `books.html` using `curated-books.js`.
- Focus: Personal Finance and Money Management, with investing foundations included.
- Each record includes bibliographic metadata, original-language details, rights note, publisher/source link, audiobook availability note, original Academy study outline, glossary and practical assignment.
- Copyrighted titles are not reproduced; the Academy provides original study notes only. The 1926 Clason work is marked as public domain in the United States only, with other jurisdictions requiring separate review.
- Titles: The Psychology of Money; The Intelligent Investor; Your Money or Your Life; A Random Walk Down Wall Street; The Millionaire Next Door; I Will Teach You to Be Rich; Common Sense on Mutual Funds; The Little Book of Common Sense Investing; The Total Money Makeover; The Richest Man in Babylon.
- The collection is currently authored in Uzbek; Russian and English catalogue localization remains a separate content task.
