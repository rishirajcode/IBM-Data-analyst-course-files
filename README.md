# IBM Data Analyst Course Files

A collection of learning materials and course-project files covering data-analysis topics.

## Overview
This repository brings together files associated with an IBM Data Analyst learning programme. The visible contents include Python, SQL, Excel and Cognos-related folders or materials, a PDF presentation and a GitHub workflow configuration.

This is best understood as a learning archive rather than one application. Each folder may have its own tools, inputs and execution method. The exact exercises and workflow behaviour must be confirmed from the files.

## Problem it addresses
Course exercises and resources can be spread across different tools and formats. Organising them in one repository makes it easier to review learning work, track changes and share reproducible examples.

## Features

### Present in the repository
- Python-related course files.
- SQL-related course files.
- Excel-related course files.
- Cognos-related course materials.
- PDF presentation or documentation.
- GitHub Actions workflow configuration, where present.

### Planned improvements (not currently claimed)
- Add an index describing each folder and exercise.
- Document setup instructions for each tool.
- List expected inputs and outputs for individual exercises.
- Add Python dependency files where required.
- Document database/schema setup where required.
- Add screenshots of selected outputs.
- Explain what the GitHub Actions workflow actually checks.

## Technology stack
- Python — course exercises or scripts.
- SQL — database queries and exercises.
- Microsoft Excel — spreadsheet exercises.
- IBM Cognos — business intelligence course materials.
- GitHub Actions — workflow automation configuration, if active.

Exact versions, Python packages, database engine and Cognos product version are not asserted. Confirm them from the files.

## Architecture and folder structure
This is a multi-topic learning repository organised by subject/tool, not one runtime architecture.

Illustrative layout:

```text
IBM-Data-analyst-course-files/
├── <Python course folder>
├── <SQL course folder>
├── <Excel course folder>
├── <Cognos course folder>
├── <PDF presentation>
├── .github/
│   └── workflows/
│       └── <workflow file>
└── README.md
```

Replace placeholders with exact directory and filenames, and describe each folder.

## Prerequisites
Install only the tools needed for the exercise you intend to use:
- Git.
- A suitable Python 3 version for Python exercises.
- A compatible SQL client and database engine for SQL exercises, if required.
- Microsoft Excel or compatible spreadsheet software.
- Access to the relevant IBM Cognos environment for Cognos exercises.
- A PDF reader.

Versions and database requirements should be taken from the individual exercise files. Not every exercise requires every tool.

## Installation and configuration
Clone the repository:

```bash
git clone https://github.com/rishirajcode/IBM-Data-analyst-course-files.git
cd IBM-Data-analyst-course-files
```

Open the folder for the topic you want to study.

### Python exercises
If an exercise contains a dependency file, create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies only if a requirements file exists:

```bash
python -m pip install -r requirements.txt
```

Do not assume that `requirements.txt` exists unless it is present or added.

### SQL exercises
Use the database engine and connection settings specified by the exercise. Review SQL statements before execution, especially statements that create, modify or delete data.

### Excel and Cognos exercises
Open the relevant workbook in a compatible spreadsheet application or use the required Cognos environment. Some Cognos exercises may depend on an external or institution-provided environment.

### Environment variables and API keys
No environment variables or API keys are specified here because their use has not been verified. If an exercise requires a database password, API token or other secret, use local environment configuration or a credential store. Never commit real credentials.

## How to run
There is no single run command for the entire repository:
- **Python:** run the relevant script or notebook using the required interpreter and dependencies.
- **SQL:** connect to the intended database and execute the relevant query after reviewing its effects.
- **Excel:** open the workbook and follow its exercise instructions.
- **Cognos:** open the relevant report or exercise in the required Cognos environment.
- **PDF:** open the document in a PDF reader.

Add exact filenames and commands after confirming each exercise's entry point.

## Testing and validation
Validation depends on the material:
- Python: run the script and compare output with the exercise requirements.
- SQL: validate query results and confirm statements affect only the intended database.
- Excel: inspect formulas, references, pivot tables and charts where used.
- Cognos: verify filters, calculations and displayed results in the target environment.
- GitHub Actions: inspect workflow run logs to establish what is checked.

No repository-wide test command is asserted.

## Build and automation
A single build process may not apply. The repository includes a GitHub workflow configuration, but its triggers, jobs and effects must be read from the YAML file. Do not assume it runs tests, deploys a site or publishes packages until verified.

## Screenshots
Add screenshots of selected exercises. Do not include account details, private workspace URLs or credentials.

| File | Description |
|---|---|
| `docs/images/python-exercise.png` | Example Python exercise |
| `docs/images/sql-exercise.png` | Example SQL query/result |
| `docs/images/excel-analysis.png` | Example spreadsheet analysis |
| `docs/images/cognos-report.png` | Example Cognos report, if available |

These paths are placeholders.

## Known limitations
- There may be no common setup or execution command.
- Tool and dependency versions may differ by exercise.
- Some work may depend on external course platforms or licensed software.
- Course files may be educational examples rather than production applications.
- GitHub Actions behaviour must be confirmed from its workflow file.
- No automated test coverage is claimed unless test files are present.

## Roadmap
- [ ] Add a folder and exercise index.
- [ ] Document prerequisites for each topic.
- [ ] Add exact run instructions for executable Python files.
- [ ] Document database requirements for SQL exercises.
- [ ] Add screenshots of selected outputs.
- [ ] Explain the GitHub Actions workflow.
- [ ] Record verified dependency and version information.

## Contributing
Explain which topic or exercise a change relates to. Keep examples focused and educational. Do not commit passwords, API keys, database credentials or private course materials. Preserve attribution and respect third-party content terms. Include reproduction or validation steps.

## Licence and educational content
Check for an existing `LICENSE` file. Course materials, IBM branding and third-party datasets may have separate terms. A repository licence does not automatically grant permission to redistribute third-party course content, datasets or trademarks. Confirm reuse rights and provide attribution before redistributing those materials.
