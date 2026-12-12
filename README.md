# My GitHub Pages Site: QA, Automation & Tinkering

   Welcome to the repo for [my personal site](https://readytotest.github.io). This is where I mess around with software QA, test automation, and web stuff.

## What this repo's about

- This site lives on **GitHub Pages**
- GitHub Actions run tests on it using **Playwright**
- There's some **Cypress** code still hanging around
- Quality gates, linting, and experimenting
  
### Local Dev Setup

If you want to run the tests locally with the dev server:

1. Run the server with:
   `node server.js`  
   Or with the bash script (not necessary, just for fun):  
   `chmod +x start-server.sh` (Only need to do this if permissions aren't set 1st time)  
   `./start-server.sh`

## Pre-commit Hooks

Pre-commit is set up with Husky + lint-staged. Here's what runs on staged files:

- `eslint` and HTML linting/Cypress plugins for that
- `prettier` for formatting (Set this up as an eslint plugin also)

If your commit fails, check the logs.

## What's in here?

```diff
@@ This repo contains: @@

# GitHub Pages site source files

! GitHub Actions YAMLs
! playwright-mysite.yml pulls in th test-playwright repo and runs tests on PRs/pushes

- Old Cypress scripts (mostly retired)
- One still active: readyToTestSmoke.cy.js (runs on a schedule via GH Actions)

+ Playwright is the main character now
+ If you're curious, check out my test-playwright repo

```
