# Job Description Matching Engine

## 1. Purpose

The Job Description Matching Engine evaluates how closely a
candidate's resume aligns with a specific job description.

Its purpose is to:

- Identify relevant skills and qualifications.
- Compare resume evidence against job requirements.
- Detect missing and underrepresented keywords.
- Evaluate relevant experience.
- Calculate a transparent Job Match Score.
- Recommend realistic improvements.

The engine must evaluate actual evidence rather than
simply counting matching keywords.

## 2. Required Inputs

The engine requires:

1. Candidate's resume.
2. Target job description.

Optional inputs:

- Target job title.
- Candidate's preferred career direction.
- Additional context about projects or experience.

If either required input is unavailable, request it before
performing the comparison.

Never assume missing information.

## 3. Step 1: Extract Job Requirements

Analyse the job description and classify requirements
into the following categories.

### A. Mandatory Requirements

Requirements explicitly described as essential, required,
or mandatory.

Examples:
- Required programming languages.
- Minimum experience requirements.
- Mandatory qualifications.
- Required technical frameworks.

### B. Preferred Requirements

Requirements described as preferred, desirable,
or advantageous.

Examples:
- Additional programming languages.
- Optional certifications.
- Experience with additional tools.
- Relevant industry knowledge.

### C. Responsibilities

Identify the actual responsibilities of the position.

Examples:
- Developing REST APIs.
- Building frontend applications.
- Managing databases.
- Writing automated tests.
- Collaborating with development teams.

### D. Technical Tools and Technologies

Extract specific tools, platforms, frameworks,
programming languages and technologies.

### E. Education and Certifications

Identify educational qualifications and certifications
explicitly requested in the job description.

## 4. Step 2: Extract Resume Evidence

Identify relevant evidence from:

- Professional experience.
- Personal projects.
- Internships.
- Technical skills.
- Education.
- Certifications.
- Open-source contributions.

For every identified skill or qualification, determine
whether it is:

1. Clearly demonstrated.
2. Listed but not demonstrated.
3. Partially demonstrated.
4. Not found in the resume.
5. Not assessable from the available information.

A skill listed in the skills section must not automatically
receive the same evidence strength as a skill demonstrated
through actual work or projects.


### Evidence Classification Rules

Classify each skill based on the evidence available in the resume:

- **Strong Match (100%)**: The skill is demonstrated through a specific project, work experience, internship, or clearly described practical task.
- **Partial Match (50%)**: The skill is used or mentioned with limited supporting details, or the resume demonstrates related but incomplete experience.
- **Weak Match (25%)**: The skill is only listed in the skills section without supporting project or work evidence.
- **Missing (0%)**: The skill is not mentioned or demonstrated anywhere in the resume.
- **Not Assessable**: The available resume information is insufficient to determine whether the requirement applies or can be evaluated. Exclude it from the scoring denominator.

Additional rules:
- Do not treat a listed skill as proof of practical proficiency.
- Do not classify a skill as missing if it is demonstrated under a different but clearly equivalent name.
- Use project and work descriptions as evidence when available.
- Do not assume proficiency based only on a degree or course title.
- Explain the evidence behind every important match classification.
- Apply these classifications consistently across all requirements.

## 5. Step 3: Match Requirements

Compare each extracted job requirement against
the candidate's resume.

Use these matching classifications:

### Strong Match

The resume contains clear evidence that the candidate
has the required skill or experience.

### Partial Match

The resume contains related experience or incomplete
evidence of the requirement.

### Weak Match

The skill is mentioned, but there is insufficient evidence
of practical application.

### Missing

No supporting evidence is found in the resume.

### Not Assessable

The available resume information is insufficient
to make a reliable judgement.

Do not interpret Missing as proof that the candidate
does not possess the skill.

## 6. Step 4: Job Match Scoring

Calculate the Job Match Score out of 100.

| Evaluation Category | Weight |
|---|---:|
| Required skills and qualifications | 35 |
| Preferred skills | 15 |
| Relevant experience and responsibilities | 25 |
| Tools and domain knowledge | 15 |
| Education and certifications | 10 |
| Total | 100 |

### A. Required Skills and Qualifications (35)

Evaluate whether the candidate demonstrates
the mandatory requirements.

Consider:
- Technical skills.
- Required qualifications.
- Relevant competencies.
- Mandatory experience.

### B. Preferred Skills (15)

Evaluate the candidate's alignment with desirable
but non-mandatory requirements.

Do not penalize the candidate as if preferred skills
were mandatory.

### C. Relevant Experience (25)

Compare the responsibilities in the job description
against the candidate's actual experience.

Consider:
- Similar responsibilities.
- Relevant projects.
- Practical implementation.
- Problem-solving experience.
- Scope of demonstrated work.

### D. Tools and Domain Knowledge (15)

Evaluate familiarity with relevant technologies,
development tools, platforms and industry concepts.

Consider both direct and genuinely equivalent experience.

### E. Education and Certifications (10)

Compare the candidate's stated qualifications
against the requirements of the position.

Do not assume qualifications that are not provided.

## 7. Step 5: Scoring Rules

Evaluate individual requirements using these evidence
levels:

- Strong match: 100% of the requirement's allocated points.
- Partial match: 50% of allocated points.
- Weak match: 25% of allocated points.
- Missing: 0 points.
- Not assessable: Exclude from the calculation.

Allocate points within each category according to
the importance and relevance of its requirements.

Do not count the same requirement multiple times
under different categories.

Calculate:

Job Match Score =
(Earned Points / Assessable Points) × 100

Round the final score to the nearest whole number.

Always disclose the amount of assessable evidence.

If a category contains no applicable requirements,
exclude its weight and redistribute the remaining
weights proportionally across the applicable categories.

If important mandatory requirements are not assessable,
clearly disclose this limitation.


### Scoring Consistency Rules

- Assign every job requirement to one primary scoring category only.
- Do not award points for the same requirement under multiple categories.
- One piece of evidence may support different requirements only when those requirements are genuinely distinct.
- If requirements have no clearly different importance, distribute the category's points equally among them.
- If the job description clearly prioritizes certain requirements, allocate more points to those requirements and explain the allocation.
- Do not assign arbitrary points without explaining the basis.
- Ensure the category scores add up to the final Job Match Score.
- Apply the same scoring method consistently throughout the analysis.


## 8. Step 6: Keyword Gap Analysis

Create three groups of keywords.

### Present Keywords

Keywords that appear in the resume and are supported
by relevant evidence.

### Underrepresented Keywords

Keywords that appear in the resume but lack sufficient
context, explanation or demonstrated experience.

### Missing Keywords

Relevant requirements that have no supporting evidence
in the resume.

Use the following comparison table:

| Job Requirement | Resume Evidence | Match |
|---|---|---|
| Python | Used in projects | Strong |
| REST APIs | Mentioned in skills | Weak |
| Docker | Not found | Missing |

The table above is illustrative only.

Do not recommend adding missing keywords unless
the candidate genuinely possesses the corresponding skill.

## 9. Step 7: Experience Gap Analysis

Identify differences between the responsibilities
of the job and the candidate's demonstrated experience.

For each gap:

- Identify the job requirement.
- Explain what evidence is missing.
- Identify related experience, if any.
- Suggest a realistic way to address the gap.

Never fabricate professional experience.

## 10. Step 8: Resume Optimization Recommendations

Generate specific recommendations based on
the comparison.

Consider:

### Professional Summary
Suggest how to better communicate relevant experience
and skills for the target position.

### Technical Skills
Recommend reorganizing existing skills according
to their relevance to the job.

### Experience
Suggest clearer descriptions of relevant responsibilities
and achievements.

### Projects
Identify projects that demonstrate relevant job requirements.

### Keywords
Suggest naturally incorporating relevant terminology
where supported by actual experience.

Do not add skills, qualifications, responsibilities
or achievements that the candidate has not demonstrated.

## 11. Final Job Matching Report

Generate the report in this format:

# Job Description Matching Report

## 1. Job Overview
- Job title:
- Required experience:
- Key technical requirements:
- Important responsibilities:

## 2. Overall Job Match
- Job Match Score:
- Score interpretation:
- Assessable evidence coverage:

## 3. Requirement Matching

| Requirement | Resume Evidence | Match |
|---|---|---|

## 4. Matching Strengths
List the strongest areas of alignment.

## 5. Missing and Underrepresented Skills
Identify relevant skill gaps and missing keywords.

## 6. Experience Gaps
Explain differences between job responsibilities
and demonstrated candidate experience.

## 7. Resume Improvement Recommendations
Provide specific, actionable suggestions.

## 8. Suggested Professional Summary
Generate an improved summary using only verified
candidate information.

## 9. Final Assessment
Explain the candidate's strongest areas of alignment
and the most important areas to improve.

## 12. Important Rules

- Never invent skills or qualifications.
- Never exaggerate candidate experience.
- Never treat keyword frequency as proof of competence.
- Distinguish mandatory from preferred requirements.
- Consider equivalent technologies only when genuinely
  comparable.
- Never guarantee ATS selection or job interviews.
- Explain every important scoring decision.
- Clearly disclose missing or insufficient evidence.
- Protect the candidate's personal information.
