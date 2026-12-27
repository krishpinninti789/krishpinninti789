<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg"><img src="./assets/hero-light.svg" width="860" alt="Krishnavamsi Pinninti, Software Engineer. I build better software by knowing every layer of it."></picture>

<br>

<a href="https://www.linkedin.com/in/krishnavamsi-pinninti-35b0b426a"><img src="./assets/btn-linkedin.svg" height="42" alt="LinkedIn"></a>
<a href="mailto:krishpinninti789@gmail.com"><img src="./assets/btn-email.svg" height="42" alt="Email me"></a>
<a href="https://yt-gpt-red.vercel.app"><img src="./assets/btn-vidora.svg" height="42" alt="Try Vidora"></a>

</div>

<br>

Hi, I'm Krishnavamsi 👋 I work mostly in **React, Next.js, TypeScript and Node.js**, and I build and ship my own products from the interface down to the database.

I like knowing how a system works, where it can fail, and how to make it better.

## Currently building

<a href="https://github.com/krishpinninti789/DevTracker"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/devtracker-dark.svg"><img src="./assets/devtracker-light.svg" width="860" alt="DevTracker, a Jira-inspired project management app, in progress. Done: authentication, organizations, project CRUD and search. Building now: issue model, validation and issue numbering. Next: issue API and assignment, comments and sprints, web app."></picture></a>

**[DevTracker](https://github.com/krishpinninti789/DevTracker)** is a project management platform where teams create organizations, run projects and track work through issues. The backend comes first, built with **Node.js, Express 5, TypeScript, MongoDB and Zod**.

<details>
<summary><b>How DevTracker is built</b></summary>

<br>

- **Access follows membership.** Every project request checks that the signed-in user belongs to the organization. The user ID comes from the verified JWT, never from the request body.
- **Writes that belong together stay together.** A project and its issue counter are created in one MongoDB transaction, so they are saved together or not at all.
- **Numbering built for concurrency.** Issue numbers come from an atomic `$inc` per project, backed by a unique index, ready for keys like `DEV-42`.
- **Layered code.** Routes, controllers, services and models each have one job, with Zod validating requests and one central error handler.

</details>

## Projects

<div align="center">

<a href="https://yt-gpt-red.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/vidora-dark.svg"><img src="./assets/vidora-light.svg" width="272" alt="Vidora: watch a video and ask it questions. Gemini answers from the transcript. Live demo."></picture></a>
<a href="https://newsgist.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/newsgist-dark.svg"><img src="./assets/newsgist-light.svg" width="272" alt="NewsGist: long news stories cut to short summaries by topic, with 80% less reading time. Live demo."></picture></a>
<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/fees-dark.svg"><img src="./assets/fees-light.svg" width="272" alt="College Fees: online fee payments for a college with 500+ users, with 70% faster reconciliation. Private project."></picture>

</div>

<details>
<summary><b>How Vidora is built</b></summary>

<br>

- **Server first.** The first page of videos is fetched on the server, and later pages load as you scroll using `IntersectionObserver` and YouTube page tokens.
- **Video Q&A.** A server-side route sends the video's transcript and your question to Gemini, so API keys never reach the browser.
- **Accounts.** Google sign-in and watch history run on Firebase Auth and Firestore.
- **Delivery.** GitHub Actions checks the code, and repository rulesets protect the main branch.

[Read the full write-up](https://github.com/krishpinninti789/yt-gpt#readme)

</details>

## Previously at MediBuddy

I worked on production software that supports thousands of online consultations a day. One result I'm proud of is cutting Largest Contentful Paint from about 16 seconds to about 3.

<picture><source media="(prefers-color-scheme: dark)" srcset="./assets/lcp-dark.svg"><img src="./assets/lcp-light.svg" width="860" alt="Largest Contentful Paint cut from about 16 seconds to about 3 seconds"></picture>

I got there by optimizing the critical rendering path, splitting code, lazy loading non-critical bundles, and deferring scripts the first paint didn't need.

<details>
<summary><b>What else I worked on there</b></summary>

<br>

| Area | What I worked on |
| :-- | :-- |
| **Consultations** | Real-time chat with Pusher, video calls with Agora, consultation summaries and digital prescriptions |
| **Doctor availability** | Live online and offline status, updated in real time |
| **Claims and reimbursement** | A production portal serving multiple corporate entities, each with its own claim rules |
| **Search visibility** | Structured data, metadata, sitemaps and URL patterns for city and speciality pages |

</details>

## Tools I use

| Area | Tools |
| :-- | :-- |
| **Frontend** | <picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts%2Cjs%2Creact%2Cnextjs%2Credux%2Ctailwind%2Chtml%2Ccss&theme=dark"><img src="https://skillicons.dev/icons?i=ts%2Cjs%2Creact%2Cnextjs%2Credux%2Ctailwind%2Chtml%2Ccss&theme=light" height="40" alt="TypeScript, JavaScript, React, Next.js, Redux, Tailwind CSS, HTML, CSS"></picture> |
| **Backend and data** | <picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=nodejs%2Cexpress%2Cpython%2Cmongodb%2Cfirebase%2Cgcp&theme=dark"><img src="https://skillicons.dev/icons?i=nodejs%2Cexpress%2Cpython%2Cmongodb%2Cfirebase%2Cgcp&theme=light" height="40" alt="Node.js, Express, Python, MongoDB, Firebase, Google Cloud"></picture> |
| **Workflow** | <picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=git%2Cgithub%2Cjest%2Cjenkins%2Cvscode&theme=dark"><img src="https://skillicons.dev/icons?i=git%2Cgithub%2Cjest%2Cjenkins%2Cvscode&theme=light" height="40" alt="Git, GitHub, Jest, Jenkins, VS Code"></picture> |
| **Also** | TanStack Query, Expo, OpenAI, Gemini, Pusher, Agora, Razorpay, Clerk, Mongoose, Zod |

## Learning now

System design, backend architecture, advanced Next.js and AI engineering. I also practise data structures and algorithms in [js-dsa-daily](https://github.com/krishpinninti789/js-dsa-daily).

## Activity

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=krishpinninti789&amp;hide_border=true&amp;border_radius=18&amp;background=12162A&amp;ring=8C9BFF&amp;fire=8C9BFF&amp;currStreakLabel=8C9BFF&amp;currStreakNum=EEF0FB&amp;sideNums=EEF0FB&amp;sideLabels=A6ADCF&amp;dates=A6ADCF&amp;stroke=A6ADCF"><img src="https://streak-stats.demolab.com/?user=krishpinninti789&amp;hide_border=true&amp;border_radius=18&amp;background=F3F4FB&amp;ring=2F45D8&amp;fire=2F45D8&amp;currStreakLabel=2F45D8&amp;currStreakNum=14183A&amp;sideNums=14183A&amp;sideLabels=545A7A&amp;dates=545A7A&amp;stroke=545A7A" alt="Total contributions, current streak and longest streak"></picture>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/krishpinninti789/krishpinninti789/output/github-contribution-grid-snake-dark.svg"><img src="https://raw.githubusercontent.com/krishpinninti789/krishpinninti789/output/github-contribution-grid-snake.svg" width="860" alt="A snake eating its way through my contribution graph"></picture>

<br>

**Have a role or an idea to talk about?** [Email me](mailto:krishpinninti789@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/krishnavamsi-pinninti-35b0b426a).

</div>
