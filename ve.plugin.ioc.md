# IOC extractor

Collects indicators of compromise from a binary and saves them for your threat-intelligence tools.

- **Network:** URLs, domains, IPv4/IPv6 addresses, e-mail addresses, Tor (`.onion`) addresses and user agents. Common benign infrastructure (Microsoft, certificate authorities, schema URLs) is marked, not dropped.
- **Host:** Windows and Unix paths, named pipes, mutex-like names, registry keys.
- **Other:** MD5/SHA-1/SHA-256 hashes and Bitcoin, Ethereum and Monero wallets.

Every indicator lists where it was found. The result can be copied or saved as **CSV**, **JSON** or a **STIX 2.1** bundle.

Permissions: read the binary, read the analysis. No network, no files.
