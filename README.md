# PipeIt Weekend: My CI/CD Pipeline

![Pipeline Status](https://github.com/oserieme/pipeit-weekend/actions/workflows/pipeline.yml/badge.svg)

**Live Website:** https://oserieme.github.io/pipeit-weekend/

## About the Project

My name is **Ebhomien Oserieme Benedict**, and this is my CI/CD pipeline project, which I built during PipeIt Weekend by SKILL.SCH.

The purpose of this project was to understand how automation works in software development using GitHub Actions.

I built a pipeline that automatically tests my project, builds a web page using my own custom GitHub Action, and deploys the result to GitHub Pages whenever I push changes to my repository.

The pipeline can also run automatically every morning based on a scheduled trigger.

## How My Pipeline Works

My pipeline follows three main stages:

1. **Test:** Checks my project using a Bash test script to make sure the README file has a proper title.
2. **Build:** Uses my custom GitHub Action to generate a website containing my project status, run number, commit information, and time.
3. **Deploy:** Automatically publishes the generated website to GitHub Pages.

The pipeline can be triggered by pushing changes to the main branch, a daily schedule, or manually running the workflow.

## Files and Folders in My Project

| File | Purpose |
|---|---|
| `.github/workflows/hello.yml` | My first workflow, which prints a message when changes are pushed. |
| `.github/workflows/ci.yml` | Runs automated tests on pushes and pull requests. |
| `.github/workflows/pipeline.yml` | Handles testing, building, and deployment. |
| `.github/actions/build-card/action.yml` | Contains my own custom GitHub Action. |
| `tests/check.sh` | Checks that my README starts with a proper Markdown title. |

## My Custom GitHub Action

One of the interesting parts of this project was creating my own GitHub Action called `build-card`.

It is a reusable composite action that accepts two inputs:

- `name`: The name displayed on my website.
- `message`: A custom message displayed on the website.

It generates an `index.html` file inside the `site` folder. The page displays information such as the workflow run number, commit, and time.

Example:

```yaml
- uses: ./.github/actions/build-card
  with:
    name: Ebhomien Oserieme Benedict
    message: Built automatically by my own GitHub Action
```

## What I Learned

While working on this project, I learned:

- How GitHub Actions works and how to create automated workflows.
- How to use triggers such as `push`, `pull_request`, `schedule`, and `workflow_dispatch`.
- How to write simple automated tests using Bash.
- How to create my own custom GitHub Action.
- How jobs are connected using `needs:` in a workflow.
- How to deploy a website automatically using GitHub Pages.
- How to check workflow results and understand errors through GitHub Actions logs.

## Challenges I Faced

Some parts of this project were challenging, especially understanding how the different workflow files work together.

I also had to understand how to create and configure my custom GitHub Action, troubleshoot errors, and make sure the pipeline completed successfully.

Working through these challenges helped me understand the importance of testing and automation in software development.

## What I Would Like to Improve

There are still things I would like to add to this project in the future:

- [ ] Add more automated tests.
- [ ] Protect the main branch and improve pull request checks.
- [ ] Publish my custom GitHub Action so other developers can use it.
- [ ] Improve the design of my generated status page.

## About Me

**Built by Ebhomien Oserieme Benedict**

Computer Science Graduate | Aspiring DevOps and Cloud Engineer

This project was completed as part of **PipeIt Weekend by SKILL.SCH**.

Project repository: https://github.com/oserieme/pipeit-weekend

Live website: https://oserieme.github.io/pipeit-weekend/

What I Learned

During this project, I learned:

How to create automated workflows using GitHub Actions.

How to use GitHub Actions to test my project automatically.

How to create my own custom GitHub Action.

How to automate the build and deployment of a website.

How to use GitHub Pages to host a website.

How to monitor workflow runs and understand whether they pass or fail.

Challenges I Faced

One of my biggest challenges was understanding how the different workflow files work together.

I also had difficulties setting up my custom GitHub Action and understanding how the pipeline handles errors.

With practice and troubleshooting, I was able to get my workflows running successfully.

What I Would Add Next

In the future, I would like to:

Add more automated tests to my project.

Improve the design of my website.

Learn more about advanced GitHub Actions.

Add notifications when a pipeline fails.

Explore deploying applications to cloud platforms such as Microsoft Azure.
