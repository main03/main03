<img src="https://capsule-render.vercel.app/api?type=waving&height=270&color=0:0B1020,50:5B3DF5,100:0E7C86&text=Sheharyar%20Khalid&fontColor=FFFFFF&fontSize=66&fontAlignY=36&desc=Full%20Stack%20AI%20Engineer&descAlignY=57&descSize=25&animation=twinkling" width="100%" alt="Sheharyar Khalid, Full Stack AI Engineer" />

<p align="center">
  <a href="https://code-with-sherry-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-5B3DF5?style=for-the-badge&logo=vercel&logoColor=white" height="36" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/sheharyarkhalid"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" height="36" alt="LinkedIn" /></a>
  <a href="mailto:sheharyarkhalid154@gmail.com"><img src="https://img.shields.io/badge/Email_me-D14836?style=for-the-badge&logo=gmail&logoColor=white" height="36" alt="Email me" /></a>
  <a href="https://github.com/main03"><img src="https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white" height="36" alt="GitHub" /></a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=20&duration=1100&pause=250&color=3DF5C4&background=0B1020&vCenter=true&multiline=true&repeat=true&width=760&height=250&lines=%C2%A0%C2%A0%24+whoami;%C2%A0%C2%A0Full+Stack+AI+Engineer%2C+4.8%2B+years;%C2%A0%C2%A0%24+ls+.%2Fai;%C2%A0%C2%A0AI+agents%2C+agentic+systems%2C+Claude%2C+Codex%2C+MCP;%C2%A0%C2%A0%24+cat+impact.log;%C2%A0%C2%A0Usermaven%3A+pipeline+with+83.8M+events+a+week;%C2%A0%C2%A0Video+production%3A+8+hours+-%3E+90+minutes;%C2%A0%C2%A02+open+source+fixes+merged" alt="Terminal: Full Stack AI Engineer, 4.8+ years. AI agents, agentic systems, Claude, Codex, MCP. Usermaven: pipeline with 83.8M events a week. Video production from 8 hours to 90 minutes. 2 open source fixes merged." />
</p>

<h2 align="center">I take AI from a demo to a product people use.</h2>

<p align="center">
  I build SaaS for clients around the world, and I work on all of it:<br/>
  the interface, the APIs, the data, and the AI agents running behind them.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rounded&height=330&color=0:1B1464,100:5B3DF5&text=83.8M&fontColor=FFFFFF&fontSize=170&fontAlignY=42&desc=events%20a%20week&descAlignY=78&descSize=62&animation=fadeIn" width="32%" alt="83.8M events a week" />
  <img src="https://capsule-render.vercel.app/api?type=rounded&height=330&color=0:3A2AB0,100:7C5CFF&text=8h%20%E2%86%92%2090m&fontColor=FFFFFF&fontSize=145&fontAlignY=42&desc=to%20make%20a%20video&descAlignY=78&descSize=62&animation=fadeIn" width="32%" alt="8 hours down to 90 minutes to make a video" />
  <img src="https://capsule-render.vercel.app/api?type=rounded&height=330&color=0:0B4F6C,100:0E7C86&text=4.8%2B&fontColor=FFFFFF&fontSize=170&fontAlignY=42&desc=years%20building%20SaaS&descAlignY=78&descSize=62&animation=fadeIn" width="32%" alt="4.8+ years building SaaS" />
</p>

## ⚡ What I've worked on

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Real-time data</h3>
      <p>I contributed to the pipeline at <a href="https://usermaven.com"><b>Usermaven</b></a> that processes <b>83.8M events a week</b>. Usermaven shows companies how people use their websites and products.</p>
    </td>
    <td width="33%" valign="top">
      <h3>AI automation</h3>
      <p>I built AI pipelines that cut video production from <b>8 hours to 90 minutes</b>. What took a full working day now takes an hour and a half.</p>
    </td>
    <td width="33%" valign="top">
      <h3>AI agents</h3>
      <p>I build <b>agentic systems</b>: AI that uses tools and finishes tasks with several steps. I work with <b>Claude</b> and <b>Codex</b>, and I'm certified by Anthropic in MCP and Claude Code.</p>
    </td>
  </tr>
</table>

I ask why before I build, and I keep the code simple enough for the next person to change.

## 🚀 Open source

### Helpin: one broken query was blanking a whole settings section

<a href="https://github.com/helpin-ai/helpin/pull/733"><img src="https://img.shields.io/badge/PR_%23733-MERGED-8957E5?style=for-the-badge&logo=github&logoColor=white&labelColor=0B1020" alt="PR #733, merged" /></a>
<a href="https://github.com/helpin-ai/helpin"><img src="https://img.shields.io/badge/View_repo-24292F?style=for-the-badge&logo=github&logoColor=white" alt="View the Helpin repo" /></a>

```diff
- state_snapshot ? 'mrr_minor'               -- 500 on every call
+ jsonb_exists(state_snapshot, 'mrr_minor')  -- 200
```

**The bug:** Postgres uses `?` to check for a JSON key, but GORM reads every `?` as a placeholder for a value. The SQL it sent was invalid, so `GET /crm/signals/outcomes` returned a 500 every time. The page loads eight reports together, so none of them showed.

**My fix:** I switched to `jsonb_exists()`, which does the same check without confusing GORM, and added a Postgres integration test that fails without the fix. Written in Go, merged October 2026.

### Mantine DataTable: corrupted saved data could crash the app

<a href="https://github.com/icflorescu/mantine-datatable/issues/818"><img src="https://img.shields.io/badge/Issue_%23818-FIXED-8957E5?style=for-the-badge&logo=github&logoColor=white&labelColor=0B1020" alt="Issue #818, fixed" /></a>
<a href="https://github.com/icflorescu/mantine-datatable"><img src="https://img.shields.io/badge/Released_in-v9.3.0-0E7C86?style=for-the-badge&labelColor=0B1020" alt="Released in v9.3.0" /></a>

**The bug:** the table saves its column settings in the browser's localStorage. If that data was corrupted, the app using the table could crash.

**My fix:** I reported the issue and added validation, so bad data is handled safely. Built with TypeScript and React.

> "Thanks again for raising and fixing, @main03. Landed in v9.3.0."
> — icflorescu, repository owner

## 🏆 Recognition

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <h3>🏅<br/>Employee of the Quarter</h3>
      <p><b>Tekrowe Digital, Q4 2024</b><br/>Chosen from more than 50 employees</p>
    </td>
    <td width="33%" align="center" valign="top">
      <h3>🎓<br/>Chancellor's Honour Award</h3>
      <p><b>SZABIST, with scholarship</b><br/>Top 5% of students, 3.53 CGPA</p>
    </td>
    <td width="33%" align="center" valign="top">
      <h3>🎤<br/>Tech Ambassador, twice</h3>
      <p><b>NUST and SZABIST</b><br/>200+ students and 50+ interviews</p>
    </td>
  </tr>
</table>

## 🛠️ Tech I use

<p align="center">
  <img src="https://skillicons.dev/icons?i=js,ts,python,cpp,react,nextjs,redux,tailwind,materialui,bootstrap,html,css,sass,nodejs,express,nestjs,fastapi,spring,graphql,postgres,mongodb,mysql,firebase,docker,aws,vercel,netlify,linux,git,rabbitmq,sentry,jest,cypress,postman,figma&perline=12" alt="Icons of the main tools listed in the table below" />
</p>

| Area | Tools |
| --- | --- |
| **AI** | AI agents, agentic systems, AI pipelines, MCP |
| **AI tools** | Claude Code, Claude Opus 4.8, Claude Sonnet, GPT Codex 5.5, Gemini 3.5 Flash, Cursor, Windsurf |
| **Languages** | JavaScript, TypeScript, Python, C++ |
| **Frontend** | React, Next.js, Redux, Tailwind CSS, Mantine, Material UI, Bootstrap, HTML5, CSS3, SCSS |
| **Backend** | Node.js, Express.js, NestJS, FastAPI, Spring Boot, GraphQL |
| **Databases** | PostgreSQL, MongoDB, MySQL, ClickHouse, Firebase |
| **Cloud and DevOps** | Docker, AWS, Vercel, Netlify, Linux, Git |
| **Queues and monitoring** | RabbitMQ, Celery, Flower, Sentry |
| **Testing** | Jest, Cypress, Playwright |
| **Other tools** | Postman, Swagger, Figma, Jira, Trello |

## 📜 Certifications

| Certificate | Issuer | Date |
| --- | --- | --- |
| **Introduction to Model Context Protocol (MCP)** | Anthropic | Apr 2026 |
| **Claude Code in Action** | Anthropic | Mar 2026 |
| Certified Node.js Developer | HackerRank | Dec 2025 |
| Frontend Developer (React) | HackerRank | Oct 2025 |
| Certified JavaScript Developer | HackerRank | Jun 2025 |
| Certified Software Engineer | HackerRank | Jun 2025 |
| CSS | Sololearn | Aug 2020 |
| HTML | Sololearn | Jul 2020 |
| C++ | Sololearn | Jul 2020 |

## 📈 My GitHub activity

<p align="center">
  <a href="https://github.com/main03"><img src="https://streak-stats.demolab.com/?user=main03&background=0B1020&ring=7C5CFF&fire=3DF5C4&currStreakLabel=3DF5C4&currStreakNum=FFFFFF&sideNums=FFFFFF&sideLabels=C9D1E0&dates=98A2B0&hide_border=true&border_radius=12&card_width=850" width="100%" alt="GitHub contributions and streak for main03" /></a>
</p>

<h2 align="center">Let's build something</h2>

<p align="center">Have a project, an idea, or an open source issue you'd like help with? Send me a message.</p>

<p align="center">
  <a href="mailto:sheharyarkhalid154@gmail.com"><img src="https://img.shields.io/badge/sheharyarkhalid154@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" height="36" alt="sheharyarkhalid154@gmail.com" /></a>
  <a href="https://linkedin.com/in/sheharyarkhalid"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" height="36" alt="LinkedIn" /></a>
  <a href="https://code-with-sherry-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-5B3DF5?style=for-the-badge&logo=vercel&logoColor=white" height="36" alt="Portfolio" /></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=120&color=0:0B1020,50:5B3DF5,100:0E7C86" width="100%" alt="" />
