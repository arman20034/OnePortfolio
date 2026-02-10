# One Portfolio - Technical Documentation

## Built With Replit

One Portfolio was built entirely on **Replit** - from initial development through deployment and iteration. The Replit platform provided the integrated development environment, PostgreSQL database hosting, continuous deployment pipeline, and collaborative AI-assisted development workflow. All backend infrastructure runs on Replit's cloud, and the app is deployed and published through Replit's built-in deployment system.

---

## 1. High-Level Architecture Overview

### System Architecture

One Portfolio follows a **client-server architecture** with three clearly separated layers:

```
+-------------------------------------------------------+
|                  Mobile Client (Expo)                  |
|  React Native + TypeScript + TanStack Query            |
|  Runs on iOS (TestFlight) / Android / Web              |
+-------------------------------------------------------+
                        |  REST API (HTTPS)
                        v
+-------------------------------------------------------+
|                Express.js Backend                      |
|  TypeScript + Session Auth + Drizzle ORM               |
|  Market Data Aggregation + AI Integration              |
|  Hosted on Replit                                      |
+-------------------------------------------------------+
                        |
                        v
+-------------------------------------------------------+
|              PostgreSQL Database (Neon)                 |
|  Managed by Replit's built-in database service         |
|  Schema managed via Drizzle ORM                        |
+-------------------------------------------------------+
```

### Frontend (Mobile Client)

- **Framework**: React Native via Expo SDK
- **Language**: TypeScript
- **State Management**: TanStack Query (React Query) for server state with automatic caching, background refetching, and cache invalidation
- **Navigation**: React Navigation 7+ with a bottom tab navigator (Dashboard, Portfolio, Analytics, Insights, Settings) nested inside a root stack navigator for modal screens
- **UI Design**: Editorial/financial aesthetic - clean typography using the Inter font family, neutral dark theme, tabular number formatting for financial data, blue accent colors (#0066FF light / #4D9FFF dark)
- **Charts**: `react-native-svg` and `react-native-chart-kit` for portfolio visualizations, allocation donut charts, and historical price charts
- **Distribution**: TestFlight (iOS) via static Expo bundles served through deep linking

**Key Screens** (25 screens total):
| Screen | Purpose |
|---|---|
| DashboardScreen | Net worth overview, allocation snapshot, risk tile, biggest movers, upcoming payments, reminders |
| PortfolioScreen | Full asset list with search, category filters, pull-to-refresh price updates |
| AssetDetailScreen | 4-tab detail view (Summary, Transactions, Chart, Income) with position details, P&L, and risk weight |
| AnalyticsScreen | Premium analytics: risk scoring, diversification metrics, Sharpe ratio, Monte Carlo projections, AI insights feed |
| InsightsScreen | Instagram-style data stories (Your Week, Market Mood, Daily News) + AI Daily Question |
| AddPositionScreen | Transaction-based asset entry with live price lookup, exchange info, and fee tracking |
| AddLoanScreen | Guided loan/mortgage creation with amortization schedule computation |
| PaywallScreen | Subscription purchase flow integrated with RevenueCat |

### Backend (Express.js API)

- **Framework**: Express.js with TypeScript
- **Authentication**: Session-based auth using `express-session` with PostgreSQL session store (`connect-pg-simple`)
- **ORM**: Drizzle ORM for type-safe database queries and schema management
- **Email**: Brevo (formerly Sendinblue) for transactional OTP verification emails
- **AI**: OpenAI (gpt-4o-mini) via Replit's AI Integrations for daily question generation, CSV parsing, and portfolio summaries

**API Surface** (~60+ endpoints):
- Auth: Registration, login, OTP verification, password reset, guest demo mode
- Assets: Full CRUD, live price refresh, search/quote from market data providers
- Transactions: Buy/sell/dividend recording with automatic asset recalculation (FIFO cost basis)
- Loans: Amortization schedule computation, payment tracking, payment history
- Bonds: Coupon schedule generation
- Reminders: Payment, valuation, and review reminders with Expo Push Notification delivery
- Analytics: Portfolio summary, data quality scoring, AI-powered insights
- User: Settings, dashboard customization, currency preferences

### Database Schema

PostgreSQL with 11 tables managed by Drizzle ORM:

| Table | Purpose |
|---|---|
| `users` | User accounts with auth, preferences, premium status, demo mode flag |
| `assets` | Portfolio holdings - 10 asset types, quantity, value, JSONB metadata for category-specific fields |
| `transactions` | Buy/sell/dividend/transfer records linked to assets |
| `price_snapshots` | Historical price data for chart rendering |
| `reminders` | Scheduled reminders with push notification support |
| `loan_payments` | Individual loan payment records |
| `loan_schedules` | Computed amortization schedules |
| `bond_schedules` | Bond coupon payment schedules |
| `notifications` | In-app notification history |
| `push_tokens` | Expo push notification device tokens |
| `session` | Express session storage |

### External Market Data APIs

The backend aggregates real-time financial data from 7 external APIs:

| Provider | Data |
|---|---|
| Alpha Vantage | Stocks, ETFs, mutual funds, historical prices, financial news |
| CoinGecko | Cryptocurrency prices, 50+ coin mappings, historical data |
| Metals.dev | Live precious metal spot prices (gold, silver, platinum, palladium) |
| Gold API | Fallback precious metals pricing |
| Currency Freaks | Real-time exchange rates for 10 major currencies |
| FRED API | Live US Treasury rates for risk-free rate calculations |
| Twelve Data | Benchmark index data for portfolio comparison |

All market data is cached server-side with configurable TTLs to minimize API calls and improve response times.

### Shared Code

A `shared/` directory contains code used by both client and server:
- **schema.ts**: Drizzle ORM table definitions and Zod validation schemas
- **loanSchedule.ts**: Amortization computation engine supporting 5 payment frequencies (weekly, biweekly, monthly, quarterly, yearly) with accurate per-period interest calculations

### Demo Mode Architecture

The app features a friction-free demo experience:
- **Guest Demo Mode**: Users can explore the app without creating an account. A temporary demo user is created server-side with 16 pre-seeded assets across all categories (stocks, crypto, bonds, real estate, loans, cash, commodities, private investments).
- **Demo Asset Limit**: Demo users can add up to 5 additional assets beyond the 16 seeded ones before being prompted to create a full account.
- **Demo Pro Preview**: Demo users see the same paywall gate on the Analytics tab as free registered users, ensuring a consistent experience of the premium upsell.

---

## 2. RevenueCat Integration and Monetization Setup

### Overview

One Portfolio uses **RevenueCat** (`react-native-purchases` SDK) as the single source of truth for subscription management. RevenueCat handles all communication with Apple's App Store (StoreKit 2), manages entitlements, and provides receipt validation - eliminating the need for custom server-side receipt verification.

### Product Configuration

| Item | Value |
|---|---|
| **RevenueCat SDK** | `react-native-purchases` (native iOS/Android) |
| **Entitlement** | `Pro` |
| **Monthly Product ID** | `com.oneportfolio.pro.monthly` |
| **Yearly Product ID** | `com.oneportfolio.pro.yearly` |
| **App Store Connect** | Products configured in App Store Connect, linked to RevenueCat via shared secret |
| **Bundle Identifier** | `app.new.oneportfolio` |

### Architecture

```
+-------------------+       +-----------------+       +-------------------+
|   PaywallScreen   | ----> |  RevenueCat SDK | ----> | App Store Connect |
|   (Purchase UI)   |       | (StoreKit 2)    |       | (Apple Billing)   |
+-------------------+       +-----------------+       +-------------------+
         |                          |
         v                          v
+-------------------+       +-----------------+
| RevenueCatContext  |       | RevenueCat      |
| (React Context)   | <---- | Dashboard       |
| Single source of  |       | (Web Console)   |
| truth for isPro   |       +-----------------+
+-------------------+
         |
         v
+-------------------+
| Express Backend   |
| Sync isPremium    |
| flag to database  |
+-------------------+
```

### Implementation Details

#### RevenueCatContext (`client/context/RevenueCatContext.tsx`)

The entire RevenueCat integration is centralized in a single React Context provider that wraps the app. This provider:

1. **Initializes the SDK** on app launch with the Apple API key (sourced from `EXPO_PUBLIC_REVENUECAT_API_KEY` environment variable, baked into the bundle at build time)
2. **Fetches customer info** to determine current entitlement status
3. **Loads available packages** (monthly and yearly subscription options) from RevenueCat's configured offerings
4. **Listens for entitlement changes** via `addCustomerInfoUpdateListener` to react in real-time when a subscription is purchased, renewed, or cancelled
5. **Syncs premium status** to the backend database via `PUT /api/user/settings` whenever entitlement state changes, ensuring the server's `isPremium` flag stays in sync

Key design decisions:
- **Entitlement-first**: The `isPro` boolean exposed by the context is derived directly from RevenueCat's `customerInfo.entitlements.active["Pro"]`, not from the database. This ensures the app immediately reflects subscription state changes without waiting for a server round-trip.
- **Graceful degradation**: On web and in Expo Go (development), RevenueCat is not available. The SDK module is loaded via `require()` inside a try-catch, and `isRevenueCatAvailable` is exposed so the UI can adapt accordingly.
- **User identification**: RevenueCat is configured with the app's internal user ID (`user.id`), linking RevenueCat's customer record to the backend user for cross-device subscription restoration.

#### Paywall Flow (`client/screens/PaywallScreen.tsx`)

The paywall is presented as a full-screen modal with:
- Radio-button plan selector (Monthly / Yearly with savings badge)
- Feature list showing what's included in Pro
- Region-aware pricing (detects UK users for GBP display)
- "Restore Purchases" link for users who already subscribed

**Purchase Flow:**
1. User selects a plan and taps "Continue with [Plan]"
2. `purchasePackage()` calls `Purchases.purchasePackage()` which triggers the native StoreKit purchase sheet
3. On success, RevenueCat returns updated `customerInfo` with the active `Pro` entitlement
4. The context sets `isPro = true` and syncs to the backend
5. The paywall auto-dismisses and the user sees full Analytics content

**Edge Case Handling:**
- If the purchase throws an error but the user actually has an active subscription (e.g., re-subscribing on the same Apple ID), the error handler re-checks `Purchases.getCustomerInfo()` and unlocks Pro if the entitlement is active
- User cancellation is detected via `error.userCancelled` and silently handled (no error alert)

#### Premium Gating (`client/screens/AnalyticsScreen.tsx`)

The Analytics tab is the primary premium-gated feature. The screen checks both:
- `isPro` from RevenueCat (entitlement-based, real-time)
- `user.isPremium` from the backend (database flag, synced)

If either is true, full analytics content is shown. If neither, a paywall gate is displayed with:
- Preview cards (locked with overlay) showing risk score, diversification, Sharpe ratio, Monte Carlo, and insights feed
- A "Start Pro" CTA that navigates to the full PaywallScreen

#### Premium Features Behind the Gate

| Feature | Description |
|---|---|
| Risk Scoring | Portfolio-wide risk assessment (0-100) based on asset type weights |
| Diversification Metrics | HHI concentration analysis, sector/geo/type breakdown |
| Sharpe Ratio | Risk-adjusted return calculation using FRED treasury rates |
| Monte Carlo Projections | 1000-simulation probabilistic outcome modeling |
| AI Insights Feed | GPT-powered advisor-style recommendations |
| Pro Daily Report | AI-generated daily portfolio briefing |
| Portfolio Doctor | Data quality analysis with improvement suggestions |

### Monetization Architecture Summary

```
Free Tier                          Pro Tier ($4.99/mo or $39.99/yr)
---------------------------------  -----------------------------------
Dashboard (net worth, movers)      Everything in Free, plus:
Portfolio (all asset types)        Advanced Analytics
Transaction tracking               Risk Scoring & Sharpe Ratio
Loan payment tracking              Monte Carlo Projections
Basic insights & stories           AI Insights Feed
CSV import                         Pro Daily Report
Multi-currency support             Portfolio Doctor
Push notification reminders        Priority support
Demo mode (explore before signup)
```

### Testing & Deployment

- **TestFlight**: The app is distributed to testers via TestFlight. RevenueCat's sandbox environment is used for subscription testing during development.
- **Deployment**: The entire application (frontend bundles + backend API + database) is deployed through Replit's built-in deployment system. The Expo app is pre-bundled as static JavaScript assets served via deep linking to Expo Go / standalone builds.
- **Environment Variables**: The RevenueCat API key is stored as `EXPO_PUBLIC_REVENUECAT_API_KEY` in Replit's secrets manager, injected at bundle build time.

---

## 3. Technology Stack Summary

| Layer | Technology |
|---|---|
| **Development Platform** | Replit |
| **Mobile Framework** | React Native (Expo SDK) |
| **Language** | TypeScript (client + server + shared) |
| **Backend** | Express.js |
| **Database** | PostgreSQL (Neon, Replit-managed) |
| **ORM** | Drizzle ORM |
| **State Management** | TanStack Query (React Query) |
| **Navigation** | React Navigation 7+ |
| **Charts** | react-native-svg, react-native-chart-kit |
| **Auth** | express-session + OTP email verification (Brevo) |
| **Payments** | RevenueCat (react-native-purchases) |
| **AI** | OpenAI gpt-4o-mini via Replit AI Integrations |
| **Push Notifications** | Expo Push Notifications |
| **Deployment** | Replit Deployments |
| **iOS Distribution** | TestFlight |

---

*Total codebase: ~29,000 lines of TypeScript across 25 screens, 30+ reusable components, a 60+ endpoint REST API, and a shared computation library.*
