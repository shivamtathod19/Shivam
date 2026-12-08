# Rajmudra

Phone-friendly daily accounts for an electrical contractor: jobs, expenses, attendance, worker khata, reports.
React + Tailwind CSS + Supabase.

To try it without any setup, open `demo.html` (supplied separately) in a browser. It uses made-up data and saves nothing.

## Setup

You need Node.js 20 or newer and a Supabase account.

1. **Create the database.** Make a new Supabase project (pick a region near you, such as Mumbai if offered).
   Open **SQL Editor**, paste all of `supabase/schema.sql`, and run it once.
2. **Create the owner login.** Under **Authentication > Users**, add a user with your email and a long, unique password,
   marked as confirmed. In the Authentication sign-in settings, turn **off** new user sign-ups.
3. **Make that user the owner.** In SQL Editor, with your own email:
   ```sql
   insert into public.app_admins (user_id)
   select id from auth.users where email = 'you@example.com';
   ```
   It should report 1 row. If it reports 0, the email does not match.
4. **Connect the app.** Copy `.env.example` to `.env` and fill in the project URL and the **anon / publishable** key.
   Never put the `service_role` / secret key in this app.
5. **Run it.**
   ```bash
   npm install
   npm test
   npm run dev
   ```
6. **Put it online.** Import the project into a static host such as Vercel or Netlify. Build command `npm run build`,
   output folder `dist`, and add the same `VITE_` variables in the host's settings. Open the address on your phone and
   use the browser's "Add to Home screen".

## Check before entering real data
- Log in, add a test worker and job, reload, and confirm they are still there. Then delete the job
  (a worker with no attendance or payments can also be deleted).
- Log out and confirm that only the login screen shows.
- Try both export buttons on your phone and open the files.

## How the numbers work
| Figure | Meaning |
|---|---|
| Total Income | Client money **received** this month (not the amount billed) |
| Total Expenses | Expenses plus all cash given to workers this month, including advances |
| Net Profit | Income minus Expenses (cash basis, not an accounting or tax profit) |
| Pending Client Payments | Unpaid bill amounts, all dates |
| Pending Employee Wages | Total owed to workers, all dates. One worker's advance does not reduce another's wages |
| Worker balance | Earned from attendance minus advances and wage payments. Negative means advance outstanding |

- Half-Day earns 50% of the daily rate. Unmarked days earn nothing.
- Each attendance entry keeps the rate in force when first marked. **Mark old days before changing a rate.**
  Clearing an entry and marking it again applies the current rate.
- "Employee Wages" in Add Expense records a payment in the worker's khata, so it is counted once.
- Weeks run Monday to Sunday.
- Currency: set `VITE_CURRENCY` and rebuild. This changes the display only; it does not convert amounts.
  There is no in-app toggle.

## Keeping your data safe
- Cloud storage alone does not guarantee that data is never lost. Deletes in this app are permanent.
- Supabase's Free plan pauses projects with low activity over a week, and does not include automatic backups.
  A paid plan avoids pausing and adds daily backups. Check current terms at https://supabase.com/pricing
- Use **Reports > Download Full Backup** regularly (for example every week) and keep copies in a second place.
  The CSV is for reading in Excel and safekeeping. **There is no one-click restore.** For a restorable copy,
  also take a database dump with the Supabase CLI (`supabase db dump`; table data needs the `--data-only` option,
  and login accounts need separate handling).
- Backups include phone numbers and ID notes. Store only the ID details you really need.

## Limits
- Needs an internet connection; there is no offline mode.
- One owner login is the intended setup. Add a password reset through the Supabase dashboard.
- If the network drops while saving, check the list before saving again to avoid a duplicate.
- All records are loaded when the app opens. This is simple and suits a small business, but will slow down after years of heavy use.

## Files
- `supabase/schema.sql`: tables, owner-only access rules, payment limits
- `src/lib/calc.js`: all money calculations (tests in `tests/calc.test.js`)
- `src/lib/api.js`: all Supabase calls
- `src/screens/`, `src/components/`: the interface
- `tests/db-test.sql`: database rule checks, written for a throwaway local Postgres with a stand-in `auth` schema. Do not run it on your real project.
- `demo/`, `scripts/build-demo.mjs`: the demo only; not part of the real app
