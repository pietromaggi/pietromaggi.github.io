---
ref: devlog-ep01
layout: devlog
title: "Episode 1 – The book that leaves home"
lang: en
permalink: /devlog/en/ep01-the-book-that-leaves-home/
description: "BookTrail dev log: how a one-line goal became an MVP, and what stayed out."
---

# Episode 1 – The book that leaves home

_BookTrail dev log · Step 1 of the system design framework: requirements · ~8 min read_

> **In this episode:** how a one-line goal became an MVP; three ways to score a feature; the one question that decides what's in and what's out; and how I'll find out if it works.

---

## A copy of *I promessi sposi* in Pavia

The first book ever registered on BookTrail's production server was an old copy of *I promessi sposi*. City: Pavia. Distance travelled: 0.0 km. Readers: 0.

On the map it's a single dot, and it's the most important dot of the whole project. BookTrail exists for that dot to move: someone picks up the book, logs where they found it, and the owner sees a line appear on the map. Then another. Then another.

That dot arrived a couple of weeks later. The story starts on a Monday night, just before midnight, with a goal that was badly defined on purpose.

## The question

**What goes into the first version of a product, and what stays out?**

## One line and two constraints

This is the brief I started from (only the typos fixed):

> Goal: create a book sharing app.
> - implement at least one distinguishing feature that similar apps do not have
> - implement a "follow the book around the world" style of site

It's a training project, but I decided to treat it as a real product: real people would use it, and new features and constraints would keep arriving. That single decision shapes everything that follows. A demo has to *work once*. A product has to *keep working while it changes*.

A word on tools, once and for all. I build BookTrail with an AI coding assistant. The frontend is entirely AI-built. The backend is written in pairs with the AI, and I review it, run it and own it: if it breaks at 3 AM, it's my problem, not the AI's. This log is about the part the AI can't do for me: deciding what to build, why, and how to tell if it was the right call. If you're looking for someone who types every line by hand, this isn't the log for you. If you care about judgement, trade-offs and evidence, welcome aboard.

With a goal this vague, the worst move is to start coding. So the first deliverable wasn't code. It was a **list of candidate features, each with a score**.

## Three lenses on a feature

The first list had 14 features, scored from 1 to 5 on **impact** and **difficulty**. Almost everything scored 4 or 5 on impact, and when everything is important, the score stops helping you choose. So I split "impact" into three questions:

| Lens | The question it answers | What it drives |
|---|---|---|
| **Impact** | Does it solve the user's core need? Without it, does the app feel broken? | Whether the product makes sense at all |
| **Wow** | Is it surprising the first time? Will people show it to a friend? | First impressions, word of mouth |
| **Stick** | Does it bring people back after weeks and months? | Retention |

Some of the results:

| Feature | Impact | Wow | Stick | Difficulty |
|---|---|---|---|---|
| Book passport (unique code + printable QR label) | 5 | 3 | 2 | 2 |
| World journey map | 5 | 5 | 3 | 3 |
| "Your book moved!" email alerts | 5 | 3 | **5** | 2 |
| Privacy-first location (city level only) | 4 | 1 | 1 | 2 |
| ★ Time capsule (a sealed message that opens after X km or Y readers) | 4 | **5** | 4 | 2 |
| ★ Page-anchored, spoiler-safe notes (readers leave notes on a page; the next reader sees them only on reaching it) | 5 | 5 | 4 | **4** |

_★ = not offered by similar apps, as far as I know._

The interesting part appears when you compare the columns, not just the totals:

- **Email alerts** score low on wow (nobody shows off an email to friends), but top marks on stick: they're what brings people back.
- **The time capsule** gets the highest wow score for one of the lowest difficulty scores: the cheapest way to surprise users.
- **Privacy-first location** scores 1 on both wow and stick. Users never notice it, yet their trust depends on it.

**The concept:** a single "priority" number hides *different kinds* of value. Separate lenses make the argument explicit: "we're building this to bring people back" is a sentence a team can discuss; "it's a 4" isn't.

## The knife: does the core loop break without it?

Scores put features in order, but they don't tell you where to cut. For that, two definitions help:

- **MVP** (minimum viable product): the smallest version of a product that still lets real users do the one thing it's for. Its goal is to learn, quickly and cheaply, whether it's worth building more.
- **Core loop**: that one thing, written as the sequence of steps a user repeats. For BookTrail it looks like this:

![BookTrail's core loop](/devlog/img/ep01-core-loop.svg)

Then every feature faces the same question: **does the core loop break without it?**

| Feature | MVP? | Why |
|---|---|---|
| Book passport | ✅ In | No code, no tracking. Cut down to a generated code and a printable label. |
| Journey map | ✅ Simplified | It's the "follow the book" constraint. Pins and lines on a free map, no animation. |
| Log "found here / released there" | ✅ Simplified | The core action. City, date and a short note; photos can wait. |
| Moved alerts | ✅ Simplified | The reason to come back. Email only, no push notifications. |
| Privacy-first location | ✅ In | Almost free from day one, expensive to retrofit. |
| ★ Time capsule | ✅ In | Covers the "distinctive feature" constraint at the lowest cost. |
| ★ Page-anchored notes | ❌ Version 2 | The strongest distinctive feature, but too hard for a first version. |
| Moderation | ⚠️ Minimal | A "report" button and an admin "hide" action. Nothing more. |

**"Expensive to retrofit"** is the best argument for putting something unglamorous into an MVP. Store exact GPS positions for a year, then decide to protect privacy, and you have a year of sensitive data to clean up. BookTrail stores only a city name and coordinates rounded to about 1 km, from the very first row.

Then there are the **enablers**: user accounts, the book page that opens when you scan the QR code, a home page. Nobody calls them features, yet nothing works without them. Put them on the list.

## One decision I'd challenge

Among the early choices (web first, English interface, the owner picks whether the capsule opens by kilometres or by readers) one deserves a second look: **everyone needs an account to log a book.** The recommendation was to let finders log anonymously; I chose accounts for everyone, for less spam and a simpler model.

Today I'd challenge it. What if a stranger finds the book? They're the person the whole loop depends on, and the one with the least reason to bother. Asking them to sign up first is one more reason to give up. And since BookTrail went online **invite-only**, they can't even sign up: they can see the book's page, but they *can't log it*.

I'm keeping the decision, deliberately: the first users are friends. But it's written down as a known risk, with the event that will force me to revisit it: the first book found by someone outside the circle.

## How will I know if it works?

An MVP is an experiment, so decide how to measure it **before** the results arrive.

BookTrail has **no analytics** by design, but it doesn't need them to start: every step of the core loop already leaves a row in a table. A few SQL queries tell me whether books get found by someone other than their owner, whether people use the time capsule, whether they come back in the following weeks.

Those rows record what **happened**. They're silent about what **didn't**. If a book's last entry is three weeks old, the table can't tell me whether it's sitting on a shelf, whether someone found it and didn't bother to log it, or whether they tried and gave up. Yet those missing steps are exactly where the loop breaks. And with ten invited friends, even the numbers that do exist are too few to mean much.

That's why I'll also talk to the users: five short chats, in person or on the phone, built around one question: *"What did you do the last time you had the book in your hands?"* Asking about real events, not opinions ("would you use…?"), surfaces the steps the database never saw: the label nobody noticed, the sign-up that felt like too much effort. The data says *what* people did; the chats say *why*, and what they didn't do.

## Critical look

- **The lenses were scored by one person.** Wow and stick are guesses until real users arrive; I'll score them again after the first feedback.
- **The biggest risk isn't technical.** It's whether a stranger bothers to log a book, and an MVP tested by friends only partly answers that.

## Takeaways

- Before coding a vague goal, **list and score** the candidate features. Writing it down is the cheapest kind of design.
- Use **separate lenses** (impact, wow, stick): they turn "it's important" into an argument.
- Cut the scope with one question: **does the core loop break without it?** Then list the **enablers**.

## Next episode

So the MVP was scoped, built, and working on my laptop. The copy of *I promessi sposi* was ready to leave home. One last question stood between the laptop and the real world, and it was far less romantic than maps and time capsules: *how many people could I actually invite?*

I estimated the capacity of the whole system and measured it with a load test. The limit wasn't the server, the database or the network. It was a quota of **300 emails a day**.

**Episode 2: 450 users and an email quota.**

_What would you have cut from this MVP that I kept? Tell me in the comments._
