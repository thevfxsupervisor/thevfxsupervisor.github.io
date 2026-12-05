---
type: note
slug: a-cash-flow-sheet-that-ties-to-the-bank
title: A cash-flow sheet that ties to the bank
description: Raw bank exports in, a live cash-flow and runway sheet out, and every closed month checked against the bank. The checking is the part that matters.
date: 2026-12-03
tags: ai, finance, method
draft: false
---

If you let AI near a company's numbers, the test is simple: does every closed month match the bank? On the cash-flow sheet I built for my company, August, September and October all match the bank statement's month-end balance.

Many runway figures, how many months a company can keep going, sit in a spreadsheet someone updates by hand when they remember. So I built a routine that works from the source. The bank exports go in, and a live cash-flow sheet comes out, with a runway figure the partners can read.

**How it runs.** One command reads a new bank export and shows me what it would change, cell by cell, without writing anything. I read that preview, and only then run the command again to write. When a month is finished, a second command turns that month from forecast into actuals, and first shows every value it will replace. The rules that sort each bank line into a category live in one small file I can read, not inside formulas.

**The check.** If a closed month does not tie to the bank, the sheet is not trusted until it does. That one rule is the check I trust.

**Questions become choices.** When the AI model hit something it could not know, such as whether a cost was still coming, it did not guess. Each question came to me as a short card. Where I knew the answer, it went into the sheet. Where I did not, the line stayed a forecast, written down as an open question. So a guess in the forecast is on record as a guess, not an assumption nobody remembers making.

**What I have not measured.** I have not measured how much time the routine saves each month, or whether anyone made a business decision because of it. Some open questions belong to my partners, and they are marked as theirs until they answer.

**What I learned.** The old one-off scripts were the danger. Several of them wrote straight into live cells, and running one again later would have quietly overwritten real figures. They now sit in an archive with a note that says do not run.

None of this is clever. The routine is bookkeeping with a check at the end, and that check is the difference between a sheet you trust and a sheet you hope is right.

If your numbers need the same check, [contact me to discuss it](/work-with-me/).
