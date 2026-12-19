# Learn with Ysh — Product Brief

## 1. Product vision
Learn with Ysh is a global language-learning adventure platform for Android and iOS. It is not Germany-only, not merely a phrasebook, and not a chatbot with lessons attached. Learners explore culturally inspired 3D worlds, visit real-world locations, meet characters, and complete structured learning missions.

Teach learners from absolute beginner to advanced/near-native mastery: scripts, letters, sounds, numbers, pronunciation, vocabulary, grammar, reading, writing, listening, speaking, and comprehension.

### Non-negotiable principles
- Global language catalogue including Indian and international languages.
- Complete learning across all five skill areas, plus scripts, alphabets, and numbers.
- Multiple saved language profiles, with only one active language at a time.
- Consistent isometric 3D miniature-world art direction.
- AI assists teaching; reviewed curriculum and assessment logic control progression.
- Separate progress, vocabulary, assessment history, and teacher context for every language profile.

## 2. Visual direction and world design
Use the supplied visual reference in the original product brief as the primary art-direction reference: a slightly elevated isometric view of a detailed miniature town with paved/cobblestone streets, shopfronts, florists, bakeries, cafés, trees, flowers, benches, lamps, small vehicles, signs, and warm natural light.

Art direction:
- Cute, polished, richly detailed isometric 3D; charming but not cheap or overly childish.
- Believable real-world architecture, objects, and culturally appropriate details.
- Warm natural daylight, golden hour, evening, and night variants.
- Consistent scale, materials, lighting, character proportions, and art direction across worlds.
- Avoid flat generic illustrations, sci-fi interfaces, robot teachers, and generic AI imagery.
- Optimise geometry, textures, lighting, and memory for mid-range phones.

World examples:
- French: Paris streets, bakeries, cafés, flower shops, museums, countryside.
- Japanese: Tokyo/Kyoto streets, traditional shops, temples, stations, gardens, seasonal scenes.
- English: London streets, parks, libraries, shops, stations; allow other regional worlds.
- Italian: piazzas, coastal villages, markets, cafés, restaurants.
- Korean: Seoul streets, cafés, markets, transport hubs, traditional neighbourhoods.
- German: town streets, bakeries, stations, castles, markets, cafés.
- Indian languages: appropriate Indian streets, homes, schools, markets, and transport hubs.

Do not assume one country represents every speaker. Support regional varieties and accent choices where relevant. Buildings can launch missions: bakery (food words), café (ordering), station (travel), school (introductions), supermarket (shopping), clinic (health vocabulary). Characters should respond naturally to learner choices. Support first-person and third-person camera modes, optional day/season/weather effects, reduced effects, and battery-saving settings.

## 3. Global language catalogue
The catalogue must be data-driven and expandable. Initial examples:
- India: Hindi, Telugu, Tamil, Kannada, Malayalam, Bengali, Marathi, Gujarati, Punjabi, Urdu, Odia, Assamese, Sanskrit, and more.
- Europe: English, German, French, Spanish, Italian, Portuguese, Dutch, Russian, Greek, Polish, and more.
- East Asia: Japanese, Korean, Mandarin Chinese, Cantonese, and more.
- Middle East: Arabic, Persian, Turkish, Hebrew, and more.
- Other regions: expand to African and other global languages.

For each language define its script, input methods, pronunciation model, curriculum, voice availability, regional varieties, reading direction, and localisation. A flag is not a language identifier.

## 4. Multiple languages, one active language
One account can save multiple language profiles, but only ONE profile is active in a learning session. The learner explicitly switches profiles to study another language.

On switching, load the selected language's world, curriculum, keyboard/input tools, teacher context, voice, vocabulary, lessons, assessments, and progress. Never reset, merge, or mix another profile's data. Use one `active_language_profile_id` per session. Account identity, subscription, and optional avatar identity may be shared; language-specific progress and memory remain separate. Where supported, allow a support/interface language distinct from the target language.

## 5. Learning pathways: zero to mastery
Offer both a placement assessment and a **Start from Zero** option.

Stages:
- Level 0 — Pre-beginner: letters/scripts, sounds, pronunciation, writing strokes, numbers, counting, character recognition.
- Level 1 — Beginner: greetings, names, family, colours, objects, food, days, words, simple sentences.
- Level 2 — Elementary: everyday conversations, foundational grammar, short reading, simple writing, slow listening.
- Level 3 — Intermediate: longer conversations, descriptions, stories, practical situations, grammar, comprehension.
- Level 4 — Upper intermediate: complex sentences, discussions, independent reading and writing.
- Level 5 — Advanced: professional communication, literature, presentations, idioms, advanced grammar.
- Level 6 — Mastery/near-native: nuance, cultural references, register, natural speech, regional expressions, specialist vocabulary.

Map to CEFR A1–C2 where appropriate; use suitable frameworks for languages where CEFR does not apply.

Script examples:
- English: ABC, letter sounds, spelling, numbers.
- Hindi: Devanagari characters, matras, pronunciation, writing.
- Telugu: vowels, consonants, gunింతాలు, numbers, writing.
- Japanese: hiragana, katakana, staged kanji.
- Korean: Hangul letters and syllable blocks.
- Arabic: letter forms, joining behaviour, right-to-left writing.
- Mandarin: pinyin, tones, characters, stroke order.
- Other scripts: expert-designed character and writing sequences.

## 6. Five essential skill areas
Track each skill separately:
1. Alphabet/script and writing: character recognition, sounds, tracing, handwriting, spelling, numbers, words, sentences, longer writing.
2. Reading: letters, syllables where relevant, words, sentences, dialogues, stories, articles, advanced texts.
3. Listening and understanding: sounds, words, slow speech, conversations, natural speed, accents, announcements, longer audio.
4. Speaking and pronunciation: sounds, words, sentences, role-play, everyday conversation, presentations, fluency.
5. Vocabulary and comprehension: meanings, examples, grammar, context, inference, complete-message understanding.

Vocabulary memorisation or chatbot conversation alone must not count as full proficiency.

## 7. Keyboard and writing input
When a language profile becomes active, show appropriate script and typing tools. Never silently change the phone's system keyboard.

Provide:
- In-app keyboard for script practice and beginner exercises.
- Guidance for enabling Android/iOS system keyboards.
- Transliteration where supported.
- Handwriting/tracing separately from keyboard typing.
- Support for diacritics, special characters, shaping, combining marks, and correct cursor behaviour.
- Japanese IME, Korean Hangul, Chinese pinyin/character input, and Arabic RTL where available.
- In-app input tools switch with the active language; system keyboard settings remain under the user's control.

## 8. AI teacher
Provide one persistent, customisable, friendly human-style AI teacher, shown full-screen in a teaching space and as a floating companion in the 3D world. It should not look like a robot.

- Custom 3D avatar; optional selfie-based likeness only with explicit consent.
- Customisable appearance, clothing, voice, and teaching style.
- Teacher identity may travel across profiles, but learning memory/context must be separate per language.
- Teacher can speak, listen, explain, read aloud, correct, role-play, ask questions, and recommend revision.
- Use the support language for explanations and active target language for practice, according to learner settings.
- Allow immediate or delayed corrections; do not interrupt every utterance.
- Provide captions and text alternatives for voice interactions.

Voice pipeline: speech input → recognition/realtime voice → active-profile context retrieval → AI response → speech output/captions → avatar animation → save relevant learning event. Use short-lived server-issued tokens. Never embed API secrets in the app. Do not retain raw voice by default.

## 9. Game progression and assessments
Progression: language world → proficiency stage → region/map → chapters → levels.

Mission types: Learn, Listen, Speak, Read, Write, Vocabulary, Grammar, Challenge, Topic Test, Checkpoint, and Revision.

Example bakery mission: learn food words; practise polite ordering; listen to dialogue; speak with shopkeeper; read menu; write an order; complete a test; unlock the next location.

Assessment rules:
- Topic tests: configurable short assessments (e.g. 5–10 questions).
- Area checkpoints: mixed-skill assessments (e.g. 15–20 tasks).
- Proficiency assessments: reading, listening, writing, and speaking where suitable.
- Revision missions for weak, missed, or forgotten content.
- Allow retries, replay, and targeted practice.
- Backend assessment engine validates answers, mastery, and unlocks. AI feedback alone cannot decide progression.
- Use reviewed core curriculum plus controlled AI-generated variations, not unlimited unreviewed AI content.

## 10. App screens and navigation
Main navigation: Explore, Adventure, Learn, Teacher, Rewards, Profile. A Home/dashboard can summarise active language, next mission, and progress.

Screens:
- Welcome, registration, sign-in, learner profile.
- Language catalogue, language details, region/accent, add-language, switcher.
- Placement test and Start from Zero.
- Dashboard, world explorer, world map, seasonal world, adventure map.
- Level selection, lesson details, lesson player, exercises.
- Alphabet/script studio, number studio, vocabulary notebook, grammar studio.
- Reading, writing, listening, speaking labs.
- Full-screen teacher, floating teacher, interactive 3D scenes, NPC conversations.
- Topic tests, checkpoints, proficiency assessments, results.
- Rewards, avatar customisation, profile, accessibility, settings.
- Subscriptions, payments, restore purchases, account management.
- Admin dashboard for catalogue, curriculum, missions, QA, analytics, content review.

## 11. Technical architecture (proposed)
- Mobile: Flutter for accounts, navigation, profiles, lessons, settings, subscriptions.
- 3D world: Unity for isometric environment, cameras, characters, animations, interactions.
- Backend: PostgreSQL/Supabase or equivalent for auth, profiles, curriculum, progress, permissions, APIs.
- AI/voice: server-mediated LLM and voice services; short-lived session tokens.
- Avatar: compatible 3D avatar system; consent-based selfie processing if offered.
- Analytics: Firebase Analytics or PostHog; Sentry or equivalent monitoring.
- Payments: Apple StoreKit and Google Play Billing with server-side verification.
- Admin: secure web dashboard for content, curriculum, QA, operations.

Architecture boundaries:
- Flutter owns standard app screens; Unity owns the 3D scene.
- Use one shared world scene with first-person and third-person camera rigs.
- Backend owns progress, assessment validation, and unlock rules.
- Unity displays backend-returned mission status; it does not independently award proficiency.
- Keep provider secrets server-side; apply row-level security.
- Build poor-network/offline fallbacks for essential lesson content where feasible.
- Validate Flutter–Unity integration early on real Android and iOS devices.

Suggested data entities: users, learner_profiles, language_catalogue, language_profiles, teacher_profiles, avatars, language_variants, scripts, input_methods, worlds, world_scenes, environment_configs, courses, proficiency_stages, modules, lessons, exercises, missions, mission_attempts, levels, assessments, assessment_attempts, vocabulary, user_vocabulary, grammar_topics, learning_memory, rewards, subscriptions, consents, and audit_logs. Link every language-specific course, vocabulary item, assessment, progress record, and teacher-memory entry to the correct language profile or language identifier.

## 12. Privacy, safety, accessibility
- Explicit consent for selfie avatar, microphone, and optional data storage.
- Explain data processing, retention, and deletion; provide account deletion and export.
- Least-privilege admin access and audit logs; private conversations are not open to ordinary admins by default.
- Child-appropriate safeguards and applicable legal compliance.
- Captions, text alternatives, adjustable text size, contrast, reduced motion.
- Data-saving and low-graphics settings.

## 13. Free and paid model
Hybrid free and premium plans are proposed, not final pricing:
- Free: language discovery, introductory lessons, limited AI teacher, basic world/avatar, introductory tests.
- Premium: full courses, expanded AI voice, more world areas, advanced avatar options, personalised revision, full assessments.

Set pricing and usage limits only after measuring AI, voice, hosting, and support costs. Clearly explain renewals, cancellation, restore purchases, and usage limits. Do not promise unlimited expensive real-time AI without a sustainable cost model.

## 14. Development phases
1. Foundation MVP: Flutter app, auth, multi-language profile architecture, reviewed beginner curriculum, text/audio teacher, progress, admin.
2. 3D prototype: Unity integration, isometric town, camera modes, interactive locations, adventure map, missions, assessments.
3. Full learning experience: voice conversations, NPC missions, floating teacher, writing/input tools, script practice, rewards, environment effects.
4. Global expansion: Indian and international languages, reviewed curricula, regional varieties, scripts, voices, worlds.
5. Scale and polish: performance, subscriptions, accessibility, analytics, security review, content operations, launch readiness.

Recommended MVP: one complete playable language world with several detailed locations, a reviewed beginner pathway, all five skill areas, script/number basics where relevant, one AI teacher, keyboard/input support, assessments, progress saving, and both camera modes. Design the global multi-language architecture from day one.

## 15. QA and launch checklist
- Multiple profiles can be added; only one is active at a time.
- Switching never loses or mixes progress, vocabulary, assessments, or teacher context.
- Script rendering and input work on Android and iOS; RTL and complex scripts are tested.
- Beginners can learn foundational letters, numbers, and sounds where relevant.
- All five skills appear in lessons and progress tracking.
- Isometric art direction is consistent and performs on target devices.
- Both camera modes work.
- AI feedback is level-appropriate and reviewed by qualified language experts.
- Backend validates assessment and unlock logic.
- Consent, deletion, purchase verification, and security controls are tested.
- Poor-network, microphone-denial, interruption, battery, and memory scenarios are tested.

## 16. Success measures
- Onboarding and first-lesson completion.
- Time to first meaningful learning activity.
- Weekly active learners and learning time.
- Progress in reading, writing, listening, speaking, and comprehension.
- Vocabulary retention and assessment improvement.
- Mission completion and revision return rate.
- Multi-language profile switching and retention.
- Free-to-paid conversion, renewal, and cancellation.
- AI/voice cost per active learner and app performance.

## 17. Delivery expectations
Product/design/engineering deliverables:
- Product requirements and user journeys.
- Information architecture and Figma-ready screens.
- Isometric art bible and Unity scene brief.
- Flutter/Unity integration plan.
- Database schema and API contracts.
- Curriculum/content model and QA workflow.
- AI teacher/voice specification.
- Keyboard/script specification.
- Assessment/progression rules.
- Privacy/security/accessibility plan.
- Phased MVP roadmap, team roles, risks, and acceptance criteria.

Do not remove or simplify the core requirements: global languages including Indian languages; multiple profiles but one active language at a time; independent progress; learning from first letters and numbers to advanced mastery; all five skills; language-aware input; and the supplied isometric 3D miniature-world visual style.
