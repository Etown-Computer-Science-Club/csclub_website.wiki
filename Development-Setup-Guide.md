## General
1. Clone the repository to your local machine.
- If you're new to Git & Github, we recommend using [GitHub Desktop](https://desktop.github.com/)
- You'll also need to install [Git](https://git-scm.com/downloads)

2. Download & open [Visual Studio Code](https://code.visualstudio.com/)
3. Open the cloned repository in Visual Studio Code (VS Code). (File -> Open Folder)
4. [Trello](https://trello.com/b/oVuJPRdV/computer-science-club) - Used to track work needed to be done on the project

## API
1. Download & Install [Python](https://www.python.org/downloads/)
- **Important: When installing, make sure you click the option to add Python to your PATH**
2. Open a terminal in VS Code
3. Switch to the api directory by running:
```bash
cd api
```
4. Install python packages:
```bash
pip install -r requirements.txt
```
5. Download & Install the following VS Code extensions:
  - [Flake8](https://marketplace.visualstudio.com/items?itemName=ms-python.flake8)
  - [autopep8](https://marketplace.visualstudio.com/items?itemName=ms-python.autopep8)
  - [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)

## Client
1. Download & Install Install LTS version of [Node.js](https://nodejs.org/en)
2. Open a terminal in VS Code
3. Switch to the client directory by running:
```bash
cd client
```
4. Install npm packages:
```bash
npm install
```
5. Download & Install the following VS Code extension:
  - [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

## Running both the Client & API:
### You'll need to open two terminals in VS Code
1. To run the client side, navigate to the client directory and run
```bash
cd client
npm run dev
```
2. To run the API side, navigate to the api directory and run
```bash
cd api
python app.py
```

## Troubleshooting
If you're getting an error on the API side regarding Python packages, try the following:
1. Create a Python virtual environment:
```bash
cd api
python3 -m venv venv
```
2. Activate the virtual environment
- Mac:
```bash
source venv/bin/activate
```
- Windows:
```bash
.\venv\Scripts\activate
```
3. Install python packages in the virtual environment
```bash
pip install -r requirements.txt
```
4. Try running the python app again:
```bash
python app.py
```
5. Deactivate
- After you're done working in the project, you'll need to deactivate the virtual environment. Just run:
```bash
deactivate
```

