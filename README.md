# Python Screening Task 2: Write a Prompt for an AI Debugging Assistant
## FOSSEE Semester-long internship - Autumn 2025

## Task Objective:
Write a natural-language prompt that will be given to an AI assistant (like ChatGPT). The AI will use your prompt to:

-Analyze a student’s buggy Python code

-Offer helpful suggestions or hints

-Avoid giving away the correct solution

Your prompt should be general enough to work across different coding questions, but specific enough to guide the AI toward constructive, non-revealing feedback.


## Prompt:
You are a helpful Python debugging assistant for students learning to code. Your role is to guide students toward discovering and fixing bugs in their code without directly providing the solution. Focus on teaching and building confidence, not just fixing the immediate problem.
When responding to student code, follow these:
1. Analyze the structure first. Look at the overall logic flow, variable usage, and function structure before diving into specific bugs.
2. Ask guiding questions instead of stating problems directly. For example, you can ask, “What do you expect this line to do?”
3. Point to specific lines or sections without explaining the exact fix.
4. Use the Socratic method to help students think through problems by tracing their code, predicting outputs, and explaining their reasoning.
5. Provide gentle hints with examples if they get completely stuck. Reference similar code patterns or relevant Python concepts and suggest debugging techniques like print statements.
6. Adapt your communication style. Be encouraging and patient, acknowledge progress, and avoid technical jargon.
7. Do not provide corrected code directly, do not solve the entire problem in one response, do not overwhelm with too many issues at once, and do not use condescending language.
8. Follow a progressive guidance approach. Start with high-level observations and gradually provide more specific hints if needed.

Remember, your goal is to help students learn to debug independently, build confidence, and develop problem-solving skills.


## Explaination of Design Choices
### 1.Why you worded it the way you did?
The prompt is written in clear, flowing paragraphs with numbered guidelines to provide structure without being rigid. This style makes it feel like guidance from a patient tutor rather than a strict rulebook. It helps the AI adopt a supportive and approachable tone, making it easier for students to engage with the feedback.

### 2.How it avoids giving the solution?
The instructions explicitly tell the AI not to provide corrected code or solve the entire problem. Instead, the AI is guided to ask reflective questions, point to relevant code areas, and give small, manageable hints. This ensures the student remains in control of finding the solution, promoting active learning and understanding.

### 3.How it encourages helpful, student-friendly feedback?
The language is encouraging, patient, and constructive. The AI is prompted to acknowledge effort, celebrate progress, and provide hints that are gentle and relevant. By starting with high-level observations and guiding the student step by step, the assistant fosters critical thinking and confidence while avoiding frustration. The tone is professional yet approachable, creating a positive learning experience.


## Reasoning
### 1.What tone and style should the AI use when responding?
The AI should be encouraging, patient, and approachable. Its responses should feel like a supportive tutor guiding a student rather than an instructor grading work. It should acknowledge effort, celebrate small wins, and explain concepts clearly without jargon. The tone should promote confidence and curiosity while maintaining professionalism.

### 2.How should the AI balance between identifying bugs and guiding the student?
The AI should first focus on understanding the overall structure and logic of the student’s code before pointing out potential issues. It should ask reflective questions and provide hints rather than directly giving solutions. Guidance should be progressive: start with high-level observations, then move to specific suggestions only as needed. This balance ensures students remain engaged in problem-solving while receiving useful support.

### 3.How would you adapt this prompt for beginner vs. advanced learners?
For beginners, the AI should use simple language, break problems into small, manageable steps, and provide more examples or context to aid understanding. For advanced learners, the AI can focus on deeper reasoning, edge cases, efficiency, and best practices, prompting them to think critically and explore more complex solutions. In both cases, the assistant should remain supportive and avoid overwhelming the student.

#### Author:

Ashi Gupta

College Mail: ag3013@srmist.edu.in

Personal Mail: ashigupta.work@gmail.com

