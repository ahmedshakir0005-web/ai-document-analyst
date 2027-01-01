
# AI Document Analyst — Daily Development Log

## Day 1 — 1 January 2027

### Objectives
- Set up the development environment.
- Configure WSL2, Ubuntu and VS Code.
- Initialise a Python project using uv.
- Configure Git and project documentation.
- Establish the initial application architecture.

### Completed Tasks
- [x] Installed and configured WSL2 with Ubuntu.
- [x] Connected VS Code to Ubuntu through Remote WSL.
- [x] Installed and verified uv.
- [x] Selected Python 3.13.
- [x] Initialised the Python package.
- [x] Installed pytest, pytest-cov and Ruff.
- [x] Created the project directory structure.
- [x] Configured .gitignore.
- [x] Prepared the project README.
- [x] Documented the initial application architecture.
- [x] Created and pushed the project repository to GitHub.
- [x] Verified the application entry point.
- [x] Verified the Python environment and Ruff.
- [x] Completed Git branching, merging and conflict-resolution exercises.

### Environment
- Operating System: Windows 11
- Development Environment: Ubuntu 26.04.1 LTS on WSL2
- Editor: VS Code
- Python: 3.13.18
- Package Manager: uv 0.14.0
- Testing: pytest 9.2.0
- Linting and Formatting: Ruff 0.17.8
- Git: 2.53.0
- pytest-cov: 7.1.0

### Key Learnings
- Understanding the relationship between Windows, WSL2 and Ubuntu.
- Managing Python projects using uv.
- Understanding virtual environments and dependency lockfiles.
- Understanding Git tracking and .gitignore.
- Understanding layered application architecture.

### Challenges
- Initial WSL2 distribution setup required troubleshooting.
- Learned to work from the Linux filesystem rather than the Windows-mounted filesystem.
- Pytest successfully executed, but no application tests have been implemented yet (0 tests collected).

### Day 1 Completion Status

- [x] Completed Git configuration and initial project commit.
- [x] Created and connected the GitHub repository.
- [x] Practised Git branching, staging, committing and merging.
- [x] Created and resolved a merge conflict.
- [x] Completed the software version record.
- [x] Verified the Python environment and application entry point.
- [x] Verified pytest and Ruff.
- [x] Documented initial customer and problem hypotheses.

### Next Steps

- Begin Day 2: PDF ingestion and validation.
- Start implementing the document-processing foundation.
- Establish the initial PDF processing tests.

## Initial Customer and Problem Hypotheses

1. **Training and coaching providers**
   - **Potential customer:** Training and coaching providers (including bootcamps, vocational academies, and corporate L&D operators).
   - **Document-related problem:** Handling learner documents, course materials, and assessments (syllabi, PDF handouts, submission packets, grading/certificate records).
   - **Current workaround:** Manual sorting in shared drives/email folders, copy-pasting into spreadsheets, and ad-hoc LMS/LTI exports.
   - **Purchasing decision-maker:** Founder/Managing Director, Head of Training/Operations, or L&D/Programme Manager (often co-reviewed by IT for LMS/data boundaries).
   - **Validation question:** "How many hours per cohort does your team spend collecting, checking, or extracting information from learner PDFs and assessments—and what happens when a submission is missing or misfiled?"

2. **Small businesses and professional service firms**
   - **Potential customer:** Small businesses and professional service firms (accounting/bookkeeping practices, agencies, legal/admin consultancies, SMEs).
   - **Document-related problem:** Extracting structured information from invoices, reports, receipts, and intake forms.
   - **Current workaround:** Manual data entry into accounting/ERP tools, optical/PDF templates, email forwarding, and spot-checking by junior staff or owners.
   - **Purchasing decision-maker:** Business Owner/Managing Partner or Finance/Operations Lead.
   - **Validation question:** "Which recurring PDF invoice, report, or form causes the most rework or month-end delay for your team, and what are you paying in staff time or existing tools to process it?"

3. **Research organisations and consultants**
   - **Potential customer:** Research organisations, policy/market institutes, and independent/boutique consulting teams.
   - **Document-related problem:** Analysing large collections of PDF reports, filings, and studies (summarising, locating claims, and cross-checking evidence).
   - **Current workaround:** Keyword search across local folders, manual reading/highlighting, ad-hoc web LLM chats without citations or access controls, and shared notes docs.
   - **Purchasing decision-maker:** Research Director, Engagement/Practice Partner, or Operations/Knowledge Manager (with compliance/IP sign-off for client files).
   - **Validation question:** "When a client or grant deadline hits, how do you verify facts across dozens of PDFs without risking missed citations or leaking confidential files into consumer tools?"

### Initial Market Validation Strategy

These customer segments are preliminary hypotheses, not validated market opportunities.

The initial product will focus on building a reusable PDF document-processing
foundation, including document ingestion, text extraction, metadata extraction,
structured information extraction, and document question answering.

Customer interviews and workflow observations will help identify the most
valuable initial market segment.

No segment will be prioritised solely on assumptions about market size.
Prioritisation will consider:
- Frequency of the document-processing problem.
- Time and cost associated with existing workflows.
- Willingness to pay for a solution.
- Accessibility of potential customers.
- Technical feasibility and data sensitivity.

## Git Practice

- Created and switched between feature branches.
- Inspected changes using git diff.
- Practised staging and committing changes.
- Completed a fast-forward merge.
- Created a deliberate merge conflict by modifying the same line
  independently on two branches.
- Resolved the conflict manually and completed a merge commit.
- Verified the final Git history and clean working tree.

Note: All experimental Git exercises were performed in a separate
git-practice repository. The main project repository remains clean.

## Initial Business Research

Identified three preliminary customer segments:
1. Training and coaching providers.
2. Small businesses and professional service firms.
3. Research organisations and consultants.

Documented potential problems, existing workarounds, purchasing
decision-makers, and customer validation questions.

These remain unvalidated hypotheses.


