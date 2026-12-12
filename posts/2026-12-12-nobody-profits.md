---
title: An economy where nobody profits from selling you anything
description: What if every payment were burned instead of collected? Nobody would gain from persuading you, and the only reason to use something would be that it's good. A design for rewarding the value people actually create.
tags: economics, incentives, ai, blockchain
draft: false
---
Years ago I asked myself a simple question: how could I create the most value in the world?

The answer I kept coming back to wasn't a product. One person, however productive, is still one person. The most value I could create would be a way for everyone else to create the most value they can. That isn't an engineering problem. It's an incentives problem.

And our incentives are broken in two well-known ways.

## The two holes

The first is the **free rider problem**. Things that benefit everyone don't pay. Open source runs most of the world's software, and the people who write it mostly get nothing. Research on a disease that affects a few thousand people is worth a lot to them and almost nothing to a market. Anything whose value spreads out to everyone gets underfunded, because nobody can charge for it.

The second is the **tragedy of the commons**. You can profit from a shared resource while the damage lands on everyone else. The reward is yours. The cost isn't.

There's a third problem we've learned to live with. Whoever sells something profits when you use it, so they have every reason to push it on you: ads, persuasion, dark patterns, lock-in. And whoever sells you something profits again when you buy it a second time, so there's a reason to make it break: phones that slow down after an update, printers that refuse third-party ink, appliances built to last just past the warranty. Planned obsolescence isn't a bug in the market. It's the market doing what it pays for. A good part of the economy is effort spent getting you to use things and buy them again, not making things worth using.

## The loop

Here's the design I've been thinking about for years.

Anyone can contribute to a service the network offers. Start with something fully digital, like an encrypted file storage service. One person writes the sync engine, another the interface, another the upload app. It's open source, except the loop closes: each contribution gets paid in coins minted for it, in proportion to the value it adds. Ideas are registered with commit and reveal, the same trick blockchains use against front-running, so nobody can copy your work and publish it first.

People, voting together, set the prices of the services. A basic tier can be free. The rest is paid, but only in the coin that was minted for the people who built it.

Then comes the detail that makes the whole thing work: **when you pay, the coins are burned.** They don't go to a company, a foundation or a treasury. They disappear.

Nobody profits from a sale, so nobody has a reason to persuade you. No ads, no growth hacks, no lock-in. Nobody profits from a replacement either, so nobody has a reason to make things break. Something that lasts creates more value than something that doesn't, and value is the only thing that gets paid. The only reason to use the service is that it's useful to you. Work gets rewarded when value is created. Consumption destroys the money. The loop is closed: work, reward, use.

## The hard part is the judge

All of this depends on one thing: who decides how much a contribution is worth?

Valuing work is often more expensive than the work itself. That's why it never scaled. Committees are slow, and votes turn into politics.

AI changes that. A model can read a contribution, compare it with everything that already exists, catch plagiarism and estimate the value it adds. It can also weigh the damage it causes. If harm outweighs value, no coins are minted, and exploiting the commons stops paying. Public goods get rewarded for the value they create, whether or not anyone can charge for them.

But a judge you can't check is the same problem I wrote about in my [first post](/posts/hack-and-lawsuit/): a black box deciding what everyone gets. An AI judge only works if its answers are verifiable. Anyone has to be able to rerun the decision and prove it wrong when it is.

That's why I'm building Kanonic. It runs a frontier open-weights model, Kimi K3.1, so that every run gives exactly the same answer on any machine. If someone publishes a wrong answer, anyone can prove it wrong, and a referee can settle the dispute without trusting either side or even holding the model. That turns an AI's judgment into something a blockchain can rely on, and it's the missing piece for a judge like this one.

## What it won't be

It won't be perfect. People will try to game the judge, as they game every system. The value of a contribution often only shows up years later. And the coin needs a rule tying how much gets minted to how much gets burned, or it turns into inflation.

That's fine. It doesn't need to be perfect. It needs to be better than what we have now, and the bar is low. Today the economy pays the most to whoever is best at making you buy, and almost nothing to whoever fixed the library your bank runs on.

Imagine an economy where the only way to get paid is to make something useful, and the only reason to use something is that it's good.

If you want to help make this real, whether by building it, testing it or poking holes in it, write to me at [dm@rafaelwerlang.com](mailto:dm@rafaelwerlang.com).
