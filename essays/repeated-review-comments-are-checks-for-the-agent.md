# Every comment your reviewers repeat is a check your review agent should run first

Last week, four people on my team left 623 review comments on 337 pull requests in our main repository. An agent that reviews every pull request left another 437. When a weekly job grouped the human comments by pattern, three of them stood out. On 36 pull requests, a reviewer wrote some version of "revert this line and every test stays green". On 33, a reviewer found a missing value displayed as zero or as a default. On 30, a reviewer found a new constant or threshold with no source and no recorded decision.

The review agent had read all of those pull requests before the humans did. It flagged almost none of these three patterns.

## The rule before

Our setup is simple. Most code is written by agents. Every pull request gets an automated review, then a review from the owner of the layer it touches: the backend owner, the frontend owner, and the chief science officer or the data owner when a formula or a reference value changes.

The automated review follows a long instruction file, and two of the three patterns were already written in our conventions. The rule that unknown data must never read as zero had been in that file for months. So had the rule that a new threshold needs a source.

The test pattern was handled by a claim. Our pull request template asks the author to write which guards were mutation-checked, meaning reverted to confirm a test fails. Agents filled in that line. The review agent read it and moved on.

## What broke

A rule that the review agent knows is a different thing from a check that the review agent runs.

The agent knew that missing data should not read as zero. Spotting it means looking at each added line that falls back to zero, an empty list or a default, and asking whether a user will see that value. In a diff of several hundred lines, the agent read for intent and missed the mechanics. The humans had each been burned by the same bug before.

The test claim failed differently. A line in a description that says "mutation-checked" costs nothing to write and nothing to believe. Nobody had reverted anything. The humans found out by doing the revert themselves, on 36 pull requests, and writing the same comment each time.

Every one of these defects was caught before merge. What it cost was the attention of the scarcest reviewers on the team, spent on the most mechanical part of the job, writing the same sentence again and again.

## The rule after

The weekly job now does two things with a repeated human comment. It counts it, and if it crosses a threshold, it turns it into a step in the review agent's instructions. Each step is something the agent executes, written so it cannot be skipped by reading.

- Missing data read as an answer: the agent greps the added lines for the usual fallback forms (null coalescing to zero or to an empty value, unwrap with a default, a warning log on a fallback path, a silent filter). It reads each hit in context. A value that is displayed, summed or stored and falls to zero when the data is absent becomes an important finding.
- New constants: the agent lists every new named constant or threshold in the diff. Each one must cite a source or state in plain words that it is a team convention with no published source, and a first-time choice must appear in the list of decisions to ratify, with the alternative that was rejected.
- Guards: when the branch is checked out, the agent picks at most two guards the diff adds, removes or inverts each one, and runs the tests that cover it. If the tests stay green, that is an important finding. If running the tests is too slow, the agent says so in one line instead of trusting the claim.

The same pass fixed a fourth pattern, about format. The backend owner folds the detail of 113 of 115 reviews under a collapsible block, the frontend owner 154 of 172, the agent 1 of 135. Its reviews now put the verdict in 500 characters and fold the rest.

These changes are one day old. I have not measured whether the human reviewers now write fewer of these comments. My hypothesis is that the three counts drop by half within two weeks, and that the comments that remain will point at the next pattern.

## What you can copy

1. Export your review comments for a week and group them by what they ask for. You will find a short list of sentences that your best reviewers type over and over.
2. For each one, ask whether a rule already covers it. If it does and the comment still repeats, the agent needs a procedure to go with it: a search, a command, a mutation.
3. Never accept a claim of verification as a substitute for the verification. If the template asks for "mutation-checked", the reviewer runs one mutation.
4. Keep the evidence next to the change. Each new step cites its count and two real comments. When the count reaches zero, the step can go.
