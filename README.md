# system-crucible

An automated pipeline for configuring, benchmarking, and validating complex system setups and hardware integrations.

**system-crucible** is a powerful collection of scripts, configuration files, and Docker setups designed to create a reproducible and thoroughly verified environment for advanced hardware interactions and system management. It orchestrates complex workflows required for setup, deployment, performance benchmarking, and verification of integrated systems.

## Features

*   **Automated System Setup:** Use comprehensive scripts to handle complex initialization, configuration files, and dependency installations.
*   **Hardware Integration Tests:** Includes specific test scripts for hardware benchmarks (e.g., SPDK verification, QEMU snapshot management) and checks.
*   **System Verification & Benchmarking:** Executes deep validation checks, smoke tests, and benchmark reproducibility routines against the configured system.
*   **Deployment Orchestration:** Provides pipelines for deployment actions and configuration manifests using Rust, Go, and standard shell scripting.
*   **Rigorous Validation:** Employs checks for consistency and correctness, including script reviews and commit message validation, ensuring reproducible results at every step.
*   **Execution Workflow:** Designed to orchestrate sequences involving deployment, artifact processing, state management (Fwtpm), and integrity checks.

## Getting Started

### Prerequisites

This project requires a system with the necessary prerequisites installed, ideally running on a host capable of running virtual machines (e.g., utilizing QEMU). Ensure all required build tools (Rust, Go toolchain, Docker) are installed before setting up the environment.

### Setup Instructions

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/thegreatmolly529/system-crucible.git
    cd system-crucible
    ```

2.  **Environment Setup:**
    Execute the main setup script to initialize the virtual environment and necessary build artifacts.
    ```bash
    ./setup.bash
    ```

3.  **Hardware and Configuration Initialization:**
    Configure hardware setup elements and manifest definitions.
    ```bash
    ./glnc_install.bash
    ./flash_sd.sh
    # Execute specific system setup commands
    ./system_setup.sh
    ```

4.  **System Execution Pipeline:**
    Run the main pipeline commands for full configuration and testing.
    ```bash
    ./sync_calling_cards.sh
    ./atlas_deployment.bash
    ./run.bash
    ```

### Pipeline Execution Workflow

The core system execution leverages scripted sequences designed for end-to-end verification:

1.  **Initial Setup:** Configure environments (OS, dependency installation, configuration).
2.  **Deployment/Artifact Management:** Handle deployment of images and artifact publishing.
3.  **System Behavioral Testing:** Execute suites of tests focusing on hardware interactions (`spdk_vhost_blk_test.sh`), system integrity (`genesis_verify_v2.sh`), and shell behaviors (`shell_behavior_tests.sh`).
4.  **Benchmarking Phase:** Replicate and validate performance metrics, using tools like `benchmark_reproduce.sh`.
5.  **Final Review:** Run comprehensive integrity and cross-check scripts, ensuring the system meets established standards and configuration goals.

### Example Test Scripts

Specific functional tests can be run independently:

*   **Benchmark Verification:** `./benchmark_reproduce.sh`
*   **System Integrity Check:** `./genesis_verify_v2.sh`
*   **Hardware Checks:** `./scripts/fwtpm_check.sh`
*   **Deployment Rollback/Integrity:** `./origin-crosscheck.sh`
*   **Smoke Testing:** `./smoke_test.sh`