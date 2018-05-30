Choosing one of the two platforms i.e. DialogFlow & RasaNLU is an important decision. Following are some deciding factors from both platforms:

### **DialogFlow:**
* **Pros:**
  1. One click integrations with about 16 different chat-bot platforms including Google assistant, Web & Messenger.
  2. Better Docs, Tutorials, Samples and Community compared to RasaNLU.
  3. No need to host the NLP Engine on own server, all the training happens on Google's servers.
  4. Easy account linking (sign in) within Google Assistant.
  5. Easy to use, in-browser interface for agent setup and training.
* **Cons:**
  1. Not open-source, less flexible for customisation of engine.
  2. Can cost money if free tier limits are crossed.
### **RasaNLU:**
* **Pros:**
  1. Open-source, free and more flexible for customisation compared to DialogFlow.
  2. Own NLP models can be used to train agents.
* **Cons:**
  1. Hosting the NLP Engine on own server can create server overhead.
  2. Unfriendly documentation becomes an hurdle for new comers.

***

Though DialogFlow has constraint of free tier, the agent development and training process as well as integration allows fast development. AgentAPI and DetectIntentAPI provided by DialogFlow are useful in increasing flexibilty and control over the engine. Also if required at any time in future, **DialogFlow's agent can be exported easily which can be later imported in Rasa to easily switch to a free platform.**
