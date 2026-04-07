# AutoTest Feedback

AutoTest feedback is meant to help you gauge your progress and to give gentle hints if you are stuck.
It is not meant as a replacement for good software engineering practices like specification analysis or test suite strengthening, nor is it meant to replace Piazza or office hours.

AutoTest feedback is meant help you progress in your implementation by:

1. Letting you know if you are on the right track.
2. Providing hints on where you could work next to improve your implementation and test code.
3. Giving you a stopping point so you can prioritize other work.

It is also meant to guide you to develop software according to learning goals of this course, including:

1. Interpreting a specification,
2. Test-driven development, and
3. Using feature/dev branches (when applicable).

## Submitting work

Your project is automatically graded every time you push or merge to your project's main branch on GitHub.

**Your checkpoint grade is the maximum grade you received from all submissions made before the deadline.**

From Checkpoint 1 onwards, the main branch is protected so you must create and merge a [pull request](./gettingstarted/pr.md) (PR) against main in order for your work to be assessed by the full acceptance test suite (i.e., the bot's private tests).
Each pull request must (and can only) be approved by your partner.
The [git cookbook](./gettingstarted/git.md) provides guidance on creating and managing branches.
Importantly: having more than 3 branches is considered an anti-pattern, and stale branches should be deleted.
When merging a branch into main, **only use the default merge option.**
If you merge using squash or rebase, the bot will not see a new commit on main and will only provide feature/dev branch feedback.

Note: the only timestamp AutoTest trusts is the timestamp associated with a push or merge event (e.g., when a commit is pushed/branch is merged to the git server).
This is the timestamp that will be used for determining whether a commit was made before a deadline (this is because commit timestamps can be modified on the client side, but push timestamps are recorded on the AutoTest server itself).
Make sure you push your work to GitHub before any deadline and know that any pushes after the deadline will not be considered (even if some commits within that push appear to come from before the deadline).

## Requesting feedback

You can request feedback by **creating a commit comment which mentions the bot and checkpoint:**  `@310-bot #<checkpoint>`.
For example, the screenshot below shows a student requesting feedback on checkpoint c0.
You can request feedback 3 times per day.
The limit is reset at midnight.

Notes:

- AutoBot only responds to comments made on a commit in GitHub; comments in commit messages or on PRs will not work.
- There is no way to cancel a request once it has been made.
- Calling the bot on a commit that already has the requested checkpoint feedback will not consume a request.
- **A project that fails build, lint, or prettier on AutoTest WILL consume a request:** be sure to always run yarn build before committing!
- If AutoTest times out, you will receive a timeout error. A timeout will not consume a request.
- It may take **more than 12 hours to respond** with feedback when AutoTest is under heavy load (typically close to the deadline).

![commit-comment](./static/img/commit-comment.png "In GitHub, navigate to view a commit and then add a comment at the bottom of the page with the checkpoint. In this example, the checkpoint is c0.")

## Receiving feedback

The bot will provide feedback as a follow-up commit comment.
The feedback will depend on the checkpoint and whether the feedback was requested for a commit on the main branch.

<!-- ### C0 feedback

**Free Mutant Cluster Status:** the number of free mutants you have caught.

**Smoke Test Clusters:** areas of the specification where you still have uncaught mutants. Use this information to strengthen your test suite.

**Additional Feedback:** if all of your tests run successfully on AutoTest, then your current bucket grade is provided.

![c0-bot-feedback](../static/img/c0-bot-feedback.png)

### C1+ feedback

The feedback you receieve from the bot on C1&ndash;3 is different for the main branch. -->

#### Commits on the main branch

**Smoke Test Clusters:** areas of the specification where your implementation is insufficient. The clusters  are computed by running  a subset of the private tests. You should strengthen your tests in the areas indicated.

**Additional Feedback:** if the statement coverage of your tests on your implementation is >85% then AutoTest will provide your current bucket grade and suggested next steps.

<!-- ![c1-main-bot-feedback](../static/img/c1-main-bot-feedback.png) -->

#### Commits on other branches

AutoTest runs your `App.spec.ts` file against our implementation primarily to help you assess accuracy of your test suite.
It can also help you identify any issues that would prevent the bot from providing complete feedback on main including:
1. **Missing Files.** Missing files will cause your test suite to fail when we run it.
2. **Performance Hints.** If your test suite takes too long, we will notify you of slow calls, large queries, and unhandled promises.

**Note:** Any problem identified on your dev branch will also inhibit AutoTest from successfully evaluating your solution when you merge it to main.

<!-- ![c1-branch-bot-feedback](../static/img/c1-branch-bot-feedback.png)
![c1-branch-bot-fail](../static/img/c1-branch-bot-fail.png) -->

## Interpreting feedback

Here are a few types of feedback that you will observe and an explanation of what each one means.

### Skipped tests

Skipped tests are usually caused by an error being thrown while running your tests against our implementation (i.e. a bug in your code).
It could be an ill-formatted JSON for the query tests, zip files required by tests that aren't committed to git, incorrect file paths in tests, etc.

### _Your_ tests failed against a reference implementation

There is a bug in your test.
Tests can have bugs, just like implementation code.
A test has a Setup, Execution and Validation.
Now your job is to figure out which one of these is causing the issue.

- The Setup contains any code required to get your application into the desired testable state.
- The Execution contains your method under tests.
- The Validation contains any asserts.

<!-- 
For example:
```ts
it("should list one dataset", async function() {
// Setup
  await insightFacade.addDataset("ubc", content, InsightDatasetKind.Sections);

  // Execution
  const datasets = await insightFacade.listDatasets();

  // Validation
  expect(datasets).to.deep.equal([{
    id: "ubc",
    kind: InsightDatasetKind.Sections
    numRows: 64612
  }]);
});
```

**Setup**

- Check each parameter, is it correct? Am I passing in a valid value for each parameter?
- Am I doing all the necessary setup for this test? If I'm testing performQuery, have I added the dataset to query?
- Am I handling promises correctly?

**Execution**

- Check each parameter, is it correct? Am I passing in a valid value for each parameter?
- Am I handling promises correctly?

**Validation**
Validation is the only thing you can test locally.
First, update your `InsightFacade` implementation to return the expected result whether it be a promise resolving with a value or a promise rejecting with an error.

For example, below I've updated `listDataset` to return the expected result for the above test:
```ts
listDatasets(): Promise<InsightDataset[]> {
   return Promise.resolve([{id: "ubc", kind: InsightDatasetKind.Sections, numRows: 64612}]);
}
```

After updating your implementation, your test should pass locally. 
-->

### Timeout

AutoTest will timeout if your tests are taking too long to run.
A common issue is repeating expensive work that only needs to be done once.
For example, adding a dataset is expensive!
For query tests, we recommend adding your datasets once in a before rather than repeatedly in beforeEach.

In addition, avoid adding the given dataset (pair.zip) when you don't have to.
You can create a smaller dataset with only a couple valid sections.
This will suffice for the vast majority of your tests.

### Unhandled promises

You have an unhandled promise in your tests!
You will need to go through each test and ensure you are handling promises correctly.
If you are unsure what it means to "handle" a promise, read the [async cookbook](../gettingstarted/async.md).

### Missing files

Missing files are a common source of difficulty, most often caused by files missing from version control, referencing files in a case-insensitive manner, or accessing directories that exist in dev but not in prod (or on a partner's machine).
Emitting any form of `ENOENT` error message to the console could trigger these warnings, so be sure to log your file accesses carefully and avoid re-throwing Node's file-related errors or just printing them straight to the console.

### Flaky tests

This message occurs when a test passes on one run, but fails on another.
Most likely, the flakiness is caused by the above issue&mdash;Unhandled Promises.
As a first step, we recommend you to review your test suite for any unhandled promises.

### [Dynamic test name omitted]

You will see this error if you have a dynamic test name in your test suite.
The names of the failing tests will only be shown _if the exact string of the test name is present in your source files._

This means a test written like
```ts
it("Should" + " add a valid dataset", function () {...});
```
will not have its name reported back upon failure, as the test name is created dynamically. This restriction is in place to prevent grading data exfiltration.

## How AutoTest works

Whether AutoTest is grading your implementation or giving you feedback on the quality of your test suite, it will follow the same steps at the beginning of each build.
The following is a list of steps that AutoTest takes whenever it is called:

Step 1: Statically analyze files to catch potential build errors
1. Check all required files are in your solution (e.g. package.json, yarn.lock, InsightFacade files). 
2. Check for banned terms (e.g. eval() and synchronous fs-extra methods).
3. Check that no libraries (dependencies) have been added to your package.json. 

Step 2: Replace files for grading

We replace the following files in your implementation with those from AutoTest:
1. All dependencies: `package.json`, `yarn.lock` and `node_modules` directory.
  _In the previous step, we check to ensure you haven't added any dependencies to your implementation. If you had, then when we replace your package.json and node_modules directory, those dependencies are no longer available to your implementation. In addition, any version changes to existing dependencies are now removed._
2. Typescript: `tsconfig.json`
  _Any changes you've made to your tsconfig.json are ignored by the grader. This is why we recommend not changing your tsconfig.json file._
3. Prettier: `.pretterrc.js`

Step 3: Build project
1. Run `yarn prettier`
2. (Optional) Run `yarn lint`
  _See the page on Formatting & Lint for more details on how to modify your eslint settings._
3. Run `yarn build`


Step 4: Collect coverage information
1. Collect coverage information: run `yarn cover`
2. Run your tests against your implementation: run `yarn test`
  _If your tests are very slow, executing your tests against your implementation can cause the bot to timeout. To view performance hits on your test suite, run the checkpoint deliverable on a development branch (e.g. @310-bot #c0 on branch performQuery)._

### Grading your implmentation

After executing the above steps, AutoTest is ready to grade your project.
To do this, it will run AutoTest's test suite against your implementation.
It performs the following steps:

Step 5: Grading
1. Replace test directory in your project with the test directory from AutoTest.
  _In the next step, we will build the project. If your src code depends on your test code in any way, then the build will fail._
2. Build the project: run `yarn build`
3. Execute our test suite: run `yarn test`
4. Calculate your grade from the number of passing tests, and create feedback to return to the student.

### Assessing the quality of your test suite

After executing the above steps, AutoTest is ready to asses the quality of your test suite.
To do this, it will run your test suite against AutoTest's implementation.
It performs the following steps:

Step 6: Test suite execution
1. Replace the `src` directory in your project with the `src` directory from AutoTest
  _In the next step, we will build the project. If your test code depends on your src code in any way, then the build will fail._
2. Remove any unit tests from your `test` directory (e.g. remove all test files except `App.spec.ts`)
  _Since we are running your tests against AutoTest's implementation, there can be no references to your internal implementation. Your unit tests will reference your internal implementation files (like helper classes for managing datasets), which our implementation does not have. We remove your unit tests to avoid build errors in the following step._
3. Build the project: run `yarn build`
4. Execute your test suite: run `yarn test`
5. Review the test run for any potential performance issues, and create feedback to return to the student.

### Classy GitHub

If you are still curious about Classy and AutoTest, feel free to checkout the open source [repo for Classy](https://github.com/ubccpsc310/classy) that 310 depends on!

## Adding unit tests

To avoid any build issues with AutoTest, we recommend adding your unit tests to a separate directory within your `test` directory.
For example, you should add all of your unit tests to `/test/unit/`.