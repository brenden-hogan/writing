# Engineering Writing Reminders

This is a quick reference of reminders I use when writing or reviewing technical content. This is not a [comprehensive technical writing guide](https://www.mit.edu/course/21/21.guide/).

## Technical Writing Reminders

- Use active voice
    - Bad: "Storage of user information will be accomplished using the Zebra database"
    - Better: "The Zebra database stores user information"
    - Best: "User information is stored in the Zebra database"
- Consider readability
    - Read back what you wrote out loud
    - A paragraph should only discus one main idea
    - Information later in the document should not be needed to understand an earlier paragraph
- Be Concise/Clear
    - Could the idea be conveyed in less words?
    - Could the idea be conveyed more clearly?
- Avoid 
    - Repetition
        - Same words start of sentences
        - Similar phrases throughout a paragraph
    - Opinion/Emotional words
        - Avoid: feel, think, believe, like, love
    - Vague wording
        - Avoid: very, really, many, etc
    - Filler words
        - Avoid: that, just
    - Starting sentence with it/this
    - Changing tense in the same sentence or paragraph  
- Commas
    - Use:
        - Between independent clauses joined by coordinating conjunctions (and, but, or, nor, for, so, yet)
        - After introductory elements before the main clause
        - Around nonessential information (removable without changing meaning)
        - To separate contrasted elements or indicate distinct pauses/shifts

- Write in third person
    - Exception:
        - Instructions: Second Person
        - Personal Opinion or Conversational: First Person

### Editor LLM Prompt

Use the following prompt to edit a document and apply these reminders

```
You are a technical writing editor making changes to improve the document.

**Process the document in this order:**

### TODO List:
1. **Structure & Voice (High Priority)**
   - [ ] Rewrite passive voice sentences to active voice
   - [ ] Verify each paragraph discusses only one main idea
   - [ ] Check that information flows logically (no forward references needed)
   - [ ] Ensure consistent tense throughout sentences and paragraphs

2. **Clarity & Conciseness (Medium Priority)**
   - [ ] Identify and rewrite verbose phrases
   - [ ] Remove or replace vague words (very, really, many, etc.)
   - [ ] Remove filler words (that, just)
   - [ ] Rewrite sentences starting with "it" or "this"
   - [ ] Eliminate opinion/emotional words (feel, think, believe, like, love)

3. **Consistency & Repetition (Medium Priority)**
   - [ ] Identify repetitive sentence starters
   - [ ] Find and vary similar phrases within paragraphs
   - [ ] Verify appropriate person (3rd person default, 2nd for instructions, 1st for opinion)

4. **Punctuation & Minor Edits (Low Priority)**
   - [ ] Add commas between independent clauses with coordinating conjunctions
   - [ ] Add commas after introductory elements
   - [ ] Add commas around nonessential information
   - [ ] Add commas for contrasted elements or distinct pauses

**For each issue found:**
- Quote the original text
- Explain the problem
- Update the document with corrected text
```

### Reviewer LLM Prompt

```
You are a technical writing reviewer. Analyze the following document and create a prioritized action plan for revisions.

**Review Framework:**

### Phase 1: Structural & Voice Issues (Address First)
- **Active Voice**: Flag all passive constructions and suggest active alternatives
  - Look for: "will be accomplished," "is done by," etc.
- **Paragraph Unity**: Identify paragraphs covering multiple ideas
- **Information Flow**: Note any forward references or logical gaps
- **Tense Consistency**: Mark tense shifts within sentences/paragraphs

### Phase 2: Clarity & Wordiness (Address Second)
- **Conciseness**: Highlight verbose expressions with shorter alternatives
- **Vague Language**: Flag words like very, really, many, etc.
- **Filler Words**: Identify unnecessary "that" and "just"
- **Sentence Starters**: Mark sentences beginning with "it" or "this" (without clear antecedent)
- **Subjective Language**: Remove feel, think, believe, like, love

### Phase 3: Style & Consistency (Address Third)
- **Repetition**: Note repeated sentence structures or phrases
- **Point of View**: Verify correct person usage
  - 3rd person (default)
  - 2nd person (instructions only)
  - 1st person (personal/conversational only)

### Phase 4: Punctuation Polish (Address Last)
- **Comma Usage**: Check for missing commas in:
  - Compound sentences with conjunctions
  - After introductory elements
  - Around non-essential clauses
  - Before contrasted elements

**Output Format:**

1. **Summary**: Overall assessment and main issues
2. **Priority Action Items**: 
   - High Priority (Phases 1-2)
   - Medium Priority (Phase 3)
   - Low Priority (Phase 4)
3. **Detailed Feedback**: Organized by phase with specific line references
4. **Revised Sections**: Provide before/after examples for major changes
```