# Ethics Channel · information flow

How an anonymous report travels from the reporter's screen to the ethics committee. The content is **not stored**: it passes through the application and goes straight to the responsible group by email.

```mermaid
flowchart LR
    U["👤 Reporter"] -->|"report + attachments"| W["Channel page"]
    W --> API["Channel API<br/>validates and cleans attachments"]

    subgraph AWS["AWS"]
        DB[("DynamoDB<br/>only protocol and<br/>password hash")]
        PS["Parameter Store<br/>who receives"]
        SES["SES<br/>sends the email"]
    end

    API -->|"minimal record"| DB
    API -->|"looks up recipients"| PS
    API -->|"full report"| SES
    SES -->|"does not involve the committee"| C["📥 Ethics committee"]
    SES -->|"involves the committee<br/>or the board"| A["📥 Alternate group"]
    API -.->|"protocol and password"| U
```

- The report and attachments exist only **in memory** while being sent; after that, the only copy is the email.
- With the protocol and password, the reporter can come back and send follow-ups, which go to the same group.
