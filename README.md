# FSD Course 5 Sprints

Coursework/practice repo for the Full Stack Developer (FSD) training program — Course 5 practice-challenge exercises.

## Contents

- `pc-1-credentials-validator/` — Practice Challenge 1: credentials validator exercise
- `pc-1-cricket-tournament/` — Practice Challenge 1: cricket tournament exercise
- `pc-1-invoice-calculation/` — Practice Challenge 1: invoice calculation exercise
- `pc-1-sort-customers-by-name/` — Practice Challenge 1: sort customers by name exercise
- `pc-2-prime-number-check/` — Practice Challenge 2: prime number check exercise
- `pc-2-sort-customers-by-loyalty-points/` — Practice Challenge 2: sort customers by loyalty points exercise

## Tech Stack

- Not verifiable from this checkout (see note below)

> **Note on this checkout:** every subfolder above is tracked in this repo as a Git submodule-style commit reference rather than as plain files, and no `.gitmodules` is present, so the actual source files (and therefore the implementation language/framework) are not available in this local clone. The descriptions above are inferred from folder names only.

## Running the exercises

Each subfolder is a standalone practice-challenge exercise. Once populated with its actual source, use whichever applies:

- Java/Maven exercise: `cd <folder> && ./mvnw spring-boot:run` (or `mvn spring-boot:run` if no wrapper is present)
- Node exercise: `cd <folder> && npm install && npm start`
