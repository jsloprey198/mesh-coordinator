# Mesh-Coordinator

Mesh-Coordinator orchestrates distributed services, agent delegations, and data streams across a resilient network. This repository contains the core logic for managing complex decentralized systems, ensuring coordination, data integrity, and service distribution in a mesh environment.

## Features

*   **Distributed Orchestration:** Manages the lifecycle and interaction of distributed services via a centralized hub.
*   **Agent Delegation:** Implements protocols for delegating tasks and functions to specialized agents.
*   **Network Transport:** Utilizes specialized transport layers (including LLM-HTTP protocols) for robust inter-service communication.
*   **Data Stream Management:** Facilitates reliable and monitored handling of dynamic data streams.
*   **Policy Analysis:** Includes an embedded policy engine capable of analyzing configurations and optimizing service execution.
*   **Auditing and Logging:** Provides comprehensive audit logs and detailed monitoring of all system activities.
*   **Configuration Management:** Handles external configuration (e.g., via `recalld.conf`) and secure key management.
*   **Asset Handling:** Supports the coordination and management of digital assets and configuration related to visual and provider delivery.

## Architecture and Core Components

The system is structured around key components designed for resilience and modularity:

*   **Coordinator Core (`src/coordinator.go`, `src/core/*`):** The central hub responsible for scheduling tasks, managing agent relationships, and overseeing the overall distributed state.
*   **Service Management (`src/service.go`):** Definitions for individual distributed services and their operational constraints.
*   **Agent Delegation (`src/delegate_to_agent.go`):** The mechanism allowing the coordinator to assign tasks and receive reports from agents.
*   **Network Transport (`src/network/transport_llmhttp.go`):** Defines methods for secure and efficient mesh-based data transmission.
*   **Storage:** Utilizes an integrated SQLite store (`src/db/sqlite_store.go`) for persistent state records.
*   **Monitoring and Auditing (`src/monitor.go`, `src/audit_logger.go`):** Features real-time tracking of system health and an immutable record of all critical operations.
*   **Policy Engine:** Analyzes contextual information (based on prompts and configurations) to enforce execution policies across the mesh.

## Setup

### Prerequisites

*   Go development environment (version required by repository context).
*   Ability to handle private key security (`encrypted_private_key.plain-text`).

### Installation

1.  Clone the repository.
2.  Navigate to the project root.
3.  (Standard Go setup, build, and execution commands are performed via main application entry points.)

## Usage

The Mesh-Coordinator system is typically configured via external files (e.g., `recalld.conf`) and initiated using the configured secure credentials. The core functionality revolves around setting up a network of agents, delegating tasks according to predefined policies, and monitoring the resulting data flows.

Detailed operational commands are exposed through the included CLI testing routines.