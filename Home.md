# pion/sctp Implementation Note
## Association

## Stream
### Stream State Diagram

```mermaid
stateDiagram-v2
    Open --> Open: onInboundStreamReset()
    Open --> Closing: [readErr==nil] Close()
    Open --> Closed: [readErr!=nil] onInboundStreamReset()
    Closing --> Closed: Close()
```
