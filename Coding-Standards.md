## General Code Rules

**There should be no more than 70 characters on one line.** No one wants to scroll horizontally to see what you wrote. Most text editors can show a line at 70 characters if you look in the settings.

**Use CaseShift for class names.** This makes all the names consistent and more contrasted with other code. This allows people to see we are accessing code from other areas.

**Use snake_case for function and variable names.** This makes all the function and variable names consistent. Consistency allows for easier reading and happy coders. c:

**Do not use global variables.** The less implicit mutating of global state, the better. Globals get very messy, very quickly. Pass the variables along in your functions.

**Always import dependencies.** You should be able to look at your file and tell immediately every dependency that it has. If the import is necessary for the code to run, import it.

**Group related code, separate new ideas.** A coder should be able to tell at a glance that a block of code does one idea, such as move the player and render it. The next block would be separated with a blank line to show it's doing a new job.

**Use spaces, not tabs.** You may have the habit to use tabs, but for the sake of our other coders, please use spaces. 4 spaces goes into a tab.

**Explicit if possible, not implicit.** Make what the code does _known_. We should know what the code does, not have to guess what the code does. This is a mix of naming the file correctly, naming the function and variables correctly, and commenting your code.

**Use spaces between commas.** While the comma _is_ a separator, using a space helps distinguish that even more. The code should be readable as easily as possible. An example of this is `do_player_draw(IsPlayerMoving, PlayerHealth)`, where you can see the space is followed by a comma.

**Use constant variables wherever possible.** If the value of your variable will not change, use a constant. This allows the compiler to save resources because it knows the variable will not change. This is useful to both the programmer and the compiler. The programmer has a nice variable, `PlayerBaseMoveSpeed` for reference and the compiler knows `PlayerBaseMoveSpeed` will never change. The compiler can take `PlayerPositionX += PlayerBaseMoveSpeed` and change it to `PlayerPositionX += 2` without any worries, it knows `PlayerBaseMoveSpeed` will never be anything but 2.

**Avoid manual looping.** If possible, do not use manual loops. i.e,

    for k, v in pairs(table) do
         v:do_stuff()
    end

over

    for i=1, #table do
        table[i]:do_stuff()
    end

It's less thinking and overhead for the programmer, which means less mistakes.

**Pure functions if possible.** We're not writing in Haskell, we don't expect everything to be pure. Games are a simulation, and mutation and OO pair very closely with how we think of simulations. However, if you can, make a function pure.

## Lua Specifics

**Variables should stay local.** Because Lua has closures, and variables are automatically declared to be global for their scope, write local before variables which will be only used in the scope.

## Git stuff

**Use descriptive commit messages.** We should be able to get the gist of what you did in a sentence or two.

**If you want to make a change to the code fork it.** This way the main code is clean for users to grab from at all times. Submit a pull request when you are done with your changes.

**Please do not directly commit to this repo.** All things should be done with forks for consistency and so quality can be checked.

**Do not immediately allow pull requests.** The purpose of the system is to allow people to check that the code works and is clean.

**Your commit should line up with your GitHub account.** Code from generic accounts will be inspected wearily. Commits from a name instead of an account are a result of improper git setups where your email for your git on your computer does not line up with your GitHub email.