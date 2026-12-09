# Core Features: Implementation Notes

How the core features are actually wired up, and which files own each piece.

## Authentication

**Files:** `lib/supabase/server.ts`, `lib/supabase/client.ts`, `app/api/auth/callback/route.ts`, `app/api/auth/signout/route.ts`, `app/api/auth/user/route.ts`

- Email/password signup collects email, password, and full name; a user profile is created and default categories auto-created in the same flow.
- Google OAuth goes through Supabase, with the callback handled at `/api/auth/callback`.
- Session tokens live in HTTP-only cookies (Supabase server-side sessions), so state survives page reloads. Protected routes redirect to login when there's no session.

## Transaction CRUD with optimistic UI

**Files:** `hooks/use-transactions.ts`, `app/api/transactions/route.ts`, `components/transaction-form.tsx`, `components/transaction-list.tsx`

All mutations update the local list immediately and roll back if the server call fails:

```typescript
// Optimistic update pattern
setTransactions(prev => [optimistic, ...prev]);
const { data, error } = await supabase.insert(...);
if (error) setTransactions(prev => prev.filter(...));
```

- Add: form with validation; AI auto-categorization suggests the category; optional recurring flag with interval.
- Edit: all fields editable; refetches latest data on error.
- Delete: confirmation dialog first; refetches if the delete fails.
- Read: filter by type, category, and date range, plus search; CSV or PDF export; color-coded income/expense icons.

## Categories

**Files:** `app/api/categories/route.ts`, `hooks/use-categories.ts`, `app/signup/page.tsx`

- 8 default categories are created on signup: Food, Travel, Entertainment, Education, Shopping, Utilities, Health, Other. Each has an icon.
- Users can create/edit/delete custom categories via `/api/categories`.
- Categories feed the transaction form dropdown, reports breakdowns, and budget planning.

## Budget alerts

**Files:** `lib/budget-alerts.ts`, `hooks/use-budget-alerts.ts`, `components/budget-alert-banner.tsx`, `app/api/budgets/check-alerts/route.ts`, `app/budgets/page.tsx`

Two thresholds: "approaching" at 80% (customizable 50–100%) and "exceeded" at 100%+.

- Alerts are checked every 5 minutes, plus a manual "Check Alerts" button on the budgets page.
- The banner sits at the top of the budgets page: yellow at 80%+, orange at 90%+, red at 100%+. It shows category name, spend vs budget, and percentage, and can be dismissed.
- Overspent categories get red borders and warning badges.

## Push notifications

**Files:** `lib/notifications.ts`, `app/api/push/send/route.ts`, `app/api/push/subscribe/route.ts`, `hooks/use-push.ts`, `public/sw.js`, `components/service-worker-registration.tsx`

Uses the Web Push API via the `web-push` package. VAPID keys come from `NEXT_PUBLIC_VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY`. Subscriptions are stored in Supabase.

Flow:

1. Service worker registers at layout load; a "Get Budget Alerts" banner on the dashboard asks for permission.
2. When a budget alert fires, a notification is sent with a payload like:

```json
{
  "title": "Budget Exceeded!",
  "body": "You've exceeded your Food budget (₹15,000+)",
  "icon": "/icons/icon-192x192.png",
  "data": {
    "type": "budget_alert",
    "categoryName": "Food",
    "percentage": 105,
    "url": "/budgets"
  }
}
```

3. The service worker's push handler shows the notification and routes clicks to the relevant page. Works regardless of app state, and offline.

Users can unsubscribe any time.

## PWA

**Files:** `public/manifest.json`, `public/sw.js`, `public/icons/`, `components/service-worker-registration.tsx`

- Manifest configured with 192x192 and 512x512 icons, standalone display, dark theme colors (`#0f172a`).
- Installable on Android and iOS.
- Caching: cache-first for static assets (`_next`, icons), network-first for API calls and pages with cache fallback. Cached dashboard and transaction data are viewable offline; sync resumes when reconnected.

## AI features

**Files:** `lib/ai.ts`, `app/api/ai/categorize/route.ts`, `app/api/ai/query/route.ts`, `components/ai-panel.tsx`, `app/ai-insights/page.tsx`

- Auto-categorization: "Auto-categorize" button in the transaction form sends the description to Gemini, which returns a suggested category ID; one click to assign.
- Natural-language queries on the AI Insights page ("How much did I spend on food?", "Am I overspending on entertainment?") answered by Gemini.
- Monthly financial summary auto-generated on page load: income, expenses, savings rate, top categories, patterns, suggestions. Manual refresh button.

## Data export

**Files:** `app/api/export/route.ts`, `app/api/export/pdf/route.ts`

- CSV: standard CSV with headers (amount, type, description, date, category, recurring), named `smartspend_transactions_YYYY-MM-DD.csv`.
- PDF (text-based): includes generated date, user info, summary stats, and the full transaction list, named `smartspend_transactions_YYYY-MM-DD.pdf`.
- Ownership is validated server-side; each user only exports their own data.

## Feature map

| Feature | Location |
|---------|----------|
| Email/password auth | `/login`, `/signup` |
| Google OAuth | Login/signup + `/api/auth/callback` |
| Session management | Supabase server-side, HTTP-only cookies |
| Transaction CRUD | Optimistic UI + `/api/transactions` |
| Default categories | Auto-created on signup |
| Custom categories | `/api/categories` |
| Budgets | Budgets page + `/api/budgets` |
| In-app alerts | Budget page banner, checked every 5 min |
| Push notifications | Service worker + `/api/push/*` |
| Offline support | `public/sw.js`, cache-first/network-first |
| App installation | Manifest + service worker |
| Auto-categorization | `/api/ai/categorize` |
| NL queries | AI Insights + `/api/ai/query` |
| CSV export | `/api/export` |
| PDF export | `/api/export/pdf` |

## Configuration

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key

# Google AI
NEXT_PUBLIC_GOOGLE_AI_API_KEY=your_google_ai_key

# Push notifications (VAPID)
NEXT_PUBLIC_VAPID_PUBLIC_KEY=your_vapid_public_key
VAPID_PRIVATE_KEY=your_vapid_private_key
VAPID_EMAIL=your_email@example.com

# App URL
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Running

```bash
npm install
npm run dev       # dev server
npm run build     # production build
npm start
```

## Manual test checklist

- [ ] Sign up with email and password
- [ ] Sign in with Google
- [ ] Session persists on page reload
- [ ] Add transaction with auto-categorization
- [ ] Edit and delete transactions
- [ ] Set budget with alert threshold
- [ ] Receive notification when budget exceeded
- [ ] Export transactions as CSV and PDF
- [ ] Install app on mobile device
- [ ] Use app offline with cached data
- [ ] Ask AI questions about finances
- [ ] View AI-generated monthly summary

## Notes

- Push notifications need browser support and VAPID keys; AI features need a Google AI API key.
- Supabase provides real-time sync.