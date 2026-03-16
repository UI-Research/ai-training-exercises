# Use GitHub Copilot to Build an Interactive Shiny App

In this exercise, you will use [GitHub Copilot](https://docs.github.com/en/copilot/using-github-copilot/using-github-copilot-in-the-command-line) as a programming tool to go from a raw dataset to a working interactive [Shiny](https://shiny.posit.co/) app. You will pick a dataset that interests you from the Urban Data Catalogue, write a script to download and clean it, and build an app that lets a user explore it visually.

This exercise is focused on using Copilot, not on learning about Shiny; if you're not familiar with Shiny, that's fine. However, if you aren't familiar with R, you should learn about R before attempting to use AI to program in R, otherwise you will be unable to verify and correct what's being generated.

The **goals of this exercise** are to: 
 - Practice giving Copilot clear, specific instructions; 
 - Develop judgment about when Copilot output is right, when it needs correction, and when to ask a different question; 
 - Build familiarity with the sorts of programming tasks where AI tools can be helpful--as well as those where they are not helpful.
 
---

## Before You Begin

Make sure you have the following installed:

- [R](https://cran.r-project.org/) (and an Interactive Development Interface, or IDE, such as [RStudio](https://posit.co/download/rstudio-desktop/) or [Positron](https://positron.posit.co/))
- [Git](https://git-scm.com/) and the [GitHub CLI](https://cli.github.com/)
- [GitHub Copilot CLI](https://docs.github.com/en/copilot/using-github-copilot/using-github-copilot-in-the-command-line) (`gh extension install github/gh-copilot`)

(Note: CLI = Command Line Interface and refers to tools that you run at the command line.)

---

## Step 0: Installation and Configuration



## Step 1: Clone the Repo and Create Your Branch

Clone this repository to your local machine and create a branch named with your name (e.g., `wcurrangroome`). All of your work should live on that branch. This keeps everyone's work separate and makes it easy to share and compare at the end.

- `git clone https://github.com/UI-Research/ai-training-exercises.git`
- `git checkout -b your-name-here`

---

## Step 2: Find a Dataset

Browse the [Urban Data Catalogue](https://datacatalog.urban.org/search/type/dataset) and find a dataset that interests you. Copy down the URL.

---

## Step 3: Direct Copilot to Write a Data Download and Cleaning Script

Direct Github Copilot to create an R script that downloads or reads in your dataset and prepares it for use in the app. 

**To use Copilot**: at the command line, type `copilot`, then prompt via open-ended text. It can be helpful to ask Copilot to review the repo (in this case, the README) and summarize its understanding of the project before asking it to develop any code.

 - Give Copilot specific instructions and check its output carefully before running. 
 - It's likely that you will want to/should provide multiple corrective prompts to address issues that arise in the first pass. 
 - Alternately, it can be faster (at times) to manually make edits after Copilot creates a decent code skeleton. 
 - Remember that you can point Copilot to URls and documents and intstruct it to refer to them. 

**Resources:**
- [`dplyr` cheat sheet](https://rstudio.github.io/cheatsheets/data-transformation.pdf)
- [`readr` documentation](https://readr.tidyverse.org/)

---

## Step 4: Design Your App Before You Write It

Before writing any Shiny code, sketch what the app should do:
- What is the main chart or visualization?
- What controls should the user have? (dropdowns, sliders, checkboxes?)
- What is the simplest version that would still be useful?

These are key features that you'll want to include in your prompt. You don't need to understand all the pieces of how Shiny operates under the hood, but
below are some resources on Shiny to help illustrate what's possible.  

**Resources:**
- [Shiny basics](https://shiny.posit.co/r/getstarted/shiny-basics/lesson1/)
- [Mastering Shiny (free online book)](https://mastering-shiny.org/)
- [Shiny cheat sheet](https://rstudio.github.io/cheatsheets/shiny.pdf)

---

## Step 5: Build the App

Prompt Copilot to create a single-page Shiny app, describing the features you outlined in the step above. Then iterate toward a product you like.

When prompting Copilot, describe what you want to happen, what you have tried, and what error or unexpected behavior you are seeing. You don't have to accept or reject Copilot's suggestions as is; you can tweak them through corrective prompts before applying them.

Aim for:
- The app loads your data and runs without errors
- There's at least one reactive input (a dropdown, slider, or filter)
- There's at least one output visualization that responds to that input
- The app and main visualizations have titles that would make sense to someone unfamiliar with the dataset

---

## Step 6: (Bonus) Test Your App

Run the app locally and interact with it as a user would. Look for:
- Inputs that produce no output or an error
- Charts that are misleading or hard to read
- Edge cases — what happens if a filter selection returns no data?

Then, prompt Copilot to create formal tests that cover your data ingestion and cleaning script as well as the Shiny app itself.

The goal of code-driven tests is that you have explicit assertions about how parts of your codebase operate given both correct/anticipated inputs as well as incorrect/unanticipated inputs. This can be very tedious to do manually; AI tools can speed this enormously. Ensure there are tests for each of the things that you interactively tested above. What happens if a user enters text instead of a number in a text input (it should throw an informative error or message)? What happens if the Data Catalogue website is temporarily down? Etc. 

---

## Step 7: Code Review with Copilot

Once the app is working, ask Copilot to review your code. You can point it at specific files or paste sections directly. Ask it to identify:
- Anything that could cause bugs or unexpected behavior
- Code that is hard to read or could be simplified
- Any Shiny-specific patterns you should be using but aren't

Work through its feedback, accept what makes sense, and push back (or ask follow-up questions) where you disagree or don't understand the suggestion.

---

## Step 8: Commit and Push

Commit your work to your branch with a descriptive commit message and push it to GitHub.

---

## Completion Checklist

- [ ] Cloned this repository to your local machine
- [ ] Created a branch named with your name
- [ ] Identified a dataset from the Urban Data Catalogue
- [ ] Created a data download and cleaning script 
- [ ] Created a Shiny app
- [ ] Successfully ran the Shiny app locally
- [ ] Tested the app by interacting with all inputs and checking for errors and writing explicit tests
- [ ] Used Copilot CLI to code review your work and addressed the feedback
- [ ] Committed and pushed your work to your branch on GitHub
