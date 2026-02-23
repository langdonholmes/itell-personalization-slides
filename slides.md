---
theme: apple-basic
title: Analytics and AI for Personalized Reading
info: |
  Analytics and AI for Personalized Reading
  Langdon Holmes
  LEAR Lab · Vanderbilt University
author: Langdon Holmes
transition: slide-left
mdc: true
fonts:
  sans: Inter
  mono: Fira Code
  provider: google
---

# Analytics and AI for Personalized Reading

How Data Revolutionizes Learning with Intelligent Textbooks

Langdon Holmes

LEAR Lab · Vanderbilt University

<div class="abs-br m-6">
  <img src="/images/itell-logo.png" class="h-12" />
</div>

---
layout: fact
---

# 50K+

summaries scored in iTELL to date

<v-clicks>

- Digital learning platforms generate millions of interactions daily
- Every click, scroll, keystroke, and summary creates a data point
- Yet most platforms treat this data as a byproduct — not a resource
- **The opportunity:** use learning analytics to personalize reading at scale

</v-clicks>

---
layout: two-cols-header
---

# The Static Reading Problem

::left::

<div class="border-2 border-red-400 bg-red-50 rounded-lg p-4 mr-2 dark:bg-red-900/20">
<h3 class="text-red-600 !mt-0">Static Platform</h3>

<ul style="list-style: none; margin-left: 0; padding-left: 0;">
<li class="!pl-0 !ml-0">✗ Same passing threshold for everyone</li>
<li class="!pl-0 !ml-0">✗ Generic "re-read the page" remediation</li>
<li class="!pl-0 !ml-0">✗ No feedback on engagement quality</li>
<li class="!pl-0 !ml-0">✗ Instructor sees only final grades</li>
</ul>
</div>

::right::

<v-click>
<div class="border-2 border-green-400 bg-green-50 rounded-lg p-4 ml-2 dark:bg-green-900/20">
<h3 class="text-green-600 !mt-0">Adaptive Platform</h3>

<ul style="list-style: none; margin-left: 0; padding-left: 0;">
<li class="!pl-0 !ml-0">✓ Dynamic thresholds based on learner history</li>
<li class="!pl-0 !ml-0">✓ Targeted re-reading of specific content</li>
<li class="!pl-0 !ml-0">✓ Gamification driven by real performance</li>
<li class="!pl-0 !ml-0">✓ Rich analytics for instructor decisions</li>
</ul>
</div>
</v-click>

---

# What Personalization Looks Like

<div class="grid grid-cols-4 gap-4 mt-8">
<v-clicks>
<div class="border-2 border-blue-400 bg-blue-50 rounded-lg p-4 text-center dark:bg-blue-900/20">
  <div class="text-3xl mb-2">📊</div>
  <h4 class="!mt-0">Dynamic Scoring Thresholds</h4>
</div>
<div class="border-2 border-purple-400 bg-purple-50 rounded-lg p-4 text-center dark:bg-purple-900/20">
  <div class="text-3xl mb-2">🎯</div>
  <h4 class="!mt-0">Targeted Remediation (STAIRS)</h4>
</div>
<div class="border-2 border-orange-400 bg-orange-50 rounded-lg p-4 text-center dark:bg-orange-900/20">
  <div class="text-3xl mb-2">🏆</div>
  <h4 class="!mt-0">Performance-Driven Gamification</h4>
</div>
<div class="border-2 border-teal-400 bg-teal-50 rounded-lg p-4 text-center dark:bg-teal-900/20">
  <div class="text-3xl mb-2">📈</div>
  <h4 class="!mt-0">Instructor Analytics & Customization</h4>
</div>
</v-clicks>
</div>

<v-click>
<p class="text-center text-sm text-gray-500 mt-6">Each pillar is driven by reading behavior data, content analysis, and performance analytics</p>
</v-click>

---
layout: image-right
image: /images/itell-screenshot.png
---

# iTELL

Intelligent Textbooks for Enhanced Lifelong Learning

<v-clicks>

- Open-source platform for interactive digital textbooks
- Works with any text — pseudo-automatic generation of activities
- AI-generated summaries, constructed-response items, and more
- Currently deployed in university courses across multiple institutions
- Core activity: students write summaries scored by NLP models in real time

</v-clicks>

---
layout: center
---

# Live Demo

<a href="https://demo.itell.ai" target="_blank" class="text-2xl">demo.itell.ai ↗</a>

---
layout: two-cols
---

# Summary Writing Activity

<v-clicks>

- Students write summaries after each page of the textbook
- ModernBERT-based NLP pipeline evaluates content coverage, language, and length
- Real-time pass/fail scoring with actionable feedback drives all downstream personalization
  - **Content score:** cosine similarity between summary and source embeddings
  - **Language score:** coherence, grammar, and vocabulary metrics

</v-clicks>

::right::

<video controls class="rounded shadow mt-12 ml-4" style="max-height: 380px;">
  <source src="/images/summary-demo.mp4" type="video/mp4">
</video>

---
layout: section
---

# Dynamic Scoring Thresholds

Hierarchical Bayesian Modeling for Personalized Assessment

---

# The Threshold Problem

<v-clicks>

- Fixed passing threshold (e.g., 80%) seems reasonable — but fails in practice
- Vygotsky's Zone of Proximal Development: learning happens at the right difficulty
- Rosenshine's "80% optimal" applies to populations — not individuals
- Score distributions vary dramatically across textbook volumes and cohorts
- A threshold that challenges one student may be trivially easy — or impossible — for another
- **We need thresholds that adapt to each learner's demonstrated ability**

</v-clicks>

---

# Score Distributions by Volume

<div class="grid grid-cols-2 gap-4 mt-4">
  <div class="text-center">
    <img src="/images/score-dist-across-volumes.png" class="rounded shadow" />
    <p class="text-sm text-gray-500 mt-2">Distribution varies by volume</p>
  </div>
  <div class="text-center">
    <img src="/images/score-dist-within-volume.png" class="rounded shadow" />
    <p class="text-sm text-gray-500 mt-2">Different cohorts, different distributions</p>
  </div>
</div>

<!--
Score distribution varies greatly between volume+cohort pairs but does not vary greatly between pages within a single volume+cohort pair.

And across same volume (see computing 24-25)
-->

---

# A Hierarchical Bayesian Algorithm

<v-clicks>

- Scores are nested: observations within students within volumes
- Model structure captures this hierarchy with Beta distributions:
  - **Population level:** volume-wide prior from all students' scores
  - **Student level:** individual posterior updated with each new score
- Prior distribution estimated from historical score data for each volume
- Posterior updated via Bayesian conjugate update (Beta-Binomial)
- Personalized threshold = 20th percentile of student's posterior
- Naturally handles "cold start" — new students get sensible population defaults

</v-clicks>

---

# How It Works: Visual Walkthrough

<div class="grid grid-cols-3 gap-6 mt-8">
<v-clicks>
<div class="border-2 border-blue-300 rounded-lg p-4 bg-blue-50 dark:bg-blue-900/20">
  <h3 class="text-blue-600 !mt-0">1. Population Prior</h3>
  <p class="text-sm">Volume-wide score distribution from all students</p>
</div>
<div class="border-2 border-purple-300 rounded-lg p-4 bg-purple-50 dark:bg-purple-900/20">
  <h3 class="text-purple-600 !mt-0">2. Bayesian Update</h3>
  <p class="text-sm">Student's own scores shift the distribution toward their ability</p>
</div>
<div class="border-2 border-green-300 rounded-lg p-4 bg-green-50 dark:bg-green-900/20">
  <h3 class="text-green-600 !mt-0">3. Personal Threshold</h3>
  <p class="text-sm">20th percentile of posterior = adaptive threshold</p>
</div>
</v-clicks>
</div>

<v-click>
<div class="mt-6 text-sm text-gray-500 text-center">

As students submit more summaries, the posterior concentrates around their true ability.
The threshold **drops** for struggling students (more support) and **rises** for strong students (more challenge).

</div>
</v-click>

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

<v-clicks>

- **Initial assumption:** student scores are i.i.d. (independent and identically distributed)
- **Reality:** scores within a session are correlated (test data contamination)
  - Students learn what the model rewards and adjust strategy within a volume
- Early scores are more informative than later (re-attempt) scores

</v-clicks>

<v-click>

**Solution: Exponential Decay Weighting**

</v-click>

<v-clicks>

- Recent attempts weighted more
- Decay parameter controls how quickly old scores lose influence
- This produces more stable and pedagogically valid thresholds

</v-clicks>

---

# Final Version (with Forgetting)

<img src="/images/algorithm-forgetting.png" class="mx-auto rounded shadow" style="max-height: 420px;" />

<!--
Adding exponential decay for k, alpha, and beta parameters.
-->

---

# Summary: Dynamic Scoring Thresholds

<div class="grid grid-cols-[auto_1fr] gap-x-4 gap-y-2 mt-4">
<v-clicks every="2">
<div class="font-bold text-blue-600">Data Source</div>
<div>Student summary scores nested within volumes</div>
<div class="font-bold text-purple-600">Method</div>
<div>Hierarchical Bayesian model with Beta conjugate updates</div>
<div class="font-bold text-orange-600">Challenge</div>
<div>Non-i.i.d. scores from test contamination</div>
<div class="font-bold text-green-600">Solution</div>
<div>Exponential decay weighting of repeated attempts</div>
<div class="font-bold text-teal-600">Outcome</div>
<div>Personalized pass/fail thresholds adapting to each learner</div>
</v-clicks>
</div>

---
layout: section
---

# When Learners Struggle

Targeting Knowledge Gaps Through Strategic Remediation

---

# From Scoring to Remediation

<v-clicks>

- Dynamic thresholds tell us **when** a student fails — but not **why**
- Generic remediation: "re-read the whole page" — inefficient and demotivating
- What if we could identify the **specific content** the student missed?
- **Goal:** analyze both what the student wrote and how they read
  - Compare summary embeddings to individual text chunks
  - Track reading behavior: time on page, scroll depth, focus patterns
- Direct the student to the most relevant passage for re-reading

</v-clicks>

---
layout: two-cols
---

# STAIRS

Strategic Thinking and Interactive Reading Support

<v-clicks>

- Triggered when a student fails a summary attempt
- Directs student to a **specific chunk** of the page
- Structured dialogue: SERT question framework
  - Summarize → Explain → Relate → Test
- AI-generated questions about the targeted content
- Scaffolded re-reading rather than passive re-reading

</v-clicks>

::right::

<img src="/images/stairs-demo.gif" class="rounded shadow mt-12 ml-4" style="max-height: 380px;" />

---

# STAIRS: Personalization

<v-clicks>

- Adaptive content selection — not random or sequential
- Multi-factor approach combines:
  - **Reading behavior analysis:** where did the student actually focus?
  - **Content gap identification:** what concepts are missing from the summary?
  - **Performance-informed exclusions:** skip chunks the student already demonstrated mastery of
- The selected chunk is the one with the **highest gap** and **lowest engagement**

</v-clicks>

---

# Targeted Re-Reading Algorithm

For each chunk of the page, compute:

<v-clicks>

- **FocusWeight:** time spent reading × scroll interactions (normalized)
- **Similarity:** cosine similarity between summary embedding and chunk embedding
- **Prior mastery:** whether the student passed this content in prior attempts

</v-clicks>

<v-click>

**Selection rule:** rank chunks by gap score

$$\text{GapScore}_i = (1 - \text{Similarity}_i) \times (1 - \text{FocusWeight}_i)$$

High gap + low engagement = highest priority for re-reading

</v-click>

<v-click>

Chunks where the student has already demonstrated mastery are excluded.

</v-click>

---

# Reading Telemetry in Action

Example: a student's reading data for one page (4 chunks)

<table class="w-full mt-4 text-sm">
  <thead>
    <tr class="border-b-2">
      <th class="text-left p-2">Chunk</th>
      <th class="text-right p-2">FocusWeight</th>
      <th class="text-right p-2">Similarity</th>
      <th class="text-right p-2">Gap Score</th>
      <th class="text-center p-2">Selected?</th>
    </tr>
  </thead>
  <tbody>
    <tr class="border-b">
      <td class="p-2">S1: Intro & Definitions</td>
      <td class="text-right p-2">0.82</td>
      <td class="text-right p-2">0.71</td>
      <td class="text-right p-2">0.05</td>
      <td class="text-center p-2"></td>
    </tr>
    <tr class="border-b bg-yellow-50 dark:bg-yellow-900/20 font-semibold">
      <td class="p-2">S2: Core Mechanism</td>
      <td class="text-right p-2">0.15</td>
      <td class="text-right p-2">0.23</td>
      <td class="text-right p-2">0.65</td>
      <td class="text-center p-2">★</td>
    </tr>
    <tr class="border-b">
      <td class="p-2">S3: Applications</td>
      <td class="text-right p-2">0.61</td>
      <td class="text-right p-2">0.55</td>
      <td class="text-right p-2">0.18</td>
      <td class="text-center p-2"></td>
    </tr>
    <tr class="border-b">
      <td class="p-2">S4: Summary Points</td>
      <td class="text-right p-2">0.43</td>
      <td class="text-right p-2">0.68</td>
      <td class="text-right p-2">0.14</td>
      <td class="text-center p-2"></td>
    </tr>
  </tbody>
</table>

<p class="text-sm text-gray-500 mt-4">S2 selected: the student barely read it (low FocusWeight) and their summary barely covered it (low Similarity). Gap Score = (1 − Similarity) × (1 − FocusWeight).</p>

---

# Summary: Targeted Re-Reading

<div class="grid grid-cols-[auto_1fr] gap-x-4 gap-y-2 mt-4">
<v-clicks every="2">
<div class="font-bold text-blue-600">Data Source</div>
<div>Reading telemetry + NLP content embeddings</div>
<div class="font-bold text-purple-600">Method</div>
<div>FocusWeight × Similarity gap scoring per chunk</div>
<div class="font-bold text-orange-600">Challenge</div>
<div>Selecting the right content, not just any content</div>
<div class="font-bold text-green-600">Solution</div>
<div>Multi-factor ranking with mastery-based exclusions</div>
<div class="font-bold text-teal-600">Outcome</div>
<div>Precise re-reading targets matched to each student's gaps</div>
</v-clicks>
</div>

---
layout: section
---

# Sustaining Engagement Through Data

Gamification Driven by Performance Analytics

---
layout: two-cols
---

# Streak-Based Assessment Adaptation

<v-clicks>

- Performance streaks unlock adaptive assessment behavior:
  - **Summary streak:** consecutive passes allow skipping summaries
  - **CRI streak:** correct answers reduce constructed-response frequency
- Rewards consistent performance — not just single high scores
- Streak resets on failure, maintaining challenge level
- Data-driven: thresholds for streaks calibrated from population data

</v-clicks>

::right::

<div class="flex flex-col gap-4 mt-12 ml-4">
  <img src="/images/streak-summary.png" class="rounded shadow" />
  <img src="/images/streak-cri.png" class="rounded shadow" />
</div>

---

# Cohort Leaderboards

<div class="grid grid-cols-2 gap-6 mt-4">
  <div class="text-center">
    <img src="/images/leaderboard-overview.png" class="rounded shadow" />
    <p class="text-sm text-gray-500 mt-2">Radar chart — multi-dimensional performance</p>
  </div>
  <div class="text-center">
    <img src="/images/leaderboard-detail.png" class="rounded shadow" />
    <p class="text-sm text-gray-500 mt-2">Class leaderboard with ranking</p>
  </div>
</div>

---

# Summary: Gamification

<div class="grid grid-cols-[auto_1fr] gap-x-4 gap-y-2 mt-4">
<v-clicks every="2">
<div class="font-bold text-blue-600">Data Source</div>
<div>Consecutive performance streaks + multi-metric scores</div>
<div class="font-bold text-purple-600">Method</div>
<div>Streak-based unlocks, radar charts, cohort leaderboards</div>
<div class="font-bold text-orange-600">Challenge</div>
<div>Sustaining motivation without undermining learning goals</div>
<div class="font-bold text-green-600">Solution</div>
<div>Data-driven rewards tied to demonstrated mastery</div>
<div class="font-bold text-teal-600">Outcome</div>
<div>Engagement mechanics that reinforce — not replace — learning</div>
</v-clicks>
</div>

---
layout: section
---

# Closing the Loop

Instructor-Facing Analytics and Customization

---
layout: image-right
image: /images/content-authoring.png
---

# Instructor Customization

<v-clicks>

- Content management system for textbook configuration
- Feature toggles: enable/disable personalization features per class
  - Summary requirements, STAIRS activation, gamification settings
- Instructors tailor the experience to their pedagogical goals
- Human-in-the-loop: AI adapts, but instructors set boundaries

</v-clicks>

---
layout: image-right
image: /images/analytics-dashboard.png
---

# Analytics for Instructor-Led Personalization

Dashboard showing student progress, engagement metrics, and performance trends

<!--
Any doubts about using Adam's researcher dashboard here? I think it's fine.
-->

---

# Summary: Instructor Dashboard

<div class="grid grid-cols-[auto_1fr] gap-x-4 gap-y-2 mt-4">
<v-clicks every="2">
<div class="font-bold text-blue-600">Data Source</div>
<div>Aggregated student performance and engagement data</div>
<div class="font-bold text-purple-600">Method</div>
<div>Real-time dashboards with class-level and individual views</div>
<div class="font-bold text-orange-600">Challenge</div>
<div>Making analytics actionable, not just informational</div>
<div class="font-bold text-green-600">Solution</div>
<div>Feature toggles + visual analytics for instructor decisions</div>
<div class="font-bold text-teal-600">Outcome</div>
<div>Instructors can identify at-risk students and customize experiences</div>
</v-clicks>
</div>

---
layout: section
---

# Putting It All Together

The Data Architecture Behind Personalization

---

# The Data Behind Personalization

```mermaid
graph LR
  SUM(Summaries) --> NLP(NLP Models)
  CRI(Quick Questions) --> NLP
  NLP --> SCORES(Score Histories)
  SCORES --> BAYES(Bayesian Model) --> THRESH(Dynamic Thresholds)
  SCORES --> STREAKS(Streak Tracking) --> GAMIF(Gamification)
  NLP --> RR(Re-Reading Targets)
  RT(Reading Telemetry) --> RR
  RT --> DASH(Instructor Dashboard)
  SCORES --> DASH

  classDef input fill:#dbeafe,stroke:#3b82f6,color:#1e40af
  classDef processing fill:#ede9fe,stroke:#8b5cf6,color:#5b21b6
  classDef data fill:#ffedd5,stroke:#f97316,color:#9a3412
  classDef method fill:#d1fae5,stroke:#10b981,color:#065f46
  classDef output fill:#ccfbf1,stroke:#14b8a6,color:#0f766e

  class SUM,CRI,RT input
  class NLP processing
  class SCORES data
  class BAYES,STREAKS method
  class THRESH,RR,GAMIF,DASH output
```

---

# What We've Learned

<v-clicks>

- **Personalization requires multiple data signals, not just scores**
  - Reading behavior, content semantics, and performance history each tell a different story
- **Bayesian approaches handle the cold-start problem gracefully**
  - New students get sensible defaults that quickly adapt
- **Semantic analysis enables targeted rather than generic remediation**
  - Directing students to specific content is more effective than "re-read everything"
- **Gamification works best when driven by real performance data**
  - Rewards tied to demonstrated mastery reinforce learning, not just engagement
- **Instructors need analytics to close the personalization loop**
  - The best AI adaptations still benefit from human oversight and customization

</v-clicks>

---

# Plans for Deeper Personalization

<v-clicks>

- **LexTORY:** adaptive vocabulary assessment and training
  - Real-time lexical profiling integrated into reading activities
- **C-tests:** gap-fill assessments generated from textbook content
  - Efficiently diagnose language proficiency at the word level
- **Self-report instruments:** motivation, self-regulation, strategy use
  - Combine behavioral data with learner self-perception
- **Richer learner models** integrating all signals
  - Moving toward a holistic learner profile that evolves across courses

</v-clicks>

---
layout: center
---

# Questions?

langdon.holmes@itell.ai · [itell.ai](https://itell.ai)

<p class="text-sm text-gray-400 mt-8">We're exploring how adaptive textbooks can work across different learning contexts. If you're building ed-tech products or running training programs, we'd love to hear about your challenges — even a 30-minute conversation helps. Reach out anytime.</p>

---
layout: center
---

# LEAR Lab

Language, Education, and AI Research Lab · Vanderbilt University

<div class="flex items-center justify-center gap-8">
  <img src="/images/lear-lab-group.jpg" class="h-48 rounded shadow" />
</div>

<div class="flex items-center justify-center gap-6 mt-4">
  <img src="/images/itell-logo.png" class="h-20" />
  <img src="/images/lear-logo.jpeg" class="h-32 rounded shadow" />
</div>