<img src="https://capsule-render.vercel.app/api?type=waving&height=270&color=0:0B1020,50:5B3DF5,100:0E7C86&text=Sheharyar%20Khalid&fontColor=FFFFFF&fontSize=66&fontAlignY=36&desc=Full%20Stack%20AI%20Engineer&descAlignY=57&descSize=25&animation=twinkling" width="100%" alt="Sheharyar Khalid, Full Stack AI Engineer" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=20&duration=1100&pause=250&color=3DF5C4&background=0B1020&vCenter=true&multiline=true&repeat=true&width=760&height=250&lines=%C2%A0%C2%A0%24+whoami;%C2%A0%C2%A0Full+Stack+AI+Engineer%2C+4.8%2B+years;%C2%A0%C2%A0%24+ls+.%2Fai;%C2%A0%C2%A0AI+agents%2C+agentic+systems%2C+Claude%2C+Codex%2C+MCP;%C2%A0%C2%A0%24+cat+impact.log;%C2%A0%C2%A0Usermaven%3A+pipeline+with+83.8M+events+a+week;%C2%A0%C2%A0Video+production%3A+8+hours+-%3E+90+minutes;%C2%A0%C2%A02+open+source+fixes+merged" alt="Terminal: Full Stack AI Engineer, 4.8+ years. AI agents, agentic systems, Claude, Codex, MCP. Usermaven: pipeline with 83.8M events a week. Video production from 8 hours to 90 minutes. 2 open source fixes merged." />
</p>

<p align="center">
  <a href="https://code-with-sherry-portfolio.vercel.app/"><b>Portfolio</b></a> ·
  <a href="https://linkedin.com/in/sheharyarkhalid"><b>LinkedIn</b></a> ·
  <a href="mailto:sheharyarkhalid154@gmail.com"><b>Email</b></a>
</p>

### I take AI from a demo to a product people use.

I'm a Full Stack AI Engineer with 4.8+ years of experience building SaaS for clients around the world. I work on all of it: the interface, the APIs, the data, and the AI agents and workflows running behind them.

## What I've worked on

- **Usermaven, 83.8M events a week:** [Usermaven](https://usermaven.com) is an analytics platform that shows companies how people use their websites and products. I contributed to the real-time pipeline that processes those events.
- **AI video pipeline, 8 hours to 90 minutes:** I built AI pipelines that cut the time it takes to produce a video from a full working day to an hour and a half.
- **AI agents and agentic systems:** I build AI that can use tools and complete tasks with several steps. I work with Claude and Codex every day, and I'm certified by Anthropic in MCP and Claude Code.

I ask why before I build, and I keep the code simple enough for the next person to change.

## Open source

### [Helpin](https://github.com/helpin-ai/helpin): fixed a CRM endpoint that failed on every request

[PR #733](https://github.com/helpin-ai/helpin/pull/733) · Go, PostgreSQL · merged October 2026

```diff
- state_snapshot ? 'mrr_minor'               -- 500 on every call
+ jsonb_exists(state_snapshot, 'mrr_minor')  -- 200
```

One broken database query left a whole settings section blank. The query used the Postgres `?` operator to check for a JSON key, but GORM reads every `?` as a placeholder for a value, so the SQL it sent was invalid. That made `GET /crm/signals/outcomes` return a 500 every time, and because the page loads eight reports together, none of them showed.

I replaced the operator with `jsonb_exists()`, which does the same check without confusing GORM, and added a Postgres integration test that fails without the fix.

### [Mantine DataTable](https://github.com/icflorescu/mantine-datatable): stopped crashes caused by corrupted saved state

[Issue #818](https://github.com/icflorescu/mantine-datatable/issues/818) · TypeScript, React · released in v9.3.0

The table saves its column settings in the browser. If that saved data was corrupted, the app using the table could crash. I reported the issue and added validation so that bad data is handled safely.

> "Thanks again for raising and fixing, @main03. Landed in v9.3.0."
> — icflorescu, repository owner

## Recognition

- 🏅 **Employee of the Quarter, Tekrowe Digital (Q4 2024):** chosen from a team of more than 50 people.
- 🎓 **Chancellor's Honour Award and scholarship, SZABIST:** given for finishing in the top 5% of students, with a 3.53 CGPA.
- 🎤 **Tech Ambassador, two times:** represented at NUST and SZABIST, meeting more than 200 students and taking part in more than 50 interviews.

## Tech I use

<p align="center">
  <img src="https://skillicons.dev/icons?i=js,ts,python,cpp,react,nextjs,redux,tailwind,materialui,bootstrap,html,css,sass,nodejs,express,nestjs,fastapi,spring,graphql,postgres,mongodb,mysql,firebase,docker,aws,vercel,netlify,linux,git,rabbitmq,sentry,jest,cypress,postman,figma&perline=12" alt="Icons of the main tools listed in the table below" />
</p>

| Area | Tools |
| --- | --- |
| AI | AI agents, agentic systems, AI pipelines, MCP |
| AI tools | Claude Code, Claude Opus 4.8, Claude Sonnet, GPT Codex 5.5, Gemini 3.5 Flash, Cursor, Windsurf |
| Languages | JavaScript, TypeScript, Python, C++ |
| Frontend | React, Next.js, Redux, Tailwind CSS, Mantine, Material UI, Bootstrap, HTML5, CSS3, SCSS |
| Backend | Node.js, Express.js, NestJS, FastAPI, Spring Boot, GraphQL |
| Databases | PostgreSQL, MongoDB, MySQL, ClickHouse, Firebase |
| Cloud and DevOps | Docker, AWS, Vercel, Netlify, Linux, Git |
| Queues and monitoring | RabbitMQ, Celery, Flower, Sentry |
| Testing | Jest, Cypress, Playwright |
| Other tools | Postman, Swagger, Figma, Jira, Trello |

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

## Let's build something

Have a project, an idea, or an open source issue you'd like help with? Email me at [sheharyarkhalid154@gmail.com](mailto:sheharyarkhalid154@gmail.com) or message me on [LinkedIn](https://linkedin.com/in/sheharyarkhalid).

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=120&color=0:0B1020,50:5B3DF5,100:0E7C86" width="100%" alt="" />
