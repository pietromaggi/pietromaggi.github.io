---
ref: exp-search
layout: experience
title: Designing a system that can evolve
category: Architectural design
summary: Integrating new information sources into a search system without changing its overall architecture.
order: 2
featured: true
---

## The context

A search system had to integrate content
from heterogeneous sources: articles, documents
managed by a CMS and content coming
from social networks.

The goal was to allow new sources to be
integrated without changing how the system
worked as a whole.

## The design choice

I defined a common interface to represent
the data, separating information gathering
from indexing, search and presentation.

Elasticsearch was used as the search
engine, relying on its native replication
features in a three-node production
setup.

The index could be updated
through scheduled jobs, keeping incoming
traffic under control, or on demand
through a REST API.

Presenting the results followed
the same principle: a common data model
and specific rendering for each
type of content, handled
by a JavaScript plugin.

## The result

Integrating a new source required
implementing one endpoint and one
rendering template.

It was enough to deploy these new components,
without redesigning or redeploying the whole system.

## The reflection

Designing for evolution doesn't necessarily
mean anticipating every possible
future need.

It means recognizing what can change,
separating it from what stays stable
and making change as simple as possible.
