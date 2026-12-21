+++
title = "On the Island of Misfit Toy SaaS Projects"
date = "2026-12-20"
tags = ["web", "software", "llm"]
categories = ["general"]
authors = ["mike"]
description = "With everyone writing SaaS now, I thought I'd share tips for keeping SaaS alive"
+++

![Misfit Toys](/img/IslandOfMisfitToys.webp)

Christmas is nearly here, and I've been reflecting on what's gone on over the past year. As I often do, I reflect even more, and I start thinking about what I've done, learned, and failed at as a software developer. 

Most of the projects I start, I abandon. Very few of the projects I've made are being used or consumed right now. I used to be ashamed of this, but I've come to realize it's neither good nor bad. Like so many things, it depends on what it leads to. That abandonment can lead to anything ranging from more time to focus on the Next Great Thing, all the way to losing confidence in oneself due to admission of failing.

Of course, everyone wants to shoot for abandoning *nothing*, and finding a home for everything. Much like the misfit toys in [Rankin and Bass's Christmas special](https://www.youtube.com/watch?v=lXhArlbBQ2k), trying to find a "home" for a misfit toy (your SaaS) is well-intentioned. But ensuring every single SaaS attempt has a "home" is unrealistic. I'd argue that abandoning a certain amount of one's own work is a natural part of the creative process. Preventing the creation of any misfits can lead to either analysis paralysis or not making anything at all.

Why am I reminded of these abandoned projects? Because everyone is now vibe-coding their own SaaS, at a much higher pace than I did when I was learning in the pre-ChatGPT days.

While [many are concerned with the security implications of doing it this way](https://soladipupo.substack.com/p/the-vibe-coding-graveyard-what-happens#:~:text=Six%20to%20twelve,appears%20to%20work.), other studies point to a high risk of abandonment.

[This one suggests only 3.4% of vibe-coded apps are being used after 1 year, but doesn't disclose how they determine if a project is considered "abandoned"](https://shipsquad.ai/blog/vibe-coding-graveyard).

[Another study](https://www.xda-developers.com/most-of-flathubs-ai-generated-apps-were-abandoned-within-months-study-finds/?via=dailydev) has a stricter criterion for abandoned projects, but it's perhaps too strict, and marks a project as abandoned if there's no major updates after just 3 months.

I can't help but think these studies are rooted in a more general, anti-AI zeitgeist. LLMs disrupted the traditional "moat" of SaaS, along with the professionals who built them. It's only natural that there will be some pushback against this disruption. Personally, I think LLMs have leveled the playing field for SaaS creation, and along with that, could facilitate a move away from bigger cloud providers and let's say, "Big SaaS". Admittedly, I have some bias here - I'm very concerned about the increasing concentration of our society into a handful of cloud providers, and within that, a small number of SaaS providers. Anything that puts "regular" users back in the driver's seat, including the freedom to build small tools for themselves, is a move in the right direction.

With all that said, here's why my hard drive ("island") becomes full of "misfit toys": 

{% listicle() %}
#### 1. They rely on a vast, yet fragile supply chain

![Node modules](/img/node-modules.jpg)
![Python dependencies](/img/python_environment.webp)

If I try and `git clone` one of my many projects on [my github](https://github.com/mikebelanger?tab=repositories), I suspect most wouldn't run. At least, they wouldn't run without some troubleshooting.  After doing an `[npm/pip/cargo/shards] install` , I'd almost certainly be greeted with a strange error about using the wrong-module-version-blah-blah-blah. Now, part of this is on me for not maintaining it, part of this is on the ecosystem for moving out of sync with each other.

The root of this issue is what is called the "supply chain". In our context, that means code that your software references to build its code. Most devs call them `dependencies`. I'd argue the higher amount of dependencies in a project can lead to a higher risk of it breaking/not upgrading down the road.

#### 2. They were hard to understand (even when I wrote it)

At different points in my career, I really wanted to be a developer who used a "sophisticated/cool" language. At one point, that meant [Clojure](https://clojure.org). During the pandemic, I put a concerted effort into learning [Rust](https://rust-lang.org). Partly, this was due to me wanting to learn "The Next Big Thing" in hopes of improving my job prospects.  It was also due to my inability to distinguish between technological sophistication vs technological liability.

In practical terms, that meant `cd`'ing onto a project one weekend, and immediately being overwhelmed by Clojure's lispy syntax `(((())))` all over the place. Even if I managed to match parenthesis correctly, I'd be met with some gnarly JVM stack-traces once the code compiled. It meant trying to refactor a function using Rust, and immediately trying to remember how to create a lifetime specifier, or their weird lifetime elision rules. There's usually a cargo feature I would need to learn. This all leads to what some studies call a [lower sense of ownership of software](https://arxiv.org/pdf/2611.31217), and it's a strong predictor in how likely someone will continue using their software just seven days after they create it.

That isn't to say those languages don't have their advantages, but it's important to understand they come with their own set of disadvantages too.

#### 3. The problem it solved wasn't painful enough

Truth be told, many of my original repos on GitHub were either academic projects, or weird artsy ones. I don't regret doing them, but a byproduct of those projects is not thinking about practicality as a day-one requirement. Most of the SaaS you see out there has one thing implicit in making it: it's saving someone time/money/preventing something bad from happening. Soon after I tried making those apps, I was met with a grim reality: the project I had in mind was too labor intensive for what it was going to solve.

#### 4. It was trying to prove something to someone else

This one is a bit harder to address. I've absolutely spun up projects because I thought proving x-y-z would impress a recruiter or hiring manager at some hot job.

This isn't necessarily a bad thing, but there's lots of trade-offs that frequently come with doing this. Whatever the latest tech that recruiters have been told to look for is, understand that it will constantly change. Constantly trying to keep up with the latest cool-new-tech can let you keep your finger on the pulse, but it can lead to burnout, too.

{% end %}

#### How to ensure your current SaaS isn't Another Misfit Toy

So how can you (or your AI agent(s)) avoid making more misfit toys?

{% listicle() %}

#### 1. Simplify your supply chain, or at least understand it

Before you find that shiny-new-JS-library-with-the-cool-thing, inspect its `package.json` on GitHub. Figure out how many transitive deps are going to be pulled into that new-rust-project-you've-been-meaning-to-try. Or ask your agent to. Either way, make sure you know how many parts are involved, and who's responsible. If lots and lots of people are responsible, that isn't necessarily bad, but understand that there will be a diffusion of responsibility (nobody feels in charge) if/when it all breaks.

Other ways of simplifying your stack involve not changing dependencies at all, but keep them contained. Create an OCI-compatible image with all your deps on it, and use that as your dev environment. I'm still wrapping my head around [dev containers](https://containers.dev/)/[dev pods](https://devpod.sh/), but I'm impressed by their ability to speed up the creation of dev environments as well.

Probably, many of you aren't too concerned about this, because AI-coding tools can fix loads of this stuff much faster. My experience with these tools thus far is, they don't read that "deeply" into the supply chain unless they're instructed to, and I'm guessing you'll burn lots of tokens in getting them to do so. So preventing this from happening will save you either a headache or your token budget.

#### 2. Use tech you can easily understand

When choosing tech, remarks like "X isn't cool, but it delivers" or "Y isn't pretty, but it gets the job done" point to something important. When devs start describing tech like it's a used Chevy, that's a good bet to keep it. It's not `<sophisticated-tool>` that you should choose.  More often, it's the `<tool-you-recognize-as-not-pretty-but-still-effective>` that you should keep using. Avoid that new tech upvoted on Hacker News, and stick with the one you *actually know*, and can easily read it after not looking at the codebase for a few months.

#### 3. Keep asking yourself how much this app will improve your life

I'd argue this one is less for the vibe-coding "casual" developer, and more for the "traditional", I-learned-to-code-before-2025 developer. Ask yourself how much better your life/work will be with this tool. And as you go through the project, keep asking it. If the answer starts looking like "no", then go ahead, ship it off to misfit island.

#### 4. Only prove things to yourself

I don't want to sound like I'm demonizing recruiters, but understand their criteria are a moving target. Proving you know React sounds great, until the company decides it's going with Angular/Vue instead. Showing you know AWS is a useful cert, but remember that there are companies using GCP.

The one person whose interests you know best is, well, you. So go ahead and prove things, but make sure those things are things you're genuinely interested in. Otherwise, you're spending your time proving something to someone who may very well change their mind. And honestly, one of the most underrated motivators for project completion is your own curiosity.
{% end %}

Anyways, I hope either you, or your agent considers the above when making your next idea. Let's all hope 2027 continues to create new toys, and hopefully, abandon very few!
