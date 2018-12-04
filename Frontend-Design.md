# Dashboard

<pre>
+-------------------------------------------------------------------+  
|                           NAVBAR                                  |  
|-------------------------------------------------------------------|
| P |                              |                                |  
|   |                              |                                |  
|   |                              |                                |  
|   |                              |           RENDERER             |  
|   |                              |                                |  
|   |                              |                                |  
|   |          CODE I/F            |                                |  
| C |                              |                                |  
| L |                              |--------------------------------|  
|   |                              |                                |  
|   |                              |                                |  
|   |                              |                                |  
|   |                              |            DEBUG LOG           |  
| S |                              |                                |  
| R |                              |                                |  
| S |                              |                                |  
+-------------------------------------------------------------------+  

P -> Code Editor Preference Settings (Cog Wheel)
C -> Commit Code (Usual Github commit icon)
L -> Commit Log
S -> Save Code 
R -> Run Code
S -> Submit Code
</pre>

## Dashboard Component Hierarchy

<pre>
Dashboard
    Code
        Toolbar
            Editor-Preferences
            Version-Control
                Commit (For each commit)
            Submission-Handler
        Editor
    Renderer
    Debug-Log



Dashboard : Puts together all components

Code : Handles everything related to code submissions, user editor etc 

Renderer : Renders the game

Debug Log : A simple div with debug log of user code

Editor : Basic Ace Editor

Editor Preference : Hoverable side navigation bar with basic preferences (basic ace editor ones)

Version Control :
    Commit button to commit code
    Log button opens a side popup with list of commits and buttons to go back to that commit

Submission Handler:
    Save button
    Run button opens a popup with list of AIs and self options
    Submit button to submit code to the leaderboard
</pre>