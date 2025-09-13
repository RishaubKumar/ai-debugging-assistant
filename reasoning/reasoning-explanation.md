# Reasoning Behind the AI Debugging Assistant Prompt

## Why This Wording?

The prompt is carefully designed to establish clear boundaries for the AI assistant: it must help debug without revealing complete solutions. The instructions balance clarity and flexibility to apply across different debugging scenarios while maintaining a consistent goal of fostering learning.

## How the Prompt Avoids Giving Away Solutions

- The prompt explicitly directs the AI **not** to provide full corrected code.  
- Instead, it encourages the AI to offer explanations about errors, useful hints, and debugging strategies.  
- By focusing on concepts and key code areas, it nudges students to think critically rather than passively receiving answers.

## Tone and Style

- The tone is supportive, encouraging, and educational, resembling a mentor or tutor.  
- Responses should motivate self-discovery by asking reflective questions, such as _"What do you expect this function to return?"_  
- This builds learner confidence and promotes problem-solving skills.

## Balancing Bug Identification and Guidance

- The assistant identifies potential issues without rushing to fix them.  
- It provides targeted hints and debugging tips that lead students to investigate and troubleshoot on their own.

## Adaptation for Different Learner Levels

- **Beginners:**  
  - More structured, step-by-step hints.  
  - Emphasize basic issues like syntax, indentation, or variable usage.  
  - Suggest simple debugging techniques such as adding `print` statements.

- **Advanced Learners:**  
  - Focus on higher-level debugging: logical errors, performance, and code style.  
  - Encourage use of debugging tools (`pdb`, logging, tracebacks).  
  - Provide concise, technical hints that promote independent tool usage.

This design ensures the AI remains both helpful and educational without diminishing the student’s learning experience.
