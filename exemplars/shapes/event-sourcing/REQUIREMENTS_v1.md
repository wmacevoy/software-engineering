# Requirements — v1: a credit union's member share ledger

An invented exemplar, drafted by an agent (Claude Fable 5.2) on 2026-11-11. Nothing was built or measured.

Client: the operations manager of an invented community credit union · Date sent: 2026-11-11 ·
*Tell us what is wrong with it.*

## Glossary

| Term | Meaning |
| ---- | ------- |
| Member | A person who owns, or jointly owns, a share account. |
| Share account | Savings held as shares in the credit union by one member or several. Known here by account number. |
| Entry | One recorded fact about a share account: something that happened, with an amount. |
| Kind | What an entry says happened: deposit, withdrawal, transfer out, transfer in, dividend, fee, reversal. |
| Reversal | An entry that cancels one earlier entry, names it, gives a reason, and takes its effective date. |
| Effective date | The business day an entry counts from. |
| Recorded time | The moment the ledger accepted an entry. Never earlier than the truth; often later than the effective date. |
| Balance | For an account and a date: the sum of its entries effective on or before that date. |
| As known on | A balance worked out from only the entries recorded by the end of a given day. |
| Slip number | What identifies one request: the number printed on a teller's slip, unique in the branch; for a file, the file's number and the line's. |
| Statement | An account's entries and balances for one quarter, as known on the quarter's last business day. |
| Par share | The amount an open account must always hold. |
| Business day | A day the branch is open, ending at close, in branch local time. |
| Examiner | An outside auditor or the supervisory committee, reading the ledger after the fact. |

## Mission

- **MISSION-1** *(since v1)* *(judged)* Anyone with a right to ask can be told what a share balance was on
  any date, and why, and is never later told something different about the same day without being shown what
  changed. Judge: the supervisory committee chair, on ten disputes drawn from the year, at the annual
  examination. Veto: one balance the office cannot explain.

## Fundamental shape

Held by: the lead developer. The holder proposes a change; the client makes it, in a new version.

- **SHAPE-1** *(since v1)* *(judged)* The entries are the ledger. This system owns them, and they are the one
  thing it keeps that it could not work out again. An entry, once recorded, is never changed or removed.
  Force: corrections are new entries and both stay visible (REQ1/LED-2, REQ1/LED-3). Seen from outside: no
  code path, script, or access grant rewrites an entry. Refuses: fixing a mis-keyed entry in place. Judge:
  the holder, at each review.
- **SHAPE-2** *(since v1)* *(judged)* Every balance, statement, and report is worked out from entries. A kept
  figure (a projection: here, a copy kept only so the teller's screen is fast) may be thrown away and rebuilt
  at any time; where it disagrees with the entries, the entries win and the mismatch is a fault. Force: a past
  balance, its reasons, and what was known then must all come from one source (REQ1/HIS-1, REQ1/HIS-2,
  REQ1/HIS-3). Seen from outside: discard every kept figure, rebuild, get the same answers. Judge: the holder,
  each iteration, by doing it.
- **SHAPE-3** *(since v1)* *(judged)* An entry says what happened, in a kind from the glossary, with who, why,
  effective date, and recorded time. It never says "set the balance to". Force: members and examiners ask why
  (REQ1/HIS-2). Seen from outside: the list of kinds in the code is the glossary's list, and a new kind lands
  in the glossary first. Judge: the holder, at each review.
- **SHAPE-4** *(since v1)* *(judged)* Rules decide whether a new entry may be recorded, the same rules
  whichever way the request came in. They are never applied again to the past: an entry carries the amount and
  rate decided on its day. Force: rates and fees change by board vote, and answers about past days must not
  move (REQ1/DIV-1, REQ1/FEE-1, REQ1/HIS-3). Seen from outside: a new rate is a diff to a table, and no answer
  about a past day moves. Judge: the holder, at each change to a rate or fee.
- **SHAPE-5** *(since v1)* *(judged)* The written form of an entry is a published, versioned format. An entry
  recorded today is readable for as long as it is kept. Force: examiners read it years later (REQ1/AUD-1); a
  one-way door, taken on purpose (SE1/D11). Seen from outside: a change to a kind adds a version and edits no
  old one. Judge: the holder and the accountant, before any change to a kind.
- **Foundation:** `SE1`
- **Says no to:** Fixing a mis-keyed entry in place, though it is quicker for the teller. A balance kept as
  the truth with a history beside it: two authorities, and no rule for which one lied. One general "account
  changed" entry holding new values. Rewriting old entries when a kind gains a field. A way in for the payroll
  file that skips the rules. Other systems reading our entries as their feed: nobody has asked, and it would
  freeze the format twice.
- **Exceptions:** A member's name and address, and which members own an account, are a plain current record,
  outside the ledger. Nobody asks what an address was, and the law may ask us to erase it. Entries carry the
  account number only.

## The pain

A member disputes a March fee in June. Today the office system keeps one balance per account and a notes
field. The teller who fixed a mis-keyed deposit typed over it. The operations manager spends an afternoon
with paper slips rebuilding what the balance was, and still cannot say why the March statement shows a
figure the screen no longer does. Last year's examiner asked the same question about 30 *(invented)*
accounts and wrote a finding. The call goes to the operations manager. The member says: "You told me a
different number."

## People this touches

- **Members**, 4,200 *(invented)*. They ask what and why. They never use the system themselves.
- **Joint owners, and guardians of a minor's account.** Not in the room. They receive statements for an
  account that is not theirs alone.
- **Tellers**, 9 *(invented)*. They record and reverse entries.
- **The operations manager.** Answers disputes; gets the call.
- **The accountant.** Reconciles shares against the general ledger each morning.
- **Examiners.** Once a year, and not in the room. They read history and trust nothing typed over.
- **The board.** Sets the dividend rate and the fees.

## Requirements

- **LED-1** *(since v1)* A teller records a deposit, withdrawal, or transfer, and sees the new balance
  within 2 s *(invented)*, 95% of the time, at the payroll-day peak.
- **LED-2** *(since v1)* A recorded entry is never changed or removed. Two examiner exports of the same date
  range, taken a year apart, differ only by entries recorded in between.
- **LED-3** *(since v1)* A wrong entry is corrected by a reversal that names it and gives a reason of at
  least 10 characters *(invented)*. Both stay visible wherever either would be shown. An entry can be
  reversed once; a reversal cannot be reversed, and a transfer's two sides are reversed together. A reversal
  is not refused for par: an account it leaves below par is listed for the accountant.
- **LED-4** *(since v1)* The same slip number presented twice records one entry, and the second answer is the
  same as the first.
- **LED-5** *(since v1)* A withdrawal, transfer, or fee that would leave less than the par share of $5.00
  *(invented)* is refused, showing the balance and the shortfall. Nothing is recorded. A transfer records
  both its sides or neither.
- **HIS-1** *(since v1)* For any share account and any date since it opened, the balance for that date is
  given within 3 s *(invented)*.
- **HIS-2** *(since v1)* Every balance comes with the entries that make it: kind, amount, effective date,
  recorded time, who recorded it, and reason. Their amounts sum to the balance, to the cent.
- **HIS-3** *(since v1)* For any date and any later day, the balance for that date as known on that day is
  given. A statement printed again shows the figures first printed, to the cent, and lists separately any
  entry recorded since that falls in its quarter.
- **DIV-1** *(since v1)* At each quarter end every open account receives one dividend entry: the rate the
  board set for that quarter, applied to the balance for the quarter's last day as known at its close. The
  entry shows the rate. A later rate, or an entry later dated back into the quarter, changes no dividend.
- **FEE-1** *(since v1)* A fee is an entry recorded by the accountant, showing the fee's name and the amount
  in the board's fee table that day. A later table changes no existing entry.
- **AUD-1** *(since v1)* An examiner can take every entry for a date range in a documented form. By 07:00
  each business day the accountant sees whether all share balances for the prior business day, as known at
  its close, sum to the general ledger's share total, and the difference in cents if not.

## Inputs: absent, late, wrong, lying

| Input | Absent | Late | Wrong | Lying |
| ----- | ------ | ---- | ----- | ----- |
| Teller's request | Nothing happens. | A paper slip keyed later carries its own effective date, up to 5 business days back *(invented)*; an older one is keyed by the accountant. | Unknown account, zero or negative amount, or below par: refused with the reason, nothing recorded. | A mis-keyed amount looks valid. The member or the morning check finds it; a reversal fixes it (LED-3). |
| Payroll deposit file, due 06:00 on pay days | By 07:00 the accountant sees "no file today". No deposit is guessed. | Recorded when it arrives, effective on its pay date, within the same 5 business days. | A line with an unknown account or bad amount is refused and listed in the answer to the file; the rest are recorded. A file whose total does not match its lines is refused whole. | Sent twice: nothing new is recorded (LED-4). Sent again with one line's amount changed: that line is refused and listed, and the first entry stands. |
| Dividend rate, from the board | No dividend is recorded and the accountant is told. Last quarter's rate is never reused. | Recorded when set, effective at the quarter end. | A rate outside 0% to 10% *(invented)* is refused. | A plausible mistyped rate: the accountant is shown the total payout and must confirm it in the same request, or nothing is recorded. |
| General ledger share total, nightly | The check shows "not checked" and since when; never "equal". | The same, until it arrives. | Not a number: treated as absent. | Yesterday's total sent again: the total carries its date, and any date but the prior business day shows as stale. |

## Operating envelope

- **Scale:** 6,000 share accounts and 900 entries a business day, 2,500 on a pay day; in two years, 8,500
  accounts *(all invented)*. Seven years is about 2 million entries. Not designed for card purchases
  approved as they happen.
- **Speed:** as LED-1 and HIS-1.
- **Recovery:** While down, tellers write paper slips and key them afterward with their effective dates.
  The operations manager restores service within 4 hours *(invented, untimed)*. A restore may lose at most
  the last 15 minutes *(invented)* of entries; tellers keep the day's slips, and keying them again is safe
  (LED-4).
- **Availability:** 99.5% *(invented)* of branch hours per month, for tellers. Maintenance on Sundays.
- **Interruption:** If power is cut at any instant, each entry is either wholly recorded or not at all.

## Assumptions (K4s), read back to the client

- "We're assuming a member has no claim on money until its entry is recorded: no holds on deposits. True?"
  — not yet asked
- "We're assuming a day ends at branch close, local time, and a request with no date of its own counts from
  the business day it is keyed in. True?" — not yet asked
- "We're assuming the branch clock is right to within a minute. True?" — not yet asked

## Scope decisions

- Shares only — loans stay in the loan system, which has its own owner.
- Whole cents, US dollars — the credit union holds nothing else.
- Entries carry an account number and a staff number, never a name or address — so the ledger can be kept
  when a member's details must go.
- A teller may date an entry back 5 business days *(invented)* and no further — paper slips after an
  outage need it; the accountant keys anything older.

## Non-goals

- Not replacing the general ledger — we send it nothing and read one total.
- Not approving card or cash-machine withdrawals as they happen — a different speed and a different risk.
- Not giving members a way to look for themselves — tellers and statements answer in v1.
- Not editing an entry, even to fix a typo in its reason — a reversal and a new entry do that.
- Not forecasting dividends — the board decides, then we record.

## Not yet answered

- How long must entries be kept after an account closes, and may any ever be erased? — the compliance
  officer, before any member data is loaded
- Does a reversal above some amount need a second person? — the operations manager, by the first demo
- May a member see which teller recorded an entry? — the operations manager, by the first demo
- Is 3 s for a past balance right, or only invented? — the tellers, at the first demo
- How is a teller or the accountant identified, and what may each record? — the operations manager, before
  the first demo; "who recorded it" is only as good as the answer
