---
layout: research-project
order: 12
slug: wortquest
title: "WortQuest"
subtitle: "Gamified German language learning — a local-first, browser-based educational product."
description: "An independent EdTech software engineering project combining structured vocabulary ingestion, interactive practice, multilingual content and local progress tracking."
status: "in progress"
date: 2026-12-17
tags: ["Software Engineering", "EdTech", "JavaScript", "Local-first"]
links:
  code: "https://github.com/sadrjahani/WortQuest"
  demo: "https://sadrjahani.github.io/WortQuest/"
---

<div class="wq-intro-links">
  <a href="https://sadrjahani.github.io/WortQuest/"><i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i> Try the live demo</a>
  <a href="https://github.com/sadrjahani/WortQuest"><i class="fa-brands fa-github" aria-hidden="true"></i> Explore the source code</a>
</div>

## Overview

WortQuest is an independent educational software project that grew out of my own experience learning German and preparing for the B2 examination. I wanted to turn the vocabulary lists I was already using into a more interactive way to practise words, grammar and connections between expressions.

The result is a browser-based learning platform designed around short practice sessions, multilingual vocabulary and targeted review. The project is in beta development and illustrates the process of turning a personal need into a reusable software product.

**Role:** Independent developer — product concept, data design, implementation, user experience and release preparation.

## Problem and solution

Static vocabulary lists are useful reference material, but they do not inherently provide active recall, contextual practice or feedback on recurring mistakes. WortQuest brings these activities together in one interface, while keeping the learner's own vocabulary library central to the experience.

The platform is designed to run in the browser without a mandatory account or dedicated backend. Learners can import structured vocabulary, choose practice activities and revisit material that needs further attention.

## Product features

- Excel vocabulary import and personal vocabulary libraries.
- Vocabulary, grammar, collocation and Nomen-Verb-Verbindungen practice.
- Interactive games, flashcards and sentence-building activities.
- Multilingual learning content, including German, English and Persian.
- Error-based review, progress tracking and local data backup/restore.

## Technical architecture

The current architecture uses a static client-side web application. The following diagram describes the high-level data flow, rather than a server-side pipeline.

<ol class="wq-flow">
  <li><strong>01 · Vocabulary input</strong> Excel workbooks and structured vocabulary content.</li>
  <li><strong>02 · Ingestion and data model</strong> Parse vocabulary fields into a consistent internal representation.</li>
  <li><strong>03 · Learning activities</strong> Present exercises, record answers and provide review feedback.</li>
  <li><strong>04 · Local persistence</strong> Store learner state in the browser and support data backup.</li>
</ol>

| Layer | Technologies / approach |
|---|---|
| Interface and logic | HTML5, CSS3, JavaScript |
| Vocabulary ingestion | Excel / XLSX, SheetJS, JSON |
| Persistence | Browser LocalStorage |
| Source control and delivery | Git, GitHub, GitHub Pages |

## Data design

The vocabulary model is designed to retain more than a word and its translation. It accommodates definitions, synonyms, usage examples, Persian and English meanings, and lesson/category metadata. This makes the same vocabulary source useful across different learning activities without requiring a separate dataset for each exercise type.

## Product and design decisions

- **Local-first:** avoid mandatory registration and a dedicated application backend; browser data can still be lost when storage is cleared, so backup is important.
- **Quiet Play / Botanical:** a calm visual identity with clear hierarchy, short practice sessions and minimal distractions.
- **Multilingual experience:** support German learning content with English and Persian meanings, taking both left-to-right and right-to-left text into account.
- **Learning from mistakes:** prioritize useful feedback and targeted practice rather than treating game scores as evidence of learning outcomes.

## Engineering practice and limitations

The project uses version control, technical documentation and a static deployment workflow. The beta is still evolving; comprehensive browser coverage, accessibility conformance and learning-outcome evaluation have not been established here. No user adoption or performance-improvement figures are claimed.

## Roadmap

Planned work includes more modular code, deeper automated testing, accessibility improvements and advanced spaced repetition. NLP-based vocabulary relationships and AI-assisted exercises are possible future extensions, not capabilities claimed for the current application.

For the current implementation, release notes and project documentation, see the linked GitHub repository. To explore the interface, open the live demo.
