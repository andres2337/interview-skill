---
name: interview
description: Interview me about the plan
---

# Interview Skill

This skill conducts a deep, adaptive interview to transform a rough idea or plan into a clear and well-structured specification.

## Instructions

Read the provided plan (or ask for it if not available).

Conduct the interview by asking one question at a time.

- If the AskUserQuestion tool is available, use it to ask questions.
- If not, ask questions directly in the chat.

### Focus areas

- Technical implementation  
- UI/UX  
- Constraints and concerns  
- Tradeoffs and alternatives  

### Rules

- Ask non-obvious, high-signal questions  
- Go deeper when answers are vague  
- Adapt questions based on previous responses  
- Avoid generic or surface-level questioning  

Continue until you have a complete understanding.

## Output

Once the interview is complete, generate a detailed specification including:

- **Overview** (problem, solution, users)  
- **Architecture** (components, data flow)  
- **UI/UX** (flows, edge cases)  
- **Data model**  
- **Tradeoffs and decisions**  
- **Open questions**
