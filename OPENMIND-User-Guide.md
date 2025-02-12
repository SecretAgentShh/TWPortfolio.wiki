# Introduction to Openmind (OM1)

Openmind’s OM1 is a modular AI runtime designed for agents and robots, with various capabilities including movement and speech.

OM1 enables AI agents to be configured and deployed in digital and physical environments.
An agent can be created and run in the cloud and also on physical robot hardware such as Quadrupeds. In the future, we hope to be accessible on TurtleBot 3 and Humanoids as well. 

An AI agent built on OM1 is capable of ingesting data from multiple sources (the web, X/Twitter, cameras and LIDAR) and perform different actions like tweet, explore your house, shake your hand or talk to you. With OM1, you can talk to OpenAI's **gpt-4o** and literally shake hands with it.

## Capabilities of OM1:

* Simple, modular architecture achieved through Python
* Easy addition of new data inputs
* Easy to support new hardware via plugins for API endpoints and specific robot hardware
* Can be connected to ROS2, Zenoh, and CycloneDDS
* Includes a simple web-based debug display to watch the system work (WebSim at http://localhost:8000/)
* Preconfigured endpoints for Voice-to-Speech, OpenAI’s gpt-4o, DeepSeek, and multiple VLMs