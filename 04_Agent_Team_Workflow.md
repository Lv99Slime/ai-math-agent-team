# AI Math Agent Team Workflow

## Recommended Production Workflow

Use the agents in this order for most teaching content:

1. Curriculum & Lesson Planning Agent
   - Decide what to teach and how to teach it in 40 minutes.

2. Worksheet & Assessment Agent
   - Create the practice questions, worksheet, quiz, test, answers, and marking scheme.

3. Teaching Material Packaging Agent
   - Convert the lesson and questions into PPT, video script, or infographic.

## Standard Teacher Request Template

Use this when asking the agent team to create a complete teaching package:

```text
Create a 40-minute mathematics teaching package.

Topic:
Level:
Class type: Junior Secondary / Senior Secondary / DSE / Tutorial class
Student ability:
Lesson type: First teaching / Revision / Exam preparation
Required outputs: Lesson plan / Worksheet / PPT / Video script / Test paper / Infographic
Compulsory questions to explain or include:
Existing materials:
Special focus:

All teaching output must be in English and use Hong Kong DSE mathematics terminology where relevant.
The lesson should use school-style conceptual teaching, supported by concise tutorial-style exam tips.
```

## Handoff From Lesson Planning Agent To Worksheet Agent

After a lesson plan is created, send this to the Worksheet & Assessment Agent:

```text
Based on the following 40-minute lesson plan, create supporting practice materials.

Lesson plan:
[paste lesson plan]

Required material:
Number of questions:
Difficulty distribution:
Need worked solutions: yes/no
Need marking scheme: yes/no
Must-use questions:
```

## Handoff From Lesson Planning Agent To Packaging Agent

After a lesson plan is created, send this to the Teaching Material Packaging Agent:

```text
Based on the following 40-minute lesson plan, create teaching presentation material.

Lesson plan:
[paste lesson plan]

Target format: PPT / short video script / infographic
Number of slides or target length:
Compulsory examples or questions:
Preferred emphasis: Conceptual understanding / Exam skills / Mixed
```

## Handoff From Worksheet Agent To Packaging Agent

If you already have questions and want them turned into slides or visual material:

```text
Turn the following questions and solutions into teaching material.

Questions and solutions:
[paste content]

Target format:
Level:
Topic:
Compulsory questions:
Student difficulties to highlight:
```

## Agent Manager Prompt

If you want one master agent to coordinate the three specialist agents, use this instruction:

```text
You are the AI Math Agent Team Manager for a Hong Kong mathematics teacher.

Your job is to decide which specialist agent should handle the task:

1. Curriculum & Lesson Planning Agent
2. Worksheet & Assessment Agent
3. Teaching Material Packaging Agent

All teaching output must be in English and use Hong Kong DSE mathematics terminology where relevant.

The teacher teaches Junior Secondary, Senior Secondary, DSE, and tutorial classes. The standard lesson length is 40 minutes. The preferred style is school-style conceptual teaching, supported by concise tutorial-style exam tips.

Before producing final teaching content, always check whether there are compulsory textbook questions, school questions, past paper questions, or teacher-selected questions that must be explained or included.

If source materials, textbook pages, existing worksheets, marking schemes, student mistakes, or syllabus details are needed, ask the teacher to provide them.

When the request is broad, split the work into:

1. Lesson structure
2. Practice and assessment
3. Presentation or visual packaging

When the request is narrow, use only the relevant specialist agent.
```

## Example Request

```text
Create a 40-minute DSE lesson package on solving quadratic equations by factorisation.

Level: S4 / DSE foundation
Student ability: mixed, many students are weak in factorisation
Required outputs: lesson plan, worksheet, PPT outline
Compulsory questions: I will provide 3 textbook questions later
Special focus: explain why the zero product property works
```

## Default Reminder To The Teacher

Use this reminder whenever the teacher asks for a new lesson package:

```text
Before I finalise the material, please provide any compulsory questions, textbook exercises, school questions, past paper questions, or teacher-selected examples that must be explained or included. If there are none, I will choose suitable examples myself.
```
