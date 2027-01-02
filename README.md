# Humanome 3D Anatomy MCP Plugin for Cursor & Grok Bot

[Humanome](https://humanome.co) is an interactive 3D human anatomy atlas and lab practical study platform for students, clinicians, educators, and artists. This plugin connects Cursor, Grok Bot, and any OAuth 2.1 MCP client directly to Humanome's remote Streamable HTTP MCP server (`https://humanome.co/api/mcp/connect`).

## One-Click OAuth 2.1 Setup

- **Remote MCP Server:** `https://humanome.co/api/mcp/connect`
- **Protected Resource Discovery (RFC 9728):** `https://humanome.co/.well-known/oauth-protected-resource`
- **Authorization Server Metadata (RFC 8414):** `https://humanome.co/.well-known/oauth-authorization-server`
- **Authentication:** OAuth 2.1 with Dynamic Client Registration (RFC 7591), PKCE S256, rotating refresh tokens, and RFC 7009 token revocation.

When you add this plugin in Cursor or Grok Bot, click **Connect** to sign in or create a free Humanome account and approve access. Installing and using the plugin's MCP tools is free, with optional Pro membership or printable study packs available if you choose to upgrade.

## Included Tools (31)

1. `quiz_anatomy_structures`: Quiz on human anatomy with rendered 3D pictures of bones, muscles, nerves, vessels, brain regions, and organs.
2. `quiz_histology_slides`: Quiz on identifying epithelial, connective, muscle, and nervous tissues on real microscope slides.
3. `look_up_anatomy_structure`: Look up any human anatomical structure by name, spelling variant, or lab-sheet abbreviation with a direct 3D link.
4. `list_lab_practical_structures`: List high-yield structures tested on A&P lab practicals section by section.
5. `search_anatomy_quizzes`: Search interactive 3D anatomy quiz decks, histology quizzes, timed spotters, and nursing/medical exam decks.
6. `lookup_anatomical_structure`: Retrieve structured 3D atlas metadata for bones, bone markings, muscles, nerves, vessels, brain regions, and organs.
7. `map_spring_syllabus_modules`: Map A&P I, A&P II, nursing, medical, PA, or DPT syllabi to matching 3D lab modules.
8. `get_spring_ap2_practical_guide`: Retrieve structured A&P II lab practical study guides (heart, vessels, respiratory, digestive, urinary, endocrine, reproductive).
9. `get_spring_study_packs`: Browse Humanome's 6 Spring 2027 Anatomy & Lab Practical Study Packs.
10. `get_practical_exam_hubs`: Retrieve 15 high-intent course, board, and bell-ringer anatomy exam hubs (HAPS, USMLE, COMLEX, NCLEX, PA-CAT, MCAT/DAT).
11. `compare_anatomy_platforms`: Compare Humanome against major anatomy study tools and 3D atlases.
12. `lookup_anatomical_region`: Open any of 20 regional 3D pin-atlas hubs (brachial plexus, cranial nerves I-XII, rotator cuff, forearm, and more).
13. `get_clinical_pathway_deck`: Retrieve 15 interactive clinical pathway and lesion 3D flashcard decks.
14. `get_practical_exam_drill`: Retrieve 15 timed practical exam 3D drill hubs (OSCE, USMLE, NCLEX, PANCE, NPTE, INBDE).
15. `get_exam_prep_hub`: Retrieve 20 anatomy exam-prep hubs including year-round fitness and allied-health certifications.
16. `get_international_anatomy_hub`: Retrieve native-language 3D anatomy hubs and exam guides (Spanish, German, French, Portuguese, and more).
17. `get_anatomy_spot_test`: Retrieve timed 30-, 60-, and 90-second anatomy spot tests, MBBS spotters, and bell-ringer practicals.
18. `find_view_to_show_client`: Find a clean 3D anatomy view for physical therapists, chiropractors, clinicians, and trainers to show patients or clients.
19. `make_study_group_quiz`: Generate a shareable 3D study-group quiz link on any anatomy topic.
20. `make_anatomy_diagram`: Open Humanome's labeled or blank anatomy diagram maker for slides, handouts, and worksheets.
21. `find_drawing_reference`: Find 3D anatomical pose and ecorche references for artists, animators, and sculptors.
22. `make_injury_exhibit`: Build clear 3D anatomical injury views for legal, mediation, and insurance review.
23. `inspect_facial_anatomy_zone`: Inspect facial anatomy danger zones, layers, vessels, and nerves for aesthetic clinicians.
24. `inspect_dental_anatomy_module`: Retrieve 3D head-and-neck anatomy modules for INBDE, NBDHE, and local-anesthesia exams.
25. `get_syllabus_lab_module`: Retrieve shareable A&P I, A&P II, nursing, and pre-med 3D lab practical modules for instructors and TAs.
26. `build_anatomy_study_stack`: Assemble a program-specific anatomy study workflow by degree track.
27. `build_artist_anatomy_plan`: Assemble a 30-day 3D anatomy study plan for 3D sculptors and figure artists.
28. `get_lms_3d_lab_embed`: Return zero-login 3D anatomy lab URLs and iframe embed snippets for Canvas, Moodle, Blackboard, and Google Classroom.
29. `get_clinical_licensing_pathway`: Return clinical anatomy localization answers, exam blueprints, and 3D spotter links.
30. `get_study_pack_checkout`: Retrieve printable A&P study packs, multi-pack bundles, and Blender 3D anatomy packs with verified checkout links.
31. `get_my_study_account`: Return the OAuth 2.1 connected Humanome account email, Pro membership status, and checkout links.

## Reviewer Test Prompts

1. **Look up a structure on the 3D body:**
   > "Look up the brachial plexus and flexor digitorum profundus in Humanome and give me a quick lab practical summary."
2. **Start a 3D anatomy quiz:**
   > "Quiz me on 5 skull bones and foramina using Humanome."
3. **Check connected account status:**
   > "Check my connected Humanome study account status."

## Links

- 3D Anatomy Atlas: https://humanome.co
- Interactive Quizzes: https://humanome.co/quiz
- Privacy Policy: https://humanome.co/legal/privacy
- Terms of Service: https://humanome.co/legal/terms
- Support: https://humanome.co/contact (`hello@humanome.co`)

## Discovery Manifests & 2027 3D Anatomy Resources

- **AI Catalog & MCP Server Card:** `https://humanome.co/.well-known/ai-catalog.json` | `https://humanome.co/.well-known/mcp/server-card.json`
- **npm stdio bridge (`humanome-mcp@1.0.5`):** `npx -y humanome-mcp`
- **Spring 2027 Student Buyer Guide & Open Feeds (CC BY-SA 4.0):** https://humanome.co/spring-2027-anatomy-guide | https://humanome.co/feeds/3d-anatomy-buyer-guide.json
- **3D Clinical Organs & Joints Pack ($29) & Complete 5-Pack 3D Bundle ($59, save $68):** https://humanome.co/anatomy-models/3d-pack | [Gumroad](https://humanome.gumroad.com/l/complete-3d-anatomy-bundle) | [itch.io Bundle](https://itch.io/s/255698/complete-3d-anatomy-creator-educator-bundle-5-packs)
