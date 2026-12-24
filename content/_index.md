---
title: ''
date: 2026-12-24
type: landing
design:
  spacing: '4rem'
sections:
  - block: resume-biography-3
    content:
      username: me
      headings:
        about: 'About'
        education: 'Education'
        interests: 'Interests'
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: compact
      avatar:
        size: medium
        shape: circle
  - block: collection
    id: now
    content:
      title: What I'm working on
      count: 3
      filters:
        folders: [blog]
      archive:
        text: All posts
    design:
      view: post
  - block: collection
    id: papers
    content:
      title: Research articles
      text: '&ast; equal contribution'
      count: 0
      filters:
        folders: [publications]
        featured_only: true
    design:
      view: citation
  - block: collection
    id: reviews
    content:
      title: Reviews
      count: 0
      filters:
        folders: [publications]
        exclude_featured: true
    design:
      view: citation
  - block: collection
    id: chapters
    content:
      title: Book chapter
      count: 0
      filters:
        folders: [book-chapters]
    design:
      view: citation
  - block: markdown
    id: talks
    content:
      title: Selected talks
      text: |-
        - **Feb 2026.** Characterization of the transcriptomic response of avian utricular supporting cells to sisomicin-induced hair cell death. *ARO MidWinter Meeting, Puerto Rico*
        - **Oct 2023.** Can we restore hearing by reprogramming the cochlea? Invited tandem talk with Andrew K. Groves. *Stowers Research Conference on Stem Cells, Tissue Plasticity, and Regenerative Biology, Kansas City*
        - **Feb 2023.** Constitutively active BMP signaling in the developing cochlea induces a duplicate organ of Corti. *ARO MidWinter Meeting, Orlando*
    design:
      columns: '1'
  - block: markdown
    id: awards
    content:
      title: Fellowships and awards
      text: |-
        - **2025.** Dean's Postdoctoral Fellowship, Stanford University School of Medicine
        - **2023.** Travel Award, Association for Research in Otolaryngology MidWinter Meeting
        - **2013.** MITACS Accelerate Graduate Student Internship Award
        - **2013.** Graduate Student Travel Award, University of Alberta
        - **2013.** B.G. Heidecker Student Award, Experimental Oncology, University of Alberta
    design:
      columns: '1'
---
