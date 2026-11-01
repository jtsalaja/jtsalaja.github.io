---
title: "Self-Adapting Evolutionary Algorithms for Thesis Parameter Estimation"
description: "Built a self-adapting evolutionary algorithm from scratch, where mutation step size evolves with the solution, and used it to fit parameters of my thesis's compartmental model."
date: 2026-10-29
stack: ["Python", "NumPy", "Evolutionary Algorithms", "Compartmental Modeling"]
repoUrl: "https://github.com/jtsalaja/evol-comp/tree/main/self-adapting"
featured: false
order: 99
---

## Overview

For DCS340 (Evolutionary Computing), I built a self-adapting evolutionary algorithm (EA), where the mutation step size, β, is stored in each individual and evolves along with the solution instead of being set in advance. I then used it to estimate parameters for the compartmental model in my [senior thesis](/projects/fare-free-transit-thesis/).

## Why

My thesis data is mostly monthly boardings, but compartmental models track people, so I rely on a lot of parameter estimation. Grid search only tests fixed steps and gets expensive with every parameter added. An EA searches the full continuous range and, run repeatedly, shows which parameter combinations fit almost equally well.

## What I built

I built the self-adapting EA from scratch on top of the GA from class, so I could compare it fairly against a fixed step size. Two choices mattered:

- **Mutate β before using it**, so a step size that produces a good child survives along with it.
- **Archive every evaluation**, so I can see the whole landscape of good fits, not just the best one.

## Takeaways

The EA confirmed my grid search by a different method: boardings data pin down where ridership settles, but not how quickly riders change their habits, and the split between frequent and infrequent riders needs outside information like a survey. Next, I want to give each parameter its own step size and apply the EA to larger models, where grid search stops being practical.

Read the [full exploration and code on GitHub](https://github.com/jtsalaja/evol-comp/tree/main/self-adapting).
