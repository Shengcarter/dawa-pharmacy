# Run Dawa on your laptop (for testing)

These steps install Dawa with a demo pharmacy ("Upendo Pharmacy") so you can try everything.
It takes about 20 minutes the first time. You only do Part A once.

You need an internet connection and about 2 GB of free disk space.

---

## Part A — Install the tools (once)

### Windows

1. **Node.js** — go to <https://nodejs.org>, download **Node.js 22 (LTS)** "Windows Installer (.msi)",
   run it and click *Next* through the installer (keep the default options).
2. **PostgreSQL** — go to <https://www.postgresql.org/download/windows/>, click *Download the installer*,
   choose **version 16** for Windows x86-64 and run it.
   * Keep the default components (PostgreSQL Server, pgAdmin, Command Line Tools).
   * When it asks for a **password for the "postgres" user**, choose one and **write it down**.
   * Keep port **5432**. Untick "Stack Builder" at the end.
3. **Git** (to download the code) — go to <https://git-scm.com/download/win>, install with the default options.

### Mac

1. Install Homebrew if you do not have it: open **Terminal** and paste the command shown on <https://brew.sh>.
2. In Terminal:
   ```bash
   brew install node@22 postgresql@16 git
   brew link --force node@22
   brew link --force postgresql@16
   brew services start postgresql@16
   ```

**Check:** open a new Command Prompt (Windows: Start → type `cmd`) or Terminal (Mac) and run
`node -v` — it should print `v22.…`. On a Mac, `psql --version` should print `psql (PostgreSQL) 16.…`.

---

## Part B — Create the database (once)

### Windows

1. Start menu → **SQL Shell (psql)**.
2. Press **Enter** four times (Server, Database, Port, Username keep their defaults), then type the
   **postgres password** from Part A (nothing appears while you type — that is normal) and press Enter.
3. Type these three lines, pressing Enter after each (you can change `DawaTest2026` to your own password):
   ```sql
   CREATE USER dawa WITH PASSWORD 'DawaTest2026';
   CREATE DATABASE dawa OWNER dawa;
   \q
   ```

### Mac

In Terminal:
```bash
psql postgres -c "CREATE USER dawa WITH PASSWORD 'DawaTest2026';"
psql postgres -c "CREATE DATABASE dawa OWNER dawa;"
```

---

## Part C — Download and set up Dawa (once)

Use **Command Prompt** on Windows (not PowerShell) or **Terminal** on Mac.

1. Go to the folder where you want Dawa (for example your Documents) and download it:
   ```bash
   cd Documents
   git clone https://github.com/Shengcarter/dawa-pharmacy.git
   cd dawa-pharmacy
   ```
   (If Git asks you to sign in, sign in with your GitHub account. Alternatively, on the GitHub page click
   **Code → Download ZIP**, unzip it into Documents, and `cd Documents\dawa-pharmacy-main`.)

2. Install the program's parts (takes 1–3 minutes):
   ```bash
   npm install
   ```

3. Create the settings file:
   * Windows: `copy server\.env.example server\.env` then `notepad server\.env`
   * Mac: `cp server/.env.example server/.env` then `open -e server/.env`

4. In the file that opens, change these two lines and **save**:
   ```
   DATABASE_URL=postgres://dawa:DawaTest2026@localhost:5432/dawa
   JWT_ACCESS_SECRET=paste-the-random-text-from-the-next-step-here
   ```
   To get the random text for `JWT_ACCESS_SECRET`, run this in the Command Prompt/Terminal and copy the
   line it prints:
   ```bash
   node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
   ```
   (Use your own database password in `DATABASE_URL` if you chose a different one in Part B.)

   **Windows only:** for the *Back up now* button to work (Part E, step 6.5), also set
   `PG_DUMP_PATH=C:\Program Files\PostgreSQL\16\bin\pg_dump.exe`

5. Load the demo pharmacy (takes about a minute):
   ```bash
   npm run seed -w server -- --reset
   ```
   It finishes with a line starting `Done: … sales, … prescriptions …`.

---

## Part D — Start Dawa (every time you want to use it)

1. Open Command Prompt / Terminal, go to the folder and start:
   ```bash
   cd Documents/dawa-pharmacy
   npm run dev
   ```
   Wait until you see `Local: http://localhost:5173/` and `Dawa API listening`.
   **Leave this window open** while you use Dawa.
2. Open **Chrome or Edge** and go to **<http://localhost:5173>**.
3. Sign in with any demo account — the password for all of them is **`Upendo@2026`**:

   | Email | Role | Try |
   | --- | --- | --- |
   | `grace@upendopharmacy.co.tz` | Owner / Manager | everything: dashboard, stock, reports, settings, staff |
   | `halima@upendopharmacy.co.tz` | Pharmacist | prescriptions and dispensing at the till |
   | `rehema@upendopharmacy.co.tz` | Cashier | the till (point of sale) |
   | `emmanuel@upendopharmacy.co.tz` | Inventory officer | purchase orders, receiving stock, expiry |
   | `fatuma@upendopharmacy.co.tz` | Accountant | payments, expenses, insurance claims, profit & loss |
   | `admin@upendopharmacy.co.tz` | Super Admin | roles and permissions |

4. To stop Dawa: go back to the Command Prompt/Terminal window and press **Ctrl + C**.

To **start again from a clean demo** at any time (this erases everything you entered): stop Dawa, run
`npm run seed -w server -- --reset`, then `npm run dev`.

---

## Part E — Test it, step by step

Work through the sections in order; each step says what you should see (**→**). If you see something
else, write down the step number, take a screenshot, and copy any red text from the `npm run dev` window.

* To switch person: **Log out** (bottom left), then sign in with the next email. Every demo password is `Upendo@2026`.
* Section 1 locks an account on purpose. If the sign-in page ever says *Too many sign-in attempts*, see the
  table at the end.
* Everything you enter stays until you reset the demo (end of Part D), so you can repeat any step later.

### 1. Sign-in and security
1. On the sign-in page enter `baraka@upendopharmacy.co.tz` with a **wrong** password, five times.
   **→** *Email or password is incorrect.* each time.
2. Now enter the **correct** password (`Upendo@2026`).
   **→** *Too many failed attempts. Try again after 15 minutes or ask a manager to reset your password.*
3. Sign in as **Grace** (`grace@upendopharmacy.co.tz`) → **Employees & users** → open **Baraka Mushi** → **Unlock**.
   Log out and sign in as Baraka with the correct password. **→** He gets in.
4. Log out. Click **Forgot password?** and enter `rehema@upendopharmacy.co.tz`.
   **→** *Email is not configured for this pharmacy. Ask a manager to reset your password from Users.*
   In the `npm run dev` window you will see the email that would have been sent, with a link
   `http://localhost:5173/reset-password?token=…`. Paste that link into the browser and choose a new password
   for Rehema — **then use that new password for Rehema from now on** (or reset the demo).
5. Sign in as **Rehema** and type `localhost:5173/reports/profit-loss` in the address bar.
   **→** *You don't have access to this page.* A cashier's menu only shows Dashboard, Sales, Inventory
   (view only), Customers and Notifications.

### 2. The till — cashier (Rehema)
1. **Sales → Point of sale**, type `paracetamol`, click **Paracetamol 500mg Tablets**.
   **→** It goes into the cart at **700** per strip.
2. Click **pack of 10** next to the quantity. **→** The price becomes **6,500** per pack (cheaper than 10 strips at 700).
   Click **strip** to switch back.
3. Change the quantity to **30**. **→** The price drops to **650** each, with a green *30+ strip price* tag (TZS 19,500).
4. Click **Charge** → **Cash** → type the cash received (e.g. 20,000) → **Complete sale**.
   **→** *Sale complete* with the receipt: invoice number, items, total, cash and change. Try **Print** and **Copy link**.
5. Search `amoxicillin` and click it. **→** *Amoxicillin 500mg Capsules is prescription-only. Attach the
   patient's prescription to dispense.* and the **Charge** button is greyed out. Click **Clear**.
6. **Sales → Invoices**: search the invoice number from step 4. **→** Your sale, paid in cash.
7. **Inventory → All products** → Paracetamol 500mg. **→** The stock is 30 strips lower than before step 4.

### 3. Prescriptions, insurance and returns — pharmacist (Halima)
1. **Prescriptions** → **Pending** → open any prescription → **Dispense at till**.
   **→** The till opens with the patient and the prescribed medicines already in the cart. Complete the sale.
2. **Prescriptions → Record prescription**: patient **Godfrey Mbwambo**, any prescriber name, today's date,
   medicine **Amlodipine 5mg Tablets**, quantity 2, dosage "1 tablet daily" → save → **Dispense at till**.
   **→** The cart shows *Jubilee Health pays* (90%) and *Patient pays* (the 10% co-pay).
   Complete the sale **→** the receipt shows *Insurance (Jubilee Health)* and *Patient share*.
3. Do the same for **Mariam Kassim** (NHIF). **→** Only medicines on the NHIF price list are covered; if nothing in the
   cart is covered the till tells you to switch insurance off.
4. **Sales → Returns → New return** → type the invoice number from a receipt → **Continue** → choose one item,
   condition *Resellable*, a reason and the refund method → save.
   **→** A return number (RET-…); the item goes back into stock.

### 4. Stock — inventory officer (Emmanuel)
1. **Purchasing → Purchase orders** → filter **Ordered** (or **Partially received**) → open one → **Receive stock**.
   Enter a batch number, an expiry date and the quantity delivered → save.
   **→** A goods received note (GRN-…); **Inventory → Stock levels** shows the higher stock and
   **Inventory → Batch management** shows the new batch with its expiry date.
2. **Inventory → Expiry tracking**. **→** *Expired stock is blocked from sale automatically*, with batches grouped as
   *Expired*, *Within 30 days*, *31–60 days* and so on, each with its value.
3. **Inventory → Stock adjustments → New adjustment** → search a product and pick its batch, adjustment
   **Damaged goods**, quantity 1, and type a reason (it is required) → save.
   **→** The stock goes down by 1 and the adjustment is listed with your name and reason.
4. **Purchasing → Purchase orders → New purchase order**: choose a supplier and a few products → save → **Submit for approval**.
   **→** It waits as *Pending approval* (Emmanuel cannot approve his own orders; Grace can, with **Approve & place order**).

### 5. Money — accountant (Fatuma)
1. **Insurance → Claims**. Tick one claim that is not yet submitted → **Submit 1 claim** → **Mark as submitted**.
   **→** It moves from *Not yet submitted* to *Awaiting payment*.
2. Open that claim → **Record payment** → enter the amount → save. **→** The claim shows as paid.
3. **Expenses → Record expense** → fill it in → **Save expense**. Then open the row's menu → **Attach receipt**
   and choose a photo or PDF. **→** The expense shows it has a receipt; a file that is not really an image or
   PDF (e.g. a renamed `.txt`) is refused.
4. **Reports → Profit & loss**. **→** Net revenue, gross profit, operating expenses and net profit, then the full
   statement. *This month* can show a loss early in the month because the demo pays the whole month's rent on the
   1st — choose **Last month** to see a complete month.

### 6. Owner / manager (Grace)
1. **Dashboard**. **→** Today's sales, transactions and gross profit, stock value, low-stock and expiring items,
   money owed to suppliers and by customers, the sales chart and the top-selling products.
2. **Employees & users → Add user**: name "Test Cashier", an email, role **Cashier**, a temporary password such
   as `Welcome-2026a` → save. **→** *User created — they must change the password at first sign-in.*
   Log out and sign in as the new user. **→** You are sent to **Choose a new password** before anything else.
3. Sign in as Grace again → **Audit log**. **→** *Grace Kimaro created user Test Cashier (…)*, plus the
   unlock, sales, returns, claims, deliveries, stock adjustments and backups from the sections above, each with the
   person, time and computer address.
4. **Reports → Sales** → **Export CSV**. **→** A spreadsheet file downloads (the export itself is also in the audit log).
5. **Settings → System & backups → Back up now**. **→** A new backup appears in the list.
   (Windows: needs `PG_DUMP_PATH` from Part C step 4.)
6. Optional — **two-factor sign-in**: on the same page turn on **Require two-factor authentication for administrators**
   → save → follow the set-up with an authenticator app on your phone (Google or Microsoft Authenticator) and
   write down the recovery codes. **→** From now on Grace and the admin need a code from the phone to sign in.
   (Resetting the demo turns this off again.)

### 7. Finish
Reset the demo (end of Part D) whenever you want a clean start. Send the step numbers of anything that did not
match, with screenshots.

---

## If something goes wrong

| Problem | Fix |
| --- | --- |
| `node` is not recognised | Close and reopen Command Prompt after installing Node.js; restart the laptop if it persists. |
| `password authentication failed for user "dawa"` | The password in `DATABASE_URL` does not match Part B. Fix the `.env` line. |
| `ECONNREFUSED 127.0.0.1:5432` | PostgreSQL is not running. Windows: Start → *Services* → start "postgresql-x64-16". Mac: `brew services start postgresql@16`. |
| `JWT_ACCESS_SECRET must be at least 32 characters` | Paste the random text from Part C step 4 into `server/.env`. |
| Port 5173 or 4000 already in use | Another copy is running: close the other window, or restart the laptop. |
| PowerShell says scripts are disabled | Use **Command Prompt** instead of PowerShell. |
| Signed out after a while | Normal: sessions end after 30 minutes without activity (change it in *Settings → System & backups*). |
| *Too many sign-in attempts. Try again in a few minutes.* | Protection against password guessing: 20 sign-ins per 15 minutes from one computer. Wait 15 minutes, or stop Dawa (Ctrl + C) and run `npm run dev` again. |
| *Back up now* fails on Windows | Add the `PG_DUMP_PATH` line from Part C step 4 to `server\.env`, then restart Dawa. |
| `psql: command not found` (Mac) | Run `brew link --force postgresql@16`, then open a new Terminal. |

If you are stuck, copy the exact message from the window and send it along with the step number.
