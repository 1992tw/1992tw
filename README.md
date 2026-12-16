<h1 align="center">Hi, I'm Tammam 👋</h1>

<p align="center">
  <a href="https://github.com/1992tw">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1200&color=2F81F7&center=true&vCenter=true&width=620&lines=Software+Engineer;Python+%2B+Scrapy+%7C+TypeScript+%2B+Next.js;Test+automation+with+Playwright+and+Selenium;Open-source+civic+data+at+City+Scrapers" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/twafai/"><img src="https://img.shields.io/badge/LinkedIn-twafai-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Open_to-Software_Engineering_roles-F78166?style=for-the-badge" alt="Open to software engineering roles" />
</p>

---

I'm a software engineer at [Code the Dream](https://codethedream.org), where I write Python scrapers for open civic data and build Next.js and TypeScript apps. Before that I spent three years in QA at the Associated Press, testing ENPS, the newsroom system that news organizations around the world run on.

I like the messy middle of software: a source that changed its date format overnight, a site that started blocking bots, an import that dies on one huge image. Finding out *why* and fixing it so it stays fixed is the part I enjoy most.

- 🕷️ **Now:** building and fixing [City Scrapers](https://github.com/City-Bureau) spiders that collect public meetings from 15+ US cities
- 🧪 **Background:** test automation with Playwright, Selenium and Katalon, and reproducing customer bugs on servers set up like theirs
- 🤖 **Daily tools:** Claude Code and the OpenAI API for building, testing and debugging
- ☁️ **Certified:** Google Associate Cloud Engineer
- 🌍 **Languages:** Arabic, English, Turkish (conversational)

## 🛠️ Tech stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Web and data**<br>
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Scrapy](https://img.shields.io/badge/Scrapy-60A839?style=flat-square&logo=scrapy&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Testing and quality**<br>
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![Katalon](https://img.shields.io/badge/Katalon-1E2A3A?style=flat-square)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white)

**Cloud, systems and tools**<br>
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![VMware ESXi](https://img.shields.io/badge/VMware_ESXi-607078?style=flat-square&logo=vmware&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 🚀 What I've been building

### 🕷️ City Scrapers · open-source civic data · `Python` `Scrapy`
[City Scrapers](https://github.com/City-Bureau) collects public meeting schedules, agendas and minutes from local government sites, so residents and reporters can see what their government is doing. I build new spiders and fix broken ones.

- **One factory, 199 spiders.** Kansas City has 199 boards and committees. Instead of 199 near-identical files, I wrote a spider factory that builds them all from one shared mixin and a config list, so one fix reaches every agency ([kancit#6](https://github.com/City-Bureau/city-scrapers-kancit/pull/6)). I used the same pattern for Sarpy County's boards ([omaha#105](https://github.com/City-Bureau/city-scrapers-omaha/pull/105)) and Anthony, NM ([lascruc#5](https://github.com/City-Bureau/city-scrapers-lascruc/pull/5)).
- **Bringing dead scrapers back.** The Illinois Commerce Commission spider returned 0 meetings after the site changed its date format. It now returns about 1,781 ([city-scrapers#1184](https://github.com/City-Bureau/city-scrapers/pull/1184)). Detroit Water and Sewerage broke on a blank column header ([det#102](https://github.com/City-Bureau/city-scrapers-det/pull/102)).
- **Hidden cancellations.** Dallas recorded cancellations in the location field instead of the title, so cancelled meetings showed as scheduled. Checking that field too fixed 89 of them ([dallas#35](https://github.com/City-Bureau/city-scrapers-dallas/pull/35)).
- **Getting past bot walls.** CloudFront and Akamai started answering with 403s. I got through with headless Firefox in Playwright ([coloh#27](https://github.com/City-Bureau/city-scrapers-coloh/pull/27)) and curl-cffi browser impersonation ([san-diego#56](https://github.com/City-Bureau/city-scrapers-san-diego/pull/56)), and added Sentry alerts so a failed run doesn't look like a quiet day.
- **A better base class.** I moved a Charlotte spider onto core's shared `LegistarSpider` ([charnc#20](https://github.com/City-Bureau/city-scrapers-charnc/pull/20)). It picked up the fix for Legistar's scraper blocking with no extra patch, and the team now builds Legistar spiders this way.

<details>
<summary><b>All my merged City Scrapers work</b> (click to expand)</summary>

| City | What I did | PR |
|---|---|---|
| Kansas City, MO | Spider factory for 199 city agencies | [kancit#6](https://github.com/City-Bureau/city-scrapers-kancit/pull/6) |
| Sarpy County, NE | Spider factory for the county boards | [omaha#105](https://github.com/City-Bureau/city-scrapers-omaha/pull/105) |
| Anthony, NM | Spider factory for two city boards | [lascruc#5](https://github.com/City-Bureau/city-scrapers-lascruc/pull/5) |
| The Dalles, OR | City Council spider, 5 meeting categories | [colgo#8](https://github.com/City-Bureau/city-scrapers-colgo/pull/8) |
| Columbus, OH | Franklin County Board of Commissioners | [coloh#9](https://github.com/City-Bureau/city-scrapers-coloh/pull/9) |
| Dallas, TX | Dallas ISD spider from the board's API | [dallas#37](https://github.com/City-Bureau/city-scrapers-dallas/pull/37) |
| Dallas, TX | Cancellation detection and duplicate fix | [dallas#35](https://github.com/City-Bureau/city-scrapers-dallas/pull/35) |
| Indianapolis, IN | Citizens' Police Complaint Board | [indianapolis#63](https://github.com/City-Bureau/city-scrapers-indianapolis/pull/63) |
| Grand Rapids, MI | Library Board of Commissioners | [grand-rapids#46](https://github.com/City-Bureau/city-scrapers-grand-rapids/pull/46) |
| Philadelphia, PA | SEPTA board meetings | [philly#28](https://github.com/City-Bureau/city-scrapers-philly/pull/28) |
| Carlsbad, CA | City of Carlsbad, past an Akamai block | [san-diego#56](https://github.com/City-Bureau/city-scrapers-san-diego/pull/56) |
| Charlotte, NC | Mecklenburg Board of Commissioners | [charnc#12](https://github.com/City-Bureau/city-scrapers-charnc/pull/12) |
| Charlotte, NC | Rebuilt on `LegistarSpider` | [charnc#20](https://github.com/City-Bureau/city-scrapers-charnc/pull/20) |
| Chicago, IL | Illinois Commerce Commission date parsing | [city-scrapers#1184](https://github.com/City-Bureau/city-scrapers/pull/1184) |
| Chicago, IL | Chicago Park District, Legistar iCal parsing | [city-scrapers#1188](https://github.com/City-Bureau/city-scrapers/pull/1188) |
| Detroit, MI | Water and Sewerage: calendar plus Legistar | [det#102](https://github.com/City-Bureau/city-scrapers-det/pull/102) |
| Detroit, MI | City Planning Commission fix | [det#107](https://github.com/City-Bureau/city-scrapers-det/pull/107) |
| Fort Worth, TX | Public meetings fix | [fortx#37](https://github.com/City-Bureau/city-scrapers-fortx/pull/37) |
| Tulsa, OK | City Council spider, then committee meetings | [tulsa#7](https://github.com/City-Bureau/city-scrapers-tulsa/pull/7), [tulsa#18](https://github.com/City-Bureau/city-scrapers-tulsa/pull/18) |

</details>

### 📊 Meetings Viewer · `Next.js` `TypeScript` `MUI`
A QA app the team uses to check scraper output before it ships. I replaced the static tables with a resizable MUI DataGrid, added search highlighting and page-number pagination, and made links in descriptions clickable, so a reviewer can check large outputs quickly ([msrezaie/meetings-viewer](https://github.com/msrezaie/meetings-viewer)).

### 🎓 AI Course Builder · `Next.js` `MongoDB` `OpenAI API` · private repo
An app that turns a text prompt into a full course and publishes it to GitHub.
- Built GitHub publishing with Octokit: it creates the course repository, and later edits arrive as pull requests.
- Imports kept failing on courses with large images, because MongoDB caps a document at 16 MB. I moved images to Google Cloud Storage and kept only their links in the database.
- Mapped every folder layout in CTD's course repos to one shared structure, and cut GitHub API calls for one course import from about 270 to 45.
- Added access control so only a course's creator, contributors and admins can edit it.

### 💬 Talckatoo · `React` `Node.js` `WebSockets` `MongoDB`
A real-time chat app that translates messages between languages. I co-founded it and built chat and translation features ([Talckatoo/talckatoo_client](https://github.com/Talckatoo/talckatoo_client)).

## 💼 Experience

| Role | Where | When |
|---|---|---|
| Software Developer | Code the Dream | Dec 2024 to now |
| QA Support Specialist, ENPS | The Associated Press | Mar 2023 to Feb 2026 |
| Co-Founder and Full-Stack Developer | Talckatoo | Dec 2023 to Dec 2024 |

B.S. in Computer Systems and Network Engineering, Al-Baath University · Google Associate Cloud Engineer · Anthropic AI Fluency and Claude 101

---

<p align="center">
  Hiring, or working on something in civic tech, QA or AI tooling? <a href="https://www.linkedin.com/in/twafai/">Let's talk on LinkedIn.</a>
</p>
