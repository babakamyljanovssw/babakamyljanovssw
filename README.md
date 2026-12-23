## Hi, I'm Babanazar

Software engineer. I build AI-powered products, full-stack web and mobile apps, and data platforms.

At [SSW](https://www.ssw.com.au) I work on [YakShaver](https://yakshaver.ai/), an AI product that turns meetings and screen recordings into backlog items. I build its MCP and OAuth integrations, desktop app and .NET backend. I also build Microsoft Fabric pipelines and Power BI reports.

I also set up Claude Code for teams: skills, hooks, subagents and MCP connectors.

### Projects

| Project | What it is | Stack |
| --- | --- | --- |
| **[YakShaver](https://yakshaver.ai/)**<br>[Desktop repo](https://github.com/SSWConsulting/SSW.YakShaver.Desktop) | AI tool that turns meetings and screen recordings into ready-to-work backlog items. I build its MCP and OAuth integrations, desktop app and backend. | Electron, TypeScript, .NET, Azure, MCP |
| **[Remote MCP server with OAuth 2.1](https://github.com/babakamyljanovssw/remote-mcp-oauth)** | Open-source remote MCP server that lets Claude connect securely without API keys: full OAuth 2.1 (PKCE, dynamic client registration, consent screen), 59 automated tests and a Dockerfile. | TypeScript, Node.js, MCP SDK, OAuth 2.1 |
| **[Sales analytics MCP server](https://github.com/babakamyljanovssw/sales-analytics-mcp)**<br>[Live](https://sales-analytics-mcp.azurewebsites.net) | Claude answers sales questions from a governed semantic model: the same metrics as the Power BI dashboard, with the DAX behind every answer. Runs on Supabase Postgres, with row-level security limiting each person to their regions. 35/35 on an eval. | TypeScript, MCP, Supabase, PostgreSQL, DAX, Power BI, Azure |
| **[Realtime chat that survives a bad network](https://github.com/babakamyljanovssw/realtime-chat-demo)**<br>[Live](https://realtime-chat-demo.azurewebsites.net) | Next.js chat with server-ordered messages, safe retries, catch-up after reconnects, and a network lab to test it. | Next.js, WebSockets, TypeScript, Node.js, Azure |
| **[AI lead triage in n8n](https://github.com/babakamyljanovssw/n8n-lead-triage-claude)** | n8n workflow that scores and routes real-estate leads with Claude. 50 of 50 priorities correct on a labelled test set. | n8n, Claude, JavaScript |
| **Data platform & BI**<br>Microsoft Certified: Power BI Data Analyst (PL-300) | Microsoft Fabric lakehouse pipelines from Bronze to Gold, fact tables and semantic models built from Dynamics 365 CRM data, and Power BI reports for the business. Public demo: [fabric-sales-analytics](https://github.com/babakamyljanovssw/fabric-sales-analytics). | Microsoft Fabric, PySpark, Spark SQL, T-SQL, Power BI, DAX |
| **[Zaman Logistics](https://zamanlogistic.com/)**<br>[App Store](https://apps.apple.com/app/id6760119040) · [Google Play](https://play.google.com/store/apps/details?id=com.babanazarkamyljanov.zamanlogistics) | Logistics management platform with a web portal, iOS and Android apps, and an API. I architected and built it. | Next.js, React Native (Expo), .NET, TypeScript |
| **[Reel Engine](https://babakamyljanovssw.github.io/babanazar-digital/)** | Turns one idea into a finished vertical video reel inside Claude Code: script, voice, captions, animated scenes and the final MP4. | Claude Code, Node.js, Python, FFmpeg |

I also contribute to [SSW Rules](https://github.com/SSWConsulting/SSW.Rules) and the [SSW website](https://github.com/SSWConsulting/SSW.Website) (Next.js, TinaCMS).

### Tech stack

<img src="https://go-skill-icons.vercel.app/api/icons?i=cs,dotnet,ts,nextjs,react,reactnative,angular,electron,nodejs,py,mcp,claude,fabric,pyspark,pbi,sqlserver,postgres,supabase,azure,docker,n8n,githubactions&perline=10&theme=dark" alt="C#, .NET, TypeScript, Next.js, React, React Native, Angular, Electron, Node.js, Python, MCP, Claude, Microsoft Fabric, PySpark, Power BI, SQL Server, PostgreSQL, Supabase, Azure, Docker, n8n, GitHub Actions" />

### GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=babakamyljanovssw&theme=github_dark">
  <img alt="GitHub contributions, including private work" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=babakamyljanovssw&theme=github" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=babakamyljanovssw&hide=stars%2Ccommits%2Ccontribs&show=prs_merged%2Creviews&hide_rank=true&show_icons=true&hide_border=true&custom_title=Pull%20requests%20%26%20reviews&theme=github_dark">
  <img alt="Pull requests opened, merged and reviewed, and issues" src="https://github-stats-extended.vercel.app/api?username=babakamyljanovssw&hide=stars%2Ccommits%2Ccontribs&show=prs_merged%2Creviews&hide_rank=true&show_icons=true&hide_border=true&custom_title=Pull%20requests%20%26%20reviews&theme=light_github">
</picture>

### Contact

[![Email](https://img.shields.io/badge/Email-babanazar.work%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:babanazar.work@gmail.com) [![LinkedIn](https://img.shields.io/badge/LinkedIn-babanazarkamyljanov-0A66C2?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCc%2BPHJlY3QgeD0nMicgeT0nOScgd2lkdGg9JzQnIGhlaWdodD0nMTMnIGZpbGw9J3doaXRlJy8%2BPGNpcmNsZSBjeD0nNCcgY3k9JzQuNScgcj0nMi4zJyBmaWxsPSd3aGl0ZScvPjxwYXRoIGQ9J005IDloMy44djEuOGMuNi0xLjEgMi0yLjEgNC0yLjEgNCAwIDQuNyAyLjYgNC43IDZWMjJoLTR2LTYuNGMwLTEuNSAwLTMuNS0yLjItMy41cy0yLjUgMS43LTIuNSAzLjRWMjJIOXonIGZpbGw9J3doaXRlJy8%2BPC9zdmc%2B)](https://www.linkedin.com/in/babanazarkamyljanov/)
