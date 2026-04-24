# PHYSICS 2VG3 Coursework Repository

This repository contains homework submissions, small practice exercises, reference material, and the final Panda3D course project for McMaster PHYSICS 2VG3.

## Repository Layout

```text
physics2vg3_mcmaster/
|-- homework/
|   |-- HW0/
|   |-- HW1/
|   |-- HW2/
|   |-- HW3/
|   |-- HW4/
|   |-- HW5/
|   |-- HW6/
|   `-- HW7/
|-- practice/
|   |-- p1/
|   |-- p2/
|   `-- p3/
|-- projects/
|   `-- tanks-hotseat/
`-- reference/
    `-- study-guides/
```

## What Lives Where

- `homework/`: full homework folders, kept intact so local assets, reports, and scripts still sit beside the files that use them.
- `practice/`: smaller exploratory or preparatory exercises.
- `projects/tanks-hotseat/`: the final course project, including source code, Panda3D assets, requirements, and project write-up PDF.
- `reference/study-guides/`: course study guides and supporting reference documents.

## Final Project

The main runnable project is [projects/tanks-hotseat](./projects/tanks-hotseat/).

To run it locally from that folder:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python main.py
```

## Notes

- Homework folders include a mix of source files, assignment PDFs, reports, and submission artifacts.
- A small `.gitignore` is included to keep OS metadata, Python cache files, and LaTeX build junk out of future commits.
- The reorganization only changed the top-level layout; files inside each homework or project folder were intentionally left in place to avoid breaking relative paths.
