# Context-Prism

Context-Prism is a complex runtime environment designed for precise operational state management, input capture, and the loading of machine learning weights. It functions as an advanced framework bridging system interaction, state tracking, network operations, and intelligent model execution.

## Features

*   **Operational State Management:** Precise tracking and synchronization of runtime state using internal locking and snapshot handling mechanisms.
*   **System Input Capture:** High-fidelity capture of external system data, including raw input, X11 events, and clipboard information.
*   **Machine Learning Integration:** Ability to load and utilize machine learning weights (e.g., Qwen3 model weights) directly within the runtime environment.
*   **Contextual Analysis:** Internal systems for code lens analysis and meta-embedding search, enabling contextual data processing.
*   **Network Handling:** Robust HTTP client functionality with rate limiting capabilities for external data retrieval.
*   **Structured Data Processing:** Schema parsing tools for handling external data inputs.
*   **Runtime Environment Control:** Managed execution contexts and container runtime handling integrated within the system.

## Architecture Overview

The Context-Prism runtime is structured into core functional modules to manage complexity and ensure separation of concerns.

### Core Runtime Management
The foundation of Context-Prism relies on core modules ensuring stable and precise operations:
*   **Runtime Core:** Manages the lifecycle of the entire operation and state.
*   **State Management (`core/lock.rs`, `core/snapshot_handle.rs`):** Provides synchronized state handling using fine-grained locks and snapshot persistence.
*   **Container Runtime (`core/containerd_runtime.rs`, `core/ct_runner.rs`):** Facilitates controlled execution and resource isolation.

### Data and System Interfacing
Modules dedicated to interacting with the external world and internal context:
*   **Input Capture (`system/x11_input_capture.rs`, `system/clipboard_wrapper.rs`):** Interfaces with operating system input streams for capturing data.
*   **Parsing and Encoding (`parser/schema_parser.rs`, `utils/parser_utils.rs`):** Handles structured data serialization and deserialization.

### Intelligence and Network Layer
Components responsible for external interactions and analytical workloads:
*   **ML Loading (`ml/qwen3_weight_loader.rs`):** Specific handlers for loading large language model weights into memory.
*   **Network Operations (`network/http_handler.rs`, `network/rate_limited_client.rs`):** Provides resilient network communication services.
*   **Context Search (`meta_embed_search.rs`, `core/code_lens_analyzer.rs`):** Mechanisms for analytical contextual indexing and code semantic investigation.

## Setup Instructions

Context-Prism is a sophisticated runtime environment, requiring a Rust build environment to compile and run the application.

1.  **Prerequisites:** Ensure you have the Rust toolchain installed.
2.  **Clone Repository:**
    ```bash
    git clone https://github.com/thedungeater129/context-prism.git
    cd context-prism
    ```
3.  **Build:** Compile the project using cargo:
    ```bash
    cargo build --release
    ```
4.  **Run:** Execute the compiled binary:
    ```bash
    ./target/release/context_prism 
    # (Application usage details would be defined in src/main.rs and linked environment specific usage scripts.)
    ```