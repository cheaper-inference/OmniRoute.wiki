> **🇪🇸 Español** | [🇺🇸 English](Auto-Combo) | [Language Hub](Languages)

# OmniRoute Auto-Combo Engine (Español)

🌐 **Languages:** 🇺🇸 [English](es‐Auto-Combo) · 🇸🇦 [ar](es‐Auto-Combo) · 🇧🇬 [bg](es‐Auto-Combo) · 🇧🇩 [bn](es‐Auto-Combo) · 🇨🇿 [cs](es‐Auto-Combo) · 🇩🇰 [da](es‐Auto-Combo) · 🇩🇪 [de](es‐Auto-Combo) · 🇪🇸 [es](es‐Auto-Combo) · 🇮🇷 [fa](es‐Auto-Combo) · 🇫🇮 [fi](es‐Auto-Combo) · 🇫🇷 [fr](es‐Auto-Combo) · 🇮🇳 [gu](es‐Auto-Combo) · 🇮🇱 [he](es‐Auto-Combo) · 🇮🇳 [hi](es‐Auto-Combo) · 🇭🇺 [hu](es‐Auto-Combo) · 🇮🇩 [id](es‐Auto-Combo) · 🇮🇹 [it](es‐Auto-Combo) · 🇯🇵 [ja](es‐Auto-Combo) · 🇰🇷 [ko](es‐Auto-Combo) · 🇮🇳 [mr](es‐Auto-Combo) · 🇲🇾 [ms](es‐Auto-Combo) · 🇳🇱 [nl](es‐Auto-Combo) · 🇳🇴 [no](es‐Auto-Combo) · 🇵🇭 [phi](es‐Auto-Combo) · 🇵🇱 [pl](es‐Auto-Combo) · 🇵🇹 [pt](es‐Auto-Combo) · 🇧🇷 [pt-BR](es‐Auto-Combo) · 🇷🇴 [ro](es‐Auto-Combo) · 🇷🇺 [ru](es‐Auto-Combo) · 🇸🇰 [sk](es‐Auto-Combo) · 🇸🇪 [sv](es‐Auto-Combo) · 🇰🇪 [sw](es‐Auto-Combo) · 🇮🇳 [ta](es‐Auto-Combo) · 🇮🇳 [te](es‐Auto-Combo) · 🇹🇭 [th](es‐Auto-Combo) · 🇹🇷 [tr](es‐Auto-Combo) · 🇺🇦 [uk-UA](es‐Auto-Combo) · 🇵🇰 [ur](es‐Auto-Combo) · 🇻🇳 [vi](es‐Auto-Combo) · 🇨🇳 [zh-CN](es‐Auto-Combo)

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
