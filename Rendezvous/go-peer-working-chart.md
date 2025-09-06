flowchart TD
    %% Client Side Components
    A[Client Host] --> B[RendezvousClient]
    B --> C[RendezvousPoint]
    
    %% Server Side Components
    D[Rendezvous Server Host] --> E[RendezvousService]
    E --> F[Database Storage]
    E --> G[RendezvousSync Services]
    
    %% Registration Flow
    subgraph "Registration Process"
        H[Client wants to register] --> I[Create REGISTER message]
        I --> J[Include: namespace, peer info, TTL, addresses]
        J --> K[Open stream to server with protocol '/rendezvous/1.0.0']
        K --> L[Send protobuf message via delimited writer]
        L --> M[Server validates registration]
        M --> N{Validation OK?}
        N -->|Yes| O[Store in database with expiry]
        N -->|No| P[Return error response]
        O --> Q[Notify sync services]
        Q --> R[Return success with actual TTL]
        P --> R
        R --> S[Client receives response]
        S --> T[Schedule re-registration before TTL expires]
    end
    
    %% Discovery Flow
    subgraph "Discovery Process"
        U[Client wants to discover] --> V[Create DISCOVER message]
        V --> W[Include: namespace, limit, cookie for pagination]
        W --> X[Open stream to server]
        X --> Y[Send discover request]
        Y --> Z[Server queries database for namespace]
        Z --> AA[Filter active registrations by expiry]
        AA --> BB[Apply pagination using cookie]
        BB --> CC[Return peer list + new cookie]
        CC --> DD[Client processes peer info]
        DD --> EE{More results needed?}
        EE -->|Yes| FF[Use returned cookie for next batch]
        FF --> Y
        EE -->|No| GG[Complete discovery]
    end
    
    %% Async Discovery Flow
    subgraph "Async Discovery"
        HH[Client starts async discovery] --> II[Open persistent stream]
        II --> JJ[Send initial discover request]
        JJ --> KK[Receive batch of peers]
        KK --> LL[Send peers to channel]
        LL --> MM{More peers available?}
        MM -->|Yes| NN[Request next batch with cookie]
        NN --> KK
        MM -->|No| OO[Wait with backoff]
        OO --> PP[Send new discover request]
        PP --> KK
        QQ[Context cancelled] --> RR[Close stream and channel]
    end
    
    %% Advertisement via Discovery Interface
    subgraph "Advertisement (Discovery Interface)"
        SS[Client calls Advertise] --> TT[Extract TTL from options]
        TT --> UU[Convert to seconds, default 2hr]
        UU --> VV[Call RendezvousPoint.Register]
        VV --> WW[Follow registration flow]
        WW --> XX[Return actual TTL duration]
    end
    
    %% Service Handler
    subgraph "Server Message Processing"
        YY[Incoming stream] --> ZZ[Read protobuf message]
        ZZ --> AAA{Message Type?}
        AAA -->|REGISTER| BBB[handleRegister]
        AAA -->|UNREGISTER| CCC[handleUnregister]
        AAA -->|DISCOVER| DDD[handleDiscover]
        AAA -->|DISCOVER_SUBSCRIBE| EEE[handleDiscoverSubscribe]
        
        BBB --> FFF[Validate namespace length < 256]
        FFF --> GGG[Validate peer address length < 2048]
        GGG --> HHH[Validate TTL <= 72hr]
        HHH --> III[Check registration limit < 1000]
        III --> JJJ[Store in database]
        
        DDD --> KKK[Validate discover limit <= 1000]
        KKK --> LLL[Query database with namespace]
        LLL --> MMM[Apply pagination]
        
        CCC --> NNN[Remove from database]
        
        EEE --> OOO[Setup subscription for real-time updates]
    end
    
    %% Sync Services
    subgraph "Synchronization Services"
        PPP[RendezvousSync Interface] --> QQQ[Register notification]
        PPP --> RRR[Unregister notification]
        SSS[RendezvousSyncSubscribable] --> TTT[Subscribe to namespace]
        UUU[RendezvousSyncClient] --> VVV[Receive real-time updates]
    end
    
    %% Data Storage
    subgraph "Database Layer"
        WWW[Registration Record] --> XXX[Peer ID + Addresses]
        XXX --> YYY[Namespace]
        YYY --> ZZZ[TTL + Expiry Time]
        ZZZ --> AAAA[Counter for ordering]
    end
    
    %% Protocol Details
    subgraph "Protocol Specifications"
        BBBB[Protocol ID: '/rendezvous/1.0.0']
        CCCC[Default TTL: 2 hours]
        DDDD[Max TTL: 72 hours]
        EEEE[Max namespace length: 256 bytes]
        FFFF[Max peer address length: 2048 bytes]
        GGGG[Max registrations per peer: 1000]
        HHHH[Max discover limit: 1000]
    end
    
    %% Connections
    C --> K
    B --> V
    B --> HH
    A --> SS
    
    style A fill:#e1f5fe
    style D fill:#f3e5f5
    style F fill:#fff3e0
    style G fill:#e8f5e8
