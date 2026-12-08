# Schedule, owners, dependencies, and risks

This reuses the exact eight jobs and 12 task titles from STUDIO 01. Estimates are planning estimates; owners are roles, not named hires.

## Eight studio jobs
1. Game Designer
2. Programmer
3. Pixel Artist
4. Sound Designer
5. QA Tester
6. Marketing / Ads
7. Player Support
8. Project Manager

## Work plan

| Stage / order | STUDIO 01 task (unchanged) | Owner | Estimate | Depends on | Stage outcome |
|---|---|---|---:|---|---|
| Try the idea 1 | Research three similar dress-up/creator games | Game Designer | 6 h | None | Audience and differentiation notes |
| Try the idea 2 | Sketch the main creator screen and test the paper layout | Game Designer + QA Tester | 5 h | Task 1 | Paper layout a tester can navigate |
| Try the idea 3 | Create a tiny sample character and starter palette | Pixel Artist | 8 h | Task 1 | Small art sample and palette |
| Make it 4 | Create the first small set of character and wardrobe art | Pixel Artist | 32 h | Tasks 2, 3 | Starter art set |
| Make it 5 | Build the character preview and category controls | Programmer | 40 h | Tasks 2, 4 | Basic customization loop |
| Make it 6 | Add save/reopen gallery and gentle UI sounds | Programmer + Sound Designer | 24 h | Task 5; sound can overlap late task 5 | Save/reopen flow and optional audio |
| Test it 7 | Test touch controls and layout on a phone-sized screen | QA Tester | 8 h | Tasks 5, 6 | Mobile usability findings |
| Test it 8 | Test mouse controls and layout on PC | QA Tester | 6 h | Tasks 5, 6 | PC usability findings |
| Test it 9 | Test combinations and fix save/display bugs | QA Tester + Programmer | 16 h | Tasks 7, 8 | Tested build candidate and bug list |
| Release it 10 | Prepare store description and screenshots | Marketing / Ads | 8 h | Tasks 4, 5, 9 | Accurate listing draft and screenshots |
| Release it 11 | Prepare release checklist and coordinate launch | Project Manager | 5 h | Tasks 9, 10 | Release decision checklist |
| Release it 12 | Collect player questions and plan a small update | Player Support + Game Designer | 6 h | Task 9; support plan can be drafted earlier | Feedback categories and update backlog |

**Total estimated task effort: 164 hours.** Some tasks overlap, but dependencies show what must be ready first.

## Four stage outcomes
- **Try the idea:** confirm audience, difference, and understandable screen layout before spending heavily.
- **Make it:** create a small consistent wardrobe and a complete customize/save/reopen loop.
- **Test it:** verify touch and mouse use, combinations, display, and saved looks; fix release-blocking bugs.
- **Release it:** publish only accurate product information, complete the checklist, and use feedback to plan a small update.

## Three risks and backup plans

| Risk | Why it matters | Backup plan |
|---|---|---|
| Art and feature scope grows too large | A huge wardrobe can delay the core creator | Launch with a small polished starter wardrobe; move extra themes to later optional packs |
| Saving or device layouts fail | Players may lose looks or struggle on small screens | Make save/reopen and phone/PC layout release-blocking tests; delay the pretend launch if they fail |
| Store discovery and cosmetic sales are weaker than expected | Free downloads do not guarantee pack purchases | Keep the core experience satisfying for free, use small updates and clear screenshots, and reduce ongoing marketing spend rather than adding pressure or pay-to-win features |

The Project Manager checks dependencies and stage outcomes at each handoff. Marketing may only describe features that pass Task 9 testing. Player Support feeds recurring issues back to Game Designer and QA.
