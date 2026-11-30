# A fourth approval sees nothing the first three missed

A pull request of 114 changed lines went through review with three approvals: the backend owner, the frontend owner and the chief science officer. It merged, it shipped, and it blocked a customer in production. The change looked small on screen. In the data it touched about 160 million pairs of records, and no reviewer can see 160 million pairs in a diff.

This essay is about what I did with that incident over three days, and why I undid half of it.

## The rule before

Our agents open most of our pull requests. Since last week, each one gets a risk level when it opens: low, mid or high. A script computes the level from the diff (size, number of layers touched, authentication, whether the change moves the numbers of existing customer projects). The label lands on the pull request, and the merge command reads it.

An agent reviews every pull request automatically. For two days, the rule was:

- low and mid: the automatic approval is enough to merge;
- high: the automatic reviewer posts a comment that says "this waits for a human review", and the merge command refuses until a human approves. That human is a layer owner, or me through a dedicated review session where I read the change one pull request at a time.

On top of that, a high pull request had to carry a section called "Blast radius": how many production projects the change touches, the worst one, and the totals and durations before and after.

The logic was simple. The riskiest changes get the most human attention.

## What broke

In the first week of labels, 125 pull requests got a level: 60 low, 50 mid, 15 high. I looked at the 15 high ones afterwards.

14 of the 15 received an approval from a layer owner anyway, most of them within a day. The gate added nothing to them. The owners were already reviewing, as they had on the pull request that caused the incident.

The fifteenth was mine to review. It added 2,908 lines. The automatic reviewer passed over it twice, and both times it posted the same comment: waits for a human. No human came. It sat for 41 hours. It got its approval four hours before it merged, a few minutes after I removed the gate.

On the second morning I asked an agent for a reminder job: a chat message three times a day listing the high pull requests waiting for me. It was committed at 11:25. At 11:29 I deleted it, along with the gate.

A gate that needs a reminder job to find its human was never a control. It was a queue with my name on it.

The incident did not come from a lack of approvals. It had three. It came from a reviewer having no way to see the effect of the change on real data. A fourth approval, from me, would have read the same 114 lines and missed the same 160 million pairs.

## The rule after

Three changes, all on the same morning.

1. High pull requests merge on the automatic approval, like mid ones. My review session still exists, but it is optional. I use it when I choose to.
2. The "Blast radius" section stays mandatory for any high pull request that changes customer numbers. The merge command refuses without it. This is the part that would have caught the incident: it puts the number of affected projects and the before and after totals in front of whoever reads.
3. The automatic reviewer never posts a plain comment. A review is an approval, possibly with remarks, or a request for changes. A comment that says "someone else should decide" is a verdict nobody owns. It left the author with nothing to fix and the merge command with nothing to count.

I did not measure whether the new rule prevents the next incident. One week is too short to tell. What I measured is narrower: the human gate held back one pull request out of 15, for 41 hours, and that one was the gate's only effect.

## What you can copy

If you are adding a human gate on risky changes, check three things first.

- Count who already approves. If the layer owners approve almost every risky change on their own, a gate on top of them is a second queue for the same review.
- Ask what the reviewer could not see in the incident that triggered the gate. If the answer is the effect on production data, another reader will not see it either. Make the author produce that effect as an artifact (affected records, worst case, totals before and after) and make the merge depend on it.
- Ban the non-verdict. An automated reviewer that can say "not me" will say it on exactly the changes where an answer matters.

The gate I wanted was a person. The gate that works is a number the person can read.
