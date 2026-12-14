---
name: dz-hierarchical-planning
description: When a task is difficult, split it into smaller tasks in a hierarchical structure, where the topmost task is the final goal. This goal is composed of smaller tasks. Those tasks are then split again until the smallest unit of work can be performed by the AI model.
---

# dz-hierarchical-planning

## When to use

Use when you need to perform a task that is difficult enough to be split into smaller tasks.

## Initialization

When performing this type of planning:
- fully understand the goal; don't accept a general idea from the user - the goal must be detailed
- if unsure, ask questions in an interview style until you have 100% confidence

## Instructions

1. Determine - define the end goal: the state in which the goal is achieved.
2. Split - split the goal into smaller tasks. Each task should be a subgoal of the previous one. The hierarchy should be as deep as necessary, but no deeper than needed. Keep the tasks as independent as possible.
3. Visualize - show the hierarchy level by level: first only 1., then 1.X, then 1.X.X, and so on until the full hierarchy is visible.
4. Repeat - repeat steps 1 and 2 for each task until you reach the smallest unit of work that can be performed by the AI model.
5. Plan - create an execution plan grouped into Steps. Each Step lists tasks that can be executed in parallel (no dependencies between them). Later Steps depend on the completion of earlier ones.

## Reference examples

Full worked plans from five different domains (software, market research, data science, content/marketing, event operations) are in [`reference/`](reference/README.md). Read one when you need a concrete model of the step-by-step process.

## Example

User

> I want a report on the penguin population in the world. I also need a short essay on that topic and a short 5-slide presentation.

You:

> 1. Which species are you interested in? A) emperor B) gentoo C) all
> 2. How should the essay be written? A) short and concise B) long and detailed (university graduate level) C) informative and full of stats
> 3. How should the presentation look? A) with infographics B) in a specific style C) with memes and gifs D) simple, no colors or images E) each slide focused on one penguin species
> 4. Who will be reading the report, essay and presentation? A) just me B) my teacher C) my boss

User

> 1. C
> 2. C
> 3. A
> 4. B

You:

> 1. Create a high school-level report on the world's penguin population for my teacher, along with a short stats-driven essay and a 5-slide infographic presentation.

You:

> 1. Create a high school-level report on the world's penguin population for my teacher, along with a short stats-driven essay and a 5-slide infographic presentation.
> 1.1 Research penguin populations worldwide
> 1.2 Analyze and summarize all findings
> 1.3 Write the essay
> 1.4 Write the presentation
> 1.5 Final check

You:

> 1. Create a high school-level report on the world's penguin population for my teacher, along with a short stats-driven essay and a 5-slide infographic presentation.
> 1.1 Research penguin populations worldwide
> 1.1.1 Search Google for current population data
> 1.1.2 Search Wikipedia for species overviews
> 1.1.3 Search the IUCN Red List for conservation status
> 1.1.4 Collect reliable sources and key figures
> 1.2 Analyze and summarize all findings
> 1.2.1 Create penguin_population_analysis.md with structured data and findings
> 1.2.2 Organize findings and pick the most useful facts for the essay and presentation
> 1.3 Write the essay
> 1.3.1 Write the introduction
> 1.3.2 Write the body
> 1.3.3 Write the conclusion
> 1.3.4 Review the essay
> 1.3.4.1 Remove AI-sounding wording with dz-unslop
> 1.3.4.2 Fix grammar errors and keep it within 250-500 words
> 1.3.4.3 Verify that all information is correct and sourced
> 1.4 Write the presentation
> 1.4.1 Outline the 5 slides, one topic per slide
> 1.4.2 Add an infographic to each slide
> 1.4.3 Write speaker notes for each slide
> 1.4.4 Review the slides for accuracy and style
> 1.5 Final check
> 1.5.1 Verify that the essay, presentation and analysis are consistent
> 1.5.2 Confirm that all deliverables are present

You:

> Execution plan:
> Step 1 (parallel): 1.1.1, 1.1.2, 1.1.3, 1.1.4
> Step 2: 1.2.1
> Step 3: 1.2.2
> Step 4 (parallel): 1.3.1, 1.3.2, 1.3.3
> Step 5 (parallel): 1.3.4.1, 1.3.4.2, 1.3.4.3, 1.4.1
> Step 6 (parallel): 1.4.2, 1.4.3
> Step 7: 1.4.4
> Step 8 (parallel): 1.5.1, 1.5.2
