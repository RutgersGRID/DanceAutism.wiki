# Development Roadmap

The Brain Dance Game follows a phased development approach to ensure thorough testing and refinement at each stage. This roadmap outlines the progression from concept to completed product, with clear milestones and deliverables.

## Where we are now (updated 2026-10-16)

The **vertical slice (Phase 2) is nearly complete**, and the first part of Phase 4 has started early: all
eight BrainDance components can now be played, with draft moves. The work left before the grant-committee
demo is testing and tuning, not new features.

Each feature has a plan in the game repo's [`Assets/Plans/`](https://github.com/RutgersGRID/Movement4Brain/tree/main/Assets/Plans) folder, with what
was built and what the playtests found. Follow-ups are [GitHub issues](https://github.com/RutgersGRID/Movement4Brain/issues).

### Done

- **The whole flow of the game:** title, room and camera setup, main menu, settings, music player,
  progress, dance start and demos, countdown, the dance, summary, and done or retry.
- **Body tracking on the player's own computer:** Google's MediaPipe Pose Landmarker, which includes a
  person detector, so an empty room or a player close to a laptop is no longer mistaken for a body
  ([plan](https://github.com/RutgersGRID/Movement4Brain/blob/main/Assets/Plans/mediapipe-tracking.md)). No camera frames or body positions leave the device.
- **Three ways to play, all first-class:** standing, sitting with the chair in view, and sitting close to
  the camera at a desk. Each has its own moves, made from the body parts that position can show.
- **The dance stage** ([plan](https://github.com/RutgersGRID/Movement4Brain/blob/main/Assets/Plans/dance-stage.md)): a side rail holds all the words, so nothing is written
  over the player. Before a dance it checks the player is framed and names the one thing to fix ("tilt your
  camera down a little"). The state is shown big: *Get in the picture*, *Ready!*, *Dancing!*, *Paused*,
  *Complete!*. When a dance ends the player stays in the camera, and can dance again, try another way of
  playing, or go on to the next dance.
- **How a dance feels** ([plan](https://github.com/RutgersGRID/Movement4Brain/blob/main/Assets/Plans/dance-feel.md)): a move counts when it is held for a moment (longer or
  shorter with Game Speed), so nothing happens by accident. Targets are measured on the body, so they work
  near or far from the camera. Players start by raising a hand (beside the face at the desk) or pressing Start.
- **A beat for each component** ([plan](https://github.com/RutgersGRID/Movement4Brain/blob/main/Assets/Plans/dance-beat.md)): tempos from the soundtrack (Cross-Lateral is
  100 BPM), a 1-2-3-4 count and "On the beat!". The beat guide can be turned off.
- **All eight components playable** ([plan](https://github.com/RutgersGRID/Movement4Brain/blob/main/Assets/Plans/all-patterns.md)) in every way of playing, one after another.
  Cross-Lateral is the most developed. The moves for the other seven are **placeholders** until Natalie's
  choreography arrives.
- **Accessibility settings:** text size, contrast, colour-vision palettes, reduced screen movement, and
  toggles for the beat guide, the partner character and the camera picture itself.
- **A macOS app** that builds and passes its start-up self-check.

### Before the committee demo

| Task | Issue |
|---|---|
| Rebuild the macOS app and play a full dance in it, on the demo machine | [#121](https://github.com/RutgersGRID/Movement4Brain/issues/121) |
| Play all eight components in every way of playing, and tune the moves that are slow to land | [#118](https://github.com/RutgersGRID/Movement4Brain/issues/118) |
| Check the hand-up start for seated players | [#110](https://github.com/RutgersGRID/Movement4Brain/issues/110) |
| Check that stepping out of the picture mid-dance pauses the dance | [#107](https://github.com/RutgersGRID/Movement4Brain/issues/107) |
| Make text fit at large sizes on three older screens | [#122](https://github.com/RutgersGRID/Movement4Brain/issues/122) |
| Nice to have: arrows and outlines for the new kinds of move (lean, tilt, keep still) | [#117](https://github.com/RutgersGRID/Movement4Brain/issues/117) |

### Waiting on others

| What | Who | Issue |
|---|---|---|
| The real moves for all eight components, in all three ways of playing (including what "lower body" means when seated) | Natalie | [#114](https://github.com/RutgersGRID/Movement4Brain/issues/114) |
| The music in the game's sound banks, so the beat can follow the music | whoever holds the FMOD Studio project | [#115](https://github.com/RutgersGRID/Movement4Brain/issues/115) |
| A licence for the code | the team | [#113](https://github.com/RutgersGRID/Movement4Brain/issues/113) |
| Update Screenflow §24: the dance now finishes in the camera | spec owners | [#116](https://github.com/RutgersGRID/Movement4Brain/issues/116) |
| Confirm the funding acknowledgement and team list in the README | the team | — |
| Review what the game would record for the longitudinal study (study session log), and answer its seven questions | IRB owner | [#126](https://github.com/RutgersGRID/Movement4Brain/issues/126) |

### After the slice

- Remove the old pose-tracking code ([#119](https://github.com/RutgersGRID/Movement4Brain/issues/119)).
- Test on Windows and on older, slower computers ([#120](https://github.com/RutgersGRID/Movement4Brain/issues/120)).
- An animated partner character who dances along.
- Older follow-ups: controller support on the Music Player slider ([#98](https://github.com/RutgersGRID/Movement4Brain/issues/98)) and the camera settings page
  ([#95](https://github.com/RutgersGRID/Movement4Brain/issues/95)), standing and seated orientation ([#92](https://github.com/RutgersGRID/Movement4Brain/issues/92), [#91](https://github.com/RutgersGRID/Movement4Brain/issues/91)), beatmap documentation ([#93](https://github.com/RutgersGRID/Movement4Brain/issues/93)), art from
  Figma ([#90](https://github.com/RutgersGRID/Movement4Brain/issues/90)), developer-tool bugs and clean-ups ([#100](https://github.com/RutgersGRID/Movement4Brain/issues/100), [#101](https://github.com/RutgersGRID/Movement4Brain/issues/101)).
- Then the rest of Phase 4 and Phase 5 below: achievements, the Hub World, and IRB-approved testing with
  players.

**User Impact Assessment:**
- **Alex:** Every extra (sounds, beat guide, partner, even the camera picture) can be turned off
- **Jamie:** One big state word at a time, and one thing to fix, said plainly
- **Maya:** Desk play works close to a laptop, with no room to clear
- **Dr. Taylor:** The choreography comes from the dance partner, not from the developers

---

The phases below are the plan as written in 2025. They are kept as the project's overall shape.

## Phase 1: Concept Development (Completed)

### Objectives
- Establish core game concept and Brain Dance integration
- Assess technical feasibility
- Develop preliminary music composition
- Define target user personas and needs

### Deliverables
- Concept document outlining game purpose and structure
- Initial storyboard sketches
- Preliminary music samples from Aaron Vaders-Collins
- Technical feasibility assessment
- User persona definitions

**User Impact Assessment:**
- **All Users:** Core concept tailored to meet varied needs
- **Jamie & Alex:** Careful consideration of neurodivergent needs from inception
- **Dr. Taylor:** Evidence-based foundation aligned with therapeutic goals

## Phase 2: Vertical Slice Development (Current, nearly complete)

### Objectives
- Create polished implementation of Cross-Lateral component
- Develop core technical systems for camera-based interaction
- Establish visual identity and user interface
- Implement basic audio framework

### Deliverables
- Functional prototype of Cross-Lateral ("Complexity") component
- Working camera capture and pose detection system
- Prototype Unity environment with core functionality
- Basic visual assets and UI elements
- Integrated "soothe" and "groove" audio elements
- Technical testing documentation

**Development Focus (2025):**
- Movement4Motion (m4m) tool implementation for pose detection
- Depth mapping visualization options
- Cross-lateral movement pattern recognition
- User interface for demonstration and feedback
- Testing on standard hardware configurations

**User Impact Assessment:**
- **Alex:** Early testing focuses on coordination challenges
- **Jamie:** Visual instruction clarity assessed with similar users
- **Maya:** Interface tested for intuitive use with minimal instruction
- **Dr. Taylor:** Therapeutic accuracy validated with professionals

## Phase 3: Expanded Storyboard & Design Document

### Objectives
- Develop comprehensive game flow documentation
- Create detailed visual assets for all components
- Complete audio composition for full experience
- Define accessibility feature specifications
- Expand user interface design

### Deliverables
- Comprehensive game design document
- Complete visual storyboard showing all game states
- Full audio composition suite from Aaron Vaders-Collins
- Detailed accessibility implementation plan
- Hub World design specifications
- Visual asset library

**Planned Activities:**
- Detailed storyboarding of all 8 Brain Dance components
- Design of title screen, menus, and transitions
- Flow mapping of complete user experience
- Multiple visual concepts for review and selection
- Documentation of complete game mechanics

**User Impact Assessment:**
- **Alex:** Visual and audio customization options prioritized
- **Jamie:** Clear visual progressions and transitions designed
- **Maya:** Flexibility and variable session design considered
- **Dr. Taylor:** Professional interface aligned with therapeutic documentation

## Phase 4: Full Prototype Development (started: all eight components playable with draft moves)

### Objectives
- Expand from vertical slice to complete implementation
- Develop all eight Brain Dance components
- Refine motion detection and feedback systems
- Implement Hub World interface
- Create complete achievement system

### Deliverables
- Functional prototype with all components
- Completed Hub World implementation
- Full achievement and progress tracking system
- Alpha version for internal testing
- Technical documentation for all systems

**Planned Activities:**
- Implementation of remaining seven Brain Dance components
- Development of complete achievement framework
- Creation of full progress tracking system
- Alpha testing with development team
- Technical optimization for performance

**User Impact Assessment:**
- **Alex:** Testing progression from simple to complex components
- **Jamie:** Visual reward system evaluated for motivation
- **Maya:** Variable difficulty and component selection tested
- **Dr. Taylor:** Assessment of therapeutic progression logic

## Phase 5: User Testing & Refinement

### Objectives
- Conduct thorough testing with target user groups
- Collect structured feedback through IRB-approved research
- Refine game based on user input
- Optimize for varying hardware capabilities
- Prepare for release

### Deliverables
- Beta version incorporating testing feedback
- User testing documentation and research findings
- Optimized final build
- User guide and support documentation
- Launch plan

**Planned Activities:**
- IRB-approved testing with neurodivergent participants
- Structured feedback collection and analysis
- Iterative refinement of user experience
- Performance optimization across hardware configurations
- Documentation finalization

**User Impact Assessment:**
- **Alex:** Testing with similar users to validate sensory considerations
- **Jamie:** Evaluation with children of various ages and abilities
- **Maya:** Testing in limited space environments for accessibility
- **Dr. Taylor:** Validation with occupational therapists for clinical use

## Phase 6: Release & Post-Launch Support

### Objectives
- Official release of completed game
- Gather ongoing usage data and feedback
- Develop plans for updates and enhancements
- Expand research component

### Deliverables
- Released product
- Support documentation and resources
- Update roadmap based on initial feedback
- Research publication plan

**Planned Activities:**
- Official launch
- Support system implementation
- Ongoing data collection (with consent)
- Research analysis and publication preparation
- Community engagement and feedback channels

**User Impact Assessment:**
- **All Users:** Monitoring of adoption and engagement
- **Dr. Taylor:** Professional community feedback collection
- **Research Community:** Data analysis for therapeutic outcomes

## Budget Allocation Across Phases

### Current Funding
- **$1,500:** Core coding and software development
- **$3,000:** Game design consultation and storyboard development
- **$1,000:** Dance components and motion design
- **$500:** Game testing and research participation
- **Total: $6,000**

### Budget Distribution
- **Phase 1 (Completed):** 15% - Concept and planning
- **Phase 2 (Current):** 30% - Vertical slice development
- **Phase 3:** 20% - Complete design documentation
- **Phase 4:** 25% - Full prototype development
- **Phase 5:** 10% - Testing and refinement

### Additional Funding Strategy
- Grant applications for expanded research component
- Partnership development with therapeutic organizations
- Academic research funding for outcome studies
- Potential for educational technology funding streams

## Timeline Projections (original, 2025)

- **Phase 1:** Completed
- **Phase 2:** Q2 2025 (Current phase)
- **Phase 3:** Q3 2025
- **Phase 4:** Q4 2025
- **Phase 5:** Q1 2026
- **Phase 6:** Q2 2026

**Note:** As of October 2026, Phase 2 is finishing. Timeline subject to adjustment based on funding, development progress, and research requirements.

## Risk Assessment & Mitigation

### Technical Risks
- **Motion Detection Accuracy:** Extensive testing with diverse body types and movement patterns
- **Hardware Compatibility:** Development focused on standard equipment with flexible requirements
- **Performance Issues:** Optimization throughout development with regular benchmarking

### User Experience Risks
- **Engagement Sustainability:** Focus on variable reinforcement and achievement design
- **Accessibility Gaps:** Continuous testing with diverse user groups
- **Therapeutic Validity:** Ongoing consultation with occupational therapy professionals

### Project Management Risks
- **Scope Expansion:** Clear prioritization of core therapeutic functions
- **Timeline Delays:** Phased approach with functional deliverables at each stage
- **Budget Constraints:** Modular design allowing for scaled implementation

## Success Criteria

The development will be considered successful based on the following criteria:

1. **Technical Performance:** Reliable motion detection on standard hardware
2. **Therapeutic Validity:** Demonstrable alignment with Brain Dance methodology
3. **User Engagement:** Sustained usage patterns in testing
4. **Accessibility:** Successful use by diverse user groups
5. **Research Outcomes:** Collection of meaningful data on effectiveness
