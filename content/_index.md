---
# Leave the homepage title empty to use the site title
title: ""
date: 2022-10-24
type: landing

design:
  spacing: "5rem"

sections:
  - block: resume-biography-3
    content:
      username: admin
      text: ""
    design:
      css_class: dark
      background:
        color: black
        image:
          filename: pattern-randomized.svg
          filters:
            brightness: 1.0
          size: cover
          position: center
          parallax: false

  - block: markdown
    content:
      title: Research
      text: |-
        I work with NV centers in diamond for quantum sensing and high-precision measurements, with applications in biology, quantum information and materials science.
    design:
      columns: '1'

  - block: collection
    id: papers
    content:
      title: Publications
      filters:
        folders:
          - publication
    design:
      view: citation

  - block: markdown
    id: talks
    content:
      title: Talks & Conferences
      text: |-
        - **Nano-MRI using single spins in diamond** (talk) — APS March Meeting 2023, Las Vegas, USA (G71.003)
        - **Diffusion restricted nano-NMR using nitrogen vacancy centers in diamond** (co-author) — APS March Meeting 2023, Las Vegas, USA (G71.004)
        - **Nanoscale temperature and surface potential sensing inside living cells** (co-author) — Biophysical Society Annual Meeting 2024, Philadelphia, USA
        - **Single-particle T1 relaxation measurements on diffusing nanodiamonds for intracellular reactive oxygen species detection** (co-author) — Biophysical Society Annual Meeting 2022, San Francisco, USA
    design:
      columns: '1'
---
