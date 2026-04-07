# Communication

Clear, concise, and thoughtful communication is an essential skill for any successful developer. In industry,
most communication happens asynchronously, so it needs to be written. Much of
what we write becomes documentation that lives (or haunts us) forever, such as git commit messages. 
Years later, you might revisit a line of code, and wonder why it was written _that_ way, and not _this_ way. 
A thoughtful commit message can save you hours - or even days - of work.

The goal of good writing is to provide all the information your reader needs to make a decision - expressed 
as succinctly as possible.

In this course, we would like you to practice being a strong communicator. In this guide, we will go over what strong
communication looks like in 310.

Course staff will be giving feedback on all writing, including piazza posts and emails, and may ask you to rewrite or amend your writing
to conform to this guide.

## Respectful Environment
At UBC, everyone is responsible for understanding and abiding by 
[UBC's Respectful Environment Statement](http://www.hr.ubc.ca/respectful-environment/).
* Everyone includes: your teammate, TA’s, classmates, course coordinator, and your instructors
* All the time: on piazza, over email, during OH, and in lab.
---
## Piazza
### Proper Hygiene
* Please save the "Students' Answer", and "Instructors' Answer" for answers and not discussions. 
* If you solve an issue yourself, please fill in the "Students' Answer" as most likely another student will have the
same issue!
* As course staff, we look for "unresolved" posts, not posts that don't have an instructor answer. We assume all answered
posts are resolved. Please make a comment, or mark a comment as unresolved if you would like course staff to view your issue.
* Please search for another post that answers your question before creating a new one.

### Asking for help with code
Bug reports are excellent examples of well-written posts, and they’re a great place to start when thinking about 
writing a Piazza post. If you aren't familiar with bug reports - here is a random example of a bug report from the [Nodejs](https://github.com/nodejs/node/issues/57960) repo. 
Typically, a well-written bug report will contain three parts that answer the questions:
1. What steps will reproduce the bug?
2. What is the expected behaviour?
3. What do you see instead?

When writing a piazza post with a question, think about the above questions and answer any that seem relevant. 
Some other questions to think about:
1. What have you tried already that didn't work?
2. What is your environment? E.g. IDE, node version, windows or mac?
3. Sometimes, it might be necessary to include a link to your project, or include your team number.

### Including code in the post?
Stack Overflow has a wonderful guide on creating a [Minimal, Reproducible Example](https://stackoverflow.com/help/minimal-reproducible-example).

* Keep the code snipit short if you can.
* Keep the code general and no code from your project (very important!). Do not include code snippets that relate to your _exact_ implementation.
* No images of code. It makes it impossible for someone to copy/paste your code to run it, or edit it.

---
## Commit Messages

You’ve probably seen something like this below. Honestly, you’ve probably done something like this below, everyone has

![Bad Commits](./images/bad_commits.png)

When you’re committing and pushing code to GitHub, writing a meaningful commit message is probably the last thing on your mind. That being said, writing meaningful commit messages is a skill that’s incredibly valued in industry. This is especially important moving forward since you’ll be working with a partner for your project, i.e. it won’t be enough for just you to know what you’ve modified or introduced.

Commit messages provide a way for other developers to obtain a very high-level overview of the changes you’ve introduced, without even needing to open up a code editor. This is why it’s incredibly important to be as detailed as possible in your commit messages. You can see the difference in the richness of information conveyed in the alternate version of the commit messages below:

![Good Commits](./images/good_commits.png)

We’ll give a very brief overview of some rules-of-thumb to take into consideration when you’re writing commit messages.

### Be Explicit

Although it might be tempting to just write “done” or “completed function”, those messages convey little to no information to the reader. Things to consider are:
* **indicate what you’ve completed**
    * “Extracted helper methods from class A to supertype B”
    * “Refactored InsightFacade.addDataset to use helper methods”

It will be much easier to find a specific point in the history of your repository when you write very explicit commit messages. Helpful for when your Autobot score suddenly goes down after 10 commits.

### Set Major Markers

It’s easy to see that some commits might be more important than others. For example, in one commit you might be refactoring, and in another you may have completed the implementation of a method. You should definitely take advantage of writing commit messages that communicate this information. Some examples can be found below:
* “Completed MVP for InsightFacade.removeDataset”
* “Finished implementing InsightFacade.listDataset”
* “Completed designing a helper class to save files to disk (DiskSaver.ts)”

### Make References

You should make use of ample references in your code. Unfortunately, I do not mean pop culture references or memes. If you and your partner are using GitHub issues to track the work to be done in your project, each issue should be created with a given number, e.g. #1, #13, etc… You can take advantage of this and link each commit you make with the issue number:
* “Adding id validation to addDataset: #3”

The commit will then be linked to the GitHub issue itself, and this comes with a slew of automations. For example, if a pull request containing a commit with the linked commit message above is closed, it will automatically close the linked issue on GitHub.

### Encode Information

You can also encode information about changes that would otherwise be lost. Take a look at the following commits:
* "Deleting test for addDataset involving Rooms"

This commit message does not communicate _why_ this deletion was performed. It would require a developer to actively search for why it was deleted. You can short-circuit this process by enriching the commit like so:
* "Deleting test for addDataset involving Rooms, see #15"

This way, the developer can simply click on the issue to see why the change was performed.

### Additional Resources

* [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

---
## Pull Requests

In collaborative software projects, in order for code to be accepted into the codebase, it typically needs to be developed in and assessed through a process. For this project (and for many others) this happens through opening a **pull request**, and undergoing **code review** by your collaborator(s).

### Opening a pull request (author)
A pull request contains the commits that you wish to check in to the codebase, and serves as a forum to discuss the changes, give feedback, and iterate until the changes are ready. Ideally, a pull request will contain the changes for exactly one purpose, whether that purpose is a feature, a bug fix, additional tests for a function, or documentation.

#### How to open a pull request
Github has great documentation on [pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests#about-pull-requests) and [how to create them](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request), and [how to request a review](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/requesting-a-pull-request-review)!

#### How to write a pull request
A well-structured PR guarantees clarity, completeness, and key congruence with project goals, hence quality collaboration. Efficiently writing PR means one's code will be understood, reviewed well, and integrated with ease into the code base. A great PR must be clear, concise, and comprehensive enough to bring context to your collaborators. A Pull Request Template generally provides guidelines on how to submit PRs by prompting contributors to describe the kind of change, the motives behind it, the tests conducted, and the focus of attention. These formats enhance peer review quality and are especially helpful for inexperienced developers in collaborative software projects.

#### Template

```
# Pull Request Template

## Issue Reference
Link to the relevant issue number. **Example:** "Addresses # (Insert Issue number here)"

---

## What?
**Concise description** of the change made. **Example:** "Implemented backend API for dataset retrieval."

---

## Why?
**Reason for the change**. **Example:** "This completes the required functionality for the dataset management system."

---

## How?
**Brief technical explanation** of the change. **Example:** "Refactored the API service to handle dataset retrieval with caching to improve performance."

---

## Type of Change (choose one)

- [ ] 🐛 Bug fix (addresses a defect)
- [ ] ✨ Feature (adds new functionality)
- [ ] 🧹 Chore (refactor, cleanup, documentation, etc.)
- [ ] ⚠️ Breaking change (incompatible with an existing interface)
- [ ] ✅ Test (adds or updates tests)

---

## Testing
List any automated tests added and provide a summary of test results or screenshots/logs, if applicable.  

---

## Points of Emphasis (Optional)
Highlight any specific areas where you would like focused feedback from reviewers. **Example:** "Please focus feedback on the caching implementation and API response handling."

---

## Checklist
- [ ] Code builds successfully (`yarn build`)
- [ ] Code is formatted correctly (`yarn prettier:fix`)
- [ ] Tests pass (`yarn test`)
- [ ] PR description aligns with code changes
- [ ] Self-review completed (optional but recommended)
- [ ] Documentation updated, if required

```

#### Example 1: Feature Implementation & Refactor
```
# Pull Request Template

## Issue Reference
Addresses #3 

---

## What?
Implemented `Filter` and `Query` data models:
- **Filter Model:** Added a data model for `Filter`, including various filter types (e.g., `IsFilter`, `GtFilter`) organized in a recursive tree structure.
- **Query Model:** Added a data model for `Query`, supporting JSON input parsing and section filtering through the `applyQuery` function.
- **Helper Functionality:** Introduced helper functions in `Section.ts` to retrieve specific section fields via enumerations.

---

## Why?
This change adds essential functionality to support filtering and querying of sections, completing the core logic for data filtering and manipulation in the backend.

---

## How?
- Refactored the `Filter` and `Query` models to work with a tree-based structure for complex filtering operations.
- Added unit tests to ensure the accuracy of the filtering and querying logic.
- Integrated this functionality with existing section fields and helper methods.

---

## Type of Change (choose one)

- [ ] 🐛 Bug fix (addresses a defect)
- [x] ✨ Feature (adds new functionality)
- [x] 🧹 Chore (refactor, cleanup, documentation, etc.)
- [x] ✅ Test (adds or updates tests)

---

## Testing
Tests added for `Filter` and `Query` models in the following files:
- `Filter.spec.ts`: Comprehensive unit tests for each filter type, including edge cases (e.g., wildcard support).
- `Query.spec.ts`: Unit tests for query construction and validation logic.
- Tests have full coverage and pass successfully.

---

## Points of Emphasis (Optional)
Please focus on:
- The recursive structure of the `Filter` class and its handling of complex filter conditions.
- The performance of the `applyQuery` method, particularly with larger datasets.

---

## Checklist
- [x] Code builds successfully (`yarn build`)
- [x] Code is formatted correctly (`yarn prettier:fix`)
- [x] Tests pass (`yarn test`)
- [x] PR description aligns with code changes
- [x] Self-review completed (optional but recommended)
- [ ] Documentation updated, if required

---

### Notes:
This implementation does not yet include the `performQuery` method; that will be added in a future PR.
```

#### Example 2: Query and Section Generation Fixes


```
# Pull Request Template

## Issue Reference
Addresses #16

---

## What?
Implemented the `performQuery` method, integrated the Query data model with the Database class, fixed the section generation logic, and enhanced the ordering query tests.

---

## Why?
To complete the integration of query functionality and address issue #16, ensuring the correct generation and ordering of sections.

---

## How?
Refactored the `performQuery` method to utilize the Query data model, retrieve datasets from the Database, and apply the query logic to sections. Adjusted the section generation logic, including casting fields like `Year` and `Uuid`, and validated specific fields for proper query results.

---

## Type of Change (choose one)

- [x] 🐛 Bug fix (addresses a defect)
- [x] ✨ Feature (adds new functionality)
- [x] 🧹 Chore (refactor, cleanup, documentation, etc.)
- [x] ✅ Test (adds or updates tests)
- [ ] ⚠️ Breaking change (incompatible with an existing interface)

---

## Testing
Updated integration tests to verify the ordering of query results. Added validation for `Year` and `Uuid` fields in generated sections and ran all tests to ensure functionality aligns with the specification. The performance of the tests is approaching the 10-second timeout limit, requiring monitoring.

---

## Points of Emphasis (Optional)
Please focus on the section generation logic and performance impacts due to the additional `_pair.zip_` operation during tests. The changes to the ordering logic for sections using unique columns should also be reviewed.

---

## Checklist
- [x] Code builds successfully (`yarn build`)
- [x] Code is formatted correctly (`yarn prettier:fix`)
- [x] Tests pass (`yarn test`)
- [x] PR description aligns with code changes
- [x] Self-review completed (optional but recommended)
- [x] Documentation updated, if required
```

### Reviewing a pull request (commentor)
Later in the course we will talk about how to review code. If you are curious,
you can read our guide on [How to Review Code](/process/code-review.md).