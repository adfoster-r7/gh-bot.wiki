Welcome to the gh-bot wiki!


```mermaid
sequenceDiagram
    actor user;

    msfconsole->>+meterpreter: load core library
    meterpreter-->>-msfconsole: return success and list of available commands
```