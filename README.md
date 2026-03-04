# Slate — A Weekly Planner That Respects Your Privacy

> The best productivity tools get out of your way.
> Slate is a weekly planner that lives in your browser and nowhere else.

## The Problem

Weekly planning tools are either too complex (Notion, Linear) or cloud-dependent
(Tweek.so, Any.do). For people who want a simple week-at-a-glance view without
setup overhead or data leaving their device, the options are sparse.

Most todo apps solve for feature richness. Slate solves for friction removal.

## The Solution

A Chrome extension that opens as a popup with a 7-day weekly calendar, local
task management, and week navigation — entirely local. No account. No server.
No subscription. Just tasks.

## Product Decisions & Tradeoffs

**Popup over new tab replacement** — A new tab replacement is high-commitment.
A popup is low-friction: it's there when you want it, invisible when you don't.
This tradeoff made the product feel optional rather than imposed, which is the
right posture for a productivity tool.

**Local storage only** — Deliberately chose chrome.storage.local over any cloud
sync. Privacy-first is a product positioning decision, not just a technical one.
Users who care about task privacy are underserved by existing tools. Everything
stays on device.

**No tags, priorities, or recurring tasks** — Every feature that wasn't essential
to the core loop was cut: see your week, add tasks, mark done. Feature restraint
is the hardest product decision to hold. Every item on the future roadmap was
considered for v1 and cut intentionally.

**Vanilla JS over a framework** — A popup this simple doesn't need React. Adding
a framework would increase bundle size, load time, and complexity for zero user
benefit. The right tool for the job is the smallest one that works.

## What I Learned

Scope management is a product skill. I built the full feature set in my head
before writing a line of code, then cut 60% of it. What shipped is better because
of what I removed. The constraint of "one thing, done well" is harder to maintain
than it sounds when you're building solo.

The decision to name it Slate — not TweekToDo or "Weekly Planner" — came from
wanting the product to feel like a blank slate: clean, ready, yours.

## Status

Working extension · Loaded as unpacked

**Stack**: Vanilla JS · HTML/CSS · Chrome MV3 · chrome.storage.local
