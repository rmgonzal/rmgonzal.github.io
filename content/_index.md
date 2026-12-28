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
        My current areas of interest include using NV centers in diamond for applications in quantum information and high-precision measurements, with potential applications in biology, quantum information and material science. My work goes from imaging with a single spin to sensing with interacting spin ensembles:

        **Nanoscale MRI with a single spin.** With a magnetically coated scanning probe, I image strong magnetic field gradients around a single NV center and locate it relative to the tip with nanometer precision, a step toward magnetic resonance imaging of single molecules with commercial magnetic tips.

        **Driven and many-body spin dynamics.** A single NV spin driven strongly near its level anticrossing shows [period doubling and higher multiplicities](/publication/deshmukh-2026/), described by Floquet theory. In dense NV ensembles, dipolar NV–NV interactions stabilize a period-doubled, time-crystalline response, and interaction-robust decoupling sequences extend coherence and improve AC-field sensitivity.

        **Nanodiamonds for biology and materials.** [Molecular nanodiamonds](/publication/liang-2026/) made at high pressure and temperature, with site-controlled silicon- and germanium-vacancy centers, and nanodiamond sensors inside living cells for [millikelvin nanothermometry](/publication/sow-2025/) and [detection of radicals](/publication/lu-2024/).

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
  - block: contact-form
    id: contact
    content:
      title: Contact
      text: 'Interested in collaborating or have a question? Send me a message.'
      # Paste your Formspree form ID here (the code after formspree.io/f/). Empty = section hidden.
      formspree_id: 'xzegorrr'
---
