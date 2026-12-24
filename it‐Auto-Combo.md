> **🇮🇹 Italiano** | [🇺🇸 English](Auto-Combo) | [Language Hub](Languages)

# OmniRoute Auto-Combo Engine (Italiano)

🌐 **Languages:** 🇺🇸 [English](it‐Auto-Combo) · 🇸🇦 [ar](it‐Auto-Combo) · 🇧🇬 [bg](it‐Auto-Combo) · 🇧🇩 [bn](it‐Auto-Combo) · 🇨🇿 [cs](it‐Auto-Combo) · 🇩🇰 [da](it‐Auto-Combo) · 🇩🇪 [de](it‐Auto-Combo) · 🇪🇸 [es](it‐Auto-Combo) · 🇮🇷 [fa](it‐Auto-Combo) · 🇫🇮 [fi](it‐Auto-Combo) · 🇫🇷 [fr](it‐Auto-Combo) · 🇮🇳 [gu](it‐Auto-Combo) · 🇮🇱 [he](it‐Auto-Combo) · 🇮🇳 [hi](it‐Auto-Combo) · 🇭🇺 [hu](it‐Auto-Combo) · 🇮🇩 [id](it‐Auto-Combo) · 🇮🇹 [it](it‐Auto-Combo) · 🇯🇵 [ja](it‐Auto-Combo) · 🇰🇷 [ko](it‐Auto-Combo) · 🇮🇳 [mr](it‐Auto-Combo) · 🇲🇾 [ms](it‐Auto-Combo) · 🇳🇱 [nl](it‐Auto-Combo) · 🇳🇴 [no](it‐Auto-Combo) · 🇵🇭 [phi](it‐Auto-Combo) · 🇵🇱 [pl](it‐Auto-Combo) · 🇵🇹 [pt](it‐Auto-Combo) · 🇧🇷 [pt-BR](it‐Auto-Combo) · 🇷🇴 [ro](it‐Auto-Combo) · 🇷🇺 [ru](it‐Auto-Combo) · 🇸🇰 [sk](it‐Auto-Combo) · 🇸🇪 [sv](it‐Auto-Combo) · 🇰🇪 [sw](it‐Auto-Combo) · 🇮🇳 [ta](it‐Auto-Combo) · 🇮🇳 [te](it‐Auto-Combo) · 🇹🇭 [th](it‐Auto-Combo) · 🇹🇷 [tr](it‐Auto-Combo) · 🇺🇦 [uk-UA](it‐Auto-Combo) · 🇵🇰 [ur](it‐Auto-Combo) · 🇻🇳 [vi](it‐Auto-Combo) · 🇨🇳 [zh-CN](it‐Auto-Combo)

---

> Self-managing model chains with adaptive scoring

## How It Works

The Auto-Combo Engine dynamically selects the best provider/model for each request using a **6-factor scoring function**:

| Factor     | Weight | Description                                     |
| :--------- | :----- | :---------------------------------------------- |
| Quota      | 0.20   | Remaining capacity [0..1]                       |
| Health     | 0.25   | Circuit breaker: CLOSED=1.0, HALF=0.5, OPEN=0.0 |
| CostInv    | 0.20   | Inverse cost (cheaper = higher score)           |
| LatencyInv | 0.15   | Inverse p95 latency (faster = higher)           |
| TaskFit    | 0.10   | Model × task type fitness score                 |
| Stability  | 0.10   | Low variance in latency/errors                  |

## Mode Packs

| Pack                    | Focus        | Key Weight       |
| :---------------------- | :----------- | :--------------- |
| 🚀 **Ship Fast**        | Speed        | latencyInv: 0.35 |
| 💰 **Cost Saver**       | Economy      | costInv: 0.40    |
| 🎯 **Quality First**    | Best model   | taskFit: 0.40    |
| 📡 **Offline Friendly** | Availability | quota: 0.40      |

## Self-Healing

- **Temporary exclusion**: Score < 0.2 → excluded for 5 min (progressive backoff, max 30 min)
- **Circuit breaker awareness**: OPEN → auto-excluded; HALF_OPEN → probe requests
- **Incident mode**: >50% OPEN → disable exploration, maximize stability
- **Cooldown recovery**: After exclusion, first request is a "probe" with reduced timeout

## Bandit Exploration

5% of requests (configurable) are routed to random providers for exploration. Disabled in incident mode.

## API

```bash
# Create auto-combo
curl -X POST http://localhost:20128/api/combos/auto \
  -H "Content-Type: application/json" \
  -d '{"id":"my-auto","name":"Auto Coder","candidatePool":["anthropic","google","openai"],"modePack":"ship-fast"}'

# List auto-combos
curl http://localhost:20128/api/combos/auto
```

## Task Fitness

30+ models scored across 6 task types (`coding`, `review`, `planning`, `analysis`, `debugging`, `documentation`). Supports wildcard patterns (e.g., `*-coder` → high coding score).

## Files

| File                                         | Purpose                               |
| :------------------------------------------- | :------------------------------------ |
| `open-sse/services/autoCombo/scoring.ts`     | Scoring function & pool normalization |
| `open-sse/services/autoCombo/taskFitness.ts` | Model × task fitness lookup           |
| `open-sse/services/autoCombo/engine.ts`      | Selection logic, bandit, budget cap   |
| `open-sse/services/autoCombo/selfHealing.ts` | Exclusion, probes, incident mode      |
| `open-sse/services/autoCombo/modePacks.ts`   | 4 weight profiles                     |
| `src/app/api/combos/auto/route.ts`           | REST API                              |
