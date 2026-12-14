<div align="center">

# 🛰️ Silicon Watch

### A live early-warning dashboard for the semiconductor supply chain

_When an earthquake, a factory fire or a new export rule hits the news, which of **your** chip suppliers are affected, and do you have a backup?_

[![Validate](https://github.com/iyafawi/semiconductor-supply-chain/actions/workflows/validate.yml/badge.svg)](https://github.com/iyafawi/semiconductor-supply-chain/actions/workflows/validate.yml)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-optional-412991?logo=openai&logoColor=white)

<img src="docs/images/overview.png" width="900" alt="Silicon Watch dashboard overview">

<sub>The overview page, connected to live news. The suppliers and links are sample data, while the news and earthquake are real.</sub>

</div>

---

## 🧩 The problem, in plain English

A single computer chip depends on **dozens of suppliers** around the world: one company makes the silicon
wafers, another the chemicals, another the packaging, and so on. If any one of them stops, production can stop.

Disruptions happen all the time, from earthquakes and factory fires to new trade restrictions. The news tells you
**what happened**, but not **what it means for you**. Someone still has to work out:

- 🤔 _Is one of our suppliers involved?_
- 🔩 _Which parts do they make for us?_
- 🔁 _Do we have another supplier for those parts?_

Doing that by hand, across many news sources, every day, is slow and easy to get wrong.

## 💡 What Silicon Watch does

It does that detective work **automatically**, every 10 minutes:

| Step | What happens                                                                                    |
| :--: | :---------------------------------------------------------------------------------------------- |
|  📰  | **Reads the news** from trusted sources                                                         |
|  🧹  | **Filters out the noise**, keeping only reports about real disruptions                          |
|  🔗  | **Links each report to a supplier**, so "Taiwan Semiconductor Manufacturing" is matched to TSMC |
|  📊  | **Scores the risk** by how serious, recent and reliable the report is                           |
|  🗺️  | **Shows the impact** on a map and a supplier network, with a link back to every source          |

You can also run **"what if?" simulations**: remove a supplier and instantly see which parts are left with few
backups, or none at all.

## 👀 A tour of the dashboard

### 🌍 Global risk map

Every dot is a supplier, and bigger dots matter more to the network. When an event happens nearby, the affected
region lights up.

<img src="docs/images/map.png" width="850" alt="Global supplier risk map">

### 🚨 Live events, with evidence

Each event explains **why** it was flagged, shows how confident the system is, and links to the original source and
to every supplier it might affect. Here, a real magnitude 5.0 earthquake off Japan is flagged as _possible_
exposure for four nearby suppliers. It is not treated as confirmed damage.

<img src="docs/images/alerts.png" width="850" alt="Live event card for an earthquake near Japan">

### 🕸️ Who supplies what?

Pick a part to see every supplier that makes it. Parts with only one or two suppliers are flagged in red, because
those are the weak links.

<img src="docs/images/network.png" width="850" alt="Supplier to component network explorer">

### 🧪 "What if this supplier went offline?"

Choose a scenario and run it. Here, losing **TSMC** leaves one critical part, the 3nm compute die, with **no
supplier at all**, while the other affected parts still have backups.

<img src="docs/images/simulation.png" width="850" alt="Disruption simulation results for TSMC">

## ⚙️ How it works

```mermaid
flowchart LR
    subgraph Sources["📰 News sources"]
        direction TB
        S1["Semiconductor Digest"]
        S2["USGS earthquakes"]
        S3["Federal Register (BIS)"]
        S4["OpenAI web search (optional)"]
    end

    W["🐍 Python worker<br/>clean, filter, match suppliers, score risk"]
    DB[("🗄️ SQL Server<br/>articles, suppliers, events, risk history")]
    API["⚡ FastAPI"]
    UI["📊 React dashboard<br/>map, exposure, simulations"]

    Sources --> W
    W --> DB
    DB --> API
    API --> UI
```

- 🔄 The **worker** runs in the background. It collects news on startup and then every 10 minutes, and keeps going
  after you close the browser.
- 🧾 Every article is stored **once**, even if it shows up again later.
- 📍 Reports are matched to suppliers **by name**, or **by distance** for earthquakes (within 300 km).
- 🗞️ Similar reports are **grouped**, so the same story repeated by ten outlets doesn't count ten times.
- 🤖 OpenAI results must cite a real, recent link, and are always treated as **low-confidence leads**.

<details>
<summary><b>📐 How is risk scored?</b> (click to expand)</summary>
<br>

Each event gets a score between 0 and 1:

```
event score = severity × source credibility × match confidence × recency
```

- **Recency** halves every 48 hours, and events expire after 7 days.
- **Regional matches**, such as "an earthquake happened near this supplier", count for less than direct mentions.
- A supplier's risk is its **single worst** active event, so the same story repeated doesn't pile up.

Separately, **structural criticality** measures how much the network depends on a supplier: suppliers that make
important parts with few alternatives score highest.

Scores **rank** what to look at first. They are not probabilities. Full details are in
[docs/PIPELINE.md](docs/PIPELINE.md).

</details>

## 🛠️ Built with

| Layer                      | Technology                                      |
| :------------------------- | :---------------------------------------------- |
| 📥 Collection and analysis | Python, OpenAI Responses API, httpx, feedparser |
| ⚡ API                     | FastAPI                                         |
| 🗄️ Database                | SQL Server, pyodbc                              |
| 📊 Dashboard               | React, Vite, JavaScript, CSS                    |
| 🗺️ Map                     | d3-geo, Natural Earth                           |
| ✅ Quality                 | GitHub Actions, unittest, Prettier, Black       |

## 🚀 Run it yourself

**You'll need:** Windows, Python 3.11+, Node.js 22+, SQL Server Express and ODBC Driver 18.

**1. Copy the example settings file:**

```powershell
Copy-Item .env.example .env
```

**2. Set your SQL Server connection in `.env`.** OpenAI news search is optional, and each search costs money.
To turn it on, also add:

```dotenv
OPENAI_NEWS_ENABLED=true
OPENAI_API_KEY=your_api_key_here
OPENAI_MODEL=gpt-5-mini
```

**3. Install and start:**

```powershell
.\setup-local.ps1
.\start-local.ps1
```

**4. Open [the dashboard](http://127.0.0.1:5173)** or [the API docs](http://127.0.0.1:8000/docs). Stop everything
with `.\stop-local.ps1`.

Having trouble? See [docs/SETUP.md](docs/SETUP.md).

## 📁 What's where

| Path                                        | What it does                             |
| :------------------------------------------ | :--------------------------------------- |
| `backend/feeds.py`                          | Fetches and cleans news feeds            |
| `backend/openai_news.py`                    | OpenAI web search and citation checks    |
| `backend/processing.py`                     | Filtering, supplier matching and scoring |
| `backend/worker.py`                         | Runs collection on a schedule            |
| `backend/repository.py`                     | Reads and writes SQL Server              |
| `backend/main.py`                           | API endpoints                            |
| `backend/schema.sql`, `backend/migrations/` | Database schema                          |
| `src/`                                      | React dashboard and simulator            |
| `scripts/generate-seed.mjs`                 | Builds the sample supplier network       |

## ⚖️ Honest limitations

- 🧪 **The supplier network is sample data.** It has 48 suppliers, 32 components and 303 links, but the relationships
  and locations are illustrative. Swap in real data before making buying decisions with it.
- 🔇 **No news doesn't mean no risk.** The sources don't cover everything, so a quiet dashboard doesn't prove a
  supplier is safe.
- 📊 **Scores rank risk, they don't predict it.** A high score means "look at this first", not "this will fail".
- 🔁 **Simulations only count backup suppliers.** They don't model inventory, production capacity or recovery time.
- 💻 **Built for one machine.** It only listens on localhost. Sharing it would need login and monitoring.

## 🙏 Credits

Inspired by [World Monitor](https://github.com/koala73/worldmonitor), which combines news and maps in a single
dashboard. More: [Testing](docs/VALIDATION.md) · [Attribution](docs/ATTRIBUTION.md)

---

<div align="center">
<sub>Built by <b>Ibrahim Yafawi</b></sub>
</div>
