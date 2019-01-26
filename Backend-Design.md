# Design

## User Authentication Routes

    Routes for handling authentication

| **Method** | **Route**                   | **Description**                          |
| ---------- | --------------------------- | ---------------------------------------- |
| POST       | /api/user/login             | Login a user with correct credentials    |
| POST       | /api/user/register          | Register a new user                      |
| GET        | /api/user/checkusername/:username         | Check if a given username already exists |
| POST       | /api/user/logout            | Logout user                              |
| GET        | /api/user/isloggedin        | Check if user is logged in               |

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

# Server Storage

    /latest_code
        /default
            code.cpp
            dll1.dll
            dll2.dll
        /${username}
            code.cpp
            dll1.dll (If not default)
            dll2.dll (If not default)
    /commits
        /${username}
            ${commit_hash}.cpp
    /leaderboard
        /${username}
            dll1.dll
            dll2.dll
    /match_logs
        ${hash1}.log
        ${hash2}.log

# Table Design

## User

| **Attribute** | **Description**                   | **Properties**                           |
|--|--|--|
| user_id | Unique id of a user | required \| auto_increment \| primary_key |
| Username |  | required \| string \| unique |
| Full Name | Name | required \| string |
| email |  | required \| string |
| password |  | required \| text |
| created_at |  | timestamp |
| updated_at |  | timestamp |

## CodeStatus

| **Attribute** | **Description**                   | **Properties**                           |
| ------------- | --------------------------------- | ---------------------------------------- |
| user_id       | Id of user who submitted code     | string \| required \| unique |
| created_at    | Timestamp of when this entry is created | timestamp \| required |
| latest_src_path | Relative path to last saved code and dlls (accessed as /dlls/${latest_src_path}_1.dll etc) | string \| required |
| status        |  | ENUM('Idle', 'Waiting', 'Compiling', 'Compiled', 'Executing', 'Executed', 'Error') |
| lastSavedAt   | Timestamp of when code was last saved | Timestamp |
| lastCompiledAt | Timestamp of when code was last compiled | Timestamp |

## Commit

| **Attribute** | **Description**                   | **Properties**                           |
| ------------- | --------------------------------- | ---------------------------------------- |
| id            |  | integer \| auto_increment \| primary key \| required  |
| user_id       | Id of user who submitted code | string \| required |
| created_at    | Timestamp of when this entry is created | timestamp \| required |
| code_path     | Path name to where the code is stored | string \| required |
| commit_hash   | Commit Hash | string \| required |

## Match

| **Attribute** | **Description**                   | **Properties**                           |
| ------------- | --------------------------------- | ---------------------------------------- |
| id      | Unique Id of the match simulated  | integer \| auto_increment \| primary_key |
| user_id_1     | User Id of the one player         | integer \| required \| foreign_key       |
| user_id_2     | User Id of the second player      | integer \| required \| foreign_key       |
| status        | Current status of the match       | ENUM('Waiting', 'Executing', 'Completed', 'Error')  |

## MatchLog

| **Attribute** | **Description**                     | **Properties**                           |
| ------------- | ----------------------------------- | ---------------------------------------- |
| match_id      | Match Id to which this log belongs  | integer \| foreign_key                   |
| match_log_path | Path to match log               | string \| required       |

## CompileQueue

| **Attribute** | **Description**                   | **Properties**                           |
| ------------- | --------------------------------- | ---------------------------------------- |
| user_id       | User who's latest code is being executed | integer \| foreign_key |
| runner_id     | Runner to which compilation has been assigned | integer \| foreign_key |
| code_text     | Code to be compiled               | blob |

## ExecuteQueue

| **Attribute** | **Description**                   | **Properties**                           |
| ------------- | --------------------------------- | ---------------------------------------- |
| match_id      | Reference to the match in Matches | integer \| foreign_key |
| user1_dll1    | Path to DLL1 of User 1            | string \| required |
| user2_dll1    | Path to DLL1 of User 2            | string \| required |
| user1_dll2    | Path to DLL2 of User 1            | string \| required |
| user2_dll2    | Path to DLL2 of User 2            | string \| required |
| runner_id     | Runner to which match has been assigned | integer \| foreign_key |

## Leaderboard

| **Attribute** | **Description**                   | **Properties**                           |
| ------------- | --------------------------------- | ---------------------------------------- |
| user_id |  | integer \| foreign_key \| unique |
| rating | Rating of current user | integer |
| dll1 | Path to DLL1 | string \| required |
| dll2 | Path to DLL2 | string \| required |
| is_ai | If these DLLS are of an AI | required \| default: false |

