# PH E-Commerce Automated Competitor Price Intelligence API
## Research & X/A9 Autonomy Score

---

## EXECUTIVE SUMMARY

**Score: 2/A9** — Not Viable for A1 Autonomy Without Significant Infrastructure

Building an automated price intelligence API for Shopee.ph and Lazada.ph at full A1 autonomy (zero manual intervention, fully self-sustained) faces severe technical, legal, and commercial obstacles. No dedicated commercial or open-source service currently provides this capability.

---

## 1. MARKET & SERVICE LANDSCAPE

### Existing Price Intelligence Services (Evaluated for PH E-Commerce Coverage)

| Service | Coverage | PH E-Commerce | Verdict |
|---------|----------|---------------|---------|
| **Keepa** | Amazon.com | ❌ Amazon only | Does not cover Shopee/Lazada |
| **Sellery** | Amazon | ❌ Amazon only | Repricer for Amazon sellers |
| **CompetitorWatch API** | Multi-retailer (mock) | ⚠️ Mock/generic data | Not real PH data |
| **ScrapeAPI / Bright Data / Oxylabs** | Proxy + scraping infrastructure | ⚠️ Generic scraping tools, not PH-specific | No PH e-commerce specialization |
| **Jungle Scout / Helium 10** | Amazon | ❌ Amazon only | No PH coverage |
| **WebKoll** | Multi-platform | ❌ No PH coverage found | — |
| **Price2Spy** | Multi-platform | ❌ No PH e-commerce confirmed | — |

**Conclusion:** No commercial or OSS service specifically offers a Shopee.ph or Lazada.ph price intelligence API.

### Related OSS Projects Found

- `Daily-Ventures/competitorwatch-api` — General competitor monitoring (mock data, no PH e-commerce)
- `AnthonyTavian/price-monitor` — Amazon Brazil price monitor using Playwright
- `camofox-browser` — Stealth headless browser (anti-bot bypass)
- `kameleo-io/kameleo` — Anti-detect browser for automation
- `ghostprobe` — Stealth browser with WAF bypass (Cloudflare/Kasada/DataDome)

---

## 2. SHOPEE.PH & LAZADA.PH — ToS & ANTI-BOT RISK

### Shopee.ph

| Factor | Assessment | Risk Level |
|--------|------------|------------|
| ToS Prohibition | Explicitly prohibits automated access, scraping, data extraction | 🔴 HIGH |
| Anti-Bot Measures | CAPTCHA, rate limiting, fingerprinting, IP-based detection | 🔴 HIGH |
| Legal Risk | CFPA or civil liability for unauthorized data collection | 🔴 HIGH |
| Enforcement History | Known to ban IPs and pursue legal action against scrapers | 🟠 MED-HIGH |

### Lazada.ph

| Factor | Assessment | Risk Level |
|--------|------------|------------|
| ToS Prohibition | Prohibits scraping, crawling, automated access | 🔴 HIGH |
| Anti-Bot Measures | Similar to Shopee — CAPTCHA, behavioral analysis, rate limits | 🔴 HIGH |
| Legal Risk | Alibaba-owned; has legal resources to pursue violators | 🔴 HIGH |
| Enforcement History | Active anti-bot enforcement observed | 🟠 MED-HIGH |

---

## 3. TECHNICAL CHALLENGES

### Anti-Bot Evolution (2024–2026)
Modern e-commerce anti-bot systems now employ:
- **Browser fingerprinting** (Canvas, WebGL, Audio context)
- **Behavioral biometrics** (mouse movements, scroll patterns, typing cadence)
- **TLS fingerprinting** (JA3/JA4 signatures)
- **Proof-of-work challenges** (header manipulation detection)
- **ML-based detection** (Distil Networks, DataDome, Kasada)

Tools like `camofox-browser`, `ghostprobe`, and `kameleo` claim to bypass these, but:
1. Detection methods evolve faster than bypass tools
2. Shopee/Lazada may have proprietary detection not covered by generic bypass tools
3. Running costs for residential proxies + stealth browsers are significant

### Infrastructure Requirements for A1 Autonomy
To maintain fully autonomous operation:
- **Residential proxy pool** (avoid IP bans) — $100–$500+/month
- **Stealth browser fleet** (rotate fingerprints) — $200–$1000+/month compute
- **CAPTCHA-solving service** — pay-per-solve
- **Monitoring & failover** — DevOps overhead
- **Regular maintenance** — anti-bot changes require frequent adaptation

**Estimated Minimum Monthly Cost:** $500–$2,000/month for small-scale operation
**True A1 Autonomy Cost:** Likely $2,000–$10,000/month for enterprise-grade reliability

---

## 4. SCORING BREAKDOWN (X/A9 Framework)

### X = Overall Technical/Commercial Viability Score

| Criterion | Score (1–10) | Notes |
|-----------|--------------|-------|
| Technical Feasibility | 3/10 | Shopee/Lazada have strong anti-bot; scraping is technically very difficult |
| Commercial Availability | 2/10 | No PH e-commerce specific service found |
| Legal/ToS Safety | 1/10 | Explicit ToS prohibition; high legal risk |
| Maintenance Sustainability | 2/10 | Anti-bot changes require constant adaptation |
| Data Reliability | 2/10 | High chance of stale/incomplete data from blocked requests |

**X Score: 2/10**

### A9 = Autonomy & Sustainability (9 sub-factors)

| Sub-Factor | Score (1–9) | Notes |
|------------|------------|-------|
| 1. Manual Intervention Required | 2/9 | Frequent intervention needed for anti-bot updates |
| 2. Infrastructure Complexity | 2/9 | Stealth browser + proxy + CAPTCHA solving = high complexity |
| 3. Cost Efficiency | 2/9 | Very high ongoing costs |
| 4. Scalability | 3/9 | Proxies/browsers scale but cost grows linearly |
| 5. Reliability / Uptime | 2/9 | High ban rate = low reliability |
| 6. Data Freshness | 3/9 | Scrapes when accessible, but blocks cause gaps |
| 7. Legal Exposure | 1/9 | Clear ToS violation; potential CFPA liability |
| 8. Ethical / Reputational Risk | 2/9 | Violates platform ToS; potential user distrust |
| 9. Long-term Sustainability | 1/9 | Unsustainable — platforms will continue to harden defenses |

**A9 Score: 18/81 = 2.2/9 (average)**

---

## 5. FINAL SCORE

```
┌─────────────────────────────────────────────────────┐
│  AUTOMATED COMPETITOR PRICE INTELLIGENCE API         │
│  FOR PH E-COMMERCE (Shopee/Lazada)                   │
│                                                     │
│  X SCORE:  2 / 10  (Not Viable)                    │
│  A9 SCORE: 2 / 9    (Not Autonomous)                │
│                                                     │
│  FINAL: 2/A9                                         │
│                                                     │
│  RECOMMENDATION: DO NOT PROCEED WITHOUT             │
│  (1) Legal counsel review of ToS implications      │
│  (2) Serious infrastructure investment             │
│  (3) Explicit platform partnership or API access    │
└─────────────────────────────────────────────────────┘
```

---

## 6. ALTERNATIVE RECOMMENDATIONS

### Option A: Official API Partnership
- **Approach:** Negotiate official data partnership with Shopee/Lazada
- **Effort:** High — requires business development
- **Risk:** Zero (compliant)
- **Cost:** Potentially high but predictable

### Option B: Crowdsourced / User-Provided Data
- **Approach:** Incentivize users to share price data via browser extension or app
- **Effort:** Medium
- **Risk:** ToS still ambiguous but lower
- **Cost:** Lower infrastructure cost but acquisition cost

### Option C: Affiliate / Official Data Programs
- **Approach:** Use Shopee/Lazada affiliate APIs where available
- **Effort:** Low
- **Risk:** Minimal
- **Data:** Limited to affiliate-eligible products

### Option D: Focus on Amazon / Other Markets
- **Approach:** Apply price intelligence to Amazon (which has robust tools like Keepa)
- **Effort:** Low
- **Risk:** Low
- **Data:** Rich historical + real-time data available

---

## 7. RESEARCH SOURCES

- GitHub repository search: `price monitoring`, `competitorwatch`, `stealth browser`, `anti-bot`
- Individual repo analysis: `competitorwatch-api`, `price-monitor`, `camofox-browser`, `kameleo`, `ghostprobe`
- General knowledge of Keepa, Sellery, Jungle Scout, Helium 10, ScrapeAPI, Bright Data, Oxylabs

---

*Research conducted: May 3, 2026*
*Autonomy Level Assessed: A1 (fully automated, zero manual intervention)*
