# How I work with AI agents

I build software with AI coding agents: Claude Code, Codex, Cursor and Antigravity. They are fast, and they can be wrong with complete confidence. So I put my trust in the process around them: a change is written down, approved and tested, and anything beyond a small edit is then read by a second agent that did not build it.

This page is the public summary. The full version is private: a working agreement that every agent reads at the start of a session, with the scripts that enforce it.

## Who does what

| Role | Job |
| :--- | :--- |
| **Me** | I decide what gets built, in what order, and when it is done. |
| **Builder** | Writes the brief, then the tests, then the code. |
| **Reviewer** | A fresh agent with no part in the build. It reads the brief before I say go, then checks the change against it and tries to break it. |
| **Overseer** | A third agent, called in when the stakes are high, or when builder and reviewer still disagree. I can overrule it. |

## The path of one change

1. **Brief.** Before any code, the agent explains the change in plain language: the goal, what it touches, the risks, the tests it will write first, and how we will know it is done.
2. **Go.** I say go, in words. Silence or enthusiasm does not count.
3. **Build.** The tests come first and have to fail for the right reason. Then comes the code, on its own branch. New ideas go on a list, not into the branch.
4. **Checks.** Formatting, types, tests, security and a production build run on the exact commit. A pass on one machine is evidence. The pipeline gives the verdict.
5. **Review.** Findings come back as one numbered list. Each one says where it breaks, how to trigger it, what it costs, and the smallest fix.
6. **Fix.** Show the failure first, then the same check passing.
7. **Ship.** Green checks and a clear review merge the change. If it touches money, sign-in or other people's data, it also waits until I have read the review.
8. **Close.** The report says what changed, what proves it, and what is still open. Nothing temporary stays behind.

## What it looks like

A brief:

| Brief | Receipt after payment |
| :--- | :--- |
| **What** | Email a receipt after each payment. |
| **Why** | Buyers keep asking support for one. |
| **Proof** | One payment sends one receipt, a failed payment sends none, and a retry sends nothing new. |
| **Risk** | The payment provider may report the same payment twice. |

A finding from the review:

| Finding 1 | A retry sends the receipt twice. This blocks the merge. |
| :--- | :--- |
| **Where** | The code that handles the provider's payment report. |
| **How** | The provider repeats the report after a timeout, and nothing records that the receipt has gone out. The retry test promised in the brief was never written. |
| **Cost** | The buyer gets two receipts for one payment. |
| **Smallest fix** | Write the missing test. Record the receipt with the payment, and send nothing if one is already recorded. |

The example is invented. The format is the one I use. For a real one, see [this pull request](https://github.com/Sina-Amare/premshop/pull/59): four review findings I chose to fix, one commit each, then four more commits after a follow-up audit.

## Rules that earned their place

A rule is added only after something has really gone wrong, and it becomes an automatic check wherever it can.

- **Green tests are not a working system.** Email, payments and the interface are proven only in real use.
- **Prove the check.** A test that should catch a bug has to fail when the bug is put back.
- **Look at it.** Anything visible is checked at phone and desktop width, with real content, before it counts as done.
- **A backup is a restore you have done.** A copy that was never put back proves nothing.
- **An agent remembers nothing.** Plans, decisions and open questions live in files that every agent reads.
- **Match the care to the risk.** A wording change gets a quick read. A payment flow gets the deep review.
- **One step at a time.** A long stretch without supervision multiplies its own mistakes.

## Where I use it

My own business, [PremShop](https://github.com/Sina-Amare/premshop), is built this way. It is an online shop, live at [premshop.ir](https://premshop.ir), that handles orders, payments and other people's account details. Between October and December 2026 it merged more than 150 pull requests, [every one with green checks](https://github.com/Sina-Amare/premshop/pulls?q=is%3Apr+is%3Amerged). Its main branch refuses a merge while a required check is red, and that includes mine.

[Back to my profile](https://github.com/Sina-Amare)
