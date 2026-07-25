---
title: "Resume"
layout: "resume"
aliases:
  - /en/cv
summary: Penultimate-year Computer Science student at Monash University, experienced in Go, TypeScript, and Python, with production work in web application development and Unix/Linux environments across server-side container orchestration, latency-sensitive synchronisation protocols, and blockchain data pipelines.
resume:
  name: "Justin Hung-Shin Lin"
  email: "justin.linhs@pm.me"
  github: "https://github.com/lancatlin"
  website: "https://wancat.cc/en"
  linkedin: "https://www.linkedin.com/in/justin-lin-25829a2b5/"

  skills:
    languages: "TypeScript/JavaScript, Go, Python"
    frameworks: "React, Vue, Nuxt, Express, Gin, ReactiveX"
    databases: "PostgreSQL, MySQL, MongoDB"
    devops: "Linux, Docker, GitHub Actions, GCP, Jenkins, Proxmox, RouterOS"
  
  education:
    - school: "Monash University"
      department: "Bachelor of Computer Science (Algorithms and Software)"
      department_url: "https://www.monash.edu/study/courses/find-a-course/computer-science-c2001"
      school_url: "https://monash.edu"
      period: "2025 - 2027 (expected)"
    - school: "National Taipei University of Technology"
      department: "Associate of Engineering (Intelligent Automation Engineering)"
      school_url: "https://www-en.ntut.edu.tw/"
      department_url: "https://iae.ntut.edu.tw/index.php?Lang=en"
      period: "2019 - 2024"

  honors:
    - title: "International ICT Innovative Services Awards 2023"
      url: "https://innoserve.tca.org.tw/"
      content: |
        **2nd Place** in the competition with the project [Linux Odyssey](https://linuxodyssey.xyz)
    - title: "g0v sch001 4th Project Incubation Competition 2023"
      url: "https://sch001.g0v.tw/dash/brd/sch001-2023/list"
      content: |
        **Top prize** in the competition with the project [Linux Odyssey](https://linuxodyssey.xyz)

  work_experience:
    - company: "Monash University"
      company_url: "https://monash.edu"
      position: "Research Assistant"
      type: "Part-time"
      location: "Melbourne, Australia"
      period: "Jun. 2026 - Jul. 2026"
      tech: "Python / Tobii Pro / RxPy / Pygame"
      content: |
        - Developed a multimodal HCI experimentation platform integrating Tobii Pro eye-tracking with concurrent mouse capture to unify visual search and Fitts' law target-acquisition test
        - Engineered a real-time event-processing pipeline using RxPy (Functional Reactive Programming) to compose high-frequency gaze streams and mouse trajectories into unified reactive signals
        - Implemented a custom Finite State Automaton to govern the rigorous experiment lifecycle, enforcing valid state transitions in the core control logic
        - Built a responsive, cross-platform simulation environment in Pygame that renders dynamic 2D targets and visual feedback
    - company: "LIN, Pei-Yao Studio"
      company_url: "https://peiyao.run"
      position: "Fullstack Developer"
      type: "Freelance"
      location: "Taipei (Remote)"
      period: "Sep. 2025 - Oct. 2025"
      url: "https://wancat.cc/en/projects/synchan"
      tech: "TypeScript / Electron / React / WebSocket / Python / RxPy / Vosk"
      content: |
        - Built a client-server video synchronisation system [Synchan](https://wancat.cc/en/projects/synchan) in TypeScript/React/Electron, deployed across heterogeneous devices (Raspberry Pi, Mac, Android) in live art exhibitions
        - Designed a round-trip latency measurement protocol with moving-window median filtering, **achieving sub-5ms synchronisation** across multiple concurrent clients
        - Replaced seek-based correction with micro speed adjustment (0.95×–1.05×), solving browser seek latency (>0.5s) on Raspberry Pi without disrupting playback continuity
        - Packaged server and client as an Electron application to bypass browser autoplay restrictions and enable unattended startup, reducing exhibition setup to a single power-on
        - Extended the system with a speech-recognition-driven automation layer (Python/RxPy/Vosk) for real-time keyword detection and reactive light and video control, deployed on a Raspberry Pi. [Details](https://wancat.cc/en/projects/actionwire)

      
    - company: "2577 Full Lucky"
      company_url: "https://2577.com.tw"
      position: "Backend Developer"
      type: "Freelance"
      location: "Taipei (Remote)"
      period: "May 2024 - Oct. 2024"
      tech: "TypeScript, VueJS, Koa, Zod, Prisma, Swagger, PostgreSQL, GitHub Action, Google Cloud"
      content: |
        - Designed a polymorphic work schedule system supporting three attendance policies (fixed, flexible, time-slot) with shift work variants, using a shared interface to unify reporting logic across distinct implementations
        - Implemented middleware-based role-based access control across five roles (admin, manager, client manager, staff, resigned), centralising permission logic across all endpoints
        - Built leave and overtime request workflows with statutory annual leave calculation derived from Taiwanese labour law
        - Deployed to Google App Engine with Jest test coverage and CI/CD via GitHub Actions
    - company: "LikeCoin"
      company_url: "https://dao.like.co"
      position: "Fullstack Developer"
      location: "Global (Remote)"
      type: "Full-time"
      period: "Mar. 2022 - Aug. 2022"
      tech: "Go, Gin, PostgreSQL, VueJS, NuxtJS, Discord Bot"
      content: |
        - Designed and optimised a blockchain data indexer ingesting on-chain records from a Cosmos SDK chain into PostgreSQL, powering the company's primary products (liker.land and Writing NFT)
        - Normalised transaction-based NFT records into relational tables and introduced targeted indices, reducing NFT search latency **from ~1 minute to 2 seconds**
        - Exposed indexed data via a SQL-based REST API built on Go/Gin/PostgreSQL
        - Independently built three companion tools: an NFT record browser (Nuxt.js/Web3), a Discord bot for LIKE donations, and an NFT statistics dashboard (Vue.js/Web3)

    - company: "IBM"
      company_url: "https://ibm.com"
      position: "Backend Developer Intern"
      type: Part-time
      location: "Taipei, Taiwan"
      period: "Nov. 2021 - Feb. 2022"
      tech: "Jenkins, Linux Operation"
      content: |
        - Built a Jenkins CI/CD pipeline for a Node.js/AngularJS project, automating builds and publishing compiled releases to GitHub on git tag

  projects:
    - name: "LinuxOdyssey.xyz"
      url: "https://wancat.cc/en/projects/linuxodyssey"
      role: "Team Leader / Fullstack Developer / DevOps Engineer"
      period: "Jul. 2023 - Present"
      tech: "TypeScript / Go / Docker / WebSocket / VueJS / Traefik / TailwindCSS / MongoDB"
      description: Architected a server-side container orchestration system where each player receives an isolated Docker container with a real shell, delivering an install-free, real-terminal experience
      achievements:
        - Built a Go microservice running inside each container to pipe WebSocket connections directly to the shell, proxied via Traefik to bypass Node.js and scale to 30+ concurrent users
        - Implemented a Zsh hook and a Go CLI program capture pipeline to stream command and file-change events from containers to the backend for real-time quest validation
        - Modelled quest logic as a YAML-defined stage dependency graph (via Zod), enabling declarative authoring of multi-stage challenges with per-command error handling
        - "Designed a fog-of-war file system visualiser in the frontend: files are revealed progressively as users run commands (ls, touch, mv, etc.), with one-depth lookahead shown as unknown nodes, mirroring exploration mechanics from game design"
        - Deployed to 1,200+ registered users; validated in a one-time event with 180 junior high students, **60% of whom completed terminal tasks without assistance**
        


  extracurricular:
    - title: "Team Lead @ Biological Observation Monash"
      url: "https://biomonash.github.io"
      role: "Team Lead / Project Lead"
      period: "Aug. 2025 - Now"
      content: |
        - Restructured a 20-member team from siloed departments into a matrix of departments and cross-functional project teams, ensuring ecology and design perspectives are represented in every technical decision
        - Introduced an alternating meeting cadence (project-week / department-week) to balance cross-disciplinary collaboration with specialisation-focused knowledge sharing
        -  Leading full-stack development of a wildlife observation visualisation platform for Nillumbik Shire, built on Go/Gin/PostgreSQL and React/TypeScript/Leaflet (in progress)
    #  -  Standardised project management across all departments using Notion for task tracking, meeting minutes, and documentation
    # - title: "Liker.Social"
    #   url: "https://liker.social"
    #   role: "Founder & Executive Director"
    #   period: "Jan. 2020 - Apr. 2021"
    #   content: |
    #     - Raised $100K in LikeCoin to start up a Mastodon instance for the LikeCoin community.
    #     - 1.8K registered users.
    #     - Now maintained by team

  publications:
    - title: "An Effective Algorithm for Skew Correction in Text Images"
      url: "https://ieeexplore.ieee.org/document/9605083"
      authors: "C. -T. Chuang and H. -S. Lin"
      conference: "2021 International Conference on Fuzzy Theory and Its Applications (iFUZZY)"
      year: "2021"
      pages: "1-5"
      doi: "10.1109/iFUZZY53132.2021.9605083"

---
