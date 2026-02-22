---
theme: default
title: Personalization Features in iTELL
info: |
  Personalization Features in iTELL
  Langdon Holmes, Wesley Morris, and Scott Crossley
author: Langdon Holmes, Wesley Morris, and Scott Crossley
transition: slide-left
mdc: true
---

# Personalization Features in iTELL

Langdon Holmes, Wesley Morris, and Scott Crossley

<div class="abs-br m-6">
  <img src="/images/aialoe-logo.png" class="h-12" />
</div>

---
layout: image-right
image: /images/itell-screenshot.png
---

# iTELL

- iTELL: Intelligent Texts for Enhanced Lifelong Learning
- iTELL works with any text
- Pseudo-automatic (human-in-the-loop) generation of learning activities
  - Short answer questions
  - Structured dialogs with chatbot
  - Summary-writing activities
- Making reading more engaging and effective through AI interaction

---
layout: two-cols
---

# iTELL Summary Writing Activity

- iTELL's includes an end-of-page summary-writing activity
- The summary is scored by an NLP pipeline that includes a finetuned feedback model
  - ModernBERT
  - Finetuned on ~5,000 human written summaries and source texts
  - Predicts "content score": the primary principal component of analytic summary ratings

::right::

<video controls class="rounded shadow mt-12" style="max-height: 400px;">
  <source src="/images/summary-demo.mp4" type="video/mp4">
</video>

---
layout: section
---

# Questions
iTELL

<!--
This is just to signal that I will pause for questions at the end of each section. I don't expect any questions here.
-->

---

# iTELL AI Personalized Scoring Thresholds

- Research suggests that an 80% success rate is optimal for learning (Rosenshine, 2012, p. 36)
  - Learning happens best in the Zone of Proximal Development (ZPD, Vygotsky, 1978)
  - iTELL should target an 80% success rate for the summary writing activity.
- But personalization is difficult because summary scores vary across the following variables:
  - The volume: Some texts are harder than others
  - The cohort: Some student populations are better readers or better summarizers
  - The student: Some students are better readers or better summarizers
- Initial tests indicate that scores do not vary dramatically between pages within the same volume.

---

# Score Distributions by Volume

<div class="grid grid-cols-2 gap-4 mt-4">
  <img src="/images/score-dist-across-volumes.png" class="rounded shadow" />
  <img src="/images/score-dist-within-volume.png" class="rounded shadow" />
</div>

<!--
Score distribution varies greatly between volume+cohort pairs but does not vary greatly between pages within a single volume+cohort pair.

And across same volume (see computing 24-25)
-->

---

# A Hierarchical Bayesian Algorithm

- Content scores are nested within individual students, who are nested within iTELL volumes
  - Bayesian algorithm accounts for both volume difficulty and individual student ability
- For each iTELL volume, estimate a population distribution of content scores
  - Under the hood, uses a beta distribution to estimate both the mean and variance of the (assumed normal) scoring distribution
- For each individual student within a volume, use the volume-level distribution as a Bayesian prior, then update it with the student's actual observed content scores to create a personalized posterior distribution
- From each student's personalized posterior distribution, calculate the threshold that would theoretically result in an 80% pass rate for that specific student
  - i.e., the 20th percentile of their predicted score distribution

---

# Testing the Algorithm

<img src="/images/algorithm-testing.png" class="mx-auto rounded shadow" style="max-height: 420px;" />

<!--
The dotted red line is our target pass rate of 80%.
The solid red line is the rolling average pass rate, which we hope will overlap with the dotted line over time.
The black line is the rolling average of content scores.
The solid purple line is the dynamic threshold, which changes over time and is personalized to each student.
The dotted purple line is the starting threshold, which is calculated from our hyperprior that represents our best guess about the volume-level distribution.

Intro-computing-2 Gets off track due to changes in the scoring distribution over time
Business-law looks a little wonky too. Takes a while to get to 80%.
-->

---

# Issues in Practice

- iTELL team members frequently test volumes by writing bad summaries, resulting in a skewed score distribution.
  - Solution: Do not update the predicted posterior distribution unless the score comes from a student enrolled in a class
- Incoming summary scores are not independent and identically distributed (i.i.d.)
  - The scoring distribution for summaries changes over time.
    - Different learners use iTELL at different times: "when assigned" vs. "when it is due"
  - Solution: Implement "forgetting" using exponential decay
    - This will allow the Bayesian algorithm to forget information and more quickly adjust to changes or trends in the scoring distribution

---

# Final Version 🤞(with forgetting)

<img src="/images/algorithm-forgetting.png" class="mx-auto rounded shadow" style="max-height: 420px;" />

<!--
Adding exponential decay for k, alpha, and beta parameters.
-->

---

# Summary: Dynamic Scoring Thresholds

- Framework Application:
  - Features adapted:
    - Individual passing thresholds for summary writing assessments
    - Cohort-informed prior distributions for new students
  - Information used:
    - Volume-level score distributions (beta distribution parameters)
    - Individual student score history (Bayesian posterior updates)
    - Temporal patterns with exponential decay weighting
    - Enrollment status filtering (excludes lab member test submissions)
  - Outcomes:
    - Reduced frustration from inappropriately difficult thresholds
    - Maintained academic rigor while accommodating individual ability differences
    - Dynamic adaptation to changing cohort performance over time

---
layout: section
---

# Questions
Dynamic passing thresholds

---
layout: two-cols
---

# Gamification Features: Summaries and CRIs

- Streak-Based Assessment Adaptation
- System adapts assessment requirements based on recent performance history
- Students who write passing summaries on 2 consecutive first attempt can skip the next summary activity
  - Or 1 first attempt that is above the 80th percentile in content score
- Consecutive successful CRIs result in positive visual feedback

::right::

<div class="flex flex-col gap-4 mt-12 ml-4">
  <img src="/images/streak-summary.png" class="rounded shadow" />
  <img src="/images/streak-cri.png" class="rounded shadow" />
</div>

---
layout: two-cols
---

# Gamification Features: Leaderboard

- Cohort Leaderboards
- Displays personalized social comparison within student's specific cohort
- Adapts motivational messaging based on relative performance ranking
- Leverages social presence to encourage continued engagement and healthy competition

::right::

<div class="flex flex-col gap-4 mt-12 ml-4">
  <img src="/images/leaderboard-overview.png" class="rounded shadow" />
  <img src="/images/leaderboard-detail.png" class="rounded shadow" />
</div>

---

# Summary: Gamification

- Framework Application:
  - Features adapted:
    - Assessment frequency
    - Visual feedback: positive messages and celebratory animations
    - Social feedback displays
  - Information used:
    - Individual performance patterns
    - Peer comparison data
  - Outcomes:
    - Sustained motivation
    - Reduced assessment burden
    - Enhanced social learning presence

---
layout: section
---

# Questions
Gamification Features

---
layout: two-cols
---

# STAIRS

- STAIRS: Strategic Thinking and Interactive Reading Support
- Is triggered when a summary fails to pass the content score threshold
- Directs the learner to reread a specific text chunk
- Engages the learner in a structured dialogue consisting of three conversational turns:
  - A SERT question (Self-Explanation Reading Training; McNamara, 2004)
  - A follow-up question
  - Summary revision advice

::right::

<img src="/images/stairs-demo.gif" class="rounded shadow mt-12 ml-4" />

---

# STAIRS: Personalization

- Adaptive Content Selection for Struggling Learners
  - Triggered when students fail summary assessments (below content threshold)
  - Algorithm personalizes which text chunk the learner will re-read
  - Combines reading behavior data with content analysis to target learning gaps
- Multi-Factor Personalization Approach
  - Analyzes individual reading pace and focus time per chunk
  - Identifies content gaps through semantic similarity analysis
  - Considers prior performance to avoid redundant instruction

---

# STAIRS: Targeted Re-Reading Algorithm

<div class="grid grid-cols-[1fr_auto] gap-6">
<div>

- Reading Behavior Analysis
  - Relative to average reading pace (3.33 words/second)
    - = 1.0 when learner reads at an average pace
    - < 1.0 when the learner reads very quickly, indicating poor engagement
  - Personalizes to individual reading patterns and engagement levels
- Content Gap Identification
  - Generates embeddings from summary to identify knowledge gaps
  - Selects chunks least similar to student's summary content
  - Targets areas where student demonstrates weakest understanding
- Performance-Informed Exclusions
  - Penalizes chunk if the learner already successfully completed a CRI activity related to that chunk
    - Prioritizes novel content areas for remediation
    - Adapts to accumulated student knowledge and mastery

</div>
<div class="flex items-center">
  <img src="/images/rereading-formula.png" class="rounded shadow" style="max-height: 300px;" />
</div>
</div>

---

# Summary: Targeted Re-reading

- Personalization Beyond Cognitive Load:
  - Addresses metacognitive awareness by directing attention
  - Supports different learning paces and comprehension patterns
  - Reduces frustration through targeted rather than generic remediation
- Framework Application:
  - Features adapted:
    - Specific text chunks selected for remedial reading
  - Information used:
    - Reading pace, summary content, prior response scores
  - Outcomes achieved:
    - Targeted remediation addressing individual learning gaps

---
layout: section
---

# Questions
Remedial Reading with STAIRS

---
layout: image-right
image: /images/content-authoring.png
---

# Instructor Customization

- iTELL's content management system allows instructors to enable/disable features:
  - Summary-writing Activities
  - Cloze (gap-fill) Activities (NEW!)
  - Constructed response items
  - Quiz modules
  - Surveys
- iTELL keeps a human in the loop during content generation.
  - All static content is AI-generated and human-corrected

---
layout: image-right
image: /images/analytics-dashboard.png
---

# Analytics for Instructor-led Personalization

- Real-time data analytics empowers instructors to…
- Make adjustments to the learning material
- Enable/disable iTELL interactive features
- Intervene with specific students who may be struggling

<!--
Any doubts about using Adam's researcher dashboard here? I think it's fine.
-->

---

# Summary: Instructor Dashboard

- Framework Application:
  - Features adapted:
    - Almost all iTELL features can be toggled by the instructor
    - All content can be modified
  - Information used:
    - The instructor can use scores, completion rates, and telemetry data to inform their decisions
  - Outcomes achieved:
    - Empowering instructors to provide bespoke materials for their learner population
    - Individualized attention for struggling learners

---
layout: section
---

# Questions
Instructor Customization

---

# Plans for Deeper Personalization

- We are working on developing assessments with the goal of creating a rich learner model:
  - In-take assessments before learners begin reading:
    - A novel lexical recognition task (still in development) called LexTORY
    - A dynamically generated C-test that is specific to the volume that learners will read
    - Self-reports of background knowledge
- A richer learner model will allow us to refine our existing personalization features and develop new pathways to better support individualized learning.

---
layout: end
---

# LEAR Lab

<div class="flex items-center justify-center gap-8">
  <img src="/images/itell-logo.png" class="h-20" />
  <img src="/images/lear-lab-group.jpg" class="h-48 rounded shadow" />
</div>

<div class="flex items-center justify-center gap-6 mt-4">
  <img src="/images/lear-photo-1.jpeg" class="h-32 rounded shadow" />
  <img src="/images/lear-photo-2.jpeg" class="h-32 rounded shadow" />
</div>
