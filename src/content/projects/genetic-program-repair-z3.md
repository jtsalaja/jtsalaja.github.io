---
title: "Repairing a Buggy Program with a Genetic Algorithm and Proving It Correct"
description: "Used a genetic algorithm to fix a bug in a small Python program, then used the Z3 solver to prove the repair correct and to generate the tests the GA was missing."
date: 2026-12-03
stack: ["Python", "Z3", "Genetic Algorithms", "Formal Verification"]
repoUrl: "https://github.com/jtsalaja/program-repair"
featured: false
order: 100
---

## Overview

In this project, I used a genetic algorithm (GA) to automatically repair a buggy Python program. Then, I asked a harder question: if the repaired program passes all its tests, is it actually correct? To answer it, I used Z3, an SMT solver that proves correctness over all possible inputs and that I used in my summer research at [IncQuery](/projects/incquery-verification-pipeline/).

## Motivation

AI tools now write a lot of code, and that code can contain subtle bugs, so we need reliable ways to catch and fix them. Testing is the usual way, but tests only cover the inputs someone thought to try. A UCL PhD project on "specification- and verification-first software factories" suggests going further by pairing automated program repair with formal verification, which proves a program correct for every input. This is the idea I wanted to try in miniature. It also builds on my summer research at IncQuery, where I used a solver to verify survey logic. There, the solver only *checked* the surveys, but here I wanted to see what happens when it works together with a search that proposes the fixes.

## What I built

I built a genetic algorithm that repairs a small Python program, and then added Z3 to check its repairs and guide the search. The program is a cinema ticket pricer, where an AI-style bug turns the senior rule into `age > 75` instead of `age >= 65`. In the GA, each candidate repair is a chromosome of four integers (two comparison operators and two thresholds), and its fitness is the number of tests it passes. To see how well this works, I compared two test suites and three search methods. Finally, I built a loop in which Z3 verifies each repair and turns any mistake it finds into a new test for the GA.

## Findings

Throughout this project, I discovered that:

- **Passing tests is not the same as being correct.** With five typical-age tests, the GA passed every test in all 30 runs but produced a correct program in none of them. With boundary-age tests added, all 30 were correct. Starting from a random population made no difference, so the problem is the tests, not the starting point.
- **The GA beats random search.** With the same budget, the GA found a correct program in 30 of 30 runs, while random search managed 1 of 30. Starting from the buggy program was about 30% faster.
- **Z3 can prove the repair and write the missing tests.** Each time Z3 found an age where the program and the specification disagreed, I added it as a new test and evolved again. Starting from the five weak tests, all 30 runs ended with a proven-correct program after 3 to 9 rounds, and Z3 found the boundary ages on its own.

The main lesson is that a GA optimizes exactly what we measure, so a high fitness score only means something if the fitness function represents what we actually care about. It was amazing to see how formal verification and ecolutionary computing can work together, and I would be exploring this combinataion further!

 Next, I want to generalize the representation using abstract syntax trees, so the same approach can work on other small functions.

Read the [full notebook, slides, and code on GitHub](https://github.com/jtsalaja/program-repair).
