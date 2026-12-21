Run DevFlow on your computer, then connect it to a disposable target repository. DevFlow is the application you launch. The target repository is where it creates branches and pull requests.

## 1. Install DevFlow

Use Git and Python 3.10 or newer. Python 3.12 is a good starting point. For Azure DevOps, install the Azure CLI as well.

```bash
git clone https://github.com/harshitkumar123192/dev-workflow-ai-agent-v2.git
cd dev-workflow-ai-agent-v2
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python src/server.py
```

On Windows PowerShell, use `py -3 -m venv .venv` and `.venv\Scripts\Activate.ps1` in place of the two environment commands.

Open [localhost:8765](http://localhost:8765). Keep the terminal running. Stop the server with Ctrl+C.

## 2. Connect the services

In **Settings**, save and test each connection.

1. Choose one provider and model using [[LLM Configuration]].
2. Connect [[Jira Integration]] with a test project and readable story.
3. Choose [[GitHub Integration]] or [[Azure DevOps Integration]]. Use a separate copy of the [[Demo Project]] for your first run.

## 3. Start a run

Open **Run**, enter the actual story key and check the target repository, branch and app folder. Starting a run can make remote changes. Watch the event stream and open the pull request when prompted.

For a first check without credentials, run `python -m unittest discover -s tests` from the DevFlow root. This exercises DevFlow's own tests. The full delivery workflow requires connected services.
