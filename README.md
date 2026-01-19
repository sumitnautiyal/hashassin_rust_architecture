# Network Password Cracking with Hashassin Rainbow Tables

[![Language: Rust](https://img.shields.io/badge/Language-Rust-orange?logo=rust&logoColor=white)]()
[![Framework: Tokio](https://img.shields.io/badge/Async-Tokio-blue)]()
[![Domain: Network Security](https://img.shields.io/badge/Domain-Network%20Security-red)]()
[![Focus: Cryptography](https://img.shields.io/badge/Focus-Cryptography-yellow)]()
[![Project: Binghamton University](https://img.shields.io/badge/Project-Binghamton%20University-005B33)]()
[![Status: Academic Showcase](https://img.shields.io/badge/Status-Academic%20Showcase-lightgrey)]()

> **Course:** CS 515 — Systems Programming  
> **Institution:** Binghamton University (School of Computing)  
> **Author:** Sumit Nautiyal  
> **Instructor:** Dr. Jeremy Blackburn  
> **Date:** May 2025

**Hashassin** is a tool I architected to generate, hash, and crack passwords using rainbow tables. This project extends my previous cryptographic work by introducing a distributed architecture, allowing a central server to coordinate password cracking for multiple connected clients.

## Source Code Availability

> [!IMPORTANT]
> **Academic Integrity & Portfolio Status**
> This repository serves as a **technical showcase** and **architectural documentation** for a coursework project. To adhere to **Academic Integrity policies**, the full source code (`.rs` files) is not public. This documentation details the system architecture to demonstrate engineering rigor.

## What Hashassin Can Do

- **Password Generation:** Custom generator with configurable length and character sets.
- **Multi-Algorithm Support:** MD5, SHA-256, SHA3-512, and Scrypt.
- **Rainbow Tables:** Pre-computed chain generation to optimize lookup times.
- **Distributed Architecture:** Async server capable of handling concurrent client connections.
- **Parallel Processing:** Multi-threaded execution for maximized CPU utilization.
- **State Persistence:** Server-side caching to prevent redundant computations.

## Project Parts

The codebase is modularized into four crates:

- `hashassin-core`: Cryptographic primitives and rainbow table logic.
- `hashassin-server`: Async TCP server implementation.
- `hashassin-client`: Client-side CLI for job submission.
- `hashassin`: The unified command-line interface.

## Engineering Quality Standards

The system adheres to strict Rust quality gates:
- `cargo clippy` - Zero warnings (Strict linting).
- `cargo fmt` - Standardized code formatting.
- `cargo test` - Full unit test coverage (8/8 tests passing).
- `cargo doc` - Comprehensive internal documentation.

## System Validation

Since the source code is not public, these screenshots serve as verification of the system's functionality, code quality, and execution.

### 1. Code Quality & Testing
*The system passes all unit tests, strict linting (Clippy), and formatting checks.*

| Test Suite Execution | Linter & Formatter Checks |
| :---: | :---: |
| ![Cargo Test](images/image-1.png) | ![Clippy Check](images/image-10.png) |
| **Protocol Codec Tests** | **Documentation Generation** |
| ![Protocol Tests](images/image-2.png) | ![Cargo Doc](images/image-3.png) |

### 2. Server Runtime Execution
*Demonstration of the async server starting up, loading configuration, and accepting client connections.*

![Server Startup](images/image-5.png)
![Server Config](images/image-6.png)

### 3. Client-Server Operations
*The client successfully handshaking with the server, uploading a rainbow table, and receiving an acknowledgement.*

**Step 1: Uploading the Rainbow Table**
![Upload Command](images/image-7.png)

**Step 2: Requesting a Password Crack Job**
![Crack Request](images/image-8.png)

### 4. Results
*Successful recovery of plaintext passwords from the provided hashes.*

![Cracked Passwords Output](images/image-9.png)

## Building the Program

Build using Cargo:

```bash
# Build everything in optimized mode
cargo build --release

# Run the tool
cargo run --release -- [COMMAND] [OPTIONS]
```

## Command Examples

### Creating and Hashing Passwords

```bash
# Generate 1000 random 8-character passwords using 4 CPU cores
hashassin gen-passwords --chars 8 --num 1000 --threads 4 --out-file passwords.txt

# Create hash values from the passwords
hashassin gen-hashes --in-file passwords.txt --out-file hashes.bin --threads 4 --algorithm md5

# Look at the hash file in a readable format
hashassin dump-hashes --in-file hashes.bin
```

### Working with Rainbow Tables

```bash
# Create a rainbow table (a special structure for faster password cracking)
hashassin gen-rainbow-table --in-file passwords.txt --out-file rainbow.bin --num-links 5 --threads 4 --algorithm md5

# View the rainbow table in readable format
hashassin dump-rainbow-table --in-file rainbow.bin

# Crack passwords using your rainbow table
hashassin crack --in-file rainbow.bin --hashes hashes.bin --threads 4 --out-file cracked.txt
```

### Using the Server

```bash
# Start a server on your computer
hashassin server --bind 127.0.0.1 --port 2025 --compute-threads 4 --async-threads 2 --cache-size 10000000

# Send a rainbow table to the server
hashassin client upload --server 127.0.0.1:2025 --in-file rainbow.bin --name "my-rainbow-table"

# Ask the server to crack passwords for you
hashassin client crack --server 127.0.0.1:2025 --in-file hashes.bin --out-file cracked.txt
```

## What the Server Can Do

The server component I implemented features:

- **State Management:** Stores rainbow tables uploaded by clients.
- **Concurrency:** Handles multiple client requests simultaneously using async I/O.
- **Parallelism:** Utilizes multiple CPU cores for heavy computational cracking tasks.
- **Caching:** Remembers previously cracked passwords to minimize latency.
- **Efficiency:** Optimized network handling for high-throughput environments.

### Server Options

- `--bind`: IP address to bind (default: 127.0.0.1).
- `--port`: Network port (default: 2025).
- `--compute-threads`: CPU cores allocated for cracking (default: 1).
- `--async-threads`: Cores allocated for network I/O (default: 1).
- `--cache-size`: Memory allocated for the password cache (disabled by default).

## Client Capabilities

The client CLI I developed allows users to:

- Upload rainbow tables to a remote server.
- Dispatch password hash batches for distributed cracking.
- Export results to local files or stdout.

### Client Commands

#### Upload Command

```bash
hashassin client upload --server 127.0.0.1:2025 --in-file rainbow.bin --name "my-table"
```

**Options:**
- `--server`: Server address (like 127.0.0.1:2025)
- `--in-file`: The rainbow table file to upload
- `--name`: A name to give your rainbow table

#### Crack Command

```bash
hashassin client crack --server 127.0.0.1:2025 --in-file hashes.bin --out-file cracked.txt
```

**Options:**
- `--server`: Server address (like 127.0.0.1:2025)
- `--in-file`: File with hashes you want to crack
- `--out-file`: Where to save the results (if not specified, shows on screen)

## Custom Network Protocol

I architected a custom binary protocol using a **Type-Length-Value (TLV)** design pattern to ensure efficient, fragmentation-resistant communication over TCP.

### Protocol Design Patterns

- **Header-Body Separation:** Every request starts with a fixed-size header containing the `Command ID` and `Payload Length`.
- **Version Control:** Includes versioning bytes to allow for future protocol upgrades without breaking backward compatibility.
- **Buffered Decoding:** The client implements a state machine to buffer incoming bytes until the full payload size (advertised in the header) is received, preventing deserialization errors on fragmented streams.

### Command Structure

The system supports distinct binary message types for:

1.  **Upload:** Transmitting serialized rainbow tables with metadata.
2.  **Crack:** Submitting hash batches for distributed processing.
3.  **Result:** Asynchronous streaming of cracked credentials back to the client.

## Engineering Challenges & Solutions

During the development of this system, I solved several low-level systems challenges:

1. **Dead Code Elimination**: 

- **Issue:** The `StoredRainbowTable` struct contained unused fields. 
- **Solution:** I utilized Rust's compiler warnings (`dead_code` lint) to identify and remove redundant memory allocations, ensuring a leaner memory footprint for the server.

2. **Protocol Robustness**: 

- **Issue:** The client initially failed when processing truncated TCP packets. 
- **Solution:** I implemented a buffered reading strategy in the client's ``decode`` method to handle fragmented streams, significantly improving network stability.

3. **State Persistence**: 

- **Issue:** The server was stateless, losing uploaded rainbow tables between client sessions.
- **Solution:** I implemented a **thread-safe shared state architecture** using atomic reference counting and read-write locks. This allows the server to persist the rainbow table data in memory across distinct TCP connections, enabling a "upload once, crack many" workflow without race conditions.

### Test Results with Different Hash Algorithms

I conducted comprehensive testing with various hash algorithms to understand their performance characteristics:

| Hash Algorithm | Time to Crack | Passwords Cracked | Notes |
|----------------|---------------|-------------------|-------|
| MD5            | 1m31s         | 194               | Fastest, highest success rate |
| SHA-256        | 2m48s         | 110               | Moderate performance |
| SHA3-512       | <1s           | 0                 | No passwords cracked (High security) |
| Scrypt         | 3m37s         | 110               | Slowest due to memory-hard design |

The SHA3-512 test found no passwords, likely because the rainbow table didn't contain the right chains. This taught me about the probabilistic nature of rainbow tables and the trade-offs between table size and success rate.

### Engineering Insights

1. **Error Handling**: I gained practical experience implementing Rust's `Result` type for robust error propagation.

2. **Concurrency**: Implementing the server required careful management of thread safety and async runtime behaviors.

3. **Binary Protocols**: Designing the protocol taught me the intricacies of serializing and deserializing binary data streams.

4. **Testing Strategies**: I established a systematic testing methodology to validate network reliability and cracking accuracy.

## Performance

Check [PERFORMANCE.md](./PERFORMANCE.md) for detailed benchmarks.

**Summary:**

- Using more CPU cores scales password cracking linearly.
- The server maintains high throughput with up to 10 concurrent clients.
- Enabling a small cache (5-10MB) significantly improves response times for repeated queries.
- Different hash algorithms have dramatically different performance characteristics

## Tech Stack & Architecture

### **Tokio (Async Runtime)**
**Role:** Network I/O Orchestration
**Implementation:** I utilized Tokio’s event loop to manage thousands of concurrent TCP connections non-blocking. This ensures the server remains responsive to heartbeats and new connections even while heavy computation occurs on other threads.

### **Rayon (Data Parallelism)**
**Role:** CPU-Bound Hashing
**Implementation:** To prevent the async runtime from stalling, I offloaded the heavy SHA/MD5 hashing tasks to a dedicated Rayon thread pool. This effectively utilizes all available CPU cores for "work-stealing" parallelism, scaling linearly with hardware capabilities.

### **Serde (Serialization)**
**Role:** Configuration & Metadata
**Implementation:** Used for robust JSON serialization of non-binary data, such as server configuration files and complex CLI argument structures.

### **Stretto (Caching)**
**Role:** High-Performance Caching
**Implementation:** Integrated a concurrent, thread-safe cache with a "TinyLFU" admission policy. This stores successfully cracked hashes, allowing the system to return instant results for previously seen passwords without re-triggering the expensive cracking logic.

### **Clap & Tracing**
**Role:** UX & Observability
**Implementation:** Implemented structured, level-based logging (Tracing) to visualize distributed system events and a type-safe CLI interface (Clap) for robust argument parsing.

### Library Summary
Here is the breakdown of the libraries I used and their official sources:

| Library | Purpose | Source |
| :--- | :--- | :--- |
| **Tokio** | Async Runtime (Networking) | [crates.io/crates/tokio](https://crates.io/crates/tokio) |
| **Rayon** | Parallel Processing (Threads) | [crates.io/crates/rayon](https://crates.io/crates/rayon) |
| **Serde** | Serialization (JSON handling) | [crates.io/crates/serde](https://crates.io/crates/serde) |
| **Clap** | Command Line Argument Parsing | [crates.io/crates/clap](https://crates.io/crates/clap) |
| **Tracing** | Logging & Diagnostics | [crates.io/crates/tracing](https://crates.io/crates/tracing) |
| **Hex** | Hexadecimal Encoding | [crates.io/crates/hex](https://crates.io/crates/hex) |
| **Num** | Big Integer Math | [crates.io/crates/num](https://crates.io/crates/num) |
| **Stretto** | High-performance Caching | [crates.io/crates/stretto](https://crates.io/crates/stretto) |
| **Bon** | Builder Pattern Macros | [crates.io/crates/bon](https://crates.io/crates/bon) |

## References

- Rust Book: [https://doc.rust-lang.org/book/](https://doc.rust-lang.org/book/)
- Rust by Example: [https://doc.rust-lang.org/rust-by-example/](https://doc.rust-lang.org/rust-by-example/)
- Async Rust: [https://rust-lang.github.io/async-book/](https://rust-lang.github.io/async-book/)
- Tokio Tutorial: [https://tokio.rs/tokio/tutorial](https://tokio.rs/tokio/tutorial)
- Cryptography in Rust: [https://cryptography.rs/](https://cryptography.rs/) 

## Acknowledgments

I would like to thank the **Systems Programming** course instructors at **SUNY Binghamton** for providing the foundational knowledge and project requirements that inspired this architecture.

## License & Academic Integrity

This project was developed for educational purposes at SUNY Binghamton and is **maintained here solely as part of my professional portfolio.** It is **not to be used to circumvent academic integrity policies.** I have intentionally withheld the source code (`.rs` files) to prevent unauthorized use. Students currently enrolled in similar courses should develop their own implementations and must not copy or adapt this design for graded submissions. I am not responsible for any misuse of this documentation.