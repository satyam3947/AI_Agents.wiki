# Options for agent development

## Azure AI Agent Service

## OpenAI Assistants API
* The OpenAI Assistants API provides a subset of the features in Azure AI Agent Service, and can only be used with OpenAI models.

## Semantic Kernel
* Semantic Kernel is a **lightweight, open-source development kit** that you can use to build AI agents and orchestrate multi-agent solutions.

## AutoGen
* AutoGen is an open-source framework for developing agents rapidly. It's useful as a research and ideation tool when experimenting with agents.

## Microsoft 365 Agents SDK

## Microsoft Copilot Studio
* Microsoft Copilot Studio provides a low-code development environment that "citizen developers" can use to quickly build and deploy agents that integrate with a Microsoft 365 ecosystem or commonly used channels like Slack and Messenger.

## Copilot Studio agent builder in Microsoft 365 Copilot


# Choosing an agent development solution
* For business users with little or no software development experience: Copilot Studio agent builder in Microsoft 365 Copilot Chat 
* If business users have sufficient technical skills to build low-code solutions using Microsoft Power Platform technologies: Copilot Studio
* complex solutions: Microsoft 365 Agents SDK
* professional developers, azure native services: Azure AI Agent Service in Azure AI Foundry

# Components of an agent
* Model: A deployed generative AI model that enables the agent to reason and generate natural language responses to prompts. 
* Knowledge: data sources that enable the agent to ground prompts with contextual data.
* Tools: Programmatic functions that enable the agent to automate actions. 

* Conversations between users and agents take place on a thread, which retains a history of the messages exchanged in the conversation as well as any data assets, such as files, that are generated.

