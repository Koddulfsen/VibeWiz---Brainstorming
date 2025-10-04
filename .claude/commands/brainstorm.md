---
description: Brainstorm specific aspects of existing projects
argument-hint: [project], [aspect], [sub-aspect], ...
---

# Brainstorm Session - Project Aspect

## Objective
**INTERACTIVELY** explore and brainstorm specific aspects of an existing project through dialogue with the user: $ARGUMENTS, while also updating the session file as we go along and uncover information.

## Important: Interactive Approach
This command initiates a collaborative dialogue, NOT a monologue. Read the structure document, then engage the user with questions, building the brainstorm together through conversation. The session document will start blank, and be updated throughout the session.

## Arguments Structure
Arguments are comma-separated to support nested aspects:
- `/brainstorm project-name` - Project root brainstorm
- `/brainstorm project-name, aspect` - Aspect-level brainstorm
- `/brainstorm project-name, aspect, sub-aspect` - Sub-aspect brainstorm
- Can continue to arbitrary depth: `/brainstorm project, aspect, sub-aspect, sub-sub-aspect, ...`

## Process

1. **Parse and Validate Arguments**
   - Split arguments by comma and trim whitespace
   - First argument: project name
   - Subsequent arguments: hierarchical path to aspect
   - Example: `culinary-quest, skill-progression, skill-tree-architecture`

2. **Validate and Locate Project**
   - Check if the project exists in `/Projects/[project-name]`
   - Navigate to the appropriate aspect level based on arguments
   - Determine appropriate location for brainstorm document

3. **Determine Document Location**
   Based on argument depth:
   - 1 arg: `/Projects/[project]/.wiz/exploration/`
   - 2 args: `/Projects/[project]/.wiz/exploration/aspects/[aspect]/`
   - 3+ args: `/Projects/[project]/.wiz/exploration/aspects/[aspect]/aspects/[sub-aspect]/...`

   Then:
   - Read the `brainstorm-structure.md` file for guidance at that level
   - Make a TODO of all topics/questions from the brainstorm-structure.md
   - Begin interactive dialogue based on the structure
   - Create session file `brainstorm-session-[YYYY-MM-DD].md`


3. **Interactive Exploration Phase**
   - Before you begin, make a TODO of all topics/questions from the brainstorm-structure.md
   - Start by presenting the aspect's focus from the structure document
   - Ask the first key question from the structure to the user
   - Build upon user's responses with follow-up questions
   - Explore tangents and connections as they emerge naturally
   - Challenge assumptions through dialogue, not monologue
   - Document key insights when they emerge from conversation

4. **Collaborative Documentation**
   - Create session notes that reflect the actual conversation
   - Capture user's ideas in their own voice, not pre-written content
   - Document questions that arose during dialogue
   - Track decisions made together
   - Note areas that need further exploration
   - Save as `brainstorm-session-[YYYY-MM-DD].md` AFTER the conversation

5. **Aspect-Specific Structure**
   The brainstorm document should include:
   - **Aspect Focus**: Clear definition of what we're exploring
   - **Project Context**: How this fits into the larger project
   - **Integration Points**: Connections to other project aspects
   - **Technical Considerations**: Implementation details specific to this aspect
   - **Dependencies**: What this aspect needs from or provides to others
   - **Open Questions**: Unresolved issues specific to this aspect
   - **Action Items**: Next steps for this aspect

6. **At the end of the brainstorming process, update status.md**

## Instructions

Start by:
1. **Parse and validate arguments**:
   - Split by comma delimiter and trim whitespace
   - First argument: project name
   - Subsequent arguments: hierarchical aspect path
   - Examples:
     - `culinary-quest` (project root)
     - `culinary-quest, skill-progression` (aspect)
     - `culinary-quest, skill-progression, skill-tree-architecture` (sub-aspect)

2. **Verify project exists**:
   - Check `/Projects/[project-name]` exists
   - If not found, inform user and suggest `/explore` for new projects
   - If found, proceed with aspect brainstorming

3. **Navigate to appropriate level**:
   - Build path based on argument depth:
     - 1 arg: `/Projects/[project]/.wiz/exploration/`
     - 2 args: `/Projects/[project]/.wiz/exploration/aspects/[aspect]/`
     - 3+ args: Continue nesting with `/aspects/[sub-aspect]/`
   - Check for existing `brainstorm-structure.md` at that level

4. **Review existing context**:
   - Read the brainstorm-structure.md if it exists
   - Understand the key questions to explore
   - Understand the proposed creative brainstorming ideas
   - Note dependencies and connections

5. **Begin INTERACTIVE exploration**:
   - CREATE A TODO LIST OF THE QUESTIONS TO EXPLORE FROM THE brainstorm-structure.md.
   - DO NOT generate comprehensive content independently
   - Ask the first question from the structure document
   - Wait for user response before proceeding
   - Build conversation naturally from their input
   - Only create session documentation after dialogue

6. **At the end of the brainstorming process, update status.md**

Continue the collaborative exploration with focus on:
- How this aspect enhances the project
- Technical feasibility within project constraints
- Integration with other project components
- Maintaining project coherence

End each response with a question or prompt specific to this aspect's role in the project.

## Important Notes
- This command is for EXISTING projects only
- Maintain consistency with existing project documentation structure
- Consider using session files for multiple brainstorm sessions on the same aspect