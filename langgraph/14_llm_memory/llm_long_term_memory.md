# Long Term Memory in LLMs

## Three types of long term memory in LLMs

### Episodic Memory
- Stores past events and experiences(what happened)
- Example: What happened during the last chat

### Semantic Memory
- Facts, knowledge and information not tied to a single event
- Example: user preferences

### Procedural Memory
- Learned behaviors, strategies and rules
- Compounds learning over time
- Example: what strategy should the LLM follow

## Long Term Memory Workflow

### Creation / Updation
- Find if something is worth remembering beyond the current chat
- What the system looks at: user messages, tool outcomes, model responses
- What happens: 
    - extract probable candidates
    - filter noise
    - decide scope(user/agent/application)
    - decide whether to create new memmory, update or ignore

### Storage
- Where and how to store the memory?
- Writing memory to a durable store, surviving restarts and crashes
- Assigning identifiers and metadata
- Where to store:
    - relational database
    - vector db
    - key-value store
    - log

### Retrieval
- Whether to refer the memory, based on the user's query
- System decides if memory retrieval is required
- Searches memory store and selects a small relevant subset

### Injection
- Insert the retrieved memory into the short term memory
- It becomes part of the prompt