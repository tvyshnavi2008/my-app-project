# Learn with Ysh

A global language-learning adventure platform for Android and iOS.

## Project status
- Product brief and initial development guidance are documented in `docs/`.
- This repository is at the documentation/setup stage; application source code has not been generated yet.
- The first implementation should be planned and reviewed before major code changes.

## Start here
1. Read [Product Brief](docs/PRODUCT_BRIEF.md).
2. Read [Development Roadmap](docs/DEVELOPMENT_ROADMAP.md).
3. Follow [AI Collaboration Rules](docs/AI_COLLABORATION.md).

## Core product rules
- Support Indian and international languages.
- A learner may save multiple language profiles, but only one language is active in a learning session.
- Switching language must load the correct curriculum, script/input tools, teacher context, and independent progress.
- Teach script/letters, numbers, reading, writing, listening, speaking, vocabulary, grammar, and comprehension.
- Use culturally appropriate, polished isometric miniature 3D worlds.
- AI assists learning; reviewed curriculum and backend assessment rules control mastery and progression.

## Proposed technology direction
- Flutter: mobile app screens and navigation.
- Unity: interactive isometric 3D worlds.
- PostgreSQL/Supabase-style backend: accounts, profiles, curriculum, progress, permissions, and APIs.
- Server-mediated AI and voice services; never expose provider secrets in the client.
- Validate Flutter–Unity integration on real Android and iOS devices.

See the linked documents for requirements and phased delivery.
