---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: "6rem"

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ""
    design:
      css_class: dark
      background:
        color: black
        image:
          # Add your image background to `assets/media/`.
          filename: pattern-randomized.svg
          filters:
            brightness: 1.0
          size: cover
          position: center
          parallax: false
  - block: markdown
    content:
      title: 'My Research'
      subtitle: ''
      text: |-
        My current areas of interest include using NV centers in diamonds for applications in quantum information and high-precision measurements, with potential applications in biology, quantum information and material science.
        
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Featured Publications
      filters:
        folders:
          - publication
        featured_only: true
    design:
      view: article-grid
      columns: 2
  - block: collection
    content:
      title: Recent Publications
      text: ""
      filters:
        folders:
          - publication
        exclude_featured: false
    design:
      view: citation
  - block: markdown
    id: talks
    content:
      title: Talks and Presentations
      text: |-
        - **Nano-MRI using single spins in diamond** — APS March Meeting 2023, Las Vegas, USA
        - **Diffusion restricted nano-NMR using nitrogen vacancy centers in diamond** (co-author) — APS March Meeting 2023, Las Vegas, USA
        - **Nanoscale temperature and surface potential sensing inside living cells** (co-author) — Biophysical Society Annual Meeting 2024, Philadelphia, USA
        - **Single-particle T1 relaxation measurements on diffusing nanodiamonds for intracellular reactive oxygen species detection** (co-author) — Biophysical Society Annual Meeting 2022, San Francisco, USA
    design:
      columns: '1'
---
