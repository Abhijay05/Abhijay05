<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=30&duration=3000&pause=800&color=58A6FF&center=true&vCenter=true&width=700&lines=Hi+%F0%9F%91%8B+I'm+Abhijay+Badaya;Backend+%26+Systems+Engineer;Building+Voice+AI+%26+Trading+Systems;IIT+Roorkee+%E2%80%A2+Codeforces+Specialist" alt="Typing intro" />

<p>
  <a href="https://linkedin.com/in/abhijay-badaya"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:abhijaybadaya@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://codeforces.com/profile/Abhijayy30"><img src="https://img.shields.io/badge/Codeforces-Specialist%20%E2%80%A2%201427-03A89E?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" /></a>
</p>

</div>

---

### ⚡ About me

```cpp
struct Abhijay {
    std::string school   = "IIT Roorkee, B.Tech (2024–2028)";
    std::string builds   = "low-latency systems, real-time backends, voice AI";
    std::string fastest  = "C++20 matching engine: ~38M req/s, 84 ns P99";
    std::string currently= "making AI agents reliable enough to trust in production";
    std::string offline  = "design lead @ Watch Out!, mentor @ SMP, stage anchor @ Thomso";
};
```

---

### 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### ⚡ [Limit Order Book & Matching Engine](https://github.com/Abhijay05/cpp-orderbook)
**C++20** · in-memory exchange core

- Red-black trees for price levels, intrusive linked lists for FIFO queues, open-addressing hash map for O(1) cancels
- Price-time priority · GTC/IOC · market orders · self-trade prevention
- Cache-line-aligned memory pools

**~38M req/s** · **84 ns P99** · 2.5× faster than a standard-container baseline

</td>
<td width="50%" valign="top">

#### 🎙️ [VoiceOps](https://github.com/Abhijay05/voiceops) · [Live ↗](https://voiceops-tawny.vercel.app)
**Python · Asyncio · WebSockets** · fault-tolerant voice AI engine

- Real-time streaming STT → LLM → TTS pipeline with incremental speech synthesis
- Barge-in: the agent stops talking the moment you interrupt
- Tool executor with Pydantic validation, idempotent retries and exponential backoff

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📈 [PM-AMM Prediction Markets](https://github.com/Abhijay05/prediction_market) · [Demo ↗](https://youtu.be/GEFVC04NtV0)
**Node.js · Redis · BullMQ · Solidity** · built at MDG Space

- Async event-indexing pipeline on Redis Pub/Sub + BullMQ
- Live market state streamed over WebSockets
- Paradigm's PM-AMM implemented in Solidity, deployed on Sepolia
- Dockerized, monitored with Prometheus + Grafana

</td>
<td width="50%" valign="top">

#### 🧠 [Memory Management Simulator](https://github.com/Abhijay05/memory_management)
**C++** · OS internals

- First-fit, best-fit, worst-fit and buddy allocation
- Coalescing and fragmentation tracking
- Virtual memory with FIFO paging, plus an L1/L2 set-associative cache simulator

#### 🚚 [Logistics Manager](https://github.com/Abhijay05/Logistics-Manager)
**Python** · delivery dispatch planning

- Clustering + nearest-neighbour routing to assign deliveries to trucks under capacity and distance limits

</td>
</tr>
</table>

<details>
<summary><b>🔍 How VoiceOps works (click to expand)</b></summary>

```mermaid
flowchart LR
    U([🎤 User speech]) -->|WebSocket| VAD[Voice activity detection]
    VAD --> STT[Speech-to-text]
    STT --> LLM[LLM + tools]
    LLM --> TTS[Incremental TTS]
    TTS -->|audio stream| U
    VAD -. barge-in cancels .-> TTS
    LLM <--> TOOLS[Tool executor<br/>validation · retries · backoff]
```

</details>

<details>
<summary><b>🔍 How the PM-AMM backend works (click to expand)</b></summary>

```mermaid
flowchart LR
    CHAIN[(Ethereum Sepolia<br/>PM-AMM contracts)] -->|events| IDX[Indexer]
    IDX -->|Redis Pub/Sub| Q[BullMQ queues]
    Q --> W[Workers]
    W -->|WebSockets| C([Clients: live market state])
    W -. metrics .-> P[Prometheus → Grafana]
```

</details>

---

### 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,python,ts,js,solidity&theme=dark" alt="Languages" /><br/>
  <img src="https://skillicons.dev/icons?i=fastapi,nodejs,postgres,redis,docker,prometheus,grafana,git,linux&theme=dark" alt="Tools" />
</p>

---

### 🏆 Highlights

| | |
|---|---|
| 🧮 **Codeforces** | Specialist (max 1427) · best global ranks **482** (Div. 3) and **1,166** (Div. 2) |
| 🎓 **JEE** | Advanced rank **6519** · Main **99 percentile** |
| 🥈 **Hackathons** | **2nd Prize**, Syntax Error 2025 · **Round-2 Finalist**, ETHGlobal HackMoney 2026 (top 10%) |
| 🤝 **Community** | Joint Secretary (Design), Watch Out! · Student Mentor, SMP IIT Roorkee |

---

### 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Abhijay05&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Abhijay05&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Abhijay05/Abhijay05/output/github-contribution-grid-snake-dark.svg" alt="Contribution snake" />
</p>

<div align="center">

**Open to backend, systems and AI engineering internships**: [let's talk](mailto:abhijaybadaya@gmail.com)

</div>
