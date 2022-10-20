# Implementation Note
## Association

## Stream
### Stream State Diagram
#### v1.8.3
```mermaid
stateDiagram-v2
    Open --> Open: onInboundStreamReset()
    Open --> Closing: [readErr==nil] Close()
    Open --> Closed: [readErr!=nil] onInboundStreamReset()
    Closing --> Closed: Close()
```

> NOTE
>   * Not to be confused by the state at the datachannel layer
>   * onInboundStreamReset() is called by Association when it received OutgoingStreamResetRequest (reconfig).
>   * Data channel (DCEP in the datachannel package) will call Close() when ReadSCTP() returns an error to fulfill RFC 8831 Sec 6.7.

#### New (proposal)
```mermaid
stateDiagram-v2
    Open --> Closing: onInboundStreamReset()\nSet readErr to io.EOF
    Open --> Closed: Close()\nSet readErr to io.EOF\nSend OutgoingStreamResetRequest
    Closing --> Closed: Close()\nSend OutgoingStreamResetRequest\nDiscard pending user data
```

> NOTE
>   * onOutgoingStreamResetAcknowledged(): a callback made by association when a response to OutgoingStreamResetRequest has been received
>   * resetErr is always non-nil in Closing state
>   * onInboundStreamReset() is called by Association when it received OutgoingStreamResetRequest (reconfig).
>   * Data channel (DCEP in the datachannel package) will call Close() when ReadSCTP() returns an error to fulfill RFC 8831 Sec 6.7.


