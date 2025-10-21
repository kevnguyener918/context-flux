# Context Flux

**A framework for managing runtime context, state sessions, and modular agent execution via defined protocols and runtime execution paths.**

Context Flux is a robust system designed to manage complex runtime states, contextual data, and modular execution flows for distributed agents. It provides a standardized protocol layer and mechanisms to define, track, and execute dynamic processes.

## ✨ Features

*   **Runtime Context Management:** Efficiently handles and updates the dynamic runtime context for complex operations.
*   **State Session Tracking:** Manages defined state sessions, allowing persistence and atomic transitions of system states.
*   **Modular Agent Execution:** Facilitates the execution of modular agents through predefined runtime paths and protocols.
*   **Protocol Definition:** Supports the definition and strict adherence to execution protocols.
*   **Dynamic Graphing:** Includes mechanisms for defining and interpreting dependency graphs to control execution flow.
*   **Extensibility:** Designed to be integrated with various systems, supporting custom data translation, logging specifications, and hook management.

## ⚙️ Setup

Context Flux is built using TypeScript and is designed to operate within a Dockerized environment for consistent deployment.

### Prerequisites

*   Node.js (LTS version recommended)
*   npm or yarn
*   Docker (for containerized deployment)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/kevnguyener918/context-flux.git
    cd context-flux
    ```

2.  Build and run the development environment (based on the provided `Dockerfile`):
    ```bash
    docker build -t context-flux .
    docker run -p <port>:3000 context-flux
    ```

## 📖 Usage Concepts

The core functionality revolves around defining modular agents, defining the protocols they follow, and mapping out the runtime dependencies:

1.  **Protocol & Actions:** Define the allowable interaction protocols (`protocol_types.ts`) and the specific actions agents can perform (`action_definitions.ts`).
2.  **Context Flow:** Runtime context (`context_runnable_collector.ts`) is fed into the execution system, which uses the `dependency_graph.ts` to determine the optimal execution paths defined by the protocols.
3.  **Session Management:** State persistence and management (`use_sessions.ts`, `session_patch.ts`) ensure that context and state transitions are recorded accurately across execution cycles.
4.  **Execution & Adapter:** The `runtime_executor.ts` handles the actual execution based on the gathered context and dependencies, mediated through an adapter system (`agent_server_adapter.ts`).

This framework allows developers to orchestrate highly complex, traceable workflows by defining clear rules (protocols) and dynamic flows (runtime paths).