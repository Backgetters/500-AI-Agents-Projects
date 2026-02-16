# Master Plan: 5-Subagent System + Multi-Stream Revenue & Learning Platform

## Executive Summary

This plan organizes your requirements into **5 subagent workstreams** that collectively cover: stock/options trading intelligence, remote income generation, mobile app development, digital product creation, and real-time news/financial aggregation. Each subagent is a CrewAI-based autonomous agent that gathers, processes, and delivers actionable data to you.

---

## Architecture Overview

```mermaid
graph TD
    ORCH[Orchestrator Agent] --> SA1[Subagent 1: Stock Trading Intelligence]
    ORCH --> SA2[Subagent 2: Income and Freelance Finder]
    ORCH --> SA3[Subagent 3: App Development Pipeline]
    ORCH --> SA4[Subagent 4: Content and Digital Products]
    ORCH --> SA5[Subagent 5: News and Intelligence Aggregation]
    
    SA1 --> DB[(Unified Data Store)]
    SA2 --> DB
    SA3 --> DB
    SA4 --> DB
    SA5 --> DB
    
    DB --> DASH[Dashboard / Notification System]
    DASH --> YOU[You - Review and Decide]
```

---

## Subagent 1: Stock Trading Intelligence Agent

### Purpose
Gather fundamentals, real-time data down to 1-second timeframes, cross-reference popular indicators into a consolidated strategy, backtest it, and generate buy/sell signals with alerts.

### What You Need to Learn
- **Backtesting**: Running a trading strategy against historical data to see how it would have performed. Tools: `backtrader`, `zipline`, `vectorbt`
- **Key Indicators**: RSI, MACD, VWAP, Bollinger Bands, EMA crossovers, Volume Profile, OBV, Stochastic, ATR
- **ORB - Opening Range Breakout**: A strategy where you define the high/low of the first 5-15 minutes, then trade breakouts
- **Short Squeeze Detection**: High short interest + rising price + increasing volume = potential squeeze

### Data Sources
| Source | Data Type | Granularity |
|--------|-----------|-------------|
| Polygon.io | Real-time quotes, trades | Tick-level / 1s |
| Alpha Vantage | Fundamentals, technicals | 1min+ |
| Yahoo Finance / yfinance | Free historical data | 1min+ |
| Finviz | Screener, short interest | Daily |
| IBKR API | Live trading, options chain | Real-time |
| Unusual Whales / FlowAlgo | Options flow, dark pool | Real-time |

### Strategy Consolidation Approach

```mermaid
graph LR
    D[Raw Price Data - 1s bars] --> IND[Indicator Engine]
    IND --> RSI[RSI]
    IND --> MACD[MACD]
    IND --> VWAP[VWAP]
    IND --> BB[Bollinger Bands]
    IND --> EMA[EMA Cross]
    IND --> VOL[Volume Profile]
    IND --> ORB[ORB Levels]
    
    RSI --> SCORE[Composite Signal Scorer]
    MACD --> SCORE
    VWAP --> SCORE
    BB --> SCORE
    EMA --> SCORE
    VOL --> SCORE
    ORB --> SCORE
    
    SCORE --> |Score > Threshold| BUY[BUY Signal + Alert]
    SCORE --> |Score < Threshold| SELL[SELL Signal + Alert]
    SCORE --> |Neutral| HOLD[No Action]
```

### Focus Instruments
- **SPY** / **QQQ** / **IWM** options for intraday
- Individual stocks showing short squeeze setups
- Sharp movement detection via volume/price anomaly scoring

### Backtesting Pipeline
1. Collect historical 1-min data for SPY, QQQ, IWM
2. Apply all indicators to generate composite scores historically
3. Simulate trades based on score thresholds
4. Measure: Win rate, profit factor, max drawdown, Sharpe ratio
5. Optimize thresholds and indicator weights
6. Paper trade for 2 weeks before going live

### Deliverables
- [ ] Python backtesting engine using `vectorbt` or `backtrader`
- [ ] Real-time signal generator with composite scoring
- [ ] Push notification system for buy/sell alerts
- [ ] Dashboard showing current signals, P&L, and positions

---

## Subagent 2: Income & Freelance Finder Agent

### Purpose
Find remote work-from-home opportunities, prop firm programs, and freelance platforms — specifically night-shift or international timezone work to complement your day job.

### Prop Firms - What They Are
Prop firms give you their capital to trade. You pass an evaluation, then trade their money and keep a profit split (typically 70-90%). Key firms:

| Firm | Eval Cost | Profit Split | Notes |
|------|-----------|-------------|-------|
| FTMO | $155-$1080 | 80-90% | Most established |
| Topstep | $165-$375 | 90% | Futures focused |
| The5ers | $95-$875 | 80% | Forex/stocks |
| Apex Trader Funding | $147-$657 | 90% | Futures, popular |
| MyFundedFX | $50-$500 | 80% | Lower barrier |

### Freelance Platforms That Actually Work

| Platform | Type | Night Work Viable | Notes |
|----------|------|-------------------|-------|
| Toptal | Dev/Design/Finance | Yes | Vetted, high pay |
| Upwork | General freelance | Yes | Volume game |
| Fiverr | Gig-based | Yes | Good for AI services |
| Scale AI / Remotasks | AI training data | Yes - async | Task-based, flexible hours |
| Outlier AI | AI training/eval | Maybe | Requires technical writing; pays $15-40/hr; acceptance varies by demand |
| Appen | Data annotation | Yes - async | Flexible, lower pay |
| DataAnnotation.tech | AI feedback | Yes | Similar to Outlier |
| Contra | Freelance | Yes | No commission |

### About Outlier Specifically
Outlier hires people to train AI models through writing, coding, and evaluation tasks. You do NOT need to be deeply technical for all roles — they have writing-focused tracks. Apply at outlier.ai. Acceptance depends on current project demand. Worth applying; rejection is not permanent.

### Night Shift / International Timezone Strategy
- Target companies in **Australia, India, UK, Middle East** — their daytime is your nighttime (UTC)
- Search terms: "remote APAC hours", "remote EMEA hours", "async remote"
- Platforms: We Work Remotely, Remote.co, FlexJobs, Remotive, Working Nomads

### Leveraging Your Corp for AI Services
Your corp already provides AI services. Expanded offerings:
- AI-powered video editing and conversion (batch processing pipelines)
- Custom AI agent development for businesses (using CrewAI/LangGraph)
- AI consulting and implementation
- White-label AI tools for agencies
- AI training data services (subcontract from Scale/Appen)

### Deliverables
- [ ] Curated list of 20+ apply-now links for remote/night work
- [ ] Prop firm comparison and evaluation prep guide
- [ ] Corp service offering expansion document
- [ ] Automated job scraper agent that monitors listings

---

## Subagent 3: App Development Pipeline Agent

### Purpose
Learn Vibe Coding, RevenueCat, and the App Store publishing process. Build and ship a trading signals app.

### What is Vibe Coding
"Vibe coding" is a term coined by Andrej Karpathy — it means using AI tools (Cursor, Copilot, Claude, etc.) to write code by describing what you want in natural language. You guide the AI, review outputs, and iterate. You are essentially doing this right now.

### Tech Stack for Your App

```mermaid
graph TD
    UI[React Native or Flutter] --> API[Backend API - FastAPI/Node]
    API --> DATA[Market Data Service]
    API --> AUTH[Auth - Firebase/Supabase]
    API --> PAY[RevenueCat - Subscriptions]
    
    DATA --> SIGNALS[Signal Engine]
    SIGNALS --> PUSH[Push Notifications - Firebase FCM]
    PUSH --> USER[User Phone]
    
    PAY --> APPLE[Apple App Store]
    PAY --> GOOGLE[Google Play Store]
```

### RevenueCat
RevenueCat is a subscription management SDK. It handles:
- In-app purchases and subscriptions
- Receipt validation
- Analytics and churn tracking
- Works with both iOS and Android
- Free tier available for < $2.5k monthly revenue

### App Store Publishing Process
1. **Apple Developer Account**: $99/year, requires your corp info
2. **Build the app** using React Native or Flutter
3. **Integrate RevenueCat** for subscription billing
4. **TestFlight** for beta testing
5. **App Store Connect** submission — requires screenshots, description, privacy policy
6. **Review process**: 1-7 days typically
7. **Launch and iterate**

### App Feature Set
- Real-time composite trading signals (from Subagent 1)
- ORB overlay, VWAP, key levels visualization
- Push notifications on signal triggers
- Watchlist with short squeeze candidates
- Educational content (from Subagent 4)
- Subscription tiers via RevenueCat

### Deliverables
- [ ] React Native or Flutter project scaffold
- [ ] RevenueCat integration guide and implementation
- [ ] Apple Developer Account setup checklist
- [ ] Signal visualization UI with chart overlays
- [ ] Push notification system for alerts

---

## Subagent 4: Content & Digital Products Agent

### Purpose
Create courses, books, digital art, and API products. Leverage AI for 3D scanning, image generation, and translation use cases.

### Content Creation Pipeline

```mermaid
graph LR
    IDEAS[Content Ideas] --> COURSES[Online Courses]
    IDEAS --> BOOKS[E-books / Guides]
    IDEAS --> ART[Digital Art / NFTs]
    IDEAS --> APIS[Apify Actors / APIs]
    
    COURSES --> PLATFORMS[Udemy, Skillshare, Teachable, Gumroad]
    BOOKS --> PLATFORMS2[Amazon KDP, Gumroad, Leanpub]
    ART --> PLATFORMS3[Etsy, Redbubble, Creative Market]
    APIS --> PLATFORMS4[Apify Store, RapidAPI]
```

### Course Topics You Can Teach
1. "AI-Powered Day Trading: Building Your Own Signal System"
2. "Vibe Coding: Build Apps Without Being a Developer"
3. "CrewAI Multi-Agent Systems for Business Automation"
4. "From Zero to App Store: Ship Your First Mobile App"

### Apify - What It Is
Apify is a web scraping and automation platform. You can:
- Build "Actors" (cloud-based scrapers/automators)
- Sell them on the Apify Store
- Use them to gather data for your other subagents
- Relevant actors to build: stock screener scraper, job listing aggregator, news aggregator

### AI + 3D / Image Generation Use Cases
- **Construction estimation**: 3D scan a room, AI estimates materials/costs
- **Real-time translation**: Camera feed + OCR + translation overlay
- **Product visualization**: AI-generated product mockups
- **Digital art generation**: Midjourney/DALL-E + post-processing pipeline

### Deliverables
- [ ] Course outline for "AI-Powered Day Trading" on Teachable/Udemy
- [ ] E-book skeleton: "The Composite Signal Trading Guide"
- [ ] Apify actor for stock screening data
- [ ] Digital art generation pipeline using AI tools
- [ ] API product on RapidAPI for trading signals

---

## Subagent 5: News & Intelligence Aggregation Agent

### Purpose
Aggregate news across tech, finance, and general categories. Feed curated intelligence into all other subagents and your app.

### Data Sources

| Category | Sources |
|----------|---------|
| Financial News | Bloomberg API, Reuters, Benzinga, MarketWatch RSS |
| Tech News | Hacker News API, TechCrunch RSS, The Verge |
| Market Sentiment | Reddit API - r/wallstreetbets, r/options, StockTwits |
| SEC Filings | SEC EDGAR API |
| Earnings | Earnings Whispers, Yahoo Finance |

### Intelligence Pipeline

```mermaid
graph TD
    SOURCES[News Sources] --> INGEST[Ingestion Layer]
    INGEST --> NLP[NLP Processing - Sentiment, Entity Extraction]
    NLP --> CLASSIFY[Classify: Bullish / Bearish / Neutral]
    CLASSIFY --> CORRELATE[Correlate with Price Action]
    CORRELATE --> ALERT[Alert if Significant]
    ALERT --> APP[Push to App]
    ALERT --> DASH[Push to Dashboard]
```

### Deliverables
- [ ] Multi-source news aggregator with NLP sentiment scoring
- [ ] Real-time feed integrated into trading signal composite
- [ ] Curated daily briefing generator
- [ ] Alert system for breaking news affecting watched tickers

---

## Implementation Priority Order

| Phase | Focus | What Gets Built |
|-------|-------|----------------|
| Phase 1 | Foundation | CrewAI orchestrator, data store, basic signal engine |
| Phase 2 | Trading Core | Indicator engine, backtesting, paper trading |
| Phase 3 | Income Streams | Freelance applications, prop firm eval prep |
| Phase 4 | App MVP | React Native app with signals + RevenueCat |
| Phase 5 | Content | First course outline, e-book draft, Apify actors |
| Phase 6 | Intelligence | News aggregation, sentiment, full alert system |
| Phase 7 | Scale | Corp service expansion, API products, digital art |

---

## Things You Dont Know You Dont Know

Here are gaps you likely havent considered yet:

1. **PDT Rule**: Pattern Day Trader rule requires $25k minimum in a margin account for unlimited day trades. Prop firms bypass this.
2. **Options Greeks**: Delta, Gamma, Theta, Vega — you need to understand these for options trading. They determine how option prices move.
3. **IV Crush**: After earnings, implied volatility drops sharply. Buying options before earnings is risky even if you guess direction correctly.
4. **Slippage and Commissions**: Backtests look better than reality. Always account for slippage and fees.
5. **App Store Rejection Reasons**: Financial apps get extra scrutiny. You cannot provide "financial advice" — frame everything as "educational" and "informational."
6. **RevenueCat Apple Tax**: Apple takes 30% of in-app purchases (15% for small business program < $1M revenue).
7. **SEC Regulations**: If your app provides trading signals for a fee, you may need to register as an Investment Adviser or use proper disclaimers.
8. **Data Costs**: Real-time 1-second market data is expensive. Polygon.io starts at $29/mo for delayed, $199/mo+ for real-time.
9. **Apify Pricing**: Free tier is limited. Paid plans start at $49/mo for meaningful usage.
10. **Course Platform Fees**: Udemy takes up to 63% of revenue from organic sales. Teachable/Gumroad give you more control.

---

## Next Steps

Once you approve this plan, we will:
1. Set up the CrewAI orchestrator project structure
2. Build Subagent 1 (Trading Intelligence) first — its the foundation
3. Start applying to freelance platforms and prop firms in parallel
4. Scaffold the mobile app project
5. Begin content creation alongside development

**Ready to proceed? Let me know which phase to start with, or if you want to adjust priorities.**
