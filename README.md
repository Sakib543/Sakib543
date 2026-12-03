<img src="./assets/banner.svg" alt="Saqib Ali — Full-Stack Developer" width="100%">

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&pause=1300&color=F2B544&center=true&vCenter=true&width=760&lines=I+own+systems+end+to+end.;Data+modeling.+APIs.+Auth.+Tests.;My+own+Linux+deployments+on+AWS.;Most+developers+hand+you+a+repo+and+stop." alt="">
</p>

<p align="center">
  <a href="mailto:alisakib543@gmail.com"><img src="https://img.shields.io/badge/EMAIL-0d1117?style=for-the-badge&logo=gmail&logoColor=f2b544&labelColor=0d1117" alt="Email"></a>
  <a href="https://linkedin.com/in/saqib-ali-developer"><img src="https://img.shields.io/badge/LINKEDIN-0d1117?style=for-the-badge&logo=linkedin&logoColor=f2b544&labelColor=0d1117" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/KARACHI%20·%20UTC%2B5-0d1117?style=for-the-badge&logo=googlemaps&logoColor=f2b544&labelColor=0d1117" alt="Location">
  <img src="https://img.shields.io/badge/OPEN%20TO%20REMOTE%20·%20AVAILABLE%20IMMEDIATELY-0d1117?style=for-the-badge&logo=protondrive&logoColor=f2b544&labelColor=0d1117" alt="Open to remote, available immediately">
</p>

<br>

<img src="./assets/numbers.svg" alt="3 years shipping · 500+ automated tests · 7 projects live in production · clients in Pakistan and the US" width="100%">

<br>

## `>` whoami

I build production web applications in **Next.js, React, TypeScript, Node.js and PostgreSQL** — and I deploy and maintain them myself on Linux servers. That second part is where most projects actually break.

Three years shipping to production, including two years of remote, asynchronous work with US-based clients. Two complete systems designed and built independently, covered by 500+ automated tests.

At **WB Communications** (Nov 2023 – Dec 2026) I built and maintained the WooCommerce and Moodle storefront for [OSHA Training School](https://store.oshatrainingschool.com), an OSHA-authorized US safety training provider, along with the company's own Next.js website and client applications for Pakistan and the US.

<details>
<summary><b>&nbsp;How I actually work</b></summary>

<br>

**I finish things.** A repo that runs on localhost isn't a project. Provisioning the box, configuring the reverse proxy, wiring up HTTPS, scripting the deploy, and being the one who gets called when it breaks — that's the job I sign up for.

**I don't trust the client.** Prices get re-validated server-side. State machines enforce what the UI merely suggests. Constraints live in the database, not in a validation function someone can bypass.

**I write tests as regression locks.** Not for a coverage badge. When something breaks, a test makes sure it never breaks silently again.

**I work async.** Two years across a 10-hour gap with US clients. Written updates, clear handoffs, no waiting on me to be awake.

</details>

<br>

## `>` selected work

<table>
<tr>
<td width="50%"><a href="https://art-man-drab.vercel.app/"><img src="./assets/card-artmen.svg" alt="Art Men's Salon — offline-first POS and accounting system" width="100%"></a></td>
<td width="50%"><a href="https://nawabpakwan.duckdns.org/"><img src="./assets/card-nawab.svg" alt="Nawab Pakwan — real-time restaurant ordering platform" width="100%"></a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/Sakib543/kismopharmacy"><img src="./assets/card-kismo.svg" alt="Kismo Pharmacy — offline-first point-of-sale" width="100%"></a></td>
<td width="50%"><a href="https://store.oshatrainingschool.com"><img src="./assets/card-osha.svg" alt="OSHA Training School — LMS e-commerce platform" width="100%"></a></td>
</tr>
</table>

<details>
<summary><b>&nbsp;The decisions behind these, in more detail</b></summary>

<br>

**Art Men's Salon — why offline-first?**  
The counter loses internet for 6 to 8 hours at a time, and a salon can't stop billing. A service worker, an IndexedDB copy of the catalog and the day, and a sync outbox let staff bill and close the day offline. When the connection comes back, the server re-prices every queued item instead of trusting the device.

**Art Men's Salon — why client-generated UUIDs?**  
On a bad connection the request often succeeds but the response is lost. The client retries, and the same bill gets saved twice. Each bill and day close carries a UUID created on the device, and a unique index rejects the duplicate, so a retry is always safe.

**Art Men's Salon — why append-only financial tables?**  
Money records shouldn't be edited in place. Triggers block updates and deletes, so corrections — reopening a day, fixing a bill, adjusting a closed month — are new rows that recalculate reports and partner shares automatically. The one maintainer override is audited and limited to a single database transaction.

**Nawab Pakwan — why a polling fallback?**  
Sockets drop. On restaurant wifi they drop constantly. A kitchen that silently stops receiving orders is worse than no system at all, so a 20-second poll runs underneath the socket as a floor. Web Push covers the case where the tablet is locked.

**Nawab Pakwan — why token versioning?**  
Stateless JWTs can't be revoked. Add a version number to the user record, embed it in the token, compare on every request — now bumping one integer kills every session on every device instantly. Costs one field, buys real security.

**Kismo — why integer paisa?**  
Floating-point arithmetic drifts. On a till that reconciles daily, drift becomes a variance nobody can explain and a pharmacist who stops trusting the software. Integers can't drift.

**Kismo — why commit before printing?**  
Printers jam, run out of paper, and lose USB connection. If the sale commits after printing, a jam loses the transaction and the money. Commit first, print second, reprint on demand.

**OSHA — why Edwiser Bridge?**  
WooCommerce handles money well. Moodle handles learning well. Neither handles the other. The bridge means every course purchase enrolls the learner automatically, instead of someone manually adding students to courses every day.

</details>

<br>

## `>` also shipped

<table>
<tr>
<td width="33%" valign="top">

**[WB Communications](https://wb-communications.co)**

The company's own website. Server-side rendered, with an animated product dashboard as the hero.

`Next.js 16` `SSR`

</td>
<td width="33%" valign="top">

**[Al Rehman Security Services](https://walisecurity.vercel.app)**

Nine-page server-rendered site for a government-licensed security company, built around six service verticals, with local SEO for Karachi.

`Next.js` `TypeScript` `Tailwind`

</td>
<td width="33%" valign="top">

**[AR Trakker](https://www.artrakker.com)**

Single-page lead-gen site for a GPS vehicle tracking company. Tabbed product sections, three pricing tiers, FAQ accordion.

`HTML` `JS` `SEO`

</td>
</tr>
<tr>
<td width="33%" valign="top">

**[Crazzy4Shoes](https://crazzy4shoes.com)**

Full WooCommerce storefront. Hosting, domain, store configuration and go-live all mine.

`WordPress` `WooCommerce`

</td>
<td width="33%" valign="top">

**BeatBuy**

Event ticket booking front end with Stripe payments and Seats.io seat selection. Coderatory internship, Jul – Sep 2024.

`React` `TypeScript` `Tailwind` `Stripe`

</td>
<td width="33%" valign="top">

**Web scraper**

Playwright scraping tool that cut manual data collection effort by about 90%. Coderatory internship, Jul – Sep 2024.

`Playwright` `React` `TypeScript`

</td>
</tr>
</table>

<br>

## `>` stack

| Area | Tools |
|---|---|
| **Languages** | `TypeScript` `JavaScript` `C#` `PHP` `HTML5` `CSS3` |
| **Frontend** | `Next.js` `React` `Tailwind CSS` `Zustand` `Bootstrap` `PWA` `Service Workers` `IndexedDB` |
| **Backend** | `Node.js` `Express` `REST APIs` `Socket.IO` `JWT` `Better Auth` `Zod` `Web Push` |
| **Databases** | `PostgreSQL` `MongoDB` `Mongoose` `MySQL` `SQLite` `Drizzle ORM` |
| **DevOps** | `AWS EC2` `Ubuntu` `SSH` `Caddy` `Nginx` `PM2` `GitHub Actions` `Vercel` `Neon` `Cloudflare R2` |
| **Desktop** | `.NET` `WPF` `Dapper` |
| **Testing** | `Jest` `Supertest` `xUnit` `Playwright` `Postman` |
| **E-commerce** | `WordPress` `WooCommerce` `Moodle` `Edwiser Bridge` `Shopify` `Stripe` |

<br>

## `>` the numbers

<img src="./metrics/calendar.svg" alt="Contribution calendar" width="100%">

<p align="center">
  <img src="./metrics/overview.svg" alt="GitHub overview" width="49%">
  <img src="./metrics/languages.svg" alt="Most used languages" width="49%">
</p>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Sakib543&bg_color=00000000&color=e6edf3&line=f2b544&point=f2b544&area_color=f2b544&area=true&hide_border=true&custom_title=Contribution%20activity" width="100%" alt="Activity graph">

<img src="https://raw.githubusercontent.com/Sakib543/Sakib543/output/snake.svg" alt="Contribution snake" width="100%">

<br>

## `>` why I write tests

Because I've been on call for my own production systems.

I'd rather catch a defect in CI than at 11pm with a kitchen full of orders and a phone that won't stop ringing. The 194 backend tests in Nawab Pakwan each lock a specific defect, so it can't come back silently. Kismo Pharmacy adds about 335 xUnit tests across a layered architecture that keeps domain logic away from database and hardware code. That's where the 500+ comes from.

<br>

---

<p align="center">
  <img src="https://img.shields.io/badge/AVAILABLE%20FOR%20EU%20HOURS%20%26%20US--EAST%20AFTERNOONS-0d1117?style=for-the-badge&labelColor=0d1117&color=f2b544" alt="Availability">
</p>

<p align="center">
  <sub><b>alisakib543@gmail.com</b>&nbsp;&nbsp;·&nbsp;&nbsp;Karachi, Pakistan&nbsp;&nbsp;·&nbsp;&nbsp;UTC+5</sub>
</p>
