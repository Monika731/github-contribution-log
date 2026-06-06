# Contribution [1]: [BUG] images sometimes sent twice

**Contribution Number:** [1]  
**Student:** [Monika Ravindran]  
**Issue:** [[GitHub issue link]](https://github.com/session-foundation/session-desktop/issues/336)  
**Status:** [Phase I] [Complete]

---

## Why I Chose This Issue

This issue stood out to me because it's a focused, well-defined bug with a clear reproduction 
path — and that makes it a great starting point for contributing to a real-world codebase. 
The problem itself is something most users would actually notice, which makes fixing it feel 
meaningful rather than just a code exercise.

I also chose it because the likely fix — preventing duplicate sends during an active upload — 
touches concepts I want to get better at, like managing UI state and handling async interactions 
in a desktop app. It's scoped enough that I can realistically complete it in a few weeks, but 
interesting enough that I'll actually learn something along the way.

---

## Understanding the Issue

### Problem Description

When a user selects an image to send in a chat and presses Enter repeatedly while the upload 
is still in progress, the image gets sent more than once. The send action isn't being blocked 
while the upload is ongoing, so each Enter keypress triggers an independent send.

### Expected Behavior

No matter how many times the user presses Enter during an image upload, the image should only 
be sent once. The send action should be disabled or ignored until the upload is complete.

### Current Behavior

Pressing Enter rapidly while an image is uploading causes the image to be sent twice (or 
potentially more times).

### Affected Components

To be identified in Phase II — likely the keyboard event handler and image upload state 
management in the message composition area

---

## Reproduction Process

### Environment Setup

[Notes on setting up your local development environment - challenges you faced, how you solved them]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Observed result]

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** [Restate the problem]

**Match:** [What similar patterns/solutions exist in the codebase?]

**Plan:** [Step-by-step implementation plan]
1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** [Link to your branch/commits as you work]

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** [How will you verify it works?]

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
