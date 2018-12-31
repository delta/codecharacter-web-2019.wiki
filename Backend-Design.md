# Design

## User Authentication Routes

    Routes for handling authentication

| **Method** | **Route**                   | **Description**                          |
| ---------- | --------------------------- | ---------------------------------------- |
| POST       | /api/user/login             | Login a user with correct credentials    |
| POST       | /api/user/register          | Register a new user                      |
| GET        | /api/user/:username         | Check if a given username already exists |
| POST       | /api/user/logout            | Logout user                              |
| GET        | /api/user/isloggedin        | Check if user is logged in               |

### Table Design

* User

| **Attribute** | **Description**                   | **Properties**                           |
|--|--|--|
| id | Unique id of a user | required \| auto_increment \| primary_key |
| Username |  | required \| string \| unique |
| Full Name | Name | required \| string |
| email |  | required \| string |
| password |  | required \| text |
| created_at |  | timestamp |
| updated_at |  | timestamp |

## User Profile Routes

    Routes for getting and update profile details

| **Method** | **Route**                   | **Description**                    |
| ---------- | --------------------------- | ---------------------------------- |
| GET        | /api/user/profile           | Get current user profile details   |
| GET        | /api/user/profile/:username | Get profile of given username      |
| POST       | /api/user/profile/update    | Update profile with given details  |

## Code Submission Routes

    Routes to handle code submissions and version control

| **Method** | **Route**                   | **Description**                           |
| ---------- | --------------------------- | ----------------------------------------- |
| GET        | api/code/latest             | Get code from last save                   |
| POST       | api/code/commit             | Add new commit with submitted code        |
| GET        | api/code/log                | Get details of all previous commits       |
| GET        | api/code/view/:commit       | View code from given commit hash          |
| POST       | api/code/fork/:commit       | Add new commit with code from given hash  |
| POST       | api/code/save               | Save given code                           |
| GET        | api/code/compile            | Compile last saved code                   |
| GET        | api/code/lock               | Lock last saved code for leaderboard      |

### Table Design

* Save (One Entry per user)

| **Attribute** | **Description**                   | **Properties**                           |
| ------------- | --------------------------------- | ---------------------------------------- |
| id            |                                   | integer \| auto_increment \| primary key \| required  |
| user_id       | Id of user who submitted code     | string \| required |
| created_at    | Timestamp of when this entry is created | timestamp \| required |
| updated_at    | Timestamp of when this entry is updated | timestamp \| required |
| code_path     | Path name to where the code is stored | string \| required |
| is_locked     | Is code locked for leaderboard | boolean \| required \| default: false |

* Commit

| **Attribute** | **Description**                   | **Properties**                           |
| ------------- | --------------------------------- | ---------------------------------------- |
| id            |  | integer \| auto_increment \| primary key \| required  |
| user_id       | Id of user who submitted code | string \| required |
| created_at    | Timestamp of when this entry is created | timestamp \| required |
| code_path     | Path name to where the code is stored | string \| required |
| commit_hash   | Commit Hash | string \| required |


## Leaderboard Routes

    Routes to get leaderboard details

| **Method** | **Route**                          | **Description**                                      |
| ---------- | ---------------------------------- | ---------------------------------------------------- |
| GET        | api/leaderboard/:start/:finish     | Fetch leaderboard details from ranks start to finish |

## Simulation Routes

    Routes to simulate match

| **Method** | **Route**                          | **Description**                                      |
| ---------- | ---------------------------------- | ---------------------------------------------------- |
| POST       | api/compete/:p1/:p2                | Simulate match between two player                    |
| GET        | api/compete/nextmatchtime          | Get the time when the next match can be initiated    |
| POST       | api/compete/ai/:id                 | Simulate match against AI                            |
| POST       | api/compete/self                   | Simulate match against the same player               |
