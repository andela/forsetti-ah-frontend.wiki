# GIT Conventions

The following conventions will help uniformity in our GIT workflow

## Branch naming 

Branches created should be named using the following format:

>{issue type}-{pivotal tracker id}-{issue summary}

*issue type* -  Indicates the context of the branch and should be one of:

* story
* bug
* task

*Pivotal Tracker Id* - The ID of the PT story associated with the branch

*issue summary* - Short 2-3 words summary about what the branch contains


**Example**

> story-111504508-resources-rest-endpoints

***

## Commit message
A commit message consists of a **header**, a **body* and a **footer**, separated by a blank line.

Note: Any line of the commit message cannot be longer than 100 characters! This allows the message to be easier to read on github as well as in various git tools.
~~~~
 <Story ID>-<type>(<scope>): <subject>
 <BLANK LINE>
 <body>
 <BLANK LINE>
 <footer>
~~~~

**Message Header**

 *Story ID* - The ID of the PT story associated with the commit

 *type* - This describes the kind of change that this commit is providing

 * story (story)
 * fix (bug fix)
 * docs (documentation)
 * style (formatting, missing semi colons, …)
 * refactor 
 * test (when adding missing tests)
 * task (maintain)

*story* - Scope can be anything specifying place of the commit change. For example events, kafka, userModel, authorization, authentication, loginPage, etc...

*subject* - This is a very short description of the change.

* use imperative, present tense: “change” not “changed” nor “changes”
* don't capitalize first letter
* no dot (.) at the end

**Message Body**

* just as in **subject** use imperative, present tense: “change” not “changed” nor “changes”
* includes motivation for the change and contrasts with previous behavior

**Message Footer**

Finished, fixed or delivered issue types should be listed on a separate line in the footer prefixed with "Finishes", "Fixes" , or "Delivers" keyword like this:

~~~~
[(Finishes|Fixes|Delivers) Story ID]
~~~~
A reminder would be to think of completion this way:

* We **Finish** tasks, so for a `task` issue type, the footer should read:

  ~~~~
  Finishes Story_ID
  ~~~~

* We **Fix** bugs, so the footer for a `bug` issue type would be:
  ~~~~
  Fixes Story_ID
  ~~~~

* We **Deliver** stories, so the footer for a `story` issue type would be:
  
  ~~~~
  Delivers Story_ID
  ~~~~

**Message Example**
  ~~~~
  #193332332-story(kafka): implement exactly once delivery

  - ensure every event published to kafka is delivered exactly once
  - implement error handling for failed delivery

  [Delivers #193332332]
  ~~~~

### Pull Request
***

**PR Title**

The PR title should be named using the following format:

```
[Story_ID] [Story description]
```

#### PR Description Template
***
The description of the PR should contain the following headings and corresponding content in Markdown format.

```md
#### Description
#### Type of change
#### How Has This Been Tested?
#### Checklist:
#### Story (PT)
```

#### PR Example
***
![](https://github.com/andela/engineering-playbook/blob/master/assets/pr-sample.png?raw=true)

#### PR Etiquette
***
It is our belief that PR reviews should not negatively impact a team's ability to deliver features.
PRs that take too much time to get reviewed can hinder on a team's progress. As such, we practice the following behaviours when raising PRs:

- When I raise a PR, I specifically assign a developer or [engineering team](https://github.com/orgs/andela/teams/technology/teams) as reviewer
- When I raise a PR, I notify the reviewer(s) on Slack in a public channel
- The reviewer(s) can re-assign the PR to someone else (e.g. TTL re-assigning to a Senior Engineer)
- The reviewer(s) has a **3 hours SLA** to review the PR
- If SLA is not met, I can merge the unreviewed PR if and only if:
    - All the PR checks are passing (CircleCI, CodeClimate, Test Coverage)
    - I communicate in #technology Slack channel that I am merging an unreviewed PR
    - I immediately take ownership of fixing any issues that arise from merging the PR




### Story Board Issues
***

**Story**

A Story issue should contain the following information

**Title:** one line describing the story

**Description:** a detailed description of the story. The description should include acceptance criteria

Example
```
Title:
As a Director of Success (DoS), I should be able to initiate a "Share with Fellows" action for engagements with "Completed" needs assessments to Fellows who are not externally placed.

Description:
* As a DoS, I should be able to select and share engagements with "Completed" Needs Assessment status
* After sharing an engagement, it shows up in the open engagement view
```

**Note:** Every story title should include the word ‘should’ as opposed to ‘can’. e.g. It’s unclear whether the story “User can delete comment” is a feature or a bug. “User should be able to delete comment” or “User should not be able to delete comment” are much clearer: the former is a feature, the latter a bug.

#### Bug
***
A Bug issue should contain the following information:

**Title:** A short description of the bug.

**Description:** What is currently happening? What should be happening?

**Steps To Reproduce:** Outline the steps to reproduce/show the bug.

**Resources:** Include screenshots and other assets to help explain/show the bug.

Example
```
Title:
Unwanted spaces should not appear between widgets.

Description:
The number of widgets showing per row is inconsistent.
When users view their dashboard, each row should contain 2 widgets per row.

Steps To Reproduce:
- Login to Skilltree dashboard.
- Some rows display unwanted spaces in between the widgets.

Resources:
Attach a screenshot of the error caused by the bug if applicable.
```

#### Task
***
A Task issue should include the following information:

**Title:** A short description of what needs to be done.

**Description:** Why is it needed? Does it help the team go faster or is it a dependency that could cause problems in the codebase if it’s not done?

**Acceptance Criteria:** These should include conditions that must be met for the chore to be accepted.

Example
```
Title:
Setup CI for user management service

Description:
Stable CI setup will make it easy to integrate our code while ensuring that all defined tests are passing per integration.

Acceptance Criteria:
Working CI integration with circle CI.

```

***

These GIT conventions Wiki is mainly abstracted from [GIT conversions](https://github.com/andela/engineering-playbook/tree/master/5.%20Developing/Conventions#branch-naming)