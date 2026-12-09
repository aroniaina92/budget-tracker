# Budget tracker — installable app (works offline)

An app you install on your phone (and computer). All data is kept **on the device**, so it works without
connection; when online it **syncs with your Google Sheet** (backup + use on several devices).
Default language: English (FR button to switch).

## Folder content

| Folder / file | What it is |
|---|---|
| `docs/` | The app (published by GitHub Pages from the `docs` folder): `index.html`, `manifest.webmanifest`, `sw.js` (offline cache), icons, `bg.svg` (background) — published on GitHub Pages |
| `apps-script/Code.gs`, `apps-script/appsscript.json` | The Google Sheet side (sync API) |


## Installation (once, ~15 minutes)

### 1. Google Sheet + sync API
1. Create a new **Google Sheet** (e.g. `Budget tracker – data`), then **Extensions › Apps Script**.
2. Paste `apps-script/Code.gs` into `Code.gs`. In **Project settings ⚙**, tick *Show "appsscript.json"* and paste `apps-script/appsscript.json`.
3. In the editor, select the function **`setup`** and click **Run** (accept the permissions for your own account).
   The **execution log** shows *Your access code: …* → copy it. (The tabs Accounts, Categories, Goals, Ledger, Settings are created.)
4. **Deploy › New deployment › Web app** — Execute as: **Me**, Who has access: **Anyone** → **Deploy** → copy the **Web app URL** (ends with `/exec`).
   "Anyone" is needed so the app can reach it; every request without your access code is refused.

### 2. Publish the app (GitHub Pages)
1. Push this folder to a GitHub repository (e.g. `budget`).
2. Repository **Settings › Pages** › Source: *Deploy from a branch* › `main` / **`/docs`** → Save.
3. After a minute the app is at `https://<your-account>.github.io/budget/`.
   The page contains no data: your data stays on your devices and in your Sheet.

### 3. Install on the phone
1. Open the GitHub Pages address in **Chrome** › menu **⋮ › Install app** (or *Add to home screen*).
2. Open the installed app › **⚙ Settings › Google Sheet sync** › paste the **Web app URL** and the **access code** › **Connect**.
   If the Sheet is empty, what is on the phone is sent to it; otherwise the Sheet's data is loaded.
3. Other devices or browsers: in Settings › Google Sheet sync, tap **Copy connection link** and open that link on the other device — it connects in one step (the link contains your access code: keep it to yourself).

## Offline and sync

- Entries are saved on the device immediately, connection or not.
- The cloud icon at the top shows the state: **☁✓** synced · **⏳ n** n changes waiting · **📴** offline · **⚠️** problem (tap it for details) · **📱** not connected to a Sheet.
- Pending changes are sent automatically when the connection comes back (or *Sync now* in Settings).
- When opening the app online, pending changes are sent first, then the Sheet's data is loaded (the Sheet is the reference if you use several devices).
- **Backup**: Settings › *Export (JSON file)* saves everything to a file; *Import* restores it.

## Updating the app later
Replace the files in the GitHub repository. In `sw.js`, change `VERSION` (e.g. `budget-v2`) so phones download the new version;
it is used the next time the app is opened. If `Code.gs` changes: paste it, then **Deploy › Manage deployments › ✏ › New version** (URL unchanged).

## Background image
The default image is an illustration (`bg.svg`). Settings › *Background image* › *Choose a photo* uses your own photo (kept on that device).

## How it works

**Savings wallets.** Your savings are physically kept in **🏛️ Savings – Bank** and **💰 Savings – Cash** (renamable, more can be added: Settings › Wallets › *Savings wallet*).
They are shown separately on Home and are **not counted in "Total in wallets"**. Every movement into or out of savings says which wallet:
the savings part of a salary or additional income goes into the chosen savings wallet; *Saving* moves money from a wallet into a savings wallet;
spending Urgency/Health or a goal asks which savings wallet the money is taken from; a *Savings transfer* to a budget says from which savings wallet and into which wallet.
Goals total should equal the savings wallets total; if not, Home shows a warning with a *Fix* button (transfer the difference from the bank).
A plain *Transfer* between an everyday wallet and a savings wallet is refused (use *Saving* or *Savings transfer*); transfers between two savings wallets are fine.

**Funds — ZA SpaFi and Field work.** Money that is not yours is kept apart: it is never counted in your wallets total, budgets or savings.
- Every entry form starts with a selector **👤 Personal / 🎶 ZA SpaFi / 🧭 Field work**.
- Fund money can sit in a shared wallet (Bank, Savings – Bank, Cash…) or in the fund's own wallet (*ZA SpaFi wallet*, *Field work cash*).
  Wallet blocks show your personal part and, below, the funds' parts (e.g. "+ 🎶 250 k · 🧭 1 M").
- **ZA SpaFi**: no categories — money in, money out (with a note), transfers between wallets.
- **Field work**: categories V1, V2, V3, Field fuel, Community participation, Equipment, Internet, Per diem, Team salary, Transportation,
  each with a progress bar. Their budgets are the amounts in Settings › Field work › *Mission budget per category*; remaining = budget − spent since the mission started.
  **Start new mission** (Field work block on Home) lists what is left from the previous mission: ticked amounts are added to the same budget (or moved to another one), unticked ones go back to 0; then every category gets its mission budget again. Spending made before the new mission is not counted in it. Money received just goes into the wallet where it arrived.
- Same rule as your personal budgets: money received is recorded in the wallet where it arrived (you tap it, no default); Field work budgets are not tied to a wallet,
  and an expense can be paid from any Field work wallet — it is taken from the total Field work money. The fund block warns when its budgets are more than its money,
  and notes a wallet below 0 (unrecorded withdrawal/transfer).
- **PhD defense** (📜): a one-off fund like Field work — its own wallet (*PhD defense cash*), its own categories (add them in Settings › PhD defense) and a budget per category, but no *Start new mission* (it is not repeated). Change its categories and budgets whenever needed.
- **+ Add a fund** (bottom of the funds in Settings) creates another one (a project, a special event…) with its own wallet. Each fund can be renamed, recoloured, set as *Repeated* (missions, like Field work) or *One-off* (event), and hidden when finished (its history stays) — or deleted (Settings › the fund › *Delete*: removes it with its own wallets and categories; if it has entries, the first tap shows how many and the second deletes them too).
- Home shows one coloured block per fund (total, where the money is, Income / Expense / Transfer buttons). Reports can be filtered by fund.

**Wallets.** Tap any wallet block to see its **history** and **adjust its balance** (type the real amount):
- everyday wallet → the wallet simply shows the new amount (nothing to assign);
- savings wallet → an added amount is shared between goals (equal parts by default, *By need* on request); a removed amount is taken in equal parts from each goal that holds money;
- for a shared wallet, choose whose money is adjusted (Personal / ZA SpaFi / Field work).
Savings wallets are shown on the **Goals** page. Their amount is set with *Adjust balance*, so it goes straight into the goals; if they hold money not yet in a goal, the Goals page shows *Share into goals*.

**Saving** (from wallet money into goals): equal parts by default (remainder to Land), with a *By need* option. The default can be changed in Settings.

**Settings**: 4 tabs at the top — 💼 Budget (wallets, categories, monthly salaries), 🎯 Savings (goals, additional income rule, saving split, rollover), 🧭 Funds (ZA SpaFi, Field work, PhD defense, add a fund), ⚙️ App (Google Sheet sync, language & background, backup); the app remembers the last tab. Coloured sections; wallets, categories and goals are blocks. *Delete* removes an item; if it has entries, the first tap shows how many ("Delete + 3 entries?") and the second tap deletes the item with them. *Hide* keeps a used item and its history but removes it from the screens.
The *Savings wallet* box and *Belongs to* (fund) choice appear only on new wallets.

**Back**: the phone's back button (or ← at the top) closes the open form, then goes back page by page to Home; back on Home leaves the app.

**Budgets are monthly and not tied to wallets.** Each category has a monthly amount (Settings › Budget › 📅 Monthly budget per category), the same every month whether a salary has arrived or not. A salary only adds money to the wallet you tap (plus its savings part into the goals).
Any expense can be paid from any wallet. If budgets add up to more than the money in your everyday wallets (savings excluded), Home shows a warning.
A wallet below 0 just means a withdrawal or transfer was not recorded (e.g. Bank → Cash): record the transfer or adjust the wallet; budgets are not affected.

**Tap a budget block** to open its page: *🧾 Add expense* at the top, then its history (expenses, budget changes, overspending), and *✏️ Adjust budget* at the bottom (changes the amount left, e.g. Laundry 15 000 until the end of the month; *Edit all budgets* there changes several at once).

**Tap a goal block** (Goals page or Home) the same way: what is saved and the target, *🧾 Use* and *🔀 Transfer*, then its history (salary parts, shares, uses, transfers).

**Borrow for savings**: in *Borrow between funds*, choose *To: 🎯 Savings* when a goal expense is paid with personal money because the savings are not available in cash yet (e.g. Car repair paid with Cash). Pick the goal it was spent on. When the savings money is available, *Pay back*: it leaves the savings wallet, the goal goes down, and the money returns to the personal wallet.

**Shared costs (one loan for the whole amount)**: e.g. PhD defense pays 500 000 for a group with personal Cash → *Borrow between funds* Personal → PhD defense for 500 000. When someone sends their share, open the loan → *Pay back* → *👥 Paid back by others*: amount, the wallet where they sent it (Cash, MVola…) and who paid. It is not counted as PhD spending. Your own part is paid back the normal way (from the PhD wallet, counted as PhD spending).

**Additional income** has an optional *From where?* field. Destinations: share by the rule, one budget/goal, or *👛 Only into the wallet* (no sharing, no budget).

**Not enough in a wallet**: when an expense or transfer would make a wallet negative (checked on the share of the fund the entry belongs to: a Field work expense from Cash only looks at Field work's money in Cash), the app shows the wallet's balance before → after and asks *Yes, save* or *No, go back*.

**Edit an entry**: a single expense or income has ✏️ *Edit* in the History page and on the budget page — change the amount, wallet, category, date or note. Overspending is recalculated. Loan entries can be edited too (amount, wallet, name, date and, for *Borrow between funds* or a pay-back counted as spending, the category it was spent on). Tap a loan's name in 🤝 Loans & advances to see all its entries: ✏️ edit, ✕ delete one entry, or *Delete this loan* (all its entries). Transfers, salaries and the monthly reset are still deleted and re-entered.

**🤝 Loans & advances** (+ menu), three types:
- **🔀 Borrow between funds** (e.g. Field work → Personal) — for money of one fund spent directly for another: choose the fund you borrow from, the fund it is for, the wallet the money was taken from and the **category it was spent on**. Nothing goes into another wallet. The lending fund keeps the amount in its total until it is paid back. **🎯 Savings** can also be the lender: the money leaves a savings wallet but still counts for the goals until it is paid back into that savings wallet. If you decide not to pay it back, choose *Don't pay back: take it from a savings goal* (one goal or equal parts): the goal goes down, the loan closes, and it is counted as savings spending (no budget category changes). **Pay back** pre-selects that category (it counts as that category's spending on that day; its budget does not change) — or *without counting it as spending* — and asks the wallet it is paid from and the wallet that gets it back.
- **🤝 Lent to someone**: leaves your wallet without counting as spending; *Repaid* into a wallet (partial repayments allowed), or counted as a category's spending if never repaid.
- **📥 Borrowed from someone**: comes into a wallet (not income); *Pay back* from a category (counted as spending) or without counting it.
  Any wallet can be used — everyday, savings, Field work, ZA SpaFi, PhD defense. Open items are listed on Home (amounts out / to pay back). Money lent from a savings wallet still counts for the goals while it is out.

**Budgets are a plan, wallets are the real money.** Each budget is the amount set for the month; remaining = budget − spent since the monthly set-up. Goals hold the money that is in the savings wallets.

Default monthly budgets: rent 920 000, JIRAMA 250 000, SecretarIA 94 000, SecretarIAroo 94 000, Netflix 20 000, fuel 60 000, food 920 000, home maintenance 100 000, laundry 60 000, transport 50 000, God's work 456 000 ·
Salary 2 savings part: Land 380 000, Health 190 000, Urgency 190 000.
Goal targets: Urgency 5 000 000 · Health 1 000 000 · Land 50 000 000 · January vacation 2 000 000 · July vacation 5 000 000 · Ohanna 2028 fees 1 250 000 · Car repair 2 000 000.
Everything can be changed in ⚙ Settings.

| Entry | Effect |
|---|---|
| **Salary 1 / 2** | Each month the home screen asks whether it is available. *Yes* → amount and the wallet where it arrived → savings lines (goals) confirmed one by one → summary. A salary cannot be recorded twice for the same month. |
| **🗓️ Monthly budgets** | At the start of each month the home screen shows *Set up*. You can also reset at any time: *🗓️ Reset* above the budget tiles, or Settings › Budget › *Reset budgets now*. Tick the budgets to reset to their monthly amount; unticked ones (spending not finished) get what is left + the monthly amount. If the ticked budgets have money left, the app asks whether you really still have it in your wallets: *Yes* → it goes into savings (equal parts or by need, moved from a wallet you choose to the savings wallet); *No* (unrecorded spending) → reset without sharing it. |
| **⚠️ Overspending** | Spending more than what is left in a budget: the app asks *Take it from which budget?* (that budget goes down) or *keep it as borrowed*. If kept, the budget stops at 0 and the extra is recorded as borrowed in 🤝 Loans & advances (*Overspent · Fuel*). *Cover* → take it from another budget that still has money (that budget goes down) or with new money when income arrives. If nothing can cover it, it stays there as money to pay back. Deleting the overspending expense removes its borrowed part too. If you delete an earlier expense or raise the budget afterwards, the category gets money back but the borrowed amount stays: tap *Cover* and take it from the same category (listed first). |
| **Additional income** | *Default split*: ≤ 200 000 Ar shared equally between the goals not yet reached; above, 70 % shared equally between goals and 30 % equally between Aroo, Ohanna and Cece personal use; rounding remainders to Land. Or *Into one budget / goal*. |
| **Saving** | From wallet money (or a budget) into goals: equal parts by default, or by need. |
| **Expense** | Keypad (12 000 + 3 000 works), tap a category = saved. 🚨 Urgency and 🩺 Health can be spent directly. Expenses are added with the 🧾 Add expense buttons (or + › Expense). |
| **Transfer** | Between wallets, optional fee (recorded as an expense). To **🛒 Household pocket** = counted directly as *Food & groceries* spent. |
| **Savings transfer** (advanced) | Goal → goal or goal → budget. |
| **Reassign** (advanced) | Move budget from one category to another (or add budget from wallet money). |

A reached goal keeps its money and gets nothing new; a goal whose deadline has passed stops receiving. July vacation is yearly.

**Budget bars**: spent / budget this month; the black tick = today's pace (budget × today ÷ days in month). Green under the tick, orange above, red = budget exceeded.
**Goals tab**: a coloured block per goal with *Use* and *Transfer*. **Reports**: spending from budgets (amber) vs savings (blue).
**History**: 3 days side by side on a phone, 5 on a computer (◀ ▶); each entry shows from → to.
Any entry can be deleted from History (tap *Delete* twice).
