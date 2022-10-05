## Dev Rules

To make sure the project is kept clean and consistent, please conform to the following rules during programming, committing, making branches, and making and merging pull requests.

### 1. Branches

#### 📦 `master`

- **ONLY** official distributions go to this branch (that means we DO NOT work on it throughout the dev process).

#### 🛠️ `dev`

- Most pull requests go to this branch. However, this branch shouldn't get commits directly.
- Upon finishing development, this branch should be merged to `master`.

#### Other

- All updates to `dev` should be developed in another branch before merged to `dev`.
- There shouldn't be dangling branches. Any branches created during dev, other than `master` and `dev`, should go into a category.

#### Name a Branch

A branch should be named as

```
<type>/<category>/<issue No.>/<short title>
```

where

- `<type>` must be one of the followings:
  - `feat`: when developing a feature.
  - `bug`: when fixing a bug of a **merged** feature.
  - `other`: when doing something that doesn't fit into a feature or a bug.
- `<category>` must be one of the followings:
  - `core`: when developing a core feature.
  - `ui`: when developing a ui feature.
  - `other`: when doing something that doesn't fit into the above categorising.
- `<issue No.>` must be the tracking number of an existent GitHub issue.
- `<short title>` must be a short descriptive name of the feature/feature that has the bug. Words are connected with hyphens.
- Everything must be in lower case.

#### Example Branch Hierarchy

```
+- 📦 master
|
+- 🛠️ dev
|
+- feat/core/25/code-serialisation
|
+- feat/core/32/code-deserialisation
|
+- feat/ui/38/calendar
|
+- bug/ui/102/participant-boxes-not-aligned
...
```
***NOTE:*** it's unnecessary to create a `bug` branch **unless the broken feature has been merged** into `dev` - fix the bug in the feature branch if possible.

### 2. Commits

#### Commit Message

All commits should conform to the following format:

```
<type> [<author>] #<issue No.> <message>
```

where

- `<type>` must be one of the following:

|       Type | Use when this commit has ...                                 |
| ---------: | :----------------------------------------------------------- |
|     `feat` | implemented new feature (including sub features)             |
|     `test` | implemented/modified test cases                              |
| `refactor` | refactored code that doesn't change behaviour                |
|     `lint` | formatted code style, e.g. removing redundant new line or correcting visual indentation |
|      `fix` | fixed a bug                                                  |
|     `docs` | inserted documentations, e.g. adding comments or README      |
|   `revert` | reverted to a previous commit                                |
|    `merge` | merged a remote branch to local                              |
|    `build` | built a new distribution                                     |

- `<author>` is your name
- `<issue No.>` is the tracking number of an existent GitHub issue (same as the branch that gets this commit). Must start with a hashtag `#`
- `<message>` is what you have done in this commit. Must not be empty.

#### Example Commits

- When committing to `feat/client/112/email-verification`

  `feat [John Wick] #112 Implemented template of this page`

  `feat [John Wick] #112 Implemented dynamic email address injection to this page`

  `fix [John Wick] #112 Fixed a bug, which made the email address italic`

  `fix [John Wick] #112 Fixed a bug, which injected full name rather than email address`

- When committing to `bug/server/249/checkout`

  `fix [John Wick] #249 Fixed a bug, which didn't properly update the database`

  `lint [John Wick] #249 Formatted checkout.router::checkout`

  `fix [John Wick] #249 Fixed a bug, which didn't validate quantity before updating the database`

  `refactor [John Wick] #249 Refactored checkout.router::checkout`

### 3. Making Pull Requests

Nothing should be directly merged to `dev` branch. Upon finishing implementing a feature/fixing a bug, make a pull request on GitHub.

Pull requests' titles must conform to the format

```
#<issue No.> Title Case Short Description
```

If a pull request closes an issue, include `closes #<issue No.>` in its description.

#### Example Pull Requests

```
#9 Session Page Sign-up Mode

Implemented sign-up section of the main state of session page.
- Implemented email format validation
- Implemented async sign-up button

closes #9
```

### 4. Merging Pull Requests

Upon finishing reviewing an assigned pull request, if you are the last reviewer finishing it and all other reviewers have approved the pull request, merge it if you find no issues.