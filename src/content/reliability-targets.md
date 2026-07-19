# THE MORNING NOTHING HAPPENED

At 2:13 AM on Saturday morning, one of our developers made the sort of mistake that is liable to take down prod.

Prod didn't actually go down, but he still spent the entire weekend fixing it, because our deployment pipeline _did_ go down. As long as his code was live, no other developer could make changes. He didn't want that kind of shame, so he worked until it came back up.

On Monday morning, I explained how he could have prevented this: 

- nothing new after 2
- nothing more after 4
- read only friday

Or, in layman's terms: you don't ever deploy a feature / major change after 2PM. You wait til the next morning and start fresh. You don't ever deploy a minor bugfix after 4PM. If something goes wrong, you'll be working until evening.

And you don't deploy ANYTHING on Friday. That rule is less strictly enforced -- it's really "you don't deploy on Friday unless a Lead Engineer (or higher) explicitly signs off on it." Sometimes you need to write code on Friday, but most Fridays, you need to write documentation. You need to collect your thoughts. You need to close out tickets. You need to talk to finance about buying more stock options. Your desk is filthy -- you need to scrub it.

---

The developer was ashamed of his mistake. I wasn't. I considered it a serious win.

The key differentiating factor between a Junior Engineer and a Staff Engineer is that the Staff Engineer has taken down prod more times than the Junior Engineer has logged into it.

Before your career is over, you're going to make a careless error and crater the database. You're gonna lose 10+ terabytes of videos. You're going to wipe a git tree.

---

But when you do, nothing will happen. PagerDuty will not wake your boss up. The CFO won't even notice a blip on the Sales dashboards. For the most part, the system stayed healthy.

That's what we mean when we guarantee 99.99% uptime. That's one hour of unscheduled downtime per year. Total. People write buggy code every day. People try their level best to take down prod twenty times a year.

You can't. Hell, neither can I. To really break shit, I'd need two other engineers to get on an airplane so we could authenticate into the extra-serious break-glass recovery steps. As a Principal Engineer, that's the design spec for prod. It does not go down, even if you try.

I'm not trying to build reliable systems. I'm trying to build the next cohort of Principal Engineers. They're going to need to break prod a thousand more times before they're ready. Our junior's got one more under his belt. I gave him that experience _on purpose_. 

Because I'm not the sort of greybeard who will interrupt a junior when they're making a terrible mistake. I'm the sort of engineer who built guardrails five years ago so the junior has a safe place to learn.

The morning nothing happened was two days after prod should have gone down. That's when I explained, "You broke it, and you fixed it. You worked through the weekend to accomplish that. That's exactly the sort of behavior that gets you promoted. I hope it happens again. Just not on read-only Friday."
