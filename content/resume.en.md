---
title: "Résumé"
layout: "resume"
aliases:
  - /en/cv
resume:
  name: "Justin Hung-Shin Lin"
  email: "justin.linhs@pm.me"
  github: "https://github.com/lancatlin"
  website: "https://wancat.cc"

  education:
    - school: "Monash University"
      department: "Bachelor of Computer Science"
      department_url: "https://www.monash.edu/study/courses/find-a-course/computer-science-c2001"
      school_url: "https://monash.edu"
      period: "2025 - 2027 (expected)"
    - school: "National Taipei University of Technology"
      department: "Associate of Engineering (Intelligent Automation Engineering)"
      school_url: "https://www-en.ntut.edu.tw/"
      department_url: "https://iae.ntut.edu.tw/index.php?Lang=en"
      period: "2019 - 2024"

  # honors:
  #   - title: "International ICT Innovative Services Awards 2023"
  #     url: "https://innoserve.tca.org.tw/"
  #     content: |
  #       **2nd Place** in the competition with the project [Linux Odyssey](https://linuxodyssey.xyz)
  #   - title: "g0v sch001 4th Project Incubation Competition 2023"
  #     url: "https://sch001.g0v.tw/dash/brd/sch001-2023/list"
  #     content: |
  #       **Top prize** in the competition with the project [Linux Odyssey](https://linuxodyssey.xyz)
  #   - title: "Creative Competition in Mechatronics, Artificial Intelligence & Electric Vehicle for Higher Education Institutes 2021"
  #     url: "https://www.chengde.org.tw/"
  #     content: |
  #       **Honorable mention** with the project EyeDrone

  work_experiences:
    - company: "2577 Full Lucky"
      company_url: "https://2577.com.tw"
      position: "Backend Developer"
      type: "freelance"
      location: "Taipei (Remote)"
      period: "May 2024 - Oct. 2024"
      tech: "TypeScript, VueJS, Koa, Zod, Prisma, Swagger, PostgreSQL, GitHub Action, Google Cloud"
      content: |
        - Developed a web-based staffing system for scheduling, attendance, and leave management. ([2577.com.tw](https://2577.com.tw))
        - Enabled real-time employee attendance reporting for supervisor visibility.
        - Implemented customizable work schedules, leave quotas, and annual leave calculation methods.
        - Built RESTful APIs using TypeScript, Koa, Prisma, Zod, and Swagger for documentation.
        - Ensured reliability through Jest testing and deployed to Google App Engine with CI/CD.
    - company: "LikeCoin"
      company_url: "https://dao.like.co"
      position: "Fullstack Developer"
      location: "Global (Remote)"
      period: "Mar. 2022 - Aug. 2022"
      tech: "Go, PostgreSQL, VueJS, NuxtJS, Discord Bot"
      content: |
        - Designed and optimised a blockchain data indexer ingesting on-chain records from a Cosmos SDK chain into PostgreSQL, powering the company's primary products (liker.land and Writing NFT)
        - Normalised transaction-based NFT records into relational tables and introduced targeted indices, reducing NFT search latency **from ~1 minute to 2 seconds**
        - Exposed indexed data via a SQL-based REST API built on Go/Gin/PostgreSQL
        - Independently built three companion tools: an NFT record browser (Nuxt.js/Web3), a Discord bot for LIKE donations, and an NFT statistics dashboard (Vue.js/Web3)

    - company: "IBM"
      company_url: "https://ibm.com"
      position: "Backend Developer Intern"
      location: "Taipei, Taiwan"
      period: "Nov. 2021 - Feb. 2022"
      tech: "Jenkins, Linux Operation"
      content: |
        - A deep-learning-based, untranslated hard-coded string detection tool.
        - Set up a Jenkins CI/CD workflow for a NodeJS and AngularJS project.
        - Automatically published GitHub releases with compiled executable files by Git tag.

  projects:
    - name: "LinuxOdyssey.xyz"
      url: "https://linuxodyssey.xyz"
      role: "Team Leader / Fullstack Developer / DevOps Engineer"
      period: "Jul. 2023 - Present"
      tech: "TypeScript / VueJS / Docker / MongoDB / WebSocket / TailwindCSS"
      description: "An interactive terminal teaching website tailored for beginners in programming and Linux, introducing a gamified learning experience to turn Linux command learning into an engaging activity."
      achievements:
        - "Provides a Docker-based development environment for users to practice Linux commands without installing Linux. Uses WebSocket to implement a real-time terminal on the website."
        - "Managed DevOps workflows with GitHub Actions for continuous integration and deployment, maintaining high code quality and facilitating agile development practices."
        - "Tested by 180 junior high students who had no experience in programming or Linux. 60% of them were able to use the terminal to complete the tasks without any help."
        
    - name: "Synchan"
      url: "/en/projects/synchan"
      period: "2024 - 2025"
      tech: "TypeScript / Electron / React / tRPC / WebSocket / Redux"
      description: Built a client-server video synchronisation system in TypeScript/React/Electron, deployed across heterogeneous devices (Raspberry Pi, Mac, Android) in live art exhibitions
      achievements:
        - Designed a round-trip latency measurement protocol with moving-window median filtering, achieving sub-5ms synchronisation across multiple concurrent clients
        - Replaced seek-based correction with micro speed adjustment (0.95×–1.05×), solving browser seek latency (>0.5s) on Raspberry Pi without disrupting playback continuity
        - Packaged server and client as an Electron application to bypass browser autoplay restrictions and enable unattended startup, reducing exhibition setup to a single power-on


  extracurricular:
    - title: "Team Lead @ Biological Observation Monash"
      url: "https://biomonash.github.io"
      role: "Team Lead / Project Lead"
      period: "Aug. 2025 - Now"
      content: |
        - Restructured a 20-member team from siloed departments into a matrix of departments and cross-functional project teams, ensuring ecology and design perspectives are represented in every technical decision
        - Introduced an alternating meeting cadence (project-week / department-week) to balance cross-disciplinary collaboration with specialisation-focused knowledge sharing
        -  Standardised project management across all departments using Notion for task tracking, meeting minutes, and documentation
        -  Leading full-stack development of a wildlife observation visualisation platform for Nillumbik Shire, built on Go/Gin/PostgreSQL and React/TypeScript/Leaflet (in progress)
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

  skills:
    languages: "TypeScript, JavaScript, Go, Python"
    frameworks: "Vue, React, Nuxt, Django, TensorFlow"
    databases: "PostgreSQL, MySQL, MongoDB"
    devops: "GitHub Actions, Linux, Docker, Jenkins, Proxmox"
---
