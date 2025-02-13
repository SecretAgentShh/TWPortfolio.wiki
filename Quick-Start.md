# Hands-On with OM1: 'Hello World' program

In this example program, _Hello World_, let's create an AI agent named Spot. This program enables the '_Spot_' agent to access your webcam to capture and label objects. These label captions are then sent to `OpenAI 4o`, a large language model (LLM) which returns commands like `movement`, `speech` and `face`. These commands are displayed on WebSim along with basic timing and other debugging information.

1. Clone the repo [here](https://github.com/OpenmindAGI/OM1.git) on Github.

![image](https://github.com/user-attachments/assets/0615ec0b-553a-4d66-95c0-a910935a095e)

_Note:_ You will need to have the Rust Python package manager `uv` installed to run the program.
* To install on MAC OS X, type the command in Homebrew `brew install uv`.
* On Linux, type the shell command `curl -LsSf https://astral.sh/uv/install.sh | sh`.

2. Configure your variables. \
Locate the `config` folder and add your Openmind API key in `/config/spot.json`. If you do not already have one, you can obtain a free access key at https://portal.openmind.org/.  

_Note:_ Using the placeholder key **openmind-free** is rate-limited.

![image](https://github.com/user-attachments/assets/94eecf5c-3870-4737-871f-3c2d76ffc80a)

3. Run the program with the name Spot, a Hello World agent. Please wait for a short while before real time information is displayed.

![image](https://github.com/user-attachments/assets/d5d544b6-93d2-40e7-a9d6-69eeeb004505)

4. Go to [http://localhost:8000](http://localhost:8000) to see real time logs along with 
 the input and output in the terminal. \
 For easy debugging, add `--debug` to see additional logging information.

Congratulations!, you just got started with OM1 and can now explore its capabilities.
