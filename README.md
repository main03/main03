# Sheharyar Khalid

Full Stack AI Engineer with 4.8+ years of experience, mostly building SaaS products for clients around the world.

[LinkedIn](https://linkedin.com/in/sheharyarkhalid) · [Portfolio](https://code-with-sherry-portfolio.vercel.app/) · [Email](mailto:sheharyarkhalid154@gmail.com)

I work on the backend, the frontend, and the AI workflows that connect to them. Two things I've worked on:

- Real-time analytics platforms that process 83.8M events a week
- AI pipelines that cut video production time from 8 hours to 90 minutes

I like to know why something is being built before I start on it. I also try to keep code simple enough that the next person can maintain it, even when it has to run at scale.

## Open source

### [Helpin](https://github.com/helpin-ai/helpin): fixed a CRM endpoint that failed on every request

[PR #733](https://github.com/helpin-ai/helpin/pull/733) · Go, PostgreSQL · merged October 2026

`GET /crm/signals/outcomes` always returned a 500. The query used the Postgres `?` operator to check for a JSON key, but GORM reads every `?` as a bind placeholder, so the SQL it sent was invalid. The settings page loads eight reports together, so this one failure left the whole CRM Autonomy section blank.

I replaced the operator with `jsonb_exists()`, which does the same check without confusing GORM, and added a Postgres integration test that fails without the fix.

### [Mantine DataTable](https://github.com/icflorescu/mantine-datatable): stopped crashes caused by corrupted saved state

[Issue #818](https://github.com/icflorescu/mantine-datatable/issues/818) · TypeScript, React · released in v9.3.0

The table saves its column state in localStorage. If that data was corrupted, the app using the table could crash. I reported the issue and added validation so that bad data is handled safely.

> "Thanks again for raising and fixing, @main03. Landed in v9.3.0."
> — icflorescu, repository owner

## Tech I use

| Area | Tools |
| --- | --- |
| Languages | JavaScript, TypeScript, Python, C++ |
| Frontend | React, Next.js, Redux, Tailwind CSS, Mantine, Material UI, Bootstrap, HTML5, CSS3, SCSS |
| Backend | Node.js, Express.js, NestJS, FastAPI, Spring Boot, GraphQL |
| Databases | PostgreSQL, MongoDB, MySQL, ClickHouse, Firebase |
| Cloud and DevOps | Docker, AWS, Vercel, Netlify, Linux, Git |
| Queues and monitoring | RabbitMQ, Celery, Flower, Sentry |
| Testing | Jest, Cypress, Playwright |
| AI tools | Cursor, Windsurf, Claude Opus 4.8, Claude Sonnet, Gemini 3.5 Flash, GPT Codex 5.5 |
| Other tools | Postman, Swagger, Figma, Jira, Trello |

## Recognition

- **Employee of the Quarter**, Tekrowe Digital, Q4 2024 (50+ employees)
- **Chancellor's Honour Award and scholarship**, SZABIST (top 5%, 3.53 CGPA)
- **Tech Ambassador, twice**, at NUST and SZABIST (200+ students, 50+ interviews)

## Certifications

| Certificate | Issuer | Date |
| --- | --- | --- |
| Introduction to Model Context Protocol (MCP) | Anthropic | Apr 2026 |
| Claude Code in Action | Anthropic | Mar 2026 |
| Certified Node.js Developer | HackerRank | Dec 2025 |
| Frontend Developer (React) | HackerRank | Oct 2025 |
| Certified JavaScript Developer | HackerRank | Jun 2025 |
| Certified Software Engineer | HackerRank | Jun 2025 |
| CSS | Sololearn | Aug 2020 |
| HTML | Sololearn | Jul 2020 |
| C++ | Sololearn | Jul 2020 |

## Contact

If you have a project, an idea, or an open source issue you'd like help with, email me at [sheharyarkhalid154@gmail.com](mailto:sheharyarkhalid154@gmail.com) or message me on [LinkedIn](https://linkedin.com/in/sheharyarkhalid).
