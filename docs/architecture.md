# sqm-autorate-rust — Modular Rate Controller Architecture

```mermaid
graph TB
    subgraph Probing["Latency Probing"]
        PS["Pinger Sender"] -->|"ICMP / Timestamps"| PR["Pinger Receiver"]
        PR -->|"PingReply"| BL["Baseliner"]
    end

    BL -->|"writes"| OWD[("OWD Baseline\nOWD Recent")]

    RS["Reflector\nSelector"] -.->|"reads"| OWD

    subgraph Control["Ratecontroller (Control Loop)"]
        direction TB
        STATS["Read Interface\nBytes"] --> CTX["Build\nRateContext"]
        CTX --> CALL["algorithm.calculate(&ctx)"]
        CALL --> APPLY["Apply Rates"]
    end

    OWD -->|"lock + read"| CTX

    CALL <-.->|"RateContext ➜ RateResult"| TRAIT

    subgraph TRAIT["trait RateAlgorithm"]
        direction LR
        EWMA["SqmEwma\n(Rust)"]
        LUA_ALGO["LuaAlgorithm\n(mlua)"]
        CAKE["CakeAutorate\n(Rust, future)"]
    end

    LUA_ALGO <-->|"mlua FFI"| LUA_SCRIPT[/"User Lua Script\nM.init() · M.calculate()"/]

    APPLY -->|"Netlink"| QDISC[["CAKE qdisc"]]

    classDef trait fill:#e8f4fd,stroke:#2196F3,stroke-width:2px
    classDef lua fill:#fff3e0,stroke:#FF9800,stroke-width:2px
    classDef future fill:#f5f5f5,stroke:#9e9e9e,stroke-width:1px,stroke-dasharray: 5 5
    classDef core fill:#e8f5e9,stroke:#4CAF50,stroke-width:2px

    class TRAIT trait
    class LUA_SCRIPT lua
    class CAKE future
    class Control core
```
