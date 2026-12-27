# Hi, I'm Muhammad Jawad Khan

I study cyber security and build security tools, mostly for Windows: C and x64 assembly, C++, Java and PHP.

## Featured project: [QuantumScan](https://github.com/mjk-sudo/QuantumScan)

A static scanner that finds public-key cryptography a quantum computer could break (RSA, DH, ECDH, ECDSA and others) inside compiled programs. It never runs the files it scans, and it shows the evidence and file offset behind every finding.

- C and MASM x64, with a C twin of each assembly routine to test against
- Untrusted files are read in a sandboxed worker process; the parsers are fuzzed
- Reports in HTML, JSON, CycloneDX CBOM and SARIF
- [Measured accuracy and known limits](https://github.com/mjk-sudo/QuantumScan/blob/main/docs/ACCURACY.md)

## Other projects

| Project | What it is | Built with |
|---|---|---|
| [H-I-P-S](https://github.com/mjk-sudo/H-I-P-S) | Host intrusion prevention: an endpoint agent with file, network and process monitoring, and a web console | Java, PHP, MySQL |
| [Cerberus](https://github.com/mjk-sudo/Cerberus-DevSecOps-Intelligence-Platform) | A web platform for managing security scans and vulnerabilities in CI/CD pipelines | PHP, MySQL, Java |
| [Sandbox-Analyzer](https://github.com/mjk-sudo/Sandbox-Analyzer) | A Windows file analyser: hashes, fuzzy hashing, Base64 detection, HTML reports | C++, Win32 |
| [secure-tools](https://github.com/mjk-sudo/secure-tools) | Encryption, hashing and steganography tools that run in the browser | JavaScript, HTML, CSS |

I use AI coding assistants in my work; the QuantumScan commits say where.
