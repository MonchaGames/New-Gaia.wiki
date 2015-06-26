## General Code Rules

**There should be no more than 70 characters on one line.** Most text editors can show a line at 70 characters if you look in the settings.

**Use CaseShift for variable names.** This makes all the names consistent and easier to tell what is going on. An example would be `IsPlayerMoving == True`, the variable was written with each word capitalized.

**Use snake_case for function names.** This makes all the function names consistent and different from variable names. An example would be `do_player_draw(IsPlayerMoving)`, the function was written with underscores between each word.

**Do not use global variables.** This is just cheating. Pass the variables along in your functions.

**Always import dependencies.** Do not trust that something will have already been imported. If the import is necessary for the code to run, import it.

**Group related code, separate new ideas.** A coder should be able to tell at a glance that a block of code does one idea, such as move the player and render it. The next block would be separated with a blank line to show it's doing a new job.

**Use spaces, not tabs.** You may have the habit to use tabs, but for the sake of our other coders, please use spaces. 4 spaces goes into a tab.

**Explicit if possible, not implicit**

**Use spaces between commas.** While the comma _is_ a separator, using a space helps distinguish that even more. The code should be readable as easily as possible. An example of this is `do_player_draw(IsPlayerMoving, PlayerHealth)`, where you can see the space is followed by a comma.

**Use constant variables wherever possible.**

**Avoid manual looping**

**Pure functions if possible.**

## Lua Specifics

**Variables should stay local.** We don't need `IsPlayer1Moving`, `IsPlayer2Moving`, `IsPlayer3Moving`, etc... visible for everything. Besides, if you see `IsPlayer2Moving` or similar, you should be worrying that your code does not conform to the standards.

## Git stuff

**Use descriptive commit messages.** We should be able to get the gist of what you did in a sentence or two.

**If you want to make a change to the code fork it.** This way the main code is clean for users to grab from at all times. Submit a pull request when you are done with your changes.

**Please do not directly commit to this repo.** All things should be done with forks for consistency and so quality can be checked.

**Do not immediately allow pull requests.** The purpose of the system is to allow people to check that the code works and is clean.

**Your commit should line up with your GitHub account.** Code from generic accounts will be inspected wearily. Commits from a name instead of an account are a result of improper git setups where your email for your git on your computer does not line up with your GitHub email.