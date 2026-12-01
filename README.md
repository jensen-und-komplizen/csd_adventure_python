# Adventures in Python

This repo is meant to be the foundation for the CSD class offered by **Falk Kühnel** and **Björn Jensen** of **Jensen und Komplizen**. 

## Preparation
In order to be able to follow this tutorial you need to have to install the following things:

- Python 3.x 
- PIP

## Step 01 - Local Setup Instructions

1. Install Python version 3.11
2. Run `python3.11 -m venv venv` to create the virtualenv (check with `python --version` after activating; Python 3.9 shipped with macOS will not work)
3. Activate venv: `source venv/bin/activate`
4. Upgrade pip (venv activated): `python -m pip install --upgrade pip` (older pip versions fail on step 5 with `File "setup.py" or "setup.cfg" not found`)
5. Install needed dependencies (venv activated) by running: `pip install -e .`
6. Run local flask development server: `flask run` (if you get any "used port"-error, you can change the port by setting the `--port=XXXX` argument like i.e. `flask run --port=5001`) or use the entryfile like "bash entry.sh"

## Server Setup
run bash start.sh or bash restart.sh to make the web app persistent as a service.

## Run tests
1. Before Pushing to main, run `python -m unittest discover tests/`
2. Run the BDD tests with `behave` (see below)
3. Check if everything is green ;)

## BDD tests with behave

[behave](https://behave.readthedocs.io/) is already listed as a dependency in `pyproject.toml`, so `pip install -e .` from the local setup installs it. No extra setup is needed.

1. Activate the venv: `source venv/bin/activate`
2. Check the installation: `behave --version`
3. Run all scenarios **from the repository root**: `behave`
   (running it from inside `features/` fails with `ModuleNotFoundError: No module named 'src'`)

Useful options:
- Run a single feature: `behave features/loo.feature`
- Run a single scenario by name: `behave -n "Look at the magazines"`
- List all available step definitions: `behave --dry-run --format steps`

### Project structure
- `features/*.feature`: the scenarios, written in Gherkin (`Given` / `When` / `Then`)
- `features/steps/*.py`: the step definitions that connect the scenarios to the game code

The steps in `features/steps/loo_steps.py` are generic (`Given I am on the loo`, `When I say "..."`, `Then I see "..."`), so new feature files for other rooms can often reuse them without writing new Python code.
