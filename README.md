# fusion-hub

A modular framework for synchronizing user input, system capabilities, and complex data processing tasks across varied interfaces.

Fusion-Hub is a comprehensive system designed to act as a central nexus for handling diverse interaction modalities, system capabilities, and complex computational workflows. It provides a modular architecture for synchronizing internal states, managing system processes, implementing data handling protocols, and processing inputs across various interfaces (UI, command-line, APIs).

## Features

*   **Unified Data Synchronization:** Manages the flow and synchronization of user input, system states, and complex processed data using dedicated configuration and data files (`data_analysis.json`, `es_translations.json`).
*   **System & Capability Handling:** Incorporates modules for handling system features, agent capabilities, endpoint registration, and capability hosting (`capability_host.rs`, `endpoint_registry.rs`).
*   **Action & Interaction Processing:** Provides frameworks for executing actions, manipulating UI elements (`drag_executor.rs`, `render_interface_panel.rs`), and handling specific input capture (e.g., `x11_input_capture.rs`, `clipboard_handler.rs`).
*   **Complex Task Processing:** Includes modules for deep data processing, graph analysis (`graph_processing.rs`, `beam_search.rs`), molecular geometry computation (`molecular_geometry.rs`), and file search tooling.
*   **Communication & Network Protocols:** Facilitates multi-threaded execution and diverse communication methods, including SSE parsing, rate limiting, and secure authentication/signing mechanisms.
*   **Service Architecture:** Features a robust service controller, plugin loading, and layered error handling for consistent operation (`plugin_loader.rs`, `service_controller.rs`, `api_error.rs`).
*   **Tooling & Utilities:** Includes specialized tools for shell interaction (`shell_value.rs`), error logging (`sct_codelist_tool.rs`), dependency management, and state hashing (`snapshot_hasher.json`).

## Core Modules

Fusion-Hub is structured around various specialized modules designed for specific domain functions:

*   **Data Handling:** Features for JSON-based data management, translation (ES), and specialized data analysis algorithms.
*   **System Interfaces:** Components handling input capture, rendering interfaces, and command execution.
*   **Backend & Logic:** Core controllers, dependency managers, API error management, and state verification logic.
*   **Computation:** Modules dedicated to graph processing, search algorithms, and mathematical modeling (molecular geometry).
*   **Communication Layers:** Handlers for endpoints, streaming data (SSE), and rate-limited client interactions.

## Setup and Installation

Fusion-Hub is written primarily in Rust, enabling high performance and modular development.

### Prerequisites

*   Rust toolchain (stable recommended)
*   Cargo (built with Rust)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/jmorenoeoeo/fusion-hub.git
    cd fusion-hub
    ```

2.  Build the project:
    ```bash
    cargo build
    ```

3.  Run tests (verifies operational integrity):
    ```bash
    cargo test
    ```

## Usage

While detailed usage examples reside in specific module implementations, the overarching goal of Fusion-Hub is to instantiate the core components—starting with the **Capability Host** and the **Service Controller**—to establish system context. Subsequent components link via the **Plugin Loader** and the **Dispatch Route** to handle input, synchronize state, perform necessary calculations (such as complex data processing or beam search), and execute physical actions.