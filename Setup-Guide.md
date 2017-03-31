### Team Information
  * Team Lead: Christopher Yeh (chrisyeh@stanford.edu)
  * Communication: [Code the Change - Slack](http://codethechange.slack.com)


### Setup Instructions
All of the commands should be run via Terminal (Mac) or Command Prompt / Git Bash (Windows). For Windows, sometimes it is more convenient to use one over the other, and I have indicated as such in these instructions.

1. Create GitHub and Heroku accounts, and request access from Chris Yeh (chrisyeh@stanford.edu). Ask Chris for invite to Slack group.
2. Install [Python 2.7](https://www.python.org/) (with pip).
  * Mac: Python is likely already installed. (Check by typing `pip` in Terminal.) If `pip` isn't already installed, run `sudo easy_install pip`
  * Windows: After installation, be sure to [add Python to your PATH](http://superuser.com/questions/143119/how-to-add-python-to-the-windows-path).
  * Make sure that the path to Python's installation directory contains no spaces. Otherwise bad things will happen.
3. Install git, and clone this repository.
  * Mac: git is likely already installed. (Check by typing `git` in Terminal.)
  * Make sure that the path to the folder where you clone this repo contains no spaces. Otherwise bad things will happen (namely, virtualenv won't work).
4. Install virtualenv (`pip install virtualenv`)
  * Mac: add `sudo` in front if it doesn't work
5. Install [PostgreSQL](http://www.postgresql.org/download/)
  * Mac: It's probably easiest to install Postgres.app
  * Make sure to add it to your PATH
  * Check that PostgreSQL is installed properly by typing `psql` in Terminal
6. Setup / install Heroku by following the steps in Heroku's [Getting Started Guide](https://devcenter.heroku.com/articles/getting-started-with-python).
  * Add Heroku as a remote server for git: `git remote add heroku git@heroku.com:copyright-license.git`
  * Upload your SSH key to Heroku: `heroku keys:add`
    * Windows: If you don't have an SSH key yet, use Git Bash to [create a SSH key](https://confluence.atlassian.com/bitbucketserver/creating-ssh-keys-776639788.html)
  * Test that you can push to Heroku: `git push heroku master`. It should say `Everything up-to-date`.
7. Set up your virtualenv
  * Make sure your current directory is `../copyright-license`
  * Create the virtual environment: `virtualenv env`
    * For a "leaner" virtual env, you can try this command instead: `virtualenv --system-site-packages --no-wheel --no-setuptools env` which will enable to the env to access globally installed packages and avoid installing the `wheel` and `setuptools` packages
  * Activate the virtual environment
    * Windows (using Git Bash): `source env/Scripts/activate`
    * Windows (using Command Prompt): `env\Scripts\activate`
    * Mac OSX / Linux: `source env/bin/activate`
  * Install the required Python packages into the virtual environment: `pip install -r requirements.txt`
    * Mac: add `sudo` in front if it doesn't work
  * You can now deactivate the virtual environment: `deactivate`
  * For more information on how virtualenv works, check out the links under [Random Useful Stuff](https://github.com/chrisyeh96/copyright-license/wiki/Random-Useful-Stuff)
8. Set up appropriate configuration variables
  * Option 1 (__Recommended__)
    * Open Terminal / Command Prompt in the project folder
    * Export all of the variables to a `.env` file. This allows `heroku local` to read the proper environment variables: `heroku config -s >> .env`
    * To view the list of configuration variables needed for the app to run, either open the `.env` file or run: `heroku config`
    * To view the value of a specific variable: `heroku config:get CONFIG-VAR-NAME -s >> .env`, where we replace `CONFIG-VAR-NAME` with the variable name
  * Option 2 (_Only if option 1 doesn't work_)
    * For each configuration variable in `copyright\config.py`, set it to the value that shows up when you run `heroku config`
    * Comment out anything that starts with `os.environ.get(...)`
    * __IMPORTANT__: Make sure you don't commit the `config.py` file to the repository. We do not want to make our API keys public, especially since they ensure that the communication with the payment system is secure.