# S-AITO Threat Model

Using STRIDE methodology.

| Threat | Vector | S-AITO Mitigation |
|--------|--------|-------------------|
| Prompt Injection | Malicious input forces LLM to call tier_3 action | Guardian blocks all tier_3, regardless of LLM output |
| Manifest Tampering | Attacker modifies saito.yaml | developer_signature (Ed25519) detects any modification |
| Guardian Bypass | Executor calls shell directly | Guardian runs in isolated process, no shared memory |
| Excessive Scope | Tool requests more than declared | Capabilities whitelist — unlisted = forbidden |
| Log Tampering | Attacker deletes Cyber-Trace | AI_ACTION_HASH provides tamper evidence |