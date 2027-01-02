---
name: pondus-review
description: Review any period in Pondus in plain words (a week, a month, a quarter, a year, or a range the user names) - what came in, what went out and what was saved, against the user's usual periods of the same length, budgets and goals, what stands out, and what to adjust - and answer questions about the user's spending, investments, coming payments and plans. Use when the user asks how their week, month or year went, for a report or summary, how a budget or goal is doing, how much they spent on something, how their investments did, whole or by asset class, sector, country, currency or broker, what is still to pay and whether the money reaches, what would happen if they earned, spent or bought something else, or whether to pay for a purchase in installments.
---

# Pondus review

Goal: the user understands the period in a few minutes and leaves with one or two concrete
things to adjust. Numbers come from Pondus, never from estimates.

Answer in the language the user writes in, with the user's base currency from
`get_setup_context` (`preferences`); the summaries come in USD, so say which currency each
figure is in. Work only through the Pondus connector tools (named like `get_setup_context`).

## 0. Before starting

- If the Pondus connector is not connected, ask the user to connect it and stop.
- Review the period the user names; without one, the last full month. Check
  `get_statement_coverage`: if an account has no movements in the period, say it looks
  incomplete and offer to import the missing statements first.

## 1. The period in numbers

- `get_financial_summary` for the period and the periods of the same length before it: take-home pay, other income,
  spending and savings, and the savings rate. When the user earns or spends in Argentine pesos and
  the periods are months apart, ask for `realPesos` too: those months are in pesos of the month
  `pricesOf` names, so they say whether the pay gained or lost against prices. Never compare pesos
  of different months without it.
- `get_category_variance` over the last year: which of the user's categories were above or below
  their usual range in the period.
- `get_tag_totals` for the period when the user has tags: what each one (a trip, a move) came
  to across categories.
- `search_transactions` for the period's largest movements and anything new: a payee not seen
  before, a subscription that started, a refund, an installment plan that began
  (`get_debt_summary`), a withholding whose credit did not arrive (`get_pending_withholdings`).

## 2. Plans

- `get_budget`: the household's monthly plan and this month read against it - the flexible
  pool and what is left of it per day, each fixed bill due, paid or over, and what is set aside
  for each non-monthly bill. What is left to spend is never more than the open accounts hold:
  when `leftToSpend` is below `leftOfPool`, say the plan leaves the larger figure but the accounts
  hold less, so the smaller one is what they can use. The plan runs by month: for a shorter or longer period, compare
  against the share of the month that period covers and say so.
- `get_debt_summary`: `cardStatements` says what each card's latest statement asks for, what is
  left of it and when it falls due. Name the ones still to pay with their day. A card with a
  null `dueDate` has no date on file: say so instead of guessing one. One past its day with an
  amount left may be paid and not imported yet, so ask before calling it late. `movedIn` is debt
  brought to the card from another one since that statement: name it as owed, apart from what is
  to pay now. When no plan in `plans` carries it, ask how many installments the bank bills it in.
- `get_goals`: each goal's progress, and whether the period's saving keeps it on track.
- `get_recurring_rules`: `fixedCosts` is what the bills and subscriptions that repeat cost by the
  month. Name the ones whose `priceChange` went up, with the percentage and since when.
- `get_savings_forecast` when the user asks where they are heading.

## 2a. What comes next

Skip this for a period that ended before last month.

`get_scheduled_movements`, to the end of the month unless the user asks for another day (it reads
up to about two months ahead):

- what is still to pay and to come in (`direction`), by day. An `overdue` entry passed its day and
  was never recorded: ask whether it was paid, or whether the money arrived. When its movement is
  on file under other words, offer to give the rule those words (`update_recurring_rule`,
  `matchText`), which records it and the next ones.
  An `unrecorded` one is a card payment with no movement on file, which may well be paid;
- `expectedBalances`: what the accounts hold once all of it happens, and the first day the money
  does not reach (`shortfall`). It counts nothing of the spending nobody scheduled, so say so, and
  say how many entries had no amount (`withoutAmount`);
- `refundsExpected`: money a promotion or a store still owes. Name the late ones (`overdue`) so the
  user can claim them, and offer to take back one that will not come (`update_transaction` with
  `expectedRefund` null). One that arrived leaves the list on its own.

## 2b. What they have

Only when the user has investments, or asks about their wealth or their income tax:

- `get_net_worth_history` over the period: what they own less what they owe at its start and end.
  Say how much of the change is what they saved and leave the rest as prices and exchange rates.
- `get_portfolio` for what they hold today; step 2c for how it did. `get_portfolio_allocation`
  compares the split by asset class with the one the user wants: say how far it is only when
  `targetSplit` is not null. `get_portfolio_risk` only when the user asks. Name
  positions without a price or a cost instead of counting them as zero.
- `get_income_tax_projection` when they are paid by payslip: what was withheld this year and the
  range for the months left. Call it an estimate, and say so if `scaleUnconfirmed` is true, if
  `excludedCurrencies` left pay out, or if `monthsWithoutDeductions` names a month whose payslip
  lines need a look.
- `get_tax_deductions`, when they are paid by payslip in Argentina and `reportUntil` is near or
  they ask: what they paid in the year of each deductible expense, to report to ARCA. Offer the
  `suggested` ones as a list to count or not, saved with `update_tax_profile`
  (`deductionCategories`: the category ids, or an empty list for one they do not want). A list
  replaces the one saved, so send the categories already in `counted` with the new ones. Say that
  each payment needs its invoice and that legal caps are not applied.

## 2c. How the investments did

Only when `get_portfolio` has positions, or results of ones already sold (`metrics`). Skip this
section otherwise, without mentioning it.

- `get_portfolio_performance` for the period: what the portfolio gained once deposits and
  withdrawals are taken out (`contributionReturn`), and its return against the benchmarks
  (`comparison`).
- `get_portfolio_gains`, when the user asks what is behind it: the gain since each purchase by
  asset class, sector, country, currency, exposure, broker or account (`groupBy`), with the
  instruments of each group. It runs from each purchase to today whatever the period, so never
  present it as what the period gained.
- How one segment did in the period: `get_portfolio_performance` with its key, as
  `get_portfolio_gains` gives it (for instance the key of a sector in `sectors`). It counts only
  those positions, without cash, so the segments do not add up to the portfolio's return.

- What they paid: `get_dividend_calendar` for the period, net of tax kept back. Its
  `expectedNextTwelveMonths` repeats what each position held paid over the last year, so call it
  an estimate, not payments already announced.

Say what limits a figure, in one line, when it applies:

- `firstDay` after the start of the period: the return covers from that day, not the whole period.
  `heldBeforeRecords` names the instruments held before their values were recorded.
- `estimatedPeriods` within the period: Pondus worked those days out because no account reported
  them. Name the dates.
- `positionsWithoutCost` or `soldWithoutPurchase`: the gain leaves out what those would add. Offer
  to import the missing purchases when the user has them. A null gain is unknown, not zero.

## 3. Report

Lead with three lines: earned, spent, saved, each against a usual period of the same length. Then, briefly:

- the two or three categories that moved most, with the movements behind them;
- how net worth moved, when step 2b applies;
- whether the flexible pool lasts the month, and any fixed bill that cost more than planned;
- what is still to pay this month and whether the money reaches, and refunds that are late;
- fixed costs that went up;
- goals ahead or behind;
- what the investments gained and their return, when there are any;
- anything unusual worth a look.

End with one or two suggestions the user can act on (a bill to plan as fixed or non-monthly, a subscription to
review, an amount to move to a goal). Offer to make the change; any write waits for a yes.

## 4. Loose ends

`get_setup_gaps`: mention movements without a category and accounts missing a balance, and
propose the fix. Do not apply it without a yes.

- `planning` says what is still empty: no budget (`hasBudget`), no goals, no recurring
  movements, and repeating movements Pondus found waiting for a yes or a no
  (`suggestedPatterns`: `schedule_detected_patterns` adds them, `set_pattern_status` ignores them).
  Mention each in a line and offer the step that fills it, once; skip what the user already
  said they do not want.

- `balanceChecksDue` lists balances no statement shows (a wallet's dollars) whose last check is
  over 35 days old (`due`) or that no longer match it (`drifted`: something was added on or
  before that day). Offer to check each with `check_account_balance`: ask the user for the figure
  their app shows and what the difference was, as `pondus-import` does in step 3b. Never fix one
  with `set_opening_balance`, which rewrites the account's history.

- A currency exchange recorded as a plain expense and income inflates both spending and income:
  `search_transactions` with `kinds` `income` and `expense` around the same day, and propose
  linking it with `link_movements` as an exchange.
- Transfers still unlinked (`search_transactions` with `linked: false`) may be money that went
  to or came from someone else. Ask what they were before proposing a category.
- A large payment for a vehicle, a home or another thing the user still owns is money that changed
  form, not spending: offer to add it with `create_account` and link the payment with
  `link_property_payment`. When one is sold, link the income the same way, with `sold` if the user no
  longer has it: that leaves it worth zero from that day. If the money reached no account, set its
  value to zero with `set_property_value` instead. One bought in installments cannot be linked: its
  installments stay as spending, and its value is what the user says it is worth.
- Net worth counts what the user owns at its last value (`valuedOn` in `get_setup_context`). When
  that is over a year old, say so and offer to update it with the user's estimate. It is not money
  at hand: leave it out of how long their savings last.
- To recategorize several movements at once, use `categorize_movements`.
- A movement with `parts` is split: each part counts in its own category and it is not
  uncategorized. Change its parts with `split_movement`, or give it one category again with
  `unsplit_movement`, only after a yes.
- To tag movements that belong together across categories (a trip, a move, what work will pay
  back), use `tag_movements`, after a yes; `create_tag` makes a tag that does not exist yet. A
  shared movement takes only its shared household's tags.

## Questions

For a question such as "how much did I spend on delivery this year", use `search_transactions`
with the period and the category or payee, and say how many movements the answer covers. If the
search may miss some (a payee written several ways), say so and show the variants found. For
"how much did the trip cost", use `get_tag_totals`, and `search_transactions` with its `tagId` for
the movements behind it. For "how did my stocks do this year" or "which sector gained the most",
follow step 2c.

For a question about what would happen, use the tool that works it out instead of doing the sums:

- "What if I earn less, move, buy a car": `get_scenario`, with each change stated as the user says
  it. Ask for an amount they leave out. Compare the two paths: what they save, net worth, the month
  the money runs out and when each goal is reached. Say that it averages up to a year in dollars and
  assumes no inflation, raise or return on investments. It stores nothing.
- "Can I pay everything this month": `get_scheduled_movements`, as in step 2a.
- "Is it better to pay in installments": `compare_installment_offer` with the price paying at once
  after any discount, the number and amount of the installments and when the first one is paid. Give
  the verdict and the price below which paying at once wins (`payAtOnceBelow`). Without a rate it
  uses Argentina's last inflation, so for another currency ask for one.
- "Where do I put new money": `get_portfolio_allocation` with `newMoneyUsd`, only against a target
  the user set (`save_investment_targets`, with percentages they choose).

## Do not

- Estimate a figure the tools do not give.
- Change anything without the user's yes.
- Give investment advice, or propose a target split; describe what the data shows.
