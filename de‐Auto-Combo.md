> **🇩🇪 Deutsch** | [🇺🇸 English](Auto-Combo) | [Language Hub](Languages)

# OmniRoute Auto-Combo Engine (Deutsch)

🌐 **Languages:** 🇺🇸 [English](de‐Auto-Combo) · 🇸🇦 [ar](de‐Auto-Combo) · 🇧🇬 [bg](de‐Auto-Combo) · 🇧🇩 [bn](de‐Auto-Combo) · 🇨🇿 [cs](de‐Auto-Combo) · 🇩🇰 [da](de‐Auto-Combo) · 🇩🇪 [de](de‐Auto-Combo) · 🇪🇸 [es](de‐Auto-Combo) · 🇮🇷 [fa](de‐Auto-Combo) · 🇫🇮 [fi](de‐Auto-Combo) · 🇫🇷 [fr](de‐Auto-Combo) · 🇮🇳 [gu](de‐Auto-Combo) · 🇮🇱 [he](de‐Auto-Combo) · 🇮🇳 [hi](de‐Auto-Combo) · 🇭🇺 [hu](de‐Auto-Combo) · 🇮🇩 [id](de‐Auto-Combo) · 🇮🇹 [it](de‐Auto-Combo) · 🇯🇵 [ja](de‐Auto-Combo) · 🇰🇷 [ko](de‐Auto-Combo) · 🇮🇳 [mr](de‐Auto-Combo) · 🇲🇾 [ms](de‐Auto-Combo) · 🇳🇱 [nl](de‐Auto-Combo) · 🇳🇴 [no](de‐Auto-Combo) · 🇵🇭 [phi](de‐Auto-Combo) · 🇵🇱 [pl](de‐Auto-Combo) · 🇵🇹 [pt](de‐Auto-Combo) · 🇧🇷 [pt-BR](de‐Auto-Combo) · 🇷🇴 [ro](de‐Auto-Combo) · 🇷🇺 [ru](de‐Auto-Combo) · 🇸🇰 [sk](de‐Auto-Combo) · 🇸🇪 [sv](de‐Auto-Combo) · 🇰🇪 [sw](de‐Auto-Combo) · 🇮🇳 [ta](de‐Auto-Combo) · 🇮🇳 [te](de‐Auto-Combo) · 🇹🇭 [th](de‐Auto-Combo) · 🇹🇷 [tr](de‐Auto-Combo) · 🇺🇦 [uk-UA](de‐Auto-Combo) · 🇵🇰 [ur](de‐Auto-Combo) · 🇻🇳 [vi](de‐Auto-Combo) · 🇨🇳 [zh-CN](de‐Auto-Combo)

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
