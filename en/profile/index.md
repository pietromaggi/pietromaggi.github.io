---
ref: profile
layout: default
title: Profile
description: My professional path, the curiosity and the principles that guide my work as a software engineer.
---

<p class="eyebrow">Profile</p>

# About me.

<div class="accent-line" aria-hidden="true"></div>

<div class="profile-intro">
  <div>
    <h2>Curious, by profession and by nature.</h2>

    <p>
      I am a freelance software engineer with
      25 years of experience in designing,
      building and evolving applications.
    </p>

    <p>
      I combine development work with technical
      training and mentoring, helping developers
      acquire method, autonomy and the ability
      to make critical choices.
    </p>
  </div>

  <div class="profile-photo">
    {% assign photo = site.static_files | where: "path", "/assets/img/profilo.jpg" | first %}
    {% if photo %}
      <img src="{{ photo.path | relative_url }}"
           alt="Portrait of Pietro Maggi">
    {% endif %}
  </div>
</div>

---

## Where it all started

I was eleven when I saw my first video game
on a home computer my brother had bought.

I wanted to create *that*.

Not just video games: I wanted to understand how
it was possible to move those things on the screen,
to bring them to life.

That curiosity stayed with me through
technical school and engineering university.

I fell in love with mathematics, always looking
for new points of view to explain things to myself,
understand them and remember them.

Optimization algorithms, operating systems,
robotics: every new piece of knowledge opened
up further possibilities.

Today, after 25 years in the profession, that curiosity
is still here. The desire to understand the world,
technology, people and myself.

And maybe, sooner or later, to write a video game
for the 6502.

---

## My path

I graduated in Computer Engineering
at the University of Pavia.

Throughout my career I have mainly worked
on enterprise Java applications, architectural
design, system integration and evolutionary
maintenance.

Working on existing systems taught me
how important it is to understand software
before changing it.

In recent years I have devoted a significant
part of my work to technical training
and to supporting new developers.

An experience that strengthened my conviction:
the growth of software and that of the people
who build it can go hand in hand.

<div class="profile-stats">
  <div>
    <span class="stat-value">25 years</span>
    <span class="stat-label">
      Of professional experience
    </span>
  </div>

  <div>
    <span class="stat-value">20+</span>
    <span class="stat-label">
      Developers mentored
    </span>
  </div>
</div>

---

## What I believe in

I believe in theory as a tool for understanding
and in pragmatism as a criterion for choosing.

I believe that the quality of a solution does not depend
on its technological sophistication, but on how well
it fits the problem it has to solve.

I believe in simplicity, clarity
and responsibility for decisions.

I believe that developing software means
understanding problems and building solutions,
not simply executing tasks.

I believe that training a developer means
passing on a method, not just notions.

I believe one can be a competent professional
without being infallible, passionate without being
obsessed, responsible without sacrificing
one's own life.

> Every intervention should leave the software
> more understandable and the people working on it more autonomous.

---

## Learn more

My professional path is also told
through the experience and reflections
I share on this site.

- [Professional experience]({{ '/en/experience/' | relative_url }})
- [Reflections]({{ '/en/reflections/' | relative_url }})

{% assign cv = site.static_files | where: "path", "/assets/docs/curriculum_en.pdf" | first %}
{% if cv %}
<div class="home-actions">
  <a class="action-secondary"
     href="{{ cv.path | relative_url }}">
    Download my CV (PDF)
  </a>
</div>
{% endif %}
