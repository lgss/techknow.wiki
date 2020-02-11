#  
## Opening project in local development environment
* open visual studio code
* click `file` on the toolbar
* click `open folder` on the revealed drop down
* navigate to the project folder in the pop up file explorer
* click on the project folder
* click `select folder` on the pop up file explorer

## Running project locally
* click `terminal` on the toolbar
* click `new terminal` on the revealed drop down
* In the terminal window type `npm run dev`

## Configuring automated user tests
* click `terminal` on the toolbar
* click `new terminal` on the revealed drop down
* run `python –m pip install –upgrade pip` to make sure that pip is up to date
* run `pip install selenium` from the project folder (Visual studio code may need to be running with administrator privileges)
* click `view` on the toolbar
* click `command palette` on the revealed drop down
* type `python: select interpreter` into the command palette and select a version of python
* open `command palette` again
* type `python: configure tests`
* select `unittest`, `tests`, `*test*.py`
* select `tests` icon from the activity bar
* If tests are not displaying, select `discover tests` icon form the tests side bar

## Running automated user tests locally
* **Important:** Run the project locally
* select `tests` icon from the activity bar
* select `run all tests` icon to run all tests or expand the tree to find an select the `run icon` next to a specific test

# Working practises

## Developing a feature
* Checkout and switch to a branch using format `feature/{name-of-the-feature}`
* Make changes
* Publish the branch
* Raise a pull request to master that will be reviewed by a lead dev
