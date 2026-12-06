# Model Context Protocol (MCP)

## What is MCP
- An imporoved way of connecting external tools to an llm/rag/agentic application
- Follows a client-server architecture
- Has a one to one relationship
- The host(your application) connects to the server(tool) through the client


## MCP Data Layer
- The language used to communicate in the MCP ecosystem
- The data layer uses JSON RPC 2.0 

 ### JSON RPC 2.0
- JSON Remote Procedure Call
- Allows a computer to execute a function on an external machine as if it was being done locally
- Why? Lightweight, transport agnostic, supports bi directional communication, notifications and batching

## MCP Transport Layer
- Transports the JSON requests between client and servers
- Two types of servers and respective transport methods
    - Local(STDIO)
    - Remote(HTTP + SSE): Server Sent Events(SSE) is an extension of HTTP that helps in streaming chunks of data rather than sending a single block

## MCP Lifecycle
- Sequence of steps to start, execute and end the session between the client and server

### Initialization Phase
- Must be the first interaction between the client and the server
- Step 1: client sends a initialization request containing protocol version and client capabilities
- Step 2: server sends back its own capablities and info
- Step 3: if initialized successfully, client sends an initialized notification to mark itself as ready

- Client(pings) and Server(pings and logging) shouldn't send any other request before initialization notification

### Capability Negotiation
- Client and server capabilities determine protocol features that will be available during the session
- Client capabilities: 
    - roots: direcctory access
    - sampling: server sends requests to client
    - elicitaion: server demands missing info from the client
- Server capabilities:
    - prompts
    - resources
    - tools
    - logging: server sends logging info to the client

- Sub-capabilities:
    - listChanged: changes in server's resources
    - subscribe

### Operation Phase
- Client and server exchange messages

### Shutdown Phase
- Usually client initiated
- For STDIO:
    - Client waits for the server to exit, if the server doesn't, a SIGTERM command is sent, if the server still doesn't shutdown a SIGKILL command is sent
- For remote(HTTP):
    - Client closes the HTTP connections it opened to the server

### Pings
- Lightweight request
- Used to check if the connection is responsive

### Error Handling
- Used to signal that something went wrong with a request

### Timeout
- Protects against unresposive servers