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
        My current areas of interest include using NV centers in diamond for applications in quantum information and high-precision measurements, with potential applications in biology, quantum information and material science. My work focuses on three directions:

        **Nanoscale MRI with single spins.** Imaging and spectroscopy of nuclear spins at the nanoscale with a single NV center, including scanned magnetic tips and NMR of confined liquids.

        **Quantum sensing in biology.** Nanodiamond sensors inside living cells, for [millikelvin nanothermometry](/publication/sow-2025/) and [detection of radicals](/publication/lu-2024/), and new [nanodiamond materials](/publication/liang-2026/) with built-in colour centers.

        **Driven and many-body spin dynamics.** Strongly driven single spins, such as [period doubling](/publication/deshmukh-2026/), and dynamics of interacting dipolar spin ensembles for robust sensing.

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
      title: All Publications
      text: ""
      # 0 = show all publications
      count: 0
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
        - **Quantum gradiometry using single spin in diamond** — Beijing Academy of Quantum Information Sciences (BAQIS), China (Oct 2026)
        - **QCIRCLE meeting** — ARQUIMEA, Santa Cruz de Tenerife, Spain (Apr 2026)
        - **Many-body dynamics in a dipolar spin ensemble** — University of Murcia, Prof. Javier Prior's group, Spain (Nov 2025)
        - **Towards nanoscale MRI using single spins in diamond** — Hatano–Iwasaki Group, Institute of Science Tokyo, Japan (May 2025)
        - **Observation of period doubling in a strongly driven single spin system in diamond** — APS March Meeting, Anaheim, USA (Mar 2025)
        - **Quantum sensing with spins in diamond** — Quantum Engineering Group, Prof. Paola Cappellaro, MIT, USA (Mar 2025)
        - **Observation of period doubling in a strongly driven single spin system in diamond** — Prof. Norman Y. Yao's group, Harvard University, USA (Mar 2025)
        - **Towards nanoscale MRI using single spins in diamond** — Prof. Amir Yacoby's group, Harvard University, USA (Mar 2025)
        - **Towards nanoscale MRI using single spins in diamond** — HyperQ workshop meeting (Feb 2025)
        - **Observation of period doubling in a strongly driven single spin system in diamond** — Prof. Jerónimo R. Maze's group, Pontificia Universidad Católica de Chile (Dec 2024)
        - **Towards nano-MRI using single spins in diamond: confined liquid NMR** — Physikalisch-Technische Bundesanstalt (PTB), research visit, Germany (2023)
        - **Nano-MRI using single spins in diamond** — APS March Meeting, Las Vegas, USA (Mar 2023)

        #### Conferences and schools

        - 18th International Conference on New Diamond and Nano Carbons (NDNC), Beppu, Japan (2025)
        - APS March Meeting, Anaheim, USA (2025)
        - Quantum Optics X, Puerto Varas, Chile (2024)
        - Hasselt Diamond Workshop 2024 – SBDD XXVIII, Belgium (2024)
        - GRC Frontiers of Sensing in the Quantum Regime with Atomic, Solid-State and Photonic Systems, Switzerland (2023)
        - QPhoton Networking Conference, Ulm, Germany (2023)
        - APS March Meeting, Las Vegas, USA (2023)
        - NanoMRI 7, ICFO, Barcelona, Spain (2022)
        - MLQ2021, Machine Learning for Quantum, online (2021)
        - ICTP-SAIFR School on Interaction of Light with Cold Atoms, São Paulo, Brazil (2019)
        - QUOST Conference on Quantum Optics and Solid State Physics, poster presentation (2017)
    design:
      columns: '1'
---
