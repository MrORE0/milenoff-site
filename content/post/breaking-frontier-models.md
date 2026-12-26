---
title: "Breaking frontier models"
date: 2026-11-13
categories: ["Hackathons"]
description: "What happened when we made a frontier model run a kitchen at Junction 2026."
---

A few weeks ago I had the chance to build something at Junction that was meant to *"move the centre of gravity"*, together with {{< mention name="Blagoy Simandoff" link="<https://www.linkedin.com/in/blagoy-simandoff-48416b27a/>" >}} and {{< mention name="Iliyan Muradilov" link="<https://www.linkedin.com/in/iliyancoding/>" >}}. The event was very memorable. It really shows that this is the **biggest hackathon in Europe**, so many people, and so many big names as sponsors.

Unlike the other hackathons I've been to, this one had multiple tracks and challenges, so you never feel restricted. They provided everything you could need, be it hardware, GPUs or other cloud resources. In a way it's like a small incubator, giving your idea room to truly blossom.

## The challenge

The track we picked was "*Break the Agent*" by [AfterQuery](https://www.afterquery.com/). The point was to show that **frontier models are not almighty**, and that there are tasks they are still bad at.

We had many ideas. Some of which we tried but didn't make it into the final submission, because we had to give the agent a fair chance (we can't ask it to dig a hole with no arms).

The first idea we tried was to show that models are not good at **wide search**. Wide search is the opposite of a deep dive. Instead of following one trail until you find a single answer, the agent has to gather many small pieces of information from many different places and put them together into one complete result. A simple example: "list all the CTOs of the current Nasdaq 100 companies and find me their emails". No single page has the answer. The agent has to work out the 100 companies, find the CTO of each one, and then track down a contact for every one of them.

This is where models fall apart, and it's rarely because of one hard step. It's the sheer number of small ones. Information from different sources **conflicts**: one site says a company's CTO is Alice, a news article from last year says Bob, and the company's own page lists nobody at all. The model has to decide who to trust, and often it just picks one with full confidence. Search results can also be **stale**. The Google index isn't always up to date, so the top result may describe someone who left the company months ago. Getting the current answer means digging further into other websites, and in our case into places like LinkedIn, where people actually update their roles. And with a hundred companies, a model that is wrong or lazy on even a few entries quietly skips them or fills the gap with a guess, so the final list looks complete when it isn't.

It didn't work, though. It is really hard to showcase this when you are also the one who has to build the environment the agent lives in (more on that below). We couldn't just give the model the whole internet inside it's environment and watch it fail: the internet changes constantly, so results would differ between runs, and we would have no reliable way to say what a perfect answer looks like. A fair test needs a world that we control, with answers we can check.

After a long day of trial and error we were starving and went to Subway, and that's where it hit us. How good would a model like Kimi K3 be in a kitchen under pressure, having to think and plan ahead, with the twist that the kitchen changes dynamically? Sounds familiar? Yep, that's basically **Overcooked**.

## The setup

We gave the model its own environment (a simulation of Overcooked) and a list of things it can do: move up, down, left or right, pick up an object, drop an object and cut an object. At every step it also gets the full state of the game. To keep it fair, we provided everything it needs, including time to think before its next action. The game *actually pauses* while the model plans.

To prove we hadn't just handed it something impossible, we also wrote a **solver** for each level: an optimised algorithm that picks the best moves based on the live state.

Frontier models are expensive, but luckily **Modal** was one of the sponsors and gave us credits to test with. Modal lets you run code and models on their GPUs and reach them through an endpoint, which is just a URL you send a prompt to and get the model's answer back from, so there are no servers to manage. We used it to put Kimi K3 and some other flash models to the test.

The flow was simple. We give the agent a descriptive prompt covering its task, its tools, the world it's in and the format of the responses we expect. Then we start the simulation, and every event or state change becomes another short message to the agent. Its response comes back to us, we execute it in the simulation, and we send back the new state.

## The results

The first level was quite easy, and the model **tied with the solver**. So we raised the difficulty. We gave it fewer actions, so less room to wiggle and more to plan, made the restaurant busier, and handed it orders with more varied ingredients. The scores started to differ much more. The supposedly almighty frontier models began to **crack under the load** of being a head chef.

I have to give the model credit, though. It was a hard task, and it didn't seem comfortable losing to our solver. In a couple of runs it **stopped early**, explaining that it wasn't worth its time and tokens to try to beat the solver. It was actually using all the information it had been given, namely its own score, the time left and the solver's score, to work out that it couldn't catch up after making some mistakes. This, however,  only happened once or twice.

## Takeaway

Models are **definitely not perfect at everything**, even though the AI labs and the internet hype try to frame them as something out of The Matrix. They are decent at most things, very good at some and terrible at others.

Thanks to all the sponsors for the opportunity and the great challenges. It was my first big hackathon, and it *definitely* won't be my last.

Quick note on Espoo and Helsinki, if you ever go there make sure to try the buffets, so worth for the price you pay.
