---
mdx:
  format: md
---

# Verification: can this result be trusted?

A check that passes and a check that cannot fail look the same from outside. So before you believe a result, yours or another agent's, ask one thing:

> **What would this check have said if the thing were wrong, and could it have said so here?**

If the answer is "the same", the result proves nothing. Every rule on this page is that question asked of one place where it has gone wrong. None of them is caught by reading the work again more carefully.

## "I could not check" is never reported as "it is fine" or "it is broken"

- **A check that could not be made fails the run.** A line saying "not proven" beside a passing result is read as a pass.
- **A check that was skipped did not pass.** Read which checks ran, not the exit code.
- **An error is not an answer.** "No such file" from the check means the check is broken, not that the thing it tests is.
- **A command that finds nothing to do and exits 0 has not succeeded.** Say what it matched.

## When you break something to prove a check catches it

1. Break it.
2. **Read the fault back from where the code under test reads it.** A value set outside a container, a setting the command rewrites before using it, or a path the code never reaches, breaks nothing.
3. Only then run the check.

Write step 2 into what you hand to a verifier, with the output it must show. A new check is trusted only after it has been seen to fail on the broken version.

## Test the thing that runs

- **Merged is not released, and released is not running.** Name what you tested: commit, version, image tag. Before grading a fix, confirm that the thing under test contains it. This is usually one command.
- **The code under test must be the code doing the work.** Installing the old version to start an update tests the old updater.
- **A passing run on the wrong commit looks the same as one on the right commit.** Read which revision the run used, not when it ran.
- **After a merge, compare what landed with what was checked.** A rebase or an extra file changes it.

## Is it the right thing you looked at?

Name the thing your claim is about. Name the thing the outcome depends on. If they are not the same thing, you have not checked what you think.

- **Present is not used.** A name found in a file does not show that the behaviour can be reached. Run it.
- **A label is not the data it describes**, and a file in the repository is not the file on the machine.
- **A number belongs to what it was measured on.** Give it with the build, the machine and the date.
- **One sample of something with several things behind it is a chance, not a result.** Say that it is mixed; do not report the one answer you got.
- **A check before the test must not use up what the test measures.** Prefer a check that looks to one that acts.

## Before you hand over a result

- Would it differ if the thing were wrong? Say how.
- What exactly was tested: which commit, version, machine?
- Did every check run, or were some skipped?
- **What did you measure, and what were you told?** Mark each, with who measured it and when. A reader cannot tell them apart unless you do.
- What could you not check? Say it in the result, not below it.

## A trial day

When a fleet is run for a day to show it needs no hand, the rule is simple:
- **Any hand that keeps the fleet working is a fault.** Record it with its time and why, and get the person's yes before you act.
- **A fault in the program under test restarts the day,** after its fix.
- **A fault in something else is noted, and that part is checked again after its fix.** For example, an agent program's own updater.

## Builder and verifier

Where one agent builds and another verifies, the verifier's work is not to run the steps. It is to establish that the steps could have failed. A verifier that refuses a request which could not have produced a valid result has done its work.
