# AI Resume ATS Optimizer

<p align="center">

  <strong>🚀 NOW LIVE ON AGENSI 🚀</strong>

  **Published on Agensi — a marketplace of skills for AI agents.**

  Agensi allows users to discover and use specialized skills that extend the capabilities of their AI agents.

  <a href="https://www.agensi.io/skills/ai-resume-ats-optimizer">
    <strong>Explore & Try AI Resume ATS Optimizer on Agensi →</strong>
  </a>

  <br/><br/>

  <a href="https://www.agensi.io/skills/ai-resume-ats-optimizer">
    <img src="https://img.shields.io/badge/Agensi-Live-brightgreen?style=for-the-badge" alt="Live on Agensi"/>
  </a>

</p>

An AI-powered, portable agent skill that helps job seekers evaluate resume readability, compare their experience against job descriptions, identify keyword gaps, and improve their resumes with evidence-based recommendations.

The skill focuses on factual accuracy and professional authenticity. It helps candidates present their experience effectively without inventing qualifications, achievements, or skills.

---

## Overview

AI Resume ATS Optimizer follows a structured analysis workflow to help candidates understand how effectively their resumes communicate their qualifications and how closely their experience aligns with a target role.

It provides two separate assessments:

- **Resume Readability Score:** Evaluates resume structure, clarity, and ATS-related readability.
- **Job Match Score:** Evaluates how closely the candidate's demonstrated qualifications align with a supplied job description.

It also identifies keyword gaps and provides actionable suggestions for improving resume content.

## Features

### 1. Resume Analysis
- Reviews professional summaries, work experience, education, skills, and projects.
- Identifies missing sections and unclear descriptions.
- Highlights inconsistencies and improvement opportunities.

### 2. ATS Readability Assessment
- Evaluates resume structure and readability.
- Checks standard section headings and formatting risks.
- Calculates a transparent Resume Readability Score out of 100.

### 3. Job Description Matching
- Extracts mandatory and preferred job requirements.
- Compares resume evidence against job requirements.
- Calculates a separate Job Match Score when a job description is provided.
- Identifies matching qualifications and experience gaps.

### 4. Keyword Gap Analysis
- Identifies relevant technical and job-specific keywords.
- Distinguishes demonstrated skills from skills that are merely listed.
- Highlights missing and underrepresented keywords.

### 5. Resume Improvement
- Improves professional summaries.
- Rewrites vague experience bullet points.
- Optimizes project and skills descriptions.
- Provides practical formatting and structure recommendations.

## How It Works

The skill follows a structured workflow:

1. Collect the candidate's resume.
2. Collect an optional target job description.
3. Analyze resume content and structure.
4. Evaluate ATS readability.
5. Extract relevant keywords.
6. Match the resume against job requirements when a job description is provided.
7. Identify weaknesses and improvement opportunities.
8. Generate a structured report with actionable recommendations.

## Scoring Methodology

The skill uses two separate heuristic scoring systems.

### Resume Readability Score

Evaluates how clearly and consistently the resume is structured and presented, using criteria such as document parsing, section headings, formatting, completeness, bullet clarity, and contact information consistency.

### Job Match Score

Evaluates how closely the candidate's demonstrated qualifications align with a supplied job description, considering required skills, preferred skills, relevant experience, tools, and education or certifications.

The Job Match Score is generated only when a job description is available.

**Important:** These scores are estimates based on the skill's defined evaluation methodology. They are not official scores from an employer's Applicant Tracking System and do not guarantee selection or an interview.

For detailed scoring rules, see:

- [`references/ats-analysis.md`](references/ats-analysis.md)
- [`references/job-matching.md`](references/job-matching.md)

## Usage

This project is packaged as a Markdown-based AI agent skill.

1. Open an AI agent environment supported by Agensi.
2. Connect your AI agent to Agensi.
3. Find and select AI Resume ATS Optimizer.
4. Provide your resume in a format supported by the connected agent, or provide its extracted text.
5. Optionally provide a target job description.
6. Request a resume analysis or optimization.
7. Review the generated scores, findings, and recommendations.

**Try the published skill on Agensi:**

https://www.agensi.io/skills/ai-resume-ats-optimizer

File format support depends on the connected agent platform.

## Example Output

An illustrative resume analysis report is available here:

[`examples/sample-analysis.md`](examples/sample-analysis.md)

It demonstrates how the skill presents:

- Resume Readability Score.
- Job Match Score.
- Keyword and evidence gaps.
- Strengths and improvement areas.
- Actionable resume recommendations.

## Project Structure

```text
AI-Resume-ATS-Optimizer/
├── SKILL.md
├── README.md
├── LICENSE
├── references/
│   ├── ats-analysis.md
│   ├── job-matching.md
│   └── resume-improvement.md
├── examples/
│   └── sample-analysis.md
├── tests/
│   └── test-cases.md
└── .gitignore
```

## Testing

The project includes test scenarios covering:

- Resume analysis without a job description.
- Resume and job description matching.
- Missing and underrepresented keywords.
- Weak experience descriptions.
- Incomplete resumes.
- Unreadable or unsupported files.
- Skills without supporting evidence.
- Privacy-related behavior.
- Unassessable job requirements and scoring adjustments.

See [`tests/test-cases.md`](tests/test-cases.md).

## Privacy and Data Handling

The skill is designed to process resume information only for the user's requested task.

- It does not require users to provide API keys for its intended workflow.
- It does not intentionally send resume contents to external tools or services unless explicitly authorized.
- It avoids unnecessarily reproducing personal contact information.
- It does not intentionally store or reuse resume information beyond the requested task.

Actual file processing, data retention, and privacy practices may depend on the hosting agent platform. Users should review the platform's privacy policy before submitting sensitive documents.

## Limitations

- ATS scoring is heuristic and cannot reproduce every employer's ATS.
- Results depend on the quality and readability of the supplied resume.
- Visual formatting cannot be reliably assessed from extracted text alone.
- Job matching requires a job description.
- File format support depends on the connected agent platform.
- Recommendations depend on the information supplied by the candidate.

## License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">

  **Want to improve your resume with AI?**

  Discover AI Resume ATS Optimizer on **Agensi, a marketplace of skills for AI agents.**

  <a href="https://www.agensi.io/skills/ai-resume-ats-optimizer">
    <strong>Try the Skill on Agensi →</strong>
  </a>

</p>
