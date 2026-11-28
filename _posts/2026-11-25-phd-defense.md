---
layout: post
title: "Data Wrangling by Example: From Rule Synthesis to Contextual Reasoning (PhD Defense)"
date: 2026-11-25 10:00:00
description: Slides from my PhD final oral examination
permalink: /posts/phd-defense/
tags: phd data-wrangling
categories: talks
---

Slides from my PhD final oral examination at the University of Alberta, supervised by Davood Rafiei.

The thesis is about preparing messy data from a few examples, first by learning transformation rules and then by giving language models the right context.

<!-- Same viewer as the resume page, but the slides live in this repo, so
     GitHub Pages serves them same-origin as application/pdf and a plain
     <iframe> renders them without the fetch-and-Blob workaround. -->

<style>
  .pdf-container {
    width: 100%;
    height: 85vh;
    border: 1px solid var(--global-divider-color);
    border-radius: 4px;
    overflow: hidden;
  }
  .pdf-container iframe {
    width: 100%;
    height: 100%;
    border: none;
  }
  .pdf-download {
    margin-top: 1rem;
    text-align: center;
  }
  /* Mobile browsers render an inline PDF as a single unscrollable page, so
     below tablet width skip the embed and lead with the link instead. */
  @media (max-width: 767px) {
    .pdf-container {
      display: none;
    }
    .pdf-download {
      margin-top: 0;
    }
  }
</style>

<div class="pdf-container">
  <iframe src="{{ '/assets/pdf/phd-defense-slides.pdf' | relative_url }}" title="PhD defense slides"></iframe>
</div>

<p class="pdf-download">
  <a href="{{ '/assets/pdf/phd-defense-slides.pdf' | relative_url }}">Download Slides (PDF)</a>
</p>
