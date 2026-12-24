> **🇵🇱 Polski** | [🇺🇸 English](Auto-Combo) | [Language Hub](Languages)

# OmniRoute Auto-Combo Engine (Polski)

🌐 **Languages:** 🇺🇸 [English](pl‐Auto-Combo) · 🇸🇦 [ar](pl‐Auto-Combo) · 🇧🇬 [bg](pl‐Auto-Combo) · 🇧🇩 [bn](pl‐Auto-Combo) · 🇨🇿 [cs](pl‐Auto-Combo) · 🇩🇰 [da](pl‐Auto-Combo) · 🇩🇪 [de](pl‐Auto-Combo) · 🇪🇸 [es](pl‐Auto-Combo) · 🇮🇷 [fa](pl‐Auto-Combo) · 🇫🇮 [fi](pl‐Auto-Combo) · 🇫🇷 [fr](pl‐Auto-Combo) · 🇮🇳 [gu](pl‐Auto-Combo) · 🇮🇱 [he](pl‐Auto-Combo) · 🇮🇳 [hi](pl‐Auto-Combo) · 🇭🇺 [hu](pl‐Auto-Combo) · 🇮🇩 [id](pl‐Auto-Combo) · 🇮🇹 [it](pl‐Auto-Combo) · 🇯🇵 [ja](pl‐Auto-Combo) · 🇰🇷 [ko](pl‐Auto-Combo) · 🇮🇳 [mr](pl‐Auto-Combo) · 🇲🇾 [ms](pl‐Auto-Combo) · 🇳🇱 [nl](pl‐Auto-Combo) · 🇳🇴 [no](pl‐Auto-Combo) · 🇵🇭 [phi](pl‐Auto-Combo) · 🇵🇱 [pl](pl‐Auto-Combo) · 🇵🇹 [pt](pl‐Auto-Combo) · 🇧🇷 [pt-BR](pl‐Auto-Combo) · 🇷🇴 [ro](pl‐Auto-Combo) · 🇷🇺 [ru](pl‐Auto-Combo) · 🇸🇰 [sk](pl‐Auto-Combo) · 🇸🇪 [sv](pl‐Auto-Combo) · 🇰🇪 [sw](pl‐Auto-Combo) · 🇮🇳 [ta](pl‐Auto-Combo) · 🇮🇳 [te](pl‐Auto-Combo) · 🇹🇭 [th](pl‐Auto-Combo) · 🇹🇷 [tr](pl‐Auto-Combo) · 🇺🇦 [uk-UA](pl‐Auto-Combo) · 🇵🇰 [ur](pl‐Auto-Combo) · 🇻🇳 [vi](pl‐Auto-Combo) · 🇨🇳 [zh-CN](pl‐Auto-Combo)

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
