# Devpost submission: BheedBus

Copy each block into the matching field on the Devpost "Edit project" page.

---

## Project name

BheedBus

## Elevator pitch (max 200 characters)

How full is your bus? BheedBus turns 2.56 million real Delhi bus tickets into crowding forecasts, so riders can pick a trip with a seat, and operators can see where one extra bus helps most.

---

## About the project

*(Paste everything below into "About the project". Devpost supports Markdown.)*

## Inspiration

Delhi's buses carry millions of rides every weekday, and at peak hours many of them are packed. For most riders a crowded bus is uncomfortable. For a woman travelling alone, an elderly passenger, someone with a disability or a parent with a child, it can decide whether the trip is safe or possible at all.

Every journey planner tells you *how long* a trip takes. None of them tell you *whether you can get on, or sit down*. Bheed means "crowd" in Hindi. We asked: can the tickets people already buy tell us how crowded each bus will be, stretch by stretch, hour by hour?

## What it does

**For riders**
- **Plan a trip with crowding.** Enter where you're going and when. Each option shows its travel time, a strip coloured by crowding for every stretch of the ride, and your **chance of getting a seat** (for example "💺 94%"). A slider trades ⚡ *fastest* against 💺 *get a seat*.
- **"Leave 20 min later".** If waiting a little gives a much calmer bus, BheedBus says so.
- **Bunched buses (🚌🚌).** Buses on a route often arrive in pairs. When the second bus of a pair is usually emptier, BheedBus tells you to let the first one go.
- **Ask in your own words, or by voice.** Type or speak in English, Hindi or Hinglish ("Anand Vihar se CP shaam 6 baje, seat chahiye"). Answers can be read aloud.
- **On your phone, with no app to install.** A Telegram bot gives the same planner through menus, voice notes and **📍 Share my location** (start from the nearest stop). It sends map images of your route with arrows. You can rate how full your bus really was, which checks the model against reality.

**For operators and planners**
- **Delhi right now:** how much of the network is crowded this hour, and which buses are fullest.
- **Hotspots:** the most crowded stretches and hours, with how many extra buses per hour each needs (CSV export).
- **🔀 Fleet rebalancer:** drag a bus from a route with spare seats to a crowded one and watch crowding recalculate. **Auto-optimise** finds the 40 best moves: **−7.8% crowded passenger-minutes in the morning peak, about 3,800 crowded passenger-hours saved per weekday**, with no new buses.
- **🏙️ City time-lapse:** every stretch of the network coloured by crowding, hour by hour, plus festivals and bunching found in the data.

## How we built it

We used one month (October 2026) of **2,559,796 real e-tickets** from Delhi's buses (Delhi Transport Stack). Each ticket only says *route, boarding stop, destination stop and time*. Turning that into "how full is this bus here at 9 am" took several steps:

1. **Stop order without a timetable.** Every ticket says "stop A comes before stop B on this route". We search for the stop order that agrees with the most tickets (a Kemeny-style ranking). 99.9% of tickets agree with the result.
2. **Load on every stretch.** Each passenger is counted on every stretch between where they board and where they get off, shifted forward in time by the running time we measured from consecutive tickets on the same bus.
3. **From tickets to people.** Not everyone buys a digital ticket. We scale by two anchors, published ridership and the physical limit of a bus, so no estimate claims 150 people on a 100-person bus.
4. **Buses per hour** are estimated from the vehicles seen on each route (Chao1 estimator). That turns passengers per hour into **passengers per bus**, which gives the crowding level: seats, standing, crowded or packed.
5. **Machine learning for quiet routes.** Where a stretch has too few tickets, a **gradient-boosted Poisson model** (HistGradientBoosting) fills in from similar stretches, routes and hours. It is kept only because it beats the plain method on a held-out week.
6. **Seat chance** models the bus load as lognormal, with day-to-day variation measured from the 20 weekdays plus bus-to-bus spread from bunching.
7. **Journey planner:** a RAPTOR-style search with up to 2 changes. Crowded minutes count for more than seated ones (perceived-time factors from transport research: standing ×1.35, crowded ×1.75, packed ×2.2).
8. **Maps** from OpenStreetMap, matched to ticket stop names with a Viterbi pass along each route.

**Stack:** Python, pandas and NumPy for the data pipeline, scikit-learn, SQLite, FastAPI, Leaflet and plain JavaScript (no framework, loads fast on cheap phones), the Telegram Bot API, Whisper for voice notes, a local LLM (Qwen 2.5 via Ollama, free and offline) for the AI chat, and n8n workflows for alerts.

## How we know it works

- **Held-out week:** we fit on three weeks of October and predicted the fourth. Route-hour peak load correlates at **r = 0.97**, and **90%** of route-hours get exactly the same crowding level.
- **Known patterns, found without being told:** weekday peaks at 08:00–10:00 and 17:00–20:00, weekends 1.6× quieter, and the corridors Delhi riders know as packed (433 towards ITO, 717A/B Badarpur–Saket).
- **Festivals found blind:** with no holiday calendar, the tickets alone flag Gandhi Jayanti (−56%), Dussehra (−48%) and Navratri.
- **Riders check it:** Telegram and web users can rate how full their bus was, and the City tab scores the model against those reports.

## Challenges we ran into

- **No timetable and no stop order.** The tickets had no GTFS link, so we had to work out the order of stops on 2,259 route directions from the tickets themselves.
- **Same name, different place.** "Super Bazar" is a stop near Anand Vihar *and* at Connaught Place. We only allow transfers where two routes actually share a stretch, and we only offer stops whose map position is confirmed.
- **Digital tickets are not everyone.** App use differs by route, which made busy routes look physically impossible at first. A second anchor (bus capacity) fixed it.
- **WhatsApp got blocked.** We first built the bot on WhatsApp. Meta restricted the account until business verification, which a student team can't pass. We rebuilt it on Telegram, which turned out better: no verification, no public server needed, and location sharing for free.

## Accomplishments that we're proud of

- Crowding for **every stretch of every route, every hour**, from tickets alone, checked on a held-out week.
- A **seat chance** on every trip, which no planner we know of shows.
- A rebalancer that shows **the same fleet can carry the morning peak with 7.8% fewer crowded passenger-minutes**.
- It works in **Hindi and Hinglish, by voice**, so it isn't only for English-speaking smartphone users.

## What we learned

- Ticket data says much more than ticket counts: stop order, running times, fleet size, holidays and bunching are all hiding in it.
- Honest uncertainty matters. Every number carries a confidence level, and low-confidence stretches are shown faded instead of being hidden or overstated.
- Meeting riders where they already are (a chat app, their own language, their voice) matters as much as the model.

## What's next for BheedBus

- **Live bus positions (GTFS-Realtime)** to say "the next bus is 4 stops away and usually has seats".
- **Metro + bus** crowding with tap-in/tap-out data, for whole-journey comfort.
- **An accessibility mode** that only suggests trips where a seat is very likely, for elderly and disabled riders.
- Sharing the hotspot and rebalancer reports with **DTC and cluster bus operators**.

---

## Built with

python, pandas, numpy, scikit-learn, sqlite, fastapi, uvicorn, javascript, leaflet, openstreetmap, telegram-bot-api, whisper, ollama, qwen, n8n, gtfs

## "Try it out" links

- GitHub: https://github.com/Madhavraj03/bheedbus
- Live demo: (add the Hugging Face link once it's up)
- Telegram bot: https://t.me/bheedbus_delhi_bot

## Video demo link

Upload the demo video to **YouTube (Unlisted is fine)** and paste the link. Devpost only accepts YouTube, Vimeo or Youku links.

## Team members

Add every team member on Devpost (**Manage team → Invite**). Each one needs a Devpost account and must accept the invite before the deadline.
