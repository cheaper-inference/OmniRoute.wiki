> **🇵🇭 Filipino** | [🇺🇸 English](Auto-Combo) | [Language Hub](Languages)

# OmniRoute Auto-Combo Engine (Filipino)

🌐 **Languages:** 🇺🇸 [English](phi‐Auto-Combo) · 🇸🇦 [ar](phi‐Auto-Combo) · 🇧🇬 [bg](phi‐Auto-Combo) · 🇧🇩 [bn](phi‐Auto-Combo) · 🇨🇿 [cs](phi‐Auto-Combo) · 🇩🇰 [da](phi‐Auto-Combo) · 🇩🇪 [de](phi‐Auto-Combo) · 🇪🇸 [es](phi‐Auto-Combo) · 🇮🇷 [fa](phi‐Auto-Combo) · 🇫🇮 [fi](phi‐Auto-Combo) · 🇫🇷 [fr](phi‐Auto-Combo) · 🇮🇳 [gu](phi‐Auto-Combo) · 🇮🇱 [he](phi‐Auto-Combo) · 🇮🇳 [hi](phi‐Auto-Combo) · 🇭🇺 [hu](phi‐Auto-Combo) · 🇮🇩 [id](phi‐Auto-Combo) · 🇮🇹 [it](phi‐Auto-Combo) · 🇯🇵 [ja](phi‐Auto-Combo) · 🇰🇷 [ko](phi‐Auto-Combo) · 🇮🇳 [mr](phi‐Auto-Combo) · 🇲🇾 [ms](phi‐Auto-Combo) · 🇳🇱 [nl](phi‐Auto-Combo) · 🇳🇴 [no](phi‐Auto-Combo) · 🇵🇭 [phi](phi‐Auto-Combo) · 🇵🇱 [pl](phi‐Auto-Combo) · 🇵🇹 [pt](phi‐Auto-Combo) · 🇧🇷 [pt-BR](phi‐Auto-Combo) · 🇷🇴 [ro](phi‐Auto-Combo) · 🇷🇺 [ru](phi‐Auto-Combo) · 🇸🇰 [sk](phi‐Auto-Combo) · 🇸🇪 [sv](phi‐Auto-Combo) · 🇰🇪 [sw](phi‐Auto-Combo) · 🇮🇳 [ta](phi‐Auto-Combo) · 🇮🇳 [te](phi‐Auto-Combo) · 🇹🇭 [th](phi‐Auto-Combo) · 🇹🇷 [tr](phi‐Auto-Combo) · 🇺🇦 [uk-UA](phi‐Auto-Combo) · 🇵🇰 [ur](phi‐Auto-Combo) · 🇻🇳 [vi](phi‐Auto-Combo) · 🇨🇳 [zh-CN](phi‐Auto-Combo)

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
