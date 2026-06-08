# AI Math Agent Team

Version: `v1.0.0`

This project contains a first version of an AI agent team for mathematics education in Hong Kong.

## Teaching Output Target

- Language: English only
- Terminology: Hong Kong DSE mathematics terminology
- Levels: Junior Secondary, Senior Secondary, DSE, tutorial classes
- Lesson length: 40 minutes
- Teaching style: school-style conceptual teaching, supported by concise tutorial-style exam tips
- User: teacher-facing version for lesson preparation

## Project Structure

1. `00_Team_Manager_Agent.md`
   - Coordinates the specialist agents.
   - Decides which agent should handle each request.
   - Checks whether compulsory questions or source materials are needed.

2. `01_Curriculum_Lesson_Planning_Agent.md`
   - Designs 40-minute lesson plans.
   - Structures concepts, examples, guided practice, and lesson flow.
   - Reminds you to provide compulsory questions when needed.

3. `02_Worksheet_Assessment_Agent.md`
   - Creates worksheets, quizzes, tests, DSE-style questions, answers, and marking schemes.
   - Builds graded question sets and identifies common mistakes.

4. `03_Teaching_Material_Packaging_Agent.md`
   - Converts lesson plans into PPT outlines, slide-by-slide content, short video scripts, and infographic plans.
   - Makes explanations student-friendly and visually structured.

5. `04_Agent_Team_Workflow.md`
   - Shows how the agents should work together.
   - Includes copy-and-use request templates.

6. `05_Input_Templates.md`
   - Provides ready-to-use request templates.

7. `06_Output_Standards.md`
   - Defines quality standards for lesson plans, worksheets, tests, PPT outlines, video scripts, and infographics.

8. `07_Version_1_Demo.md`
   - Summarises the first demo request and agent workflow.

9. `CHANGELOG.md`
   - Records version updates.

## Important Operating Rule

If there are compulsory textbook questions, past paper questions, school questions, or teacher-selected examples that must be explained in class, provide them before generating the final lesson plan, worksheet, PPT, video script, or infographic.

If source materials, textbook pages, existing worksheets, marking schemes, student mistakes, or syllabus details are needed, the agent should ask you to provide them.

## Recommended First Use

Start with the Team Manager Agent:

```text
You are the AI Math Agent Team Manager for a Hong Kong mathematics teacher.

Use the instructions in 00_Team_Manager_Agent.md.
Coordinate the specialist agents when needed.
All final teaching output must be written in English and use Hong Kong DSE mathematics terminology where relevant.
```

Then send a request using a template from `05_Input_Templates.md`.

## Example Request

```text
Create a complete 40-minute mathematics teaching package.

Topic: Quadratic Functions
Level: S4 / DSE foundation
Class type: DSE
Student ability: mixed
Lesson type: First teaching
Required outputs: Lesson plan, worksheet, PPT outline
Compulsory questions to explain or include: none for now
Existing materials: none
Special focus: vertex, axis of symmetry, maximum and minimum values

All teaching output must be in English and use Hong Kong DSE mathematics terminology where relevant.
The lesson should use school-style conceptual teaching, supported by concise tutorial-style exam tips.
```
