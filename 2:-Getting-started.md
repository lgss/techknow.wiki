## Opening project in local development environment (windows)
* open visual studio code
* click `file` on the toolbar
* click `open folder` on the revealed drop down
* navigate to the project folder in the pop up file explorer
* click on the project folder
* click `select folder` on the pop up file explorer

## Running project locally
* add `.env` file to your project and set the following variables;
```
VUE_APP_S3D_BUCKET = bucket_name_here
VUE_APP_API_ENDPOINT = endpoint_here
```
* click `terminal` on the toolbar
* click `new terminal` on the revealed drop down
* in the terminal window type `npm run serve`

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
* if tests are not displaying, select `discover tests` icon form the tests side bar

## Running automated user tests locally
* **Important:** Run the project locally
* add test variables to your local .env file e.g.
```
ROOT=http://127.0.0.1:8080/
TITLE=techKnow (Dev)
```
(or add to separate or external file and reference in settings.json with "python.envFile")
* VS Code will need to be restarted after any changes to .env
* make sure chromedriver.exe is in your local path variable (or saved in the project root)
* select `tests` icon from the activity bar
* select `run all tests` icon to run all tests or expand the tree to find an select the `run icon` next to a specific test
