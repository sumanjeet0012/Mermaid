graph TB
    subgraph "Initialization Phase"
        A[Start Go Peer] --> B[Create libp2p.Host]
        B --> C[Configure Transports]
        C --> D[Setup Identity crypto.PrivKey]
        D --> E[Initialize Peer Routing]
        E --> F[Setup Rendezvous Client]
    end

    subgraph "Transport Layer Configuration"
        C --> C1[QUIC Transport]
        C --> C2[WebTransport]
        C --> C3[TCP Transport]
        C --> C4[WebRTC Transport]
        
        C1 --> C1A["multiaddr.Multiaddr<br/>e.g. /ip4/x.x.x.x/udp/port/quic-v1"]
        C2 --> C2A["multiaddr.Multiaddr<br/>e.g. /ip4/x.x.x.x/udp/port/webrtc/certhash/..."]
        C3 --> C3A["multiaddr.Multiaddr<br/>e.g. /ip4/x.x.x.x/tcp/port"]
        C4 --> C4A["multiaddr.Multiaddr<br/>e.g. /ip4/x.x.x.x/tcp/port/p2p-webrtc-direct"]
    end

    subgraph "Peer Discovery & Routing"
        F --> G[Bootstrap Nodes Connection]
        G --> H["Connect to bootstrap.libp2p.io<br/>[]peer.AddrInfo"]
        H --> I[DHT Client Setup]
        I --> J["kad-dht routing.Routing"]
        J --> K[Peer Advertising via Rendezvous]
        K --> L["Advertise('universal-connectivity')<br/>rendezvous.DiscoveryServiceType"]
    end

    subgraph "GossipSub Setup"
        L --> M[Create GossipSub Instance]
        M --> N["pubsub.PubSub with GossipSub router"]
        N --> O["Subscribe to Topic<br/>*pubsub.Topic"]
        O --> P["Topic: 'universal-connectivity'<br/>*pubsub.Subscription"]
    end

    subgraph "Message Processing Loop"
        P --> Q[Listen for Messages]
        Q --> R["Receive pubsub.Message"]
        R --> S["Extract Message Data<br/>[]byte (JSON payload)"]
        S --> T["Parse Chat Message<br/>struct{From: peer.ID, Message: string, Timestamp: time.Time}"]
        T --> U[Display Message]
        U --> Q
    end

    subgraph "Message Publishing"
        V[User Input] --> W["Create Message Struct<br/>ChatMessage{From: host.ID(), Message: string, Timestamp: time.Now()}"]
        W --> X["JSON Marshal to []byte"]
        X --> Y["Publish to Topic<br/>topic.Publish(ctx, []byte)"]
        Y --> Z[GossipSub Propagation]
        Z --> AA["Broadcast to Peers<br/>network.Stream via various transports"]
    end

    subgraph "Connection Management"
        BB[Incoming Connections] --> CC["network.Conn with multiaddr.Multiaddr"]
        CC --> DD["Peer Handshake<br/>crypto.PubKey exchange"]
        DD --> EE["Establish secure.SecureConn"]
        EE --> FF["Add to Peerstore<br/>peerstore.Peerstore"]
        FF --> GG["Notify ConnectionGater<br/>connmgr.ConnManager"]
    end

    subgraph "Data Types Summary for Python Interop"
        HH["Key Data Types:<br/>
        - peer.ID: string (base58btc encoded)<br/>
        - multiaddr.Multiaddr: string format<br/>
        - pubsub.Message: {Data: []byte, From: peer.ID, Topic: string}<br/>
        - ChatMessage: {From: string, Message: string, Timestamp: string}<br/>
        - network.Stream: bidirectional byte stream<br/>
        - crypto.PrivKey: Ed25519 or RSA private key<br/>
        - crypto.PubKey: corresponding public key"]
    end

    subgraph "Wire Protocol Format"
        II["Protocol Buffers (protobuf):<br/>
        - GossipSub messages: pb.Message<br/>
        - DHT queries: pb.Message with specific types<br/>
        - Identify protocol: pb.Identify<br/>
        - Stream multiplexing: yamux or mplex frames"]
    end

    %% Connections between subgraphs
    AA -.-> R
    EE --> P
    GG --> M
    
    %% Styling
    classDef dataType fill:#e1f5fe
    classDef protocol fill:#f3e5f5
    classDef transport fill:#e8f5e8
    
    class S,T,W,X,HH dataType
    class N,O,J,DD protocol
    class C1A,C2A,C3A,C4A transport
