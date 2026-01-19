# Hashassin Performance Benchmarks

## Source Code Availability

> [!IMPORTANT]
> **Academic Integrity & Portfolio Status**
> This repository serves as a **technical showcase** and **architectural documentation** for a coursework project. To adhere to **Academic Integrity policies**, the full source code (`.rs` files) is not public. This documentation details the system architecture to demonstrate engineering rigor.

---

This document details the performance characteristics of the Hashassin password cracking system, focusing on the distributed server component I architected.

## Real-World Benchmarks

I conducted comprehensive testing with various hash algorithms to evaluate real-world throughput.

| Hash Algorithm | Time to Crack | Passwords Cracked | Success Rate |
|----------------|---------------|-------------------|--------------|
| **MD5** | 1m 31s        | 194/1000          | 19.4%        |
| **SHA-256** | 2m 48s        | 110/1000          | 11.0%        |
| **Scrypt** | 3m 37s        | 110/1000          | 11.0%        |
| **SHA3-512** | <1s           | 0/1000            | 0.0%         |

**Analysis of Results:**
- **MD5:** As expected, the weakest algorithm yielded the fastest crack times and highest success rate.
- **Scrypt vs SHA-256:** Both showed identical success rates, but Scrypt took ~29% longer. This validates Scrypt's design as a "memory-hard" function intended to resist brute-force attacks.
- **SHA3-512:** My configuration cracked 0 passwords, demonstrating the algorithm's high collision resistance and the need for significantly larger rainbow tables for this complexity.

### Test Configuration
- **Dataset:** 1000 passwords, 5 chain links
- **Server Resources:** 4 Compute Threads, 2 Async Threads
- **Hardware:** MacOS, 8-Core Processor

## Performance Factors

Through my testing, I identified several critical factors affecting system throughput:

### 1. Hash Algorithm Complexity
The algorithm choice is the primary bottleneck:
- **MD5:** Fastest / Lowest Security (Baseline)
- **SHA-256:** ~1.8x slower than MD5
- **Scrypt:** ~2.4x slower than MD5 (CPU & Memory intensive)

### 2. Resource Scaling
- **CPU:** Usage scaled linearly with the number of `compute_threads`.
- **Memory:** Usage was dominated by the rainbow table size rather than the active connection count.
- **Concurrency:** The server handled multiple clients efficiently, though I observed a slight latency increase per request as client count scaled.

### 3. Network Protocol
- **State Management:** The stateful design (persisting tables) reduced bandwidth usage for repeat clients but increased server memory pressure.
- **Error Handling:** Robust handling of truncated data was essential for maintaining high throughput without dropping connections.

## Engineering Insights

### 1. Theoretical vs. Actual Performance
I observed a divergence between theoretical estimates and measured reality:

| Metric | Theoretical | Measured | Variance |
|--------|-------------|----------|----------|
| MD5 Cracking | 45s | 91s | 2.0x slower |
| SHA-256 Cracking | 72s | 168s | 2.3x slower |

**Insight:** This variance highlights the overhead of the async runtime context switching and network I/O, which purely algorithmic estimates often overlook.

### 2. Optimization Recommendations
Based on my data, I recommend the following production configurations:
* **Compute Threads:** Match the physical core count.
* **Async Threads:** 2-4 threads are sufficient to saturate the network link.
* **Caching:** Enabling the Stretto cache (10MB+) significantly reduces redundant work in multi-client scenarios.

## Conclusion

My testing confirms that the Hashassin architecture effectively balances concurrency (via Tokio) and raw compute (via Rayon). The performance trade-offs align with cryptographic theory, validating the system's design for distributed password recovery.