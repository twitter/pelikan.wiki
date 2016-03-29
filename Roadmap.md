Details on this roadmap is subject to change. We want to provide a sense of where things are going, not a precise timeline.

1. Implement Redis client-server protocol parser/composer.
2. Add command processing and storage support for data structures such as hashes and sorted set.
3. Create a tutorial for writing a new cache-like service from scratch.
4. Provide standalone tools for command log (klog) analysis.
5. Design a new generation of cache protocol that supports features such as hot-key/congestion signaling, command-agnostic forwarding, data integrity verification / checksum, etc.
6. A proxy service, potentially refactoring ``twemproxy`` to be based on ccommon.
7. A high performance client, one for each backend included in this project.