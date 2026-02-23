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
layout: intro
class: title-slide-bg
---

# Analytics and AI for<br/>Personalized Reading

How Data Revolutionizes Learning with Intelligent Textbooks

<div class="absolute bottom-8 left-12 text-sm text-gray-500">
Langdon Holmes · LEAR Lab · Vanderbilt University
</div>

<div class="absolute bottom-8 right-12">
  <img src="/images/itell-logo-transparent.svg" class="h-10" />
</div>

---
layout: fact
class: slide-enhanced-bg
---

# Opportunity

<div class="i-lucide-lightbulb w-10 h-10 text-blue-400 opacity-40 absolute top-8 right-12" />

Digital learning platforms generate millions of interactions — but most treat this data as a byproduct

<v-clicks>

- Every click, scroll, and learner input creates a data point
- Yet few platforms use this data to personalize the learning experience
- **What if we could close the loop** — using reading behavior and AI scoring to adapt in real time?

</v-clicks>

---
class: slide-enhanced-bg
---

# Evidence for Interactive Learning

<div class="i-lucide-book-open w-10 h-10 text-blue-400 opacity-40 absolute top-8 right-12" />

<v-clicks>

- Students using iTELL showed increased learning gains vs. control group (Crossley et al., 2024)
- NLP models provide real-time formative feedback, explaining 82% of summary quality variance (Morris et al., 2024)
- Student engagement metrics (focus time, scrolling) predict writing performance (Choi et al., 2024)

</v-clicks>

<div class="mt-8 text-sm text-gray-500">

  More at [itell.ai/research](https://itell.ai/research)

</div>

---
layout: two-cols-header
---

# The Static Reading Problem

::left::

<div class="border-2 border-red-400 bg-red-50 rounded-lg p-4 mr-2 dark:bg-red-900/20">
<h3 class="text-red-600 !mt-0">Static Platform</h3>

<ul style="list-style: none; margin-left: 0; padding-left: 0;">
<li class="!pl-0 !ml-0">✗ Same experience for everyone</li>
<li class="!pl-0 !ml-0">✗ Generic "re-read the page" remediation</li>
<li class="!pl-0 !ml-0">✗ Not adaptive to engagement quality</li>
<li class="!pl-0 !ml-0">✗ Instructor sees only completion status</li>
</ul>
</div>

::right::

<v-click>
<div class="border-2 border-green-400 bg-green-50 rounded-lg p-4 ml-2 dark:bg-green-900/20">
<h3 class="text-green-600 !mt-0">Adaptive Platform</h3>

<ul style="list-style: none; margin-left: 0; padding-left: 0;">
<li class="!pl-0 !ml-0">✓ Dynamic experience based on learner profile</li>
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
  <div class="i-lucide-chart-no-axes-combined icon-card-icon text-blue-500" />
  <h4 class="!mt-0">Dynamic Scoring Thresholds</h4>
</div>
<div class="border-2 border-purple-400 bg-purple-50 rounded-lg p-4 text-center dark:bg-purple-900/20">
  <div class="i-lucide-footprints icon-card-icon text-purple-500" />
  <h4 class="!mt-0">Targeted Remediation (STAIRS)</h4>
</div>
<div class="border-2 border-orange-400 bg-orange-50 rounded-lg p-4 text-center dark:bg-orange-900/20">
  <div class="i-lucide-flame icon-card-icon text-orange-500" />
  <h4 class="!mt-0">Performance-Driven Gamification</h4>
</div>
<div class="border-2 border-teal-400 bg-teal-50 rounded-lg p-4 text-center dark:bg-teal-900/20">
  <div class="i-lucide-layout-dashboard icon-card-icon text-teal-500" />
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

Intelligent Texts for Enhanced Lifelong Learning

<v-clicks>

- Digital platform for interactive reading
- Works with any text: automatically generated
- Learning activities: Summaries, Quick Questions, and more
- Students generate knowledge and receive real-time feedback

</v-clicks>

---
layout: center
---

# Live Demo

<a href="https://civics.itell.ai" target="_blank" class="text-2xl">demo.itell.ai ↗</a>

<v-clicks>

- Reading a volume page with embedded activities
- Answering a quick question and receiving real-time feedback
- Interacting with the guide-on-the-suide
- Seeing how the student dashboard reflects progress

</v-clicks>

---
layout: two-cols
---

# Summary Writing Activity

<v-clicks>

- Summary writing forces retrieval, organization, and integration of material (Dunlosky et al., 2013)
- Students write summaries after each page, scored in real time
- Actionable feedback drives all downstream personalization:
  - **Content score:** ModernBERT model evaluating overall summary quality and coverage
  - **Relevance score:** cosine similarity between summary and source embeddings
  - **Engagement metrics:** word count, revision diff, and English language detection

</v-clicks>

::right::

<video controls class="rounded shadow mt-12 ml-4" style="max-height: 380px;">
  <source src="/images/summary-demo.mp4" type="video/mp4">
</video>

---
layout: section
---

<div class="i-lucide-chart-no-axes-combined w-12 h-12 text-blue-500 mb-4" />

# Dynamic Scoring Thresholds

<p class="text-gray-500 dark:text-gray-400 text-lg mt-2">Hierarchical Bayesian Modeling for Personalized Assessment</p>

---
class: slide-enhanced-bg
---

# The Threshold Problem

<div class="i-lucide-alert-triangle w-10 h-10 text-amber-400 opacity-40 absolute top-8 right-12" />

<v-clicks>

- Students must pass a summary to advance —> we need a passing threshold
- Research suggests ~80% success rate is optimal for learning (Rosenshine, 2012)
- But content scores aren't on a fixed scale: distributions shift across volumes and cohorts
  - A cutoff that works for Business Law is meaningless for Intro Computing
  - A threshold that challenges one student may be trivially easy or impossible for another
- **The passing threshold must adapt to each volume and each learner**

</v-clicks>

---

# Score Distributions by Volume

Scores vary dramatically between volumes — but are consistent within one

<div class="grid grid-cols-2 gap-4 mt-4">
  <div class="text-center">
    <img src="/images/score-dist-across-volumes.png" class="rounded shadow" />
    <p class="text-sm text-gray-500 mt-2">Between volumes: no single cutoff fits all</p>
  </div>
  <div class="text-center">
    <img src="/images/score-dist-within-volume.png" class="rounded shadow" />
    <p class="text-sm text-gray-500 mt-2">Within a volume: pages cluster tightly — stable enough to model</p>
  </div>
</div>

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
class: slide-enhanced-bg
---

# Issues in Practice

<div class="i-lucide-bug w-10 h-10 text-red-400 opacity-40 absolute top-8 right-12" />

<v-clicks>

- **Initial assumption:** student scores are i.i.d. (independent and identically distributed)
- **Reality:** scores within a deployment drift over time
  - Students who start reading early are different from those who start later
</v-clicks>

<v-click>

<div class="solution-callout flex items-start gap-2">
  <div class="i-lucide-circle-check-big w-5 h-5 text-green-600 mt-0.5 shrink-0" />
  <div><strong>Solution: Exponential Decay Weighting</strong></div>
</div>

</v-click>

<v-clicks>

- Effectively caps how confident the algorithm can get, so it always remain adaptive to recent history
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

<div class="i-lucide-chart-no-axes-combined w-8 h-8 text-blue-300 opacity-30 absolute top-8 right-12" />

<div class="summary-grid-scoring grid grid-cols-[auto_1fr] gap-x-4 gap-y-2 mt-4">
<v-clicks every="2">
<div class="font-bold text-blue-600">Data Source</div>
<div>Student summary scores nested within volumes</div>
<div class="font-bold text-purple-600">Method</div>
<div>Hierarchical Bayesian model with Beta conjugate updates</div>
<div class="font-bold text-orange-600">Challenge</div>
<div>Non-i.i.d. scores from trends in scoring over time</div>
<div class="font-bold text-green-600">Solution</div>
<div>Exponential decay weighting of repeated attempts</div>
<div class="font-bold text-teal-600">Outcome</div>
<div>Personalized pass/fail thresholds adapting to each learner</div>
</v-clicks>
</div>

---
layout: section
---

<div class="i-lucide-footprints w-12 h-12 text-purple-500 mb-4" />

# When Learners Struggle

<p class="text-gray-500 dark:text-gray-400 text-lg mt-2">Targeting Knowledge Gaps Through Strategic Remediation</p>

---

# From Scoring to Remediation

<v-clicks>

- Dynamic thresholds tell us **when** a student fails — but not **why**
- Generic remediation: "re-read the whole page" — inefficient and demotivating
- What if we could identify the **specific content** the student missed?
- **Goal:** analyze both what the student wrote and how they read
  - Compare summary embeddings to individual text chunks
  - Track reading behavior: focus patterns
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
- Structured dialogue guides deeper processing (SERT framework):
  - **Summarize** — restate the key idea (retrieval)
  - **Explain** — articulate *why* it works (elaboration)
  - **Relate** — connect to prior knowledge (integration)
  - **Test** — apply the concept (transfer)
- AI-generated questions scaffold active re-reading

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

For each chunk $i$ and learner $j$, compute:

<v-clicks>

- **FocusWeight:** time spent reading, normalized by chunk length
- **Similarity:** cosine similarity between summary and chunk embeddings
- **Mastery:** whether the student passed a quick question for that chunk

</v-clicks>

<v-click>

$$
\begin{aligned}
\text{FocusWeight}_{ij} &= \frac{\text{FocusTime}_{ij}}{\text{WordCount}_i} \\[4pt]
\text{Similarity}_{ij} &= \cos(\vec{\text{Summary}}_j,\;\vec{\text{Chunk}}_i) \\[4pt]
\text{Mastery}_{ij} &= \mathbb{1}[\text{PassedQQ}_{ij}] \\[8pt]
\text{GapScore}_{ij} &= \text{FocusWeight}_{ij} \cdot \text{Similarity}_{ij} + \text{Mastery}_{ij}
\end{aligned}
$$

**Selection:** reread the chunk with the lowest GapScore

</v-click>

---

# Reading Telemetry in Action

Example: a student's reading data for one page (4 chunks)

<table class="w-full mt-4 text-sm">
  <thead>
    <tr class="border-b-2">
      <th class="text-left p-2">Chunk</th>
      <th class="text-center p-2">FocusWeight</th>
      <th class="text-center p-2">Similarity</th>
      <th class="text-center p-2">Mastery</th>
      <th class="text-center p-2">GapScore</th>
      <th class="text-center p-2">Selected?</th>
    </tr>
  </thead>
  <tbody>
    <tr class="border-b">
      <td class="p-2">S1: Intro & Definitions</td>
      <td class="text-center p-2">0.82</td>
      <td class="text-center p-2">0.71</td>
      <td class="text-center p-2">1</td>
      <td class="text-center p-2">1.58</td>
      <td class="text-center p-2"></td>
    </tr>
    <tr class="border-b bg-yellow-50 dark:bg-yellow-900/20 font-semibold">
      <td class="p-2">S2: Core Mechanism</td>
      <td class="text-center p-2">0.15</td>
      <td class="text-center p-2">0.23</td>
      <td class="text-center p-2">0</td>
      <td class="text-center p-2">0.03</td>
      <td class="text-center p-2">★</td>
    </tr>
    <tr class="border-b">
      <td class="p-2">S3: Applications</td>
      <td class="text-center p-2">0.61</td>
      <td class="text-center p-2">0.55</td>
      <td class="text-center p-2">0</td>
      <td class="text-center p-2">0.34</td>
      <td class="text-center p-2"></td>
    </tr>
    <tr class="border-b">
      <td class="p-2">S4: Summary Points</td>
      <td class="text-center p-2">0.43</td>
      <td class="text-center p-2">0.68</td>
      <td class="text-center p-2">1</td>
      <td class="text-center p-2">1.29</td>
      <td class="text-center p-2"></td>
    </tr>
  </tbody>
</table>

<p class="text-sm text-gray-500 mt-4">S2 selected: lowest GapScore — the student barely read it and their summary barely covered it, with no prior mastery. S1 and S4 are effectively excluded by the Mastery term.</p>

---

# Summary: Targeted Re-Reading

<div class="i-lucide-footprints w-8 h-8 text-purple-300 opacity-30 absolute top-8 right-12" />

<div class="summary-grid-remediation grid grid-cols-[auto_1fr] gap-x-4 gap-y-2 mt-4">
<v-clicks every="2">
<div class="font-bold text-blue-600">Data Source</div>
<div>Reading telemetry + NLP content embeddings</div>
<div class="font-bold text-purple-600">Method</div>
<div>GapScore combining FocusWeight, Similarity, and Mastery per chunk</div>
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

<div class="i-lucide-flame w-12 h-12 text-orange-500 mb-4" />

# Sustaining Engagement Through Data

<p class="text-gray-500 dark:text-gray-400 text-lg mt-2">Gamification Driven by Performance Analytics</p>

---
layout: two-cols
---

# Streak-Based Assessment Adaptation

<v-clicks>

- Performance streaks unlock adaptive assessment behavior:
  - **Summary streak:** consecutive passes allow skipping summaries
  - **QQ streak:** correct answers reduce Quick Question frequency
- Rewards consistent performance — not just single high scores
- Streak resets on failure, maintaining challenge level
- Data-driven: thresholds for streaks calibrated from population data

</v-clicks>

::right::

<div class="flex flex-col gap-4 mt-12 ml-4">
  <img src="/images/streak-summary.png" class="rounded shadow" />
  <img src="/images/streak-qq.png" class="rounded shadow" />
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

<div class="i-lucide-flame w-8 h-8 text-orange-300 opacity-30 absolute top-8 right-12" />

<div class="summary-grid-gamification grid grid-cols-[auto_1fr] gap-x-4 gap-y-2 mt-4">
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
<div>Engagement mechanics that reinforce learning</div>
</v-clicks>
</div>

---
layout: section
---

<div class="i-lucide-refresh-cw w-12 h-12 text-teal-500 mb-4" />

# Closing the Loop

<p class="text-gray-500 dark:text-gray-400 text-lg mt-2">Instructor-Facing Analytics and Customization</p>

---
layout: image-right
image: /images/content-authoring.png
---

# Instructor Customization

<v-clicks>

- Content management system for volume configuration
- Feature toggles: enable/disable personalization features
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

<div class="i-lucide-layout-dashboard w-8 h-8 text-teal-300 opacity-30 absolute top-8 right-12" />

<div class="summary-grid-instructor grid grid-cols-[auto_1fr] gap-x-4 gap-y-2 mt-4">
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

<div class="i-lucide-puzzle w-12 h-12 text-blue-500 mb-4" />

# Putting It All Together

<p class="text-gray-500 dark:text-gray-400 text-lg mt-2">The Data Architecture Behind Personalization</p>

---

# The Data Behind Personalization

```mermaid
graph LR
  SUM(Summaries) --> NLP(NLP Models)
  QQ(Quick Questions) --> NLP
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

  class SUM,QQ,RT input
  class NLP processing
  class SCORES data
  class BAYES,STREAKS method
  class THRESH,RR,GAMIF,DASH output
```

---
class: slide-enhanced-bg
---

# What We've Learned

<div class="i-lucide-graduation-cap w-10 h-10 text-blue-400 opacity-40 absolute top-8 right-12" />

<v-clicks>

- <span class="i-lucide-layers inline-block w-4 h-4 text-blue-500 mr-1 align-middle" /> **Personalization requires multiple data signals, not just scores**
  - Reading behavior, content semantics, and performance history each tell a different story
- <span class="i-lucide-thermometer inline-block w-4 h-4 text-purple-500 mr-1 align-middle" /> **Bayesian approaches handle the cold-start problem gracefully**
  - New students get sensible defaults that quickly adapt
- <span class="i-lucide-target inline-block w-4 h-4 text-orange-500 mr-1 align-middle" /> **Semantic analysis enables targeted rather than generic remediation**
  - Directing students to specific content is more effective than "re-read everything"
- <span class="i-lucide-trophy inline-block w-4 h-4 text-amber-500 mr-1 align-middle" /> **Gamification works best when driven by real performance data**
  - Rewards tied to demonstrated mastery reinforce learning, not just engagement
- <span class="i-lucide-layout-dashboard inline-block w-4 h-4 text-teal-500 mr-1 align-middle" /> **Instructors need analytics to close the personalization loop**
  - The best AI adaptations still benefit from human oversight and customization

</v-clicks>

---
class: slide-enhanced-bg
---

# Impact So Far

<div class="i-lucide-trending-up w-10 h-10 text-green-400 opacity-40 absolute top-8 right-12" />

<v-clicks>

- **Demonstrated learning gains** in peer-reviewed studies — students using iTELL outperform static materials
- **Comprehension boost from AI feedback** — real-time scoring improves outcomes vs. reading without feedback
- Deployed across **5 partner institutions** including Georgia Tech, Vanderbilt, and TCSG
  - University courses in nursing, programming, business law, and more
- **Workforce training** focus — platform designed to transform static training documents into interactive learning

</v-clicks>

---
class: slide-enhanced-bg
---

# Evaluation & Open Questions

<div class="i-lucide-flask-conical w-10 h-10 text-purple-400 opacity-40 absolute top-8 right-12" />

<v-clicks>

- **Planned evaluation:** A/B testing of personalization features once we have a suitable student population
  - Compare adaptive vs. fixed thresholds, STAIRS vs. generic remediation
- **Key equity question:** which students benefit most from personalization?
  - Do adaptive thresholds help struggling students without holding back strong ones?
  - Does STAIRS disproportionately help (or burden) particular groups?
- Early indicators suggest personalization narrows performance gaps — but rigorous evaluation is needed

</v-clicks>

---
class: slide-enhanced-bg
---

# Plans for Deeper Personalization

<div class="i-lucide-rocket w-10 h-10 text-blue-400 opacity-40 absolute top-8 right-12" />

<v-clicks>

- **LexTORY:** current models don't account for language proficiency
  - A language proficiency profile at onboarding couold power richer learner models
- **Cloze:** summaries elicit the generation effect, but can become burdensome with many pages
  - Gap-fill exercises offer a lighter-touch alternative
- **Self-report instruments:** behavioral data alone can't capture motivation or strategy use
  - Combine observed behavior with learner self-perception for richer models
- **Richer learner models** integrating all signals into a holistic profile and moving toward a learner model that evolves across courses and volumes.

</v-clicks>

---
layout: center
---

# Questions?

langdon.holmes@vanderbilt.edu

hello@itell.ai · [itell.ai](https://itell.ai)

<p class="text-sm text-gray-400 mt-8">We're exploring how adaptive texts can work across different learning contexts. If you're building ed-tech products or running training programs, we'd love to hear about your challenges — even a 30-minute conversation helps!</p>

<div class="absolute bottom-10 left-1/2 -translate-x-1/2 opacity-8">
  <img src="/images/itell-logo-transparent.svg" class="h-12" />
</div>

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