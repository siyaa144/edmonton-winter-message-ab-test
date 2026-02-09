# Survey Logic & Randomization

1. **Random Assignment**
   - Participants are randomly assigned to see **Message A** or **Message B** with equal probability (50/50 split).
   - In Qualtrics, this can be implemented using a Randomizer block that branches to two embedded message blocks.
   - In Google Forms, use the *Go to section based on answer* setting: create a first page with a hidden question, randomize using a linear distribution tool or embed script.

2. **Attention & Quality Checks**
   - Include a straightforward attention-check question (e.g., “Select ‘Agree’ for this question”) to detect inattentive respondents.
   - Include a comprehension check: ask respondents to type the main action required. Responses are coded as correct (1) or incorrect (0) during cleaning.

3. **Skip Logic**
   - If a respondent indicates they will *follow* the notice (Likert 4–5), the non-compliance reason question is skipped.
   - If a respondent selects “Other” for non-compliance reasons or preferred channel, an additional text field appears for specification.

4. **Pilot Testing**
   - Conduct a pilot with ~5–10 participants to ensure skip logic works, questions are clear, and the survey takes under 5 minutes to complete.
   - Revise question wording, logic, or layout based on feedback before launching the main survey.

---

*This document describes how to implement randomization, quality checks, and skip logic for the Edmonton Winter Parking Communications survey.*
