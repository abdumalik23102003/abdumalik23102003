<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=1f7a5a&height=180&section=header&text=Abdumalik&fontSize=48&fontColor=ffffff&animation=fadeIn" alt="header" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1200&color=1F7A5A&center=true&vCenter=true&width=520&lines=Laravel+backend+developer;Telegram+bots+%26+Mini+Apps;Filament+admin+panels;AI+integrations+(Gemini);From+Uzbekistan+%F0%9F%87%BA%F0%9F%87%BF" alt="typing" />

</div>

## 👋 Hi, I'm Abdumalik

**Laravel backend developer.** I build Telegram bots, admin panels and business systems that real people use every day: shops, couriers, cashiers, teachers.

- 🛒 Built a full **order-to-cash delivery platform**: Telegram Mini App → cash desk → courier → money confirmation, all live in real time
- 🤖 Built a **Telegram bot that grades handwritten homework with AI**, and hands unclear work back to the teacher instead of guessing
- 🔎 Built a **classifieds marketplace** with Elasticsearch search, moderation and a documented REST API for mobile apps
- 🧪 I write tests: **900+ automated tests** in my main project, 200+ in the marketplace
- 🌍 Multilingual apps out of the box: Uzbek · Russian · English
- 💼 **Open to freelance work:** Telegram bots, Laravel backends, Filament admin panels, AI integrations

## 🛠 Tech

<p>
  <img src="https://skillicons.dev/icons?i=php,laravel,mysql,postgres,elasticsearch,docker,tailwind,js,html,css,git,github,githubactions" alt="skills" />
</p>

**Backend:** PHP 8 · Laravel · Events & Listeners · Queues & Jobs · Scheduler · Policies  
**APIs:** REST · Laravel Sanctum · OpenAPI / Swagger docs  
**Search:** Elasticsearch (full-text, nested attribute filters, category & region trees)  
**Auth:** Socialite (Google, GitHub, Facebook) · SMS phone verification  
**Admin panels:** Filament · Livewire  
**Real-time:** Laravel Reverb (WebSockets)  
**Telegram:** Bot API · Nutgram · Mini Apps · Local Bot API server  
**AI:** Google Gemini API (vision, structured JSON output)  
**Testing & tools:** PHPUnit / Pest · Pint · Docker Compose / Laravel Sail · GitHub Actions

## 🚀 Featured projects

### 🛒 [Magaziine](https://github.com/abdumalik23102003/magaziine): delivery & cash-desk platform

Customer orders in a Telegram Mini App → the order appears **live** at the cash desk → a courier picks it up, delivers and collects cash → the cashier confirms the money → the courier's ledger updates.
Five roles (admin, operator, partner, courier, customer), Filament panels, real-time updates with Reverb, uz/ru/en, **931 tests**, safe public demo mode.

`Laravel` `Filament` `Reverb` `Telegram Mini App` `MySQL`

### 🤖 [Library Bot](https://github.com/abdumalik23102003/library-bot): AI homework checker for Telegram

A teacher creates homework, students send photos of handwritten work, and Gemini checks it against the answer key, returning a score with explanations. Blurry or unclear work is **flagged for the teacher** instead of being auto-graded.

`Laravel` `Nutgram` `Gemini API` `PostgreSQL` `Docker`

### 🔎 [Classifieds Board](https://github.com/abdumalik23102003/classifieds-board): marketplace with Elasticsearch

An OLX-style marketplace: users post adverts with photos and **category-specific fields** (a car asks for mileage, a flat for rooms), moderators approve them, buyers search and message sellers. Everything the website does is also available through a **REST API with Swagger docs** for a mobile app.

- **Elasticsearch search**: full text, price range, nested attribute filters, category and region trees
- **Event-driven index sync**: model events → listeners → queued jobs, dispatched only **after the DB transaction commits**
- **Moderation workflow**: draft → moderation → active → closed, with reject reasons and scheduled auto-expiry
- **Policies** keep every advert, photo and conversation private to its owner, on the web and in the API
- Chat between buyer and seller, banners with click tracking, support tickets, OAuth login, SMS verification, **206 tests**

`Laravel` `Elasticsearch` `Sanctum` `Swagger` `Pest` `Docker`

### 🕌 [Prayer Times / Namoz vaqtlari](https://abdumalik23102003.github.io/prayer-times/)

Prayer times for 223 regions of Uzbekistan in four languages (Latin, Cyrillic, Русский, English). Fully static, runs on GitHub Pages and updates daily via GitHub Actions.

[**Open →**](https://abdumalik23102003.github.io/prayer-times/) · [Source](https://github.com/abdumalik23102003/prayer-times)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=1f7a5a&height=100&section=footer" alt="footer" />

</div>
