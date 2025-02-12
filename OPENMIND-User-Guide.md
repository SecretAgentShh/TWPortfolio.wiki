# Introduction to Openmind (OM1)

Openmind’s OM1 is a modular AI runtime designed for agents and robots, with various capabilities including movement and speech.

OM1 enables AI agents to be configured and deployed in digital and physical environments.
An agent can be created and run in the cloud and also on physical robot hardware such as Quadrupeds. In the future, we hope to be accessible on TurtleBot 3 and Humanoids as well. 

An AI agent built on OM1 is capable of ingesting data from multiple sources (the Web, X/Twitter, cameras and LIDAR) and perform different actions like tweet, explore your house, shake your hand or talk to you. With OM1, you can talk to OpenAI's **gpt-4o** and literally shake hands with it.

## Capabilities of OM1:

* **Modular Architecture**: Designed with Python for simplicity and seamless integration.
* **Data Input**: Made easier to add new data inputs.
* **Hardware Support via Plugins**: Supports new hardware via plugins for API endpoints and specific robot hardware connections to ROS2, Zenoh, and CycloneDDS.
* **Web-Based Debugging Display**: Watch the system at work (WebSim at http://localhost:8000/) for easy debugging through visuals.
* **Pre-configured Endpoints**: Supports Voice-to-Speech, OpenAI’s gpt-4o, DeepSeek, and multiple Visual Language Models (VLMs) with pre-configured endpoints for each service.