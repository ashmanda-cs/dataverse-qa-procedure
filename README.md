# QA Procedure Draft for IQSS Dataverse

Linking the old QA Guide (v6.11) for reference: <https://guides.dataverse.org/en/6.11/qa/index.html>

## Contents

- [What’s the goal?](#whats-the-goal)
- [Some thoughts on QAing Software](#some-thoughts-on-qaing-software)
- [Fine-Grained Basic QA Procedure Draft for IQSS Dataverse](#fine-grained-basic-qa-procedure-draft-for-iqss-dataverse)
  - [Ground Rules](#ground-rules)
  - [Step 1: Preflight Checklist](#step-1-preflight-checklist)
  - [Step 2: Understand the PR and list its claims](#step-2-understand-the-pr-and-list-its-claims)
  - [Step 3: Check PR completeness](#step-3-check-pr-completeness)
  - [Step 4: Environment](#step-4-environment)
  - [Step 5: For bug fixes, reproduce the bug first (30 minutes)](#step-5-for-bug-fixes-reproduce-the-bug-first-30-minutes)
  - [Step 6: Plan the tests](#step-6-plan-the-tests)
  - [Step 7: Run the tests and save proof](#step-7-run-the-tests-and-save-proof)
  - [Step 8: Upgrade Tests](#step-8-upgrade-tests)
  - [Step 9: Make your decision](#step-9-make-your-decision)
  - [Step 10: Build your sign-off sheet or your comment to the author](#step-10-build-your-sign-off-sheet-or-your-comment-to-the-author)
  - [Step 11: Retest after fixes](#step-11-retest-after-fixes)
  - [Step 12: Merge and check the deploy](#step-12-merge-and-check-the-deploy)
  - [SPA PRs and Paired PRs](#spa-prs-and-paired-prs)
  - [Cheatsheet](#cheatsheet)
- [Advanced Quality Assurance](#advanced-quality-assurance)
- [Data Analytics](#data-analytics)

---

## What’s the goal?

We want to catch bugs and issues as much as possible before they ever get merged into develop. Why? Retroactively fixing bugs consumes development cycles that we can’t afford during tight deadlines. We aren't going to just throw away our GHA setup, Test API, or Performance Scripts. We would shift the manual 'Examining a PR for Test Cases' checklist out of human hands and into automated CI gates, and upgrade our existing Performance Script to run against synthetic 2x/3x scale. We drip feed changes on a timeline.

Most importantly, **DON’T BE A BOTTLENECK.** The entire goal is to let devs ship as fast as confidently as possible.

---

## Some thoughts on QAing Software

1. **Design:**
   1. Reduce ambiguous requirements by establishing clear acceptance criteria and a strict definition of done
   2. Ask upfront how do we test this, and ask upfront what existing features could this silently or loudly break
2. **Automated Gatekeeping:**
   1. Humans should never manually verify things CI can check deterministically. Human QA time should be reserved only for exploratory testing, UX/curation workflows, and high-risk edge cases.
   2. Linters, unit tests, build checks, security scans, integration tests must all pass long before a human even picks up a PR
3. **Basic QA:**
   1. Existing features don’t stop working during releases (Regression)
   2. New features don’t ship incomplete (Tests added by devs)
   3. Frontend maintains parity with the backend, getting auto-flagged if something in the backend shifts that requires a frontend change (API contracts/DTOs)
4. **Advanced Performance Testing:**
   1. Some failures only specifically show up at scale like slow/inefficient DB queries.
   2. More importantly, testing with just production data is **NOT SUFFICIENT**. This is a data archival repository, scale only goes up with time, it never decreases, we need to test 2x/3x the size of prod using synthetic data to ensure we won’t be blindsided with scale.
   3. We need fine-grained monitoring into the instance/database (Think ELK stack or PLG stack) so we can analyze and understand where the issues are.
   4. Basic QA will catch the obvious stuff, but this is where we catch the big issues
   5. Ideally runs nightly or on release candidates or on risky PRs in a way that devs are not bottlenecked.
5. **Data Analytics:**
   1. Read Production Support Tickets, past GitHub issues tagged with “bug”, Zulip conversations to figure out what’s the most common points of failure. The top three or four most common failure points should provide us with 90% of the benefit.

---

## Fine-Grained Basic QA Procedure Draft for IQSS Dataverse

Welcome to IQSS Dataverse Basic Quality Assurance for Pull Requests. This guide is written to guide someone new to the role through the entire process of performing Quality Assurance on any given Pull Request. This is not a static guide, it will keep evolving as we find more and more stuff.

If you sign off, you hold the responsibility.

Advanced Quality Assurance (Deep Security, Performance/Load Testing, etc.) are not covered here.

> [!NOTE]
> No matter how hard you work, how much time you spend on a PR, every PR you ship will be buggy to some extent, that’s a reality of developing software. Your job is to primarily manage risk, improve the system over time. When a bug inevitably gets shipped, ask why it happened, and make sure you make/design new automation that catches it before you ever pick up the PR. If you follow this document religiously, that’s about as rigorous you can get with a PR. You are also not a maverick. QA is a team sport, you’re not expected to be the single lone wolf who ensures the software is perfect, that kind of mindset is highly counterproductive. There are good people here to help you, make good use of their expertise.

---

### Ground Rules

1. **Never redo what CI already proved.** By the time a PR reaches you, GitHub Actions has run at least half a dozen checks. Clicking through “create a dataset, publish, download” proves nothing new. You can get a video of that test being run from CI. Spend time on things CI is unable to judge.
2. **Every result requires a proof you can hand to someone.** It could be a screenshot, a video, or the exact request and response, saved to a file. “I checked it” without evidence counts as never being checked.
3. **A bug report must include steps to reproduce.** If the author is unable to see the bug from their side from your comment/proof then, your report is not good.
4. **Test the real thing.** If the PR affects the SPA, bring up the SPA. If the PR affects the backend, bring up the backend. If the PR affects only containers then bring up the containers. If the PR affects only a traditional installation, then use `dataverse-ansible` to bring up a traditional installation. Reading the code, replaying the logic, and assuming things are not a test. There are experienced developers who do exactly that.
5. **Decide, never stall.** “I don’t know” is not an answer. Every PR that goes through you must end with exactly one of these outcomes:
   1. **APPROVED**. Fill in the QA sign-off sheet, then merge, then delete the branch
   2. **APPROVED W/ NOTES.** Approved, but open follow-up issues for each note. Link them on the sign off sheet and merge the pull request. Ex: A doc wording fix, an extra test, an edge case that already existed, etc.
   3. **REQUEST CHANGES.** A bug was reproduced or a claim that doesn’t hold, a regression, a missing release note or required doc. Retest the diff, PR remains in QA.
   4. **BLOCKED.** There is no way to test this PR in a meaningful way. Reach out to the person who can unblock it, collaborate as needed, and if it’s taking too much effort while being unable to move forward, then boot the PR out of the milestone.
6. **No sign-off sheet, not QA’ed.** If every accepted PR does not come with a sign-off sheet attached, then it will be assumed that the PR was never QA’ed. At the same time, don’t be stupid. Your time is very valuable, don’t spend an hour signing off and approving a Dependabot PR. Merge it, if something goes wrong with the version bump, revert it, as simple as that.

---

### Step 1: Preflight Checklist

![QA flow: ready for QA, gates passed, plan, test with proof, merge](images/qa-flow.png)

**Automated checks that are strongly expected to pass (regularly updated):**

1. Unit Tests
2. Build Containers
3. Integration Tests
4. JSF Tests (Chromium)
5. API Tests
6. Read the Docs Build
7. CodeQL Advanced
8. Check for Secrets Availability
9. SDK & SPA compatibility checks (planned)

If any of these consistently keep turning red for a PR without a clear reason (eg: breaking API change will make compatibility checks fail), the chance of it being approved is next to none.

A PR can enter QA only when everything CI can check has passed. If any item below fails, don’t bother to test the PR, send it back to the author with:

> Moving this back out of QA: `<which item failed, one line>`. Ping me when it's fixed and I'll pick it up first.

- [ ] The PR is in the **Ready for QA** column of the [project board](https://github.com/orgs/IQSS/projects/34) and is not a draft.
- [ ] A developer has approved this PR in code review. Read any changes requested and ensure each one was answered.
- [ ] Mentioned automated checks on the latest commit are green or are noted otherwise.
- [ ] Compare the API test results count with develop. If there’s a sudden drop means tests were skipped, not run.
- [ ] The branch isn’t too far behind develop. If the PR adds a Flyway migration, its version number should be the next free one on develop. A stale number would break deployment for everyone.
- [ ] The PR body has a “How to test” section, or the issue makes the expected behavior clear. If there’s neither, ask the author in one comment before you begin.
- [ ] Finally, assign the PR to yourself, so nobody else picks it up

---

### Step 2: Understand the PR and list its claims

This step is considered done when two things are written down.

1. A sentence saying what problem the PR solves for whom
2. A numbered list of claims and how to prove them. A claim is any checkable/verifiable promise the PR makes. Claims are where most bugs hide, because the author tested only the obvious cases.

Read these, in this order:

1. **The PR body**. What it does and why, which issue it closes, notes for the reviewer, how to test, and whether there’s a release note.
2. **The issue it closes.** Read the comments too. If the PR closes only a part, it must explicitly say so.
3. **Every review comment.** Reviewers often find a problem that the author fixes in a way that could change the original design. Check that the PR body and title match the final code.
4. **The release note** and any changed docs.
5. **The diff.** Find the parts that change behavior a user, an admin, an API client, or a downstream consumer could notice.

Then, write the claims list into the sign-off sheet. Also write down everyone who consumes what the PR changes. API changes, Shared Java code, Exports, search indexing, harvesting, emails, external tools, etc. At this stage, you should have decided how deep you want to test.

- **Light:** Docs only, logging, build or CI config, typos, test-only changes
- **Standard:** One feature’s behavior, new API parameter/response field, UI changes
- **Deep:** Permissions/Who can see what, Flyway migration or anything that touches stored data, Solr schema/indexing, exports/harvesting, API responses that SPA or downstream consumers read, anything that sends emails to anyone.

When you decide to test deep, but you can’t test part of it, write that down in the sign-off sheet. It’s a risk you’re accepting, and it must be clearly visible.

---

### Step 3: Check PR completeness

Go down this pre-prepared table

| If the PR… | It needs |
| :---- | :---- |
| Fixes a bug users or admins could notice | A release note snippet, and a test that fails without the fix |
| Adds or changes an API endpoint, parameter or response field | Release note, `native-api.rst` docs, an API integration test covering success and permission failures |
| Changes an API in a way that could break a client (a field removed or moved, a new status code, a new required permission) | All of the above, plus an entry in `api/changelog.rst` |
| Changes who can do what | An API test per role it affects, including at least one “must be denied” case |
| Adds a setting, JVM option or feature flag | Release note with the default value noted, `installation/config.rst`, tests with it off and on |
| Adds a Flyway migration | Release note with upgrade notes and the next free version number |
| Changes the Solr schema | Release notes with reindex instructions |
| Adds text users see | A key in `Bundle.properties`, not text typed into the code ideally |
| Changes something the SPA calls | A matching `dataverse-frontend` PR, or a note saying why none is needed |

Remember to read the test assertions, not just test names. You should ask would this test fail if the fix were reverted? Does it only ever check zeros or empty lists? Make sure that the release note says what an admin must do. 100+ installations upgrade from these notes. If the note doesn’t tell them about a new setting, a reindex, or a changed API response, they’re going to find out straight in production. Make sure the Docs build looks fine, renders, and makes sense.

---

### Step 4: Environment

Testing will most likely be done on your own computer. There’s also Dataverse Internal if you’d like to use it, but most things you will catch on your PC. Ideally, if you have time you would deploy to Dataverse Internal and make sure everything behaves the same way you expected it to behave

#### Backend PR’s

1. `gh dataverse-pr up <n>`. It finds the PR’s CI images, downloads them, and starts the containers to ensure you maintain parity with CI-built images for reproducibility
2. `gh dataverse-pr up <n> --json`. It shows a commit which is usually CI’s merge commit, not the PR’s last commit. Confirm with `git log -1 --format=%P <commit>`: that one of the two parents is the PR head. This commit should go on your sign-off sheet
3. Get a superuser API token from the DB and keep it in a shell variable
4. Open a second terminal and watch the server log the whole time you test. An exception in the log is a real finding even when the page/response looks completely fine.
5. Change settings from inside the containers, which works even when the admin API is blocked from outside. Write down every setting you change. Put them back when you finish.

#### Frontend PR’s

1. ```sh
   git clone --depth 1 https://github.com/IQSS/dataverse-frontend.git && cd dataverse-frontend
   ```

2. Install the recommended node version, set the backend url in the SPA, `npm run build`
3. Expose on port `5173`, then opening `localhost:5173/modern` should let you see modern.
4. `npm run build`, `npx vite --port 5173`, and the design system package also has to be built first.

A developer server, for bug fixes can be brought up using `gh dataverse-pr up develop`. Two stacks WILL NOT run at the same time if they both need port `8080`.

When you’re done, `gh dataverse-pr down <n>`

---

### Step 5: For bug fixes, reproduce the bug first (30 minutes)

If the PR fixes a bug, you need to see the bug happen on develop before you test any fix.

1. Bring up develop, or use [demo.dataverse.org](https://demo.dataverse.org)
2. Follow the issue’s steps. Save the evidence of the bug: a screenshot or the request/response
3. Write down the exact steps that made the bug happen. This will automatically become your very first test on the PR
4. Also record what develop does for the neighboring cases you’re going to test on the PR

If you can’t reproduce the bug on develop, stop and ask the author.

---

### Step 6: Plan the tests

Write the test list before running anything. Each test is one row: an ID, the setup, the action, the expected result, and where that expectation comes from. Has to be written either in Playwright or Cypress or as a unit/integration/api test. You obviously can’t run every single combination, so choose by these rules, in this order.

1. **The person the feature is for, by every route they use.** First prove the right person can do the thing. A change that blocks the wrong person is easy to look for; one that also blocks the right person is easy to miss, and users report it first
2. **Each claim from Step 2.** The claim’s own case, plus its neighbours: the same user on a different state, and a different user on the same state
3. **Each branch in the changed code.** Every `if` the diff adds or changes splits behavior. Put one test on each side. A setting checked in the code is a branch: test it off (the default) and on. A default install must behave exactly as before. If not, note it down on the sign-off document.
4. **Two or three unusual things at once.** Don’t go on a wild goose chase for every possible edge case. Query Harvard Dataverse and try to stick to realistic edge cases.
5. **Users at the edge.** The role that almost has the permission (contributor vs curator); the right role on the wrong object (admin of collection A acting on collection B); a user whose role was removed.
6. **Use real, distinct test data.** Self-explanatory.

| Who | How they arrive | What state |
| :---- | :---- | :---- |
| Guest (not logged in) | API with a token | Collection published or not |
| Logged-in user with no role | API without a token | Dataset: draft only, published, published plus new draft, deaccessioned, deaccessioned plus new draft, in review, locked |
| Member, contributor, curator, admin | JSF page in a browser | File: restricted, embargoes, under retention, draft only |
| User with `ActAsSuperuser` on this object, or on a different one | SPA in a browser | Harvested dataset; Locally FAIR collection |
| Superuser | Signed URL, external tool | Each setting the code reads: off and on |

---

### Step 7: Run the tests and save proof

Make one folder per PR, for example `qa-<n>/evidence/`, with `screenshots/`, `videos/` and one markdown file per group of tests. Every test row in your plan ends with a result and a proof file. For each UI test, save the exact command and the full response. For each test, save a screenshot at the moment that matters and a video of the steps. Draw attention to the part that matters: a red outline, or a crop. When two interfaces should agree (JSF and SPA), screenshot both for the same dataset under the same settings, and name the files as a pair (`T7-SPA.png`, `T7-JSF.png`). That pair is the clearest evidence that Playwright records for you. After each test, look at the server log terminal and note anything new under the test.

When a test fails, before you call it a bug:

1. Decide whether it’s a product bug, a mistake in your test (wrong setup, wrong expectation), an environment problem, or flakiness.
2. Rerun it once. If it passes the second time, run it a third time and note it as flaky.
3. Reproduce a real failure twice, from a clean start of that test, and save proof of both runs.
4. Find the oracle: what says this is wrong? The PR’s own claim, the issue, the docs, how the same thing behaves elsewhere (JSF vs SPA, API vs page), or how it behaved on develop. “It seems wrong” isn’t an oracle.
5. If you can, find the likely cause in the diff (file and line). It saves the author an hour. This is a good-to-have, but you’re not expected to hunt down the root cause all by yourself. Your role is to flag.
6. Comparing “exists but you can’t see it’ with “doesn't exist” reveals a lot of hidden cases.

Sad paths fail safely only if they reveal nothing. For every “should be denied” test, also check the response body and the log for titles, names, emails, file names or internal IDs that shouldn’t be there, and that no side effect happened (an email sent, a count increased, a notification created.)

---

### Step 8: Upgrade Tests

Do this step when the PR adds a Flyway migration, changes the Solr schema, or changes data already in the database. Reverting the code doesn’t undo any of these, and more than 100 installations will run the upgrade from the release note alone.

1. Start from the previous release, not develop, with real objects in it that the PR’s migration touches. Dataverse Ansible will come in clutch here.
2. Back up the database before upgrading, so you can repeat the upgrade if you find a bug.
3. Follow the PR’s release note to the letter, as an oblivious admin would. If a step is missing or unclear, that’s a finding.
4. Deploy the PR and watch the log for Flyway errors during startup
5. Check the old objects still open, display correctly and can be edited and published.
6. If the release note says to reindex, then reindex and then verify search finds the old objects.

This part cannot be done locally. `gh dataverse-pr` always uses a new database, so you will need to figure out a way to get on a longer-lived test server with a copy of previous release data. If there is no way to do this, mark it on the sign-off sheet, and say why. For a PR with a migration, this is a perfectly valid reason to not approve the PR.

---

### Step 9: Make your decision

Approve? Approve with notes? Request Changes? Blocked? Always make sure the author knows clearly what will let you approve the PR easily. A bug that existed before the PR is not the author’s to fix in this PR. If you discover something new, it goes straight into a follow-up issue.

---

### Step 10: Build your sign-off sheet or your comment to the author

Self explanatory, you may look at any of the recently closed/approved PRs for the sign-off sheet.

---

### Step 11: Retest after fixes

* Start a fresh stack and confirm the commit changed.
* When the author pushes fixes, pick the PR up before any new ones as it’s the one closest to done.
* Update the sheet and try to keep the old failure linked

---

### Step 12: Merge and check the deploy

QA merges the PR when it’s approved.

1. Confirm the checks are green on the latest commit, one last time.
2. Click **Merge pull request** and choose **Create a merge commit**. Not squash, not rebase: a merge commit keeps the history and makes a revert one step.
3. Delete the branch if it’s in `IQSS/dataverse`.
4. Check and make sure the issue closed. If the PR didn’t use `Closes` properly, close it by hand
5. Attach the sign-off sheet to the PR as a comment or a file
6. Take your stack down and clean up.

If develop’s build goes red after your merge, say so in the team channel straight away. Develop should always be ready to release

---

### SPA PRs and Paired PRs

The same procedure applies to `IQSS/dataverse-frontend` with a few minor differences:

* Preflight: the frontend’s GitHub workflow runs unit tests, end-to-end tests and the linter on every push. All three should pass before QA
* The backend it needs: test against the backend version the PR targets, usually `unstable`/`develop`. If it depends on a different one, then boot that one up instead
* Paired PRs: Sometimes features need a PR in each repo. Test them together on the versions they’re targeting for each other.
* A backend PR with SPA label or one whose API change the SPA reads with no frontend PR: Ask whether a frontend change is needed. If the backend change alters a response that the SPA is reading today, the SPA must keep working until its own PR lands ideally.

This does not mean QA is over. All the above steps are just preliminary basic QA to ensure that we’re not shipping garbage.

---

### Cheatsheet

**Read the PR, with comments**

```sh
gh pr view <n> -R IQSS/dataverse --comments
```

**Inline review comments**

```sh
gh api repos/IQSS/dataverse/pulls/<n>/comments
```

**Diff**

```sh
gh pr diff <n> -R IQSS/dataverse
```

**CI Checks**

```sh
gh pr checks <n> -R IQSS/dataverse
```

**Start the PR’s stack**

```sh
gh dataverse-pr up <n>
```

**Start develop**

```sh
gh dataverse-pr up develop
```

**List stacks**

```sh
gh dataverse-pr status
```

**Remove a stack**

```sh
gh dataverse-pr down <n>
```

**Server version**

```sh
curl -s http://localhost:8080/api/info/version
```

**Watch errors**

```sh
docker logs -f dvpr-<n>-dev_dataverse-1 2>&1 | grep -E "SEVERE|Exception"
```

**Change a setting**

```sh
docker exec dvpr-<n>-dev_dataverse-1 curl -s -X PUT -d <value> http://localhost:8080/api/admin/settings/:<Name>
```

Remove a setting (the same with `-X DELETE` and no `-d`):

```sh
docker exec dvpr-<n>-dev_dataverse-1 curl -s -X DELETE http://localhost:8080/api/admin/settings/:<Name>
```

**Query the database**

```sh
docker exec dvpr-<n>-dev_postgres-1 psql -U dataverse dataverse -c "<sql>"
```

**Find an API’s consumers**

```sh
gh search code "<path>" -R IQSS/dataverse-frontend
```

**Find a method’s callers**

```sh
rg -n "methodName\(" src/main
```

---

## Advanced Quality Assurance

So you’ve shipped PRs carefully, gone through all of the steps, and prevented the basic issues from flaring up on prod. But, there’s a problem with Basic QA. It reflects neither the scale nor the architecture of prod. We can’t test everything. There are connectors, big data, and many other things that show up only in prod at prod scale.

---

## Data Analytics
