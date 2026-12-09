# Frontend Features

Reference for the frontend pages, components, and features. Setup and deployment live in the [README](../README.md); this doc covers what's actually in the app.

## Pages

### Dashboard (`/`)

The main hub for logged-in users. Guests see the landing page instead (`components/landing-page.tsx`), with a feature showcase and Get Started / Sign In buttons.

Dashboard contents:

- Summary cards: total income, total expenses, savings rate, for the current month
- Monthly trend chart: income vs expense for the last 6 months
- Top spending categories: top 5 with progress bars
- Quick action cards linking to Transactions, Budgets, and Reports (Budgets shows the count of active budgets)
- Tabs: recent transactions (last 10) and budget overview with progress

Main components: `DashboardSummary`, `TransactionList`.

### Transactions (`/transactions`)

Full CRUD plus filtering.

- Add/edit via modal dialog (amount, type, category, date, description, recurring flag)
- Delete with a confirmation dialog
- Recurring transactions with an interval selector (daily, weekly, monthly, yearly)
- AI auto-categorize: the "Auto-categorize" button sends the description to Gemini and assigns the suggested category
- Filter by type, category, and date range; search by description
- CSV export of all transactions
- Amounts color-coded green (income) / red (expense)

Main components: `TransactionForm`, `TransactionList`.

### Budgets (`/budgets`)

- View all budgets for the current month
- Add/edit budgets per category: amount, month picker, alert threshold slider (50–100%)
- Progress bars with color-coded status (green safe, red danger)
- Alert banner at 80% (approaching) and 100%+ (exceeded); alerts are dismissible
- "Check Alerts" button for a manual check
- Overspent categories get a red border highlight

Main components: `BudgetPlanner`, `BudgetAlertBanner`.

### Reports (`/reports`)

- Bar chart: monthly income vs expense
- Pie chart: category breakdown
- Line chart: daily spending trend
- Time range tabs: last 1, 3, 6, 12 months
- Built with Recharts

### AI Insights (`/ai-insights`)

Natural-language queries against your own spending data, powered by Gemini.

- Auto-generated monthly summary on page load: income, expenses, savings rate, top categories, suggestions. Refresh button to regenerate.
- Query box with conversation-style history
- Suggested queries as quick buttons ("How much did I spend on food this month?", "Am I overspending on entertainment?", etc.)

Main component: `AiPanel`.

### Settings (`/settings`)

- Profile: display name, currency (USD, EUR, GBP, INR, AUD, CAD, JPY), theme (light/dark/system)
- Notifications: toggle push notifications, budget alerts, and individual notification types
- Security: change password (min 8 characters, confirmation field)
- Data: CSV export, delete account with double confirmation and full data cleanup

### Notifications (`/notifications`)

- Notification history with timestamps
- Filter by type: alerts, warnings, success, info
- Search, mark as read, delete individual or all
- Stats: total count, active alerts, unread count
- Time formatting via `date-fns`

### Help (`/help`)

Three tabs: feature showcase, FAQ (expandable Q&A), and tips & tricks, plus support links (email, GitHub, install guide).

### Login (`/login`) and Signup (`/signup`)

Email/password plus Google OAuth. Signup auto-creates the 8 default categories.

## Navigation

Desktop gets a horizontal nav bar (Dashboard, Transactions, Budgets, Reports, AI Insights) plus a user menu with email, notifications, settings, and logout.

Mobile gets a hamburger menu opening a slide-out drawer (`MobileNav`) with the same links, plus Help, Notifications, Settings, and logout. It closes on navigation.

A shared `Footer` appears on all pages.

## UI components

Built on Radix UI + Tailwind CSS. Available primitives in `components/ui/`: Alert, Avatar, Badge, Button, Card, Dialog, Dropdown Menu, Input, Label, Progress, Select, Sheet, Switch, Table, Tabs.

Forms use React Hook Form with Zod validation, both client-side and server-side.

## API endpoints used by the frontend

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/transactions` | GET, POST | List / add transactions |
| `/api/transactions/{id}` | PUT, DELETE | Update / delete |
| `/api/transactions/summary` | GET | Dashboard stats and top categories |
| `/api/budgets` | GET, POST | Manage budgets |
| `/api/categories` | GET | List categories |
| `/api/ai/categorize` | POST | Auto-categorize a transaction |
| `/api/ai/query` | POST | Natural-language financial queries |
| `/api/export` | GET | CSV export |
| `/api/auth/delete-account` | POST | Delete account and all data |

## File structure

```
app/
├── (auth)/
│   ├── login/page.tsx
│   ├── signup/page.tsx
│   └── layout.tsx
├── page.tsx                  # Dashboard
├── transactions/page.tsx
├── budgets/page.tsx
├── reports/page.tsx
├── ai-insights/page.tsx
├── settings/page.tsx
├── notifications/page.tsx
├── help/page.tsx
├── layout.tsx
└── api/
    ├── auth/                 # callback, signout, user, delete-account
    ├── transactions/route.ts
    ├── budgets/route.ts
    ├── categories/route.ts
    ├── ai/                   # categorize, query
    ├── push/                 # subscribe, send
    └── export/               # CSV + pdf

components/
├── dashboard-summary.tsx
├── transaction-form.tsx
├── transaction-list.tsx
├── budget-planner.tsx
├── budget-alert-banner.tsx
├── ai-panel.tsx
├── landing-page.tsx
├── mobile-nav.tsx
├── footer.tsx
├── install-prompt.tsx
├── service-worker-registration.tsx
└── ui/                       # Radix UI primitives
```

## Responsive behavior

- Mobile (< 640px): single-column layouts, drawer navigation, 44px minimum touch targets
- Tablet (640–1024px): two-column layouts
- Desktop (> 1024px): multi-column grids, horizontal nav

Breakpoints: sm 640px, md 768px, lg 1024px, xl 1280px.

## Theme

Light mode, dark mode, and system-follow. Accent colors: blue for primary actions, red for destructive, green for success, yellow/orange for warnings.

## Browser support

Chrome/Edge 90+, Firefox 88+, Safari 14+, iOS Safari 14+, Chrome Android.

## Ideas for later

- Profile picture upload
- Transaction templates and quick add
- Multi-currency conversion
- Spending forecasting
- Bulk transaction import
- Transaction tags
- Savings goal tracking

## Running it

```bash
npm run dev      # http://localhost:3000
npm run build
npm start
```

Environment variables are covered in the main README. The frontend needs `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and the Gemini key.