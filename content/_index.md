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
        I work with color centers, tiny light-emitting defects in diamond such as the nitrogen-vacancy (NV) center. Their electron spins are qubits that can be controlled and read out with light, and they make very sensitive sensors of magnetic fields and temperature, with applications in biology, quantum technology and materials science.

        **Imaging at the nanoscale.** Mapping magnetic fields around a single NV center with nanometer precision, a step toward MRI of single molecules.

        **Interacting quantum spins.** Driven NV spins can respond at [half the driving rate](/publication/deshmukh-2026/), and in dense groups their interactions keep this rhythm stable, a so-called time crystal.

        **Diamond sensors for biology.** Nanodiamonds that measure [temperature inside living cells](/publication/sow-2025/) and [detect radicals](/publication/lu-2024/), and new [molecular nanodiamonds](/publication/liang-2026/).

        **Quantum control and automation.** Software that runs experiments automatically and controls quantum spins precisely with laser and microwave pulses.

    design:
      columns: '1'
  - block: collection
    id: news
    content:
      title: Recent News
      count: 4
      filters:
        folders:
          - news
      archive:
        enable: true
        text: All news
        link: /news/
    design:
      view: date-title-summary
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Featured Publications
      # 0 = show all featured publications
      count: 0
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
