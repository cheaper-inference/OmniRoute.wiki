> **🇧🇷 Português (Brasil)** | [🇺🇸 English](Auto-Combo) | [Language Hub](Languages)

# OmniRoute Auto-Combo Engine (Português (Brasil))

🌐 **Languages:** 🇺🇸 [English](pt-BR‐Auto-Combo) · 🇸🇦 [ar](pt-BR‐Auto-Combo) · 🇧🇬 [bg](pt-BR‐Auto-Combo) · 🇧🇩 [bn](pt-BR‐Auto-Combo) · 🇨🇿 [cs](pt-BR‐Auto-Combo) · 🇩🇰 [da](pt-BR‐Auto-Combo) · 🇩🇪 [de](pt-BR‐Auto-Combo) · 🇪🇸 [es](pt-BR‐Auto-Combo) · 🇮🇷 [fa](pt-BR‐Auto-Combo) · 🇫🇮 [fi](pt-BR‐Auto-Combo) · 🇫🇷 [fr](pt-BR‐Auto-Combo) · 🇮🇳 [gu](pt-BR‐Auto-Combo) · 🇮🇱 [he](pt-BR‐Auto-Combo) · 🇮🇳 [hi](pt-BR‐Auto-Combo) · 🇭🇺 [hu](pt-BR‐Auto-Combo) · 🇮🇩 [id](pt-BR‐Auto-Combo) · 🇮🇹 [it](pt-BR‐Auto-Combo) · 🇯🇵 [ja](pt-BR‐Auto-Combo) · 🇰🇷 [ko](pt-BR‐Auto-Combo) · 🇮🇳 [mr](pt-BR‐Auto-Combo) · 🇲🇾 [ms](pt-BR‐Auto-Combo) · 🇳🇱 [nl](pt-BR‐Auto-Combo) · 🇳🇴 [no](pt-BR‐Auto-Combo) · 🇵🇭 [phi](pt-BR‐Auto-Combo) · 🇵🇱 [pl](pt-BR‐Auto-Combo) · 🇵🇹 [pt](pt-BR‐Auto-Combo) · 🇧🇷 [pt-BR](pt-BR‐Auto-Combo) · 🇷🇴 [ro](pt-BR‐Auto-Combo) · 🇷🇺 [ru](pt-BR‐Auto-Combo) · 🇸🇰 [sk](pt-BR‐Auto-Combo) · 🇸🇪 [sv](pt-BR‐Auto-Combo) · 🇰🇪 [sw](pt-BR‐Auto-Combo) · 🇮🇳 [ta](pt-BR‐Auto-Combo) · 🇮🇳 [te](pt-BR‐Auto-Combo) · 🇹🇭 [th](pt-BR‐Auto-Combo) · 🇹🇷 [tr](pt-BR‐Auto-Combo) · 🇺🇦 [uk-UA](pt-BR‐Auto-Combo) · 🇵🇰 [ur](pt-BR‐Auto-Combo) · 🇻🇳 [vi](pt-BR‐Auto-Combo) · 🇨🇳 [zh-CN](pt-BR‐Auto-Combo)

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
