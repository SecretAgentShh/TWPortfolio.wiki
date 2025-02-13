# Introduction to Openmind (OM1)

Openmind’s OM1 is a modular AI runtime designed for agents and robots, with various capabilities including movement and speech.

OM1 enables AI agents to be configured and deployed in digital and physical environments. For example, an agent can be created and run in the cloud and also on physical robot hardware such as Quadrupeds. In the future, we hope to be accessible on TurtleBot 3 and Humanoids as well. 

An AI agent built on OM1 is capable of ingesting data from multiple sources (the Web, X/Twitter, cameras and LIDAR) and performing various actions like tweeting, exploring your house, shaking your hand or talking to you. With OM1, you can talk to OpenAI's **gpt-4o** and literally shake hands with it.

## Key Features:

* **Modular Architecture**: Designed with Python for simplicity and seamless integration.
* **Data Input**: Easily handles new data.
* **Hardware Support via Plugins**: Supports new hardware through plugins for API endpoints and specific robot hardware connections to ROS2, Zenoh, and CycloneDDS.
* **Web-Based Debugging Display**: Monitor the system in action with WebSim (available at http://localhost:8000/) for easy debugging through visuals.
* **Pre-configured Endpoints**: Supports Voice-to-Speech, OpenAI’s gpt-4o, DeepSeek, and multiple Visual Language Models (VLMs) with pre-configured endpoints for each service.