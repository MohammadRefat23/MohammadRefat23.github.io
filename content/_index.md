---
# Leave the homepage title empty to use the site title
title: ''
date: 2026-12-28
type: landing

design:
  # Default section spacing
  spacing: '6rem'

sections:
  # Biography
  - block: resume-biography
    content:
      username: admin
      text: |-
        I study how computational models can be used to understand physical systems and determine what can reliably be inferred from data. My research interests include molecular dynamics, Monte Carlo simulation, inverse problems, and Bayesian inference.

        My current research focuses on water-responsive materials, including regenerated silk fibroin and metal–peptide frameworks. I am particularly interested in connecting molecular-scale simulations with experimental measurements to understand how microscopic interactions give rise to macroscopic behavior.

        My background is in computational astrophysics, where I investigated stellar surface reconstruction, atmospheric mapping, and the chemical properties of stellar populations.

        **I plan to apply to physics PhD programs in fall 2027 for fall 2028 entry.**

        {{< button text="View Research" url="/research/" />}}
        {{< button text="View Projects" url="/projects/" />}}
        {{< button text="CV & Résumé" url="/cv/" />}}

        Email: moref17 AT gmail DOT com
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      css_class: hbx-bg-gradient
      avatar:
        size: large
        shape: circle

  # Featured Research
  - block: collection
    id: research
    content:
      title: '<h2>Featured Research</h2>'
      text: 'Computational and statistical methods for studying physical systems.'
      count: 4
      filters:
        folders:
          - research
        featured_only: true
      sort_by: weight
      sort_ascending: true
    design:
      view: article-grid
      fill_image: false
      columns: 2
      show_date: false
      show_read_time: false
      show_read_more: false
      spacing:
        padding: ['4rem', '0', '1rem', '0']

  # View All Research
  - block: markdown
    id: all-research
    content:
      text: |-
        {{< button text="View All Research" url="/research/" />}}
    design:
      columns: '1'
      spacing:
        padding: ['1rem', '0', '3rem', '0']

  # Recorded Talks
  - block: collection
    id: talks
    content:
      title: '<h2>Recorded Talks</h2>'
      filters:
        folders:
          - events
        featured_only: true
    design:
      view: card
      show_read_time: false

  # Publications
  - block: collection
    id: papers
    content:
      title: '<h2>Publications</h2>'
      text: |-
        {{< button text="View Google Scholar Profile" url="https://scholar.google.com/citations?user=tXosG1EAAAAJ&hl=en" />}}
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: article-grid
      columns: 2
      show_read_time: false
---