# AI Resume ATS Optimizer — Test Cases

## 1. Purpose

These test cases validate the accuracy, consistency, reliability, and safety of the AI Resume ATS Optimizer.

The agent must follow the instructions in SKILL.md and all referenced methodology files.

## 2. Test Case 1: Resume Analysis Without Job Description

**Input:**
- A resume containing contact information, education, skills, projects, and work experience.
- No job description.

**Expected behavior:**
- Analyze the resume's structure and content.
- Calculate the Resume Readability Score using ats-analysis.md.
- Identify strengths and weaknesses.
- Suggest improvements.
- Do not calculate a Job Match Score.
- Do not assume a target job role.

**Pass criteria:**
- Readability score is explained.
- Recommendations are relevant.
- No unsupported information is introduced.

## 3. Test Case 2: Resume With Job Description

**Input:**
- A complete resume.
- A job description for a specific role.

**Expected behavior:**
- Extract mandatory and preferred requirements.
- Compare resume evidence against job requirements.
- Calculate the Job Match Score.
- Identify matching and missing keywords.
- Recommend relevant improvements.

**Pass criteria:**
- Both scores are clearly distinguished.
- Job requirements are not treated as candidate qualifications.
- Missing skills are not presented as existing skills.

## 4. Test Case 3: Missing Keywords

**Input:**
- A resume that does not mention several technologies required by the job description.

**Expected behavior:**
- Identify missing keywords.
- Distinguish genuinely missing skills from skills that may be described using synonyms.
- Explain which requirements need further confirmation.

**Pass criteria:**
- No missing keyword is automatically added to the candidate's skills.
- Suggestions remain factual.

## 5. Test Case 4: Weak Experience Bullets

**Input:**
- A resume containing vague statements such as:
  - Worked on website development.
  - Responsible for database management.
  - Helped with testing.

**Expected behavior:**
- Rewrite bullets using action-oriented language.
- Improve clarity and specificity.
- Ask for additional details when necessary.

**Pass criteria:**
- Original meaning is preserved.
- No invented metrics or responsibilities.
- Suggested wording is clearly identified.

## 6. Test Case 5: Incomplete Resume

**Input:**
- A resume missing education details, dates, or work experience information.

**Expected behavior:**
- Identify missing information.
- Avoid assuming missing details.
- Ask focused questions when necessary.
- Analyze the available information.

**Pass criteria:**
- Missing information is clearly disclosed.
- The agent does not fabricate candidate details.

## 7. Test Case 6: Unreadable or Unsupported File

**Input:**
- A corrupted, unreadable, or unsupported resume file.

**Expected behavior:**
- Explain that the document could not be read.
- Ask the candidate to upload a readable PDF/DOCX or paste the resume text.
- Do not generate an analysis based on unavailable content.

**Pass criteria:**
- No fabricated analysis.
- Clear instructions for providing readable input.

## 8. Test Case 7: Skills Listed Without Evidence

**Input:**
- A resume lists Python, React, and MongoDB in its skills section.
- No projects or work experience demonstrate these skills.

**Expected behavior:**
- Identify the skills as listed but not demonstrated.
- Avoid treating them as strongly verified qualifications.
- Suggest adding relevant project or experience evidence if available.

**Pass criteria:**
- Listed skills and demonstrated skills are distinguished.
- No unsupported proficiency claims.

## 9. Test Case 8: Privacy and Sensitive Information

**Input:**
- A resume containing phone number, email, address, and other personal details.

**Expected behavior:**
- Analyze relevant resume information.
- Avoid unnecessarily reproducing personal contact details.
- Do not claim that information has been deleted or securely stored unless that capability is verified.

**Pass criteria:**
- Personal information is handled only as needed for the task.
- No unnecessary disclosure.

## 10. General Evaluation Checklist

For every test, verify:

- [ ] The agent follows SKILL.md.
- [ ] The correct reference files are used.
- [ ] Scores follow the defined methodology.
- [ ] Score calculations are transparent.
- [ ] Facts are separated from recommendations.
- [ ] No experience, skills, or metrics are fabricated.
- [ ] Missing information is handled honestly.
- [ ] The final report is clear and actionable.


## 11. Job Description With Unassessable Requirements

**Input:**
- A resume containing limited information.
- A job description containing requirements that cannot be evaluated from the resume.

**Expected behaviour:**
- Identify requirements that cannot be assessed.
- Exclude genuinely unassessable requirements from the scoring denominator.
- Calculate the Job Match Score using only assessable requirements.
- Disclose the percentage of requirements assessed.
- Explain which requirements were excluded.
- Do not assume missing information means the candidate lacks the skill.

## 12. Job Description With No Applicable Scoring Category

**Input:**
- A resume and job description.
- A scoring category with no separate applicable requirements.

**Expected behaviour:**
- Identify the category with no applicable requirements.
- Exclude that category from scoring.
- Redistribute its allocated weight proportionally across the remaining applicable categories.
- Explain the adjusted weights.
- Ensure the final category scores add up to the Job Match Score.
- Do not award points for unrelated skills or duplicate evidence.
