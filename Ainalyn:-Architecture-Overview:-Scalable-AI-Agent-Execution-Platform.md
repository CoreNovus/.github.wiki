# Architecture Overview: The "Diet MVP" Strategy

> **Status:** Active  
> **Philosophy:** Pragmatism over Premature Optimization  
> **Architecture Style:** Event-Driven Serverless / Hybrid Polyrepo

## 1. System Objectives

The objective is to build a scalable execution platform for AI Agents capable of handling two distinct traffic patterns:

1. **Sub-second latency tasks:** Conversational interactions requiring immediate feedback.
2. **Long-running tasks:** Deep-reasoning jobs requiring extended compute time.

The "Diet MVP" strategy prioritizes a decoupled architecture to minimize idle infrastructure costs while maintaining the ability to scale horizontally during high traffic.

---

## 2. Core Mechanism: Dual-Mode Routing

The system implements a dual-protocol approach to handle varying latency requirements without imposing unnecessary overhead or complexity.

### Synchronous Execution (Low Latency)

Used for immediate tasks (e.g., translation, simple Q&A).

* **Data Flow:** Client  Core  Worker  Client.
* **Characteristics:** Direct HTTP response connection; minimal overhead.
* **Response:** Standard HTTP 200 with payload.

### Asynchronous Execution (High Compute)

Used for long-running processes (e.g., report generation).

* **Data Flow:** Client  Core  Worker (Fire-and-Forget)  Self-Reporting.
* **Mechanism:** The Core issues a job ticket (HTTP 201) and immediately releases the client connection.
* **State Management:** Inversion of Control. The Worker is responsible for updating the database state upon completion, rather than the Core polling the Worker.

---

## 3. Architecture Components (5-Domain Model)

The system is structurally separated into five distinct domains to balance development velocity with system stability.

### 1. Authority (Router & State)

Functions as the central control plane.

* **Responsibilities:** Determines routing logic (Sync vs. Async) based on request type.
* **Data:** Maintains the "Single Source of Truth" for execution status.

### 2. Runtime (Worker Execution)

The environment where user code executes.

* **Implementation:** Utilizes a lightweight **SDK** to abstract platform complexity.
* **SDK Functions:** Handles communication protocols, error reporting, and asynchronous state updates, isolating business logic from infrastructure requirements.

### 3. Observer (Billing & Analytics)

Operates as a decoupled sidecar service.

* **Mechanism:** Subscribes to the database event stream asynchronously.
* **Function:** Calculates resource usage and costs post-execution.
* **Resiliency:** Failures in the billing subsystem do not impact the success or latency of the main execution thread.

### 4. Presentation (Client Layer)

The frontend implementation handles the Dual-Mode protocol logic.

* **Logic:** Automatically detects response types to switch between displaying immediate results or initiating polling mechanisms for async jobs.

### 5. Registry (Service Definitions)

The static definition layer.

* **Function:** Stores schemas defining Agent inputs, outputs, and pricing models prior to instantiation.

---

## 4. Architectural Comparison

The following table contrasts standard orchestration approaches with the current implementation:

| Feature | Standard Orchestration | Current Implementation |
| --- | --- | --- |
| **Routing Logic** | State Machines & Message Queues | **Code-based Routing** |
| **Cost Structure** | Idle costs for queues/managers | **Compute-time only (Serverless)** |
| **Latency Overhead** | High (Queue persistence/retrieval) | **Low (Direct invocation)** |
| **Operational Complexity** | High | **Low** |

---

## 5. Scalability Roadmap

The current architecture is designed for immediate efficiency, with a defined upgrade path to address specific bottlenecks as concurrency increases.

* **Phase 1 (Current): Direct Invocation.**
* Focus: Simplicity and speed.


* **Phase 2 (Reliability): Buffer Layer.**
* Trigger: High concurrency (e.g., >1,000 concurrent heavy jobs).
* Action: Introduce **Message Queues** between the Authority and Runtime to manage traffic spikes and provide backpressure.


* **Phase 3 (Complexity): Advanced Orchestration.**
* Trigger: Complex dependency workflows.
* Action: Implement a dedicated **State Machine** service to manage Directed Acyclic Graphs (DAGs) for multi-step agent workflows.



## Summary

This architecture relies on strict interface definitions (JSON Schemas) between the five domains. This separation of concerns allows parallel development across different functional areas while avoiding the overhead of a full microservices mesh in the early stages.