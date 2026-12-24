> **🇨🇳 中文** | [🇺🇸 English](Auto-Combo) | [Language Hub](Languages)

# OmniRoute Auto-Combo Engine (中文 (简体))

🌐 **Languages:** 🇺🇸 [English](zh-CN‐Auto-Combo) · 🇸🇦 [ar](zh-CN‐Auto-Combo) · 🇧🇬 [bg](zh-CN‐Auto-Combo) · 🇧🇩 [bn](zh-CN‐Auto-Combo) · 🇨🇿 [cs](zh-CN‐Auto-Combo) · 🇩🇰 [da](zh-CN‐Auto-Combo) · 🇩🇪 [de](zh-CN‐Auto-Combo) · 🇪🇸 [es](zh-CN‐Auto-Combo) · 🇮🇷 [fa](zh-CN‐Auto-Combo) · 🇫🇮 [fi](zh-CN‐Auto-Combo) · 🇫🇷 [fr](zh-CN‐Auto-Combo) · 🇮🇳 [gu](zh-CN‐Auto-Combo) · 🇮🇱 [he](zh-CN‐Auto-Combo) · 🇮🇳 [hi](zh-CN‐Auto-Combo) · 🇭🇺 [hu](zh-CN‐Auto-Combo) · 🇮🇩 [id](zh-CN‐Auto-Combo) · 🇮🇹 [it](zh-CN‐Auto-Combo) · 🇯🇵 [ja](zh-CN‐Auto-Combo) · 🇰🇷 [ko](zh-CN‐Auto-Combo) · 🇮🇳 [mr](zh-CN‐Auto-Combo) · 🇲🇾 [ms](zh-CN‐Auto-Combo) · 🇳🇱 [nl](zh-CN‐Auto-Combo) · 🇳🇴 [no](zh-CN‐Auto-Combo) · 🇵🇭 [phi](zh-CN‐Auto-Combo) · 🇵🇱 [pl](zh-CN‐Auto-Combo) · 🇵🇹 [pt](zh-CN‐Auto-Combo) · 🇧🇷 [pt-BR](zh-CN‐Auto-Combo) · 🇷🇴 [ro](zh-CN‐Auto-Combo) · 🇷🇺 [ru](zh-CN‐Auto-Combo) · 🇸🇰 [sk](zh-CN‐Auto-Combo) · 🇸🇪 [sv](zh-CN‐Auto-Combo) · 🇰🇪 [sw](zh-CN‐Auto-Combo) · 🇮🇳 [ta](zh-CN‐Auto-Combo) · 🇮🇳 [te](zh-CN‐Auto-Combo) · 🇹🇭 [th](zh-CN‐Auto-Combo) · 🇹🇷 [tr](zh-CN‐Auto-Combo) · 🇺🇦 [uk-UA](zh-CN‐Auto-Combo) · 🇵🇰 [ur](zh-CN‐Auto-Combo) · 🇻🇳 [vi](zh-CN‐Auto-Combo) · 🇨🇳 [zh-CN](zh-CN‐Auto-Combo)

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
