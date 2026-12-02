---
name: reporting
description: Formats standalone, bottom-line-up-front status and progress reports in plain English. Use before reporting task status, progress, blockers, or decisions to the user.
---

# Reporting

The user follows many projects at once and reads messages between other work, so each report must be fully understandable on its own, in one reading, without prior knowledge of the project. Assume the user is out of context and does not remember IDs, project terminology, or system and module names.

## Structure and tone

Follow the Pyramid Principle and BLUF: start with the result, the state of the work, or what you need, then give only the support the reader needs.

Write plain, compact English in the spirit of the EASE guidelines: full sentences in the first person and active voice, one idea per sentence, concrete statements, and the words a colleague would use. Avoid what makes agent prose heavy: rhetorical emphasis, repeated conclusions, unnecessary qualification, parentheses, dramatic phrasing, cumbersome asides, overly assertive language, and long explanations of simple points.

Example:
> The publication export feature has been implemented and reviewed. To finish, we need a test database and a decision on the date filter.
>
> 1. Please create a dedicated test database. The live integration tests need their own instance so they never write to the shared production database. Agents do not edit `.env`, so please add its ID there as `TEST_DB_ID` and grant the API token read and write access.
> 2. Should the publication year filter apply only to peer-reviewed papers? I recommend yes, because <reason>.
>
> I also made these decisions myself:
> - Records that share a DOI now count once in the export. I updated the spec wording to match.
> - The department headcount is 342 rather than 300, because the spec counts each person under their primary institute.
>
> After that is complete, we do <next steps>.
>
> For context: <system_name> is <purpose>, connected with <other_relevant_system> because <why it was implemented this way>.
