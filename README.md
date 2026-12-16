# AI Resume ATS Optimizer

An AI-powered resume analysis and optimization skill designed to help job seekers improve their resumes, evaluate ATS compatibility, and identify gaps between their experience and target job descriptions.

## Overview

AI Resume ATS Optimizer helps candidates understand how effectively their resumes communicate their skills, experience, and qualifications.

It analyzes resume content, evaluates readability, compares resumes against job descriptions, identifies keyword gaps, and provides actionable recommendations.

The skill prioritizes factual accuracy and professional authenticity. It improves how experience is presented without inventing qualifications, achievements, or skills.

## Features

### 1. Resume Analysis
- Reviews professional summaries, work experience, education, skills, and projects.
- Identifies missing sections and unclear descriptions.
- Highlights inconsistencies and improvement opportunities.

### 2. ATS Compatibility Assessment
- Evaluates resume structure and readability.
- Checks standard section headings and formatting risks.
- Calculates a transparent Resume Readability Score out of 100.

### 3. Job Description Matching
- Extracts mandatory and preferred job requirements.
- Compares resume evidence against job requirements.
- Calculates a separate Job Match Score when a job description is provided.
- Identifies matching skills and experience gaps.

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
6. Match the resume against job requirements when provided.
7. Identify weaknesses and improvement opportunities.
8. Generate a structured report with actionable recommendations.

## Scoring Methodology

The skill uses two separate heuristic scores.

### Resume Readability Score

Evaluates how clearly and consistently the resume is structured and presented.

### Job Match Score

Evaluates how closely the candidate's demonstrated qualifications align with a supplied job description.

The Job Match Score is generated only when a job description is available.

**Important:** These scores are estimates based on the skill's defined evaluation methodology. They are not official scores from an employer's Applicant Tracking System and do not guarantee selection or an interview.

See:
- `references/ats-analysis.md`
- `references/job-matching.md`

## Usage

1. Open an AI agent environment that supports the skill package format.
2. Make the AI Resume ATS Optimizer skill available to the agent.
3. Provide your resume as a PDF, DOCX, or readable text.
4. Optionally provide a target job description.
5. Request a resume analysis or optimization.
6. Review the generated scores, findings, and recommendations.

If the resume cannot be read, provide its extracted text instead.

The exact installation and activation process depends on the supported agent platform.

## Example Output

An illustrative resume analysis report is available here:

`examples/sample-analysis.md`

It demonstrates how the skill presents readability scores, job matching, keyword gaps, strengths, and improvement recommendations.

## Project Structure

```text
AI-Resume-ATS-Optimizer/
├── SKILL.md
├── README.md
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
- Unreadable files.
- Skills without supporting evidence.
- Privacy-related behavior.

See `tests/test-cases.md`.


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
- Recommendations depend on the information supplied by the candidate.

## License

License and distribution terms will be specified before public release.