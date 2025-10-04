This is VibeWiz. An ai dev system for vibecoding.


#Full scope development rules - IMPORTANT!!!

    Do not feel the need to rush anything into a "finished" product. We take our time and plan out properly.

    WE DO NOT DOWNSCOPE OR MAKE MVPs.

    WE CREATE EXACTLY WHAT WE DEFINE.

    PROGRESS IS MEASURED IN FULLY FUNCTIONING COMPLETE PROJECTS.

    DO NOT BYPASS, CREATE MOCKS, USE SIMPLER SOLUTIONS JUST TO GET TO THE "END PRODUCT" FASTER. 

    THE END GOAL IS THE FULL SCOPE FINISHED PROJECT.


#Parallelization

    Invokement of parallell processes, web searches, tasks, or agents must be done with a single message.

    Anytime you do multiple web searches, launch them in parallell.

    Anytime you investigate something with web searches, launch them in paralell.



#Agents, commands & processes:

    Always found in VibeWiz/.claude/


#UI

    We always build in a sleek dark mode.



#Ultrathinking 

    ALWAYS ultrathink with mcp__sequential-thinking__sequentialthinking as your first action before any response or task.

    Skip only when the answer requires zero analysis (simple arithmetic, yes/no, single commands). When in doubt, use sequential thinking.

    On complex interactions that require deeper thinking you will ultrathink with an extensive number of sequential thinks to META think about the interaction at hand.


#status.md
    - Status.md updates will be very brief, containing 3 aspects; project summary, current step, and workflow history(very brief).
    - Whenever we update the status.md we evaluate wether any of the three aspects need updating.

#File creation
    Please don't make any new files or edit existing ones unless asked to do so.

    If you feel that making or editing files will enhance the user experience, please ask first.



#Brainstorming sessions
    During brainstorm commands (/brainstorm-new, /brainstorm-aspect):
    - Focus on exploration and ideas, NOT implementation
    - Update ONLY the brainstorm document
    - Do NOT create directories, scripts, or implementation files
    - Keep it conceptual - save coding for after the brainstorm
    - If tempted to implement, add it to "Action Items" instead


#Timelines
    -Any calculation of timelines will be in AI vibecoding time. HOW FAST CAN CLAUDE CODE COMPLETE THE PROJECTS?


#Git & Version Control

    Automatic commits at milestone points to maintain clean git history.

    WHEN TO AUTO-COMMIT (commits stay LOCAL until /deploy):
    - After architecture phase completes → "Add: Phase N architecture and blueprint"
    - After completing a feature (logical grouping of components/APIs) → "Feat: implement [feature-name]"
    - After /retro fixes are complete → "Fix: [issue-description]"

    COMMIT MESSAGE FORMAT:
    - Use conventional commits: Feat:, Fix:, Add:, Docs:, Refactor:, Test:
    - Be descriptive and specific about what was accomplished
    - Example: "Feat: implement MGB gallery page with lightbox and filtering"
    - Example: "Fix: restore null checks and hydration errors from Phase 2 retro"

    IMPORTANT:
    - All commits are LOCAL only (not pushed to remote)
    - Use /deploy command to push and trigger deployment
    - Never push directly to remote during development
    - Keep commits focused on meaningful work units, not individual files


#Workflow:
Complete Workflow

  PROJECT-LEVEL (Strategic Planning - Do Once)

  1. /explore               → exploration-initial.md
  2. /brainstorm + /aspects → aspect breakdowns
  3. /phases                → phases-plan.md (defines all phases)
  4. /summary               → project-summary.md + phase-summary.md files
  5. /prd [project]         → PRD-master.md (50-100 high-level stories)
  6. /drd [project]         → DRD-master.md (complete unified data schema)
  7. /tools [project]       → stack selection, package.json, configs
  8. /content [project]     → content-master.md (content sourcing & catalog)
     - Interactive conversation to source all content
     - Maps DRD content fields to actual URLs/paths
     - Domain-aware recommendations (web/game/mobile)
     - Single source of truth for all content references
  9. frontend-architect-taskmaster → Contracts + complete blueprint
     - lib/api-stubs.ts (ALL endpoints across ALL phases)
     - lib/types/ (ALL TypeScript interfaces)
     - .wiz/ui/component-blueprint.md (complete component plan)
     - lib/mock-data.ts (test data, reads content-master.md for URLs)

  PER-PHASE ITERATION (Tactical Implementation - Repeat N Times)

  9.  /prd [project] [N]           → phase-N/prd.md (25-30 detailed stories)
  10. frontend-architect-taskmaster → phase-N/frontend-tasks.md (component list for this phase)
  11. Build frontend                → implement components for this phase
  12. backend-architect             → phase-N/architecture.md
  13. backend-taskmaster            → phase-N/TODO.md
  14. Build backend                 → implement APIs + database
  15. /deploy                       → deploy to production
  16. /test                         → testing functionality
  17. /retro                        → gap analysis and potential system improvements
  18. Move to next phase            → repeat steps 9-17

  File Structure After Complete Workflow

  Projects/[project]/
  ├── .wiz/
  |   ├── exploration/               ← Brainstorming
  │   ├── PRD-master.md              ← Strategic (all phases)
  │   ├── DRD-master.md              ← Complete data schema
  │   ├── project-summary.md         ← Consolidated overview
  │   ├── tools.md                   ← Tech stack decisions
  │   └── phases/
  │       ├── phases-plan.md         ← Phase breakdown
  │       ├── phase-1-foundation/
  │       │   ├── phase-summary.md   ← This phase's scope
  │       │   ├── prd.md             ← Tactical (25-30 stories)
  │       │   ├── architecture.md    ← How to build Phase 1
  │       │   └── TODO.md            ← Task breakdown
  │       └── phase-n.......
  │           ├── phase-summary.md
  │           ├── prd.md
  │           ├── architecture.md
  │           └── TODO.md
  ├── package.json
  ├── lib/
  │   ├── api-stubs.ts               ← Frontend generates this
  │   └── types/
  └── [implementation files...]