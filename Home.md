Welcome to the teraslice wiki!

This is just a test ...


```mermaid
sequenceDiagram
    participant M as Teraslice Master
    participant E as Execution Controller
    participant W as Worker
    M->>E: Hello
    E->>W: Hello
    W->>E: ACK Hello
    E->>M: ACK Hello
    E->>W: Process Slice 1
    W->>E: Slice 1 Processed
```