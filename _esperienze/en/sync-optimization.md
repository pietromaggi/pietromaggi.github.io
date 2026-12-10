---
ref: exp-sync
layout: experience
title: From forty minutes to a few seconds
category: Application optimization
summary: A focused change to a synchronization mechanism, using information the system already had.
order: 1
featured: true
before: 40 minutes
after: A few seconds
---

## The context

A Liferay platform allowed a central editorial
team to define reference pages, which were then
distributed to the sites managed by the individual
local teams for content translation.

Under load, the synchronization process
took about forty minutes.

## The analysis

Looking at the synchronization mechanism,
I noticed that page collection involved
the entire set of content, regardless
of the changes actually made.

The data structure already contained the
timestamps needed to identify the differences.

So there was no need to redesign the process
as a whole.

## The intervention

I changed the page collection mechanism,
moving from a full selection to a selection
of the differences only.

The change was implemented as a custom
OSGi module, intervening in a focused way
on the platform's behaviour.

## The result

Synchronization time went from about
forty minutes to a few seconds.

Changes made by the central team became
available to the local teams practically
in real time.

## The reflection

Before looking for a more efficient way to perform
a task, it's worth asking whether it really
needs to be performed at all.

In this case, the improvement didn't come
from introducing a new technology,
but from a better understanding of the existing
system and of the information it already held.
