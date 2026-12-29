# Course Creation Context

A comprehensive guide and specification for autonomously creating and registering courses in the [course-repo](https://github.com/courseflow-content/course-repo).

## Overview

This repository contains all the knowledge and specifications needed to develop an application that can autonomously:
- Create course configuration files
- Register courses in the course-repo
- Manage course metadata and repository links
- Handle Git workflows for course registration

## Contents

This pack follows the same levels as the [generation guidelines](../course-generation-guidelines/README.md): files here are for every course, and subject files say so.

- **[RESUME_TO_OFFER_ARCHETYPE.md](RESUME_TO_OFFER_ARCHETYPE.md)** - Context for the **Resume-to-Offer** course archetype: candidate-specific, company-targeted interview preparation whose syllabus is *derived* from a resume × a target company rather than authored in advance. Covers:
  - How this archetype differs from a subject-teaching technical course
  - The fixed chapter pipeline (Target Lock → Company Dossier → Resume Audit & Score → Tech Stack Defined → Introduction → Gap Map → Round Prep → Readiness Call)
  - Provenance tagging for company process facts
  - Archetype non-negotiables (no fabricated company facts, auditable scores, private-by-default, honest verdicts)
  - Registration schema (`archetype`, `visibility`)

- **[ml/](ml/)** - Everything for planning a **machine-learning course**, one course per model:
  - [ML_COURSE_ARCHETYPE.md](ml/ML_COURSE_ARCHETYPE.md): the chapters, files, build commands and order of work
  - [models/](ml/models/): one planning sheet per model, approved by the owner before lessons are written
  - [comparisons_used.md](ml/comparisons_used.md): everyday comparisons already used, and ones to avoid
  - Works with the [Core Checklist](../course-generation-guidelines/generic/07_core_checklist.md) and the [ML rules](../course-generation-guidelines/ml/ml_rules.md), which must be read before generating

- **[LEARNER_EXPERIENCE_DESIGN.md](LEARNER_EXPERIENCE_DESIGN.md)** - *(proposal, not yet ratified)* How courses should **look and feel**, raised because delivered chapters read as dense prose. Covers:
  - Why a marketing landing page and a study chapter need opposite designs
  - What transfers from reference products (journey framing, time costs, comparison tables, own-progress counters) and what must be refused (invented social proof, sales urgency, decorative imagery)
  - Seven concrete design moves, ordered by value per hour
  - The content-side / renderer-side split, and which work is blocked on which
  - Constraints that do not move regardless of presentation

- **[COURSE_CREATION_GUIDE.md](COURSE_CREATION_GUIDE.md)** - Complete course creation specification including:
  - Repository architecture and structure
  - Configuration file hierarchy
  - Course entry specifications
  - Step-by-step workflow
  - Naming conventions
  - Validation checklist
  - Git workflow
  - Error handling
  - Example implementations

## Key Features

### Course Structure
- Hierarchical organization: Navigation → Categories → Subcategories → Courses
- JSON-based configuration system
- Flexible metadata storage
- GitHub repository integration

### Supported Categories
- Cloud (Azure, AWS, GCP)
- Data Science
- GenAI
- DevOps
- Extensible for new categories

### Course Entry Fields
- Course ID and title
- Detailed description
- Author information
- Tags and keywords
- Thumbnail/media
- GitHub repository details (owner, repo name, branch)

## Quick Start

To create a new course:

1. **Determine Category**: Check if course fits in existing category or needs new one
2. **Create Config Files**: 
   - Category index file (if new category)
   - Course entry file with metadata
3. **Update categories.json**: Add new category entry if needed
4. **Git Operations**: Stage, commit, and push to main branch

See [COURSE_CREATION_GUIDE.md](COURSE_CREATION_GUIDE.md) for detailed instructions.

## Example Use Case

Creating "DevOps Fundamentals" course:

```
Files Created:
- config/devops/devops.json
- config/devops/devops-fundamentals.json

Files Updated:
- config/categories.json (added DevOps category)

Result:
DevOps category with "DevOps Fundamentals" course registered in course-repo
```

## Application Development

This context is designed for developers building autonomous course creation applications. Use this guide to:
- Understand the course registration system
- Implement file generation logic
- Automate Git workflows
- Validate course metadata
- Handle errors and edge cases

## Course-Repo Integration

All configurations reference the main [course-repo](https://github.com/courseflow-content/course-repo):
- Owner: `courseflow-content`
- Repository: `course-repo`
- Main branch: `main`

Individual courses reference their own repositories with author/name/branch information.

## License

MIT - Use freely for course creation and development applications

## Author

Created by: Vinod Seth
Date: 2026-06-24
