---
description: Analyze brainstorm/exploration and break down into aspectual planning areas
argument-hint: [project], [aspect/file], [sub-aspect/file], ...
---

# Aspects Analysis Command

## Objective
Analyze a specific brainstorm/exploration document from a designated project and decompose it into distinct aspects that require focused planning and development.

## Arguments Structure
Arguments are comma-separated to support nested aspect analysis:
- `/aspects project-name, file.md` - Analyze file in project root
- `/aspects project-name, aspect` - Analyze aspect's brainstorm
- `/aspects project-name, aspect, sub-aspect` - Analyze sub-aspect's brainstorm
- `/aspects project-name, aspect, sub-aspect, file.md` - Analyze specific file in sub-aspect

## Usage Examples
- `/aspects ai-assistant, initial-exploration.md`
- `/aspects website-redesign, backend, api-design`
- `/aspects culinary-quest, skill-progression`
- `/aspects culinary-quest, skill-progression, skill-tree-architecture`
- `/aspects project, aspect, sub-aspect, brainstorm-session-2025.md`

## Process

1. **Parse Input and Validate Environment**
   - Split arguments by comma and trim whitespace
   - First argument: project name
   - Subsequent arguments: hierarchical path to aspect/file
   - Last argument can be either:
     - A specific file name (ends with .md)
     - An aspect name (will look for latest brainstorm in that aspect)
   - Build path: `/Projects/[project]/.wiz/exploration/aspects/[aspect]/aspects/[sub-aspect]/...`
   - Verify the specified project and path exists

2. **Analyze file Content**
   Scan the document to identify aspects requiring planning:

   **Technical Aspects:**
   - System architecture components
   - Database/data management needs
   - API/service definitions
   - Integration requirements
   - Infrastructure needs

   **Functional Aspects:**
   - Core features and capabilities
   - User workflows
   - Business logic components
   - Automation requirements

   **Design Aspects:**
   - User interface elements
   - User experience flows
   - Visual design systems
   - Accessibility considerations

   **Operational Aspects:**
   - Security requirements
   - Performance targets
   - Scaling considerations
   - Monitoring/observability needs

   **Process Aspects:**
   - Development workflow
   - Testing strategies
   - Deployment pipelines
   - Documentation needs

   **ANY OTHER ASPECT THAT NEEDS FURTHER PLANNING FOR THE FULL SCOPE OF A PROJECT TO EMERGE**

3. **Create Folder Structure**
   Based on the current level being analyzed:
   ```
   # For project root analysis:
   /Projects/[project-name]/.wiz/exploration/
     - [initial-file].md (remains in place)
     /aspects/
       /[aspect-name-1]/
         - brainstorm-structure.md
       /[aspect-name-2]/
         - brainstorm-structure.md
     - aspects-map.md

   # For aspect-level analysis:
   /Projects/[project]/.wiz/exploration/aspects/[aspect]/
     - [brainstorm-file].md (remains in place)
     /aspects/
       /[sub-aspect-1]/
         - brainstorm-structure.md
       /[sub-aspect-2]/
         - brainstorm-structure.md
     - aspects-map.md

   # Pattern continues for deeper nesting
   ```

4. **Generate Aspect Structure Documents**
   Each aspect brainstorm-structure.md should include:

   ```markdown
   # Aspect: [Aspect Name]

   *This is a structure document to guide interactive brainstorming sessions. Use this as a framework for collaborative exploration with the user.*

   ## Context from file specified
   [Relevant excerpts and connections from original file]

   ## Focus Area
   [Specific problem/component this aspect addresses]

   ## Key Questions to Explore
   - [Questions extracted from file specified]
   - [New questions specific to this aspect]
   - [Technical decisions needed]

   ## Creative brainstorming techniques for any question or aspect that deserves some creative exploring!
   - Evaluate areas that need some creative exploring
   - Use established OR creative brainstorming ideas.
   - Attach these to the questions and areas you deem fitting.

   ## Dependencies
   - Related aspects: [links to other aspect folders]
   - External requirements: [list]
   - Prerequisites: [list]

   ## Success Criteria
   [What constitutes a complete plan for this aspect?]

   ## Initial Context
   [Pre-populated insights and ideas from file specified]

   ## Planning Notes
   [Space for detailed exploration and planning]

   ## Next Steps
   - [ ] [Identified action items]
   - [ ] [Research needs]
   - [ ] [Decisions required]
   ```

5. **Create Aspects Map**
   Generate `/[path]/aspects-map.md`:
   ```markdown
   # Project Aspects Overview

   ## Identified Aspects
   [Table with aspect name, priority, status, description]

   ## Aspect Relationships
   [Dependency graph or list showing connections]

   ## Implementation Order
   [Suggested sequence based on dependencies]

   ## Coverage Analysis
   [What from original brainstorm is covered by aspects]
   [Any gaps or uncategorized items]
   ```

6. **Update status.md**
   - Update the status.md current step with:
      [ ] - "aspect title"
      [ ] - "aspect title"
      n...

   - Do this for each aspect uncovered
   - so we tick them off after each brainstorm session
   - Keep it very brief, we keep the status.md clean.

## Implementation Instructions

1. **Parse arguments and build path**
   - Split arguments by comma
   - Build hierarchical path based on argument count
   - Determine if analyzing file or aspect folder
   - Find most recent brainstorm if no specific file given

2. **Read the specified document**
   - Navigate to the constructed path
   - Read the target file (specific file or latest brainstorm)
   - Focus analysis on the specific content

3. **Extract and categorize content**
   - Identify distinct planning areas
   - Group related ideas and questions
   - Detect dependencies between components
   - Prioritize based on criticality and dependencies

4. **Create folder structure**
   - Keep source file in its current location
   - Create /aspects/ directory at the current level
   - Create subdirectories for each identified aspect
   - Use kebab-case naming (e.g., user-authentication, data-pipeline)

4. **Generate aspect structure documents**
   - Create brainstorm-structure.md in each aspect folder
   - Populate each with relevant context from original file
   - Include specific questions and considerations to explore
   - Consider where creative brainstorming techniques might enhance the ideation process
   - Link related aspects
   - Provide clear scope definition
   - Note that these are frameworks for interactive sessions, not final content

5. **Create overview documentation**
   - Generate aspects-map.md
   - Include visual or textual representation of relationships
   - Suggest implementation sequence

6. **Update status.md**

## Aspect Identification Guidelines

**Good Aspects:**
- Self-contained but connected components
- Clear scope and boundaries
- Specific enough to plan thoroughly
- Broad enough to be meaningful

**Avoid:**
- Too granular (single functions)
- Too broad (entire system)
- Overlapping scopes
- Technical implementation details (save for development)

## Output

After completion:
1. Inform user of identified aspects and structure created
2. Provide summary of each aspect's focus
3. Suggest next steps (reviewing specific aspects, starting detailed planning)
4. Ask which aspect they'd like to explore first
