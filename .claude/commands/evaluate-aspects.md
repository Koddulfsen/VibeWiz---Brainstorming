# Evaluate Aspects Command

**Purpose**: Analyze brainstorming sessions in a project to identify which aspects need further breakdown into sub-aspects.

## Process

1. **Locate Project Brainstorms**
   - Find all brainstorming session documents in `Projects/[project-name]/.wiz/exploration/aspects/`
   - Recursively traverse the aspect hierarchy (aspects can have sub-aspects, which can have sub-sub-aspects, etc.)
   - Identify "leaf" aspects (endpoints with no further sub-aspects) at ANY depth level

2. **Analyze Each Leaf Aspect**
   For each leaf aspect (whether top-level or nested):
   - Read the brainstorming session document
   - Evaluate complexity, scope, and topical diversity
   - Determine if it contains multiple distinct concerns that warrant breakdown

3. **Evaluation Criteria**
   An aspect should be broken down if it:
   - Contains 3+ distinct functional areas
   - Mixes different technical domains (e.g., UI + backend + infrastructure)
   - Has subsystems that could be independently designed
   - Shows significant scope that would benefit from focused exploration

4. **Output Brief Summary**
   For each aspect needing breakdown:
   - Aspect name
   - One-line reason why it should be broken down
   - Suggested sub-aspects (2-4 recommendations)

## Usage

```bash
/evaluate-aspects [project-name]
```

## Example Output

```
Aspect Breakdown Evaluation for mg-site:

TOP-LEVEL ASPECTS:
✓ product-catalog-management - HAS SUB-ASPECTS (evaluating leaves below)
✓ store-partnership-integration - HAS SUB-ASPECTS (evaluating leaves below)
⚠ order-processing-system - SHOULD BREAK DOWN
  Reason: Mixes payment, fulfillment, and notification concerns
  Suggested: payment-gateway, order-fulfillment, notification-system

NESTED LEAF ASPECTS:
✓ product-catalog-management/product-data-model - OK (focused single concern)
⚠ product-catalog-management/search-filtering - SHOULD BREAK DOWN
  Reason: Contains search algorithm, UI filters, and performance optimization
  Suggested: search-algorithm, filter-ui, search-performance

✓ store-partnership-integration/api-integration - OK (cohesive scope)
✓ authentication-system - OK (focused single concern)
```

## Implementation Notes

- Recursively find ALL leaf aspects regardless of nesting depth
- A "leaf" = any aspect directory containing a brainstorm doc but NO sub-aspect directories
- Keep output concise - one line per aspect
- Group output by hierarchy level for clarity
- Focus on structural complexity, not implementation details
- Recommend 2-4 sub-aspects when breakdown is needed
