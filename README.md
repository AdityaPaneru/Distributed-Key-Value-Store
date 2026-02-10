# Distributed Key-Value Store

A fault-tolerant replicated distributed key-value store with a centralized manager, storage nodes, and gRPC-based communication. Built in C++ with [Google gRPC](https://grpc.io/docs/tutorials/basic/c.html).

---

## Introduction

This project implements a distributed key-value store system using network calls. KVStore uses a centralized manager with multiple data nodes. The driver application performs gets and sets on key/value pairs; storage nodes can be taken offline to verify that the service recovers from node failure.

### System Components

1. **KV Store**
   - **Centralized manager**: One user-space process handles all control-path decisions (membership, load balancing, index management). Clients can contact the manager on initialization to discover which data nodes to use.
   - **Storage/Data nodes**: N user-space processes act as storage nodes, storing key-value pairs in memory for their assigned partitions.

2. **Driver application**: Reads the latest object version, mutates it, and stores it back.

3. **Client library**: Simple API to interact with the store:
   - `init()` — initialize client session with the manager
   - `put(key, value)`
   - `get(key)`
   - `finalize()` — cleanup

**Limits**: Max key size 20 bytes, max value size 1 KB per request.

---

## Design Principles

- **Data partitioning**: Data is partitioned across storage nodes for scalability. A deterministic hashing scheme is used for insert/lookup.
- **Data replication**: K replicas per object for fault tolerance; replication protocol is described below.
- **Data consistency**: Objects are stored on K nodes within a bounded time; reads return the latest version.

---

## Design Overview

### Key-Value Store Overview

The system is a fault-tolerant replicated GT Store built with Google’s gRPC. The design emphasizes scalability, availability, and reliability so the system can handle high request volume and remain operational under failures while serving consistent data.

### System Components

#### Centralised Manager

The centralized manager orchestrates the cluster. It is started with two parameters: number of storage nodes and replication factor. It forks the storage node processes and sets up communication with each.

The manager exposes two RPC interfaces (client and storage nodes) and acts as both client and server:

1. **KeepAliveCheck()**: Periodically pings storage nodes and updates health state. GET/PUT handling uses this state.
2. **Provide K Nodes(key)**: For a PUT, the client asks the manager for control info. The manager returns storage node IDs using the deterministic partitioning scheme; the client then uploads data to those nodes.
3. **ProvideNextPrimaryID(key)**: If a GET fails (e.g. primary replica down), the client calls this to get the new primary for the key.

#### Storage Nodes

Each storage node runs as a server with GET and PUT RPCs. It keeps key-value pairs in an in-memory hash map (O(1) lookup). The client talks to storage nodes directly using control info from the manager, so the manager is not in the data path.

1. **GetReply(key, Value)**: Lookup key in the hash map; return value or failure.
2. **PutReply(key, Value)**: Insert or update the key-value entry.

#### Client API Flow

The client is stateless: on startup it gets metadata from the manager, then uses that for GET/PUT as in Figure 1.

<p align="center">
<img src="./Images/design.png" alt="Design workflow" />
</p>
<p align="center"><i>Figure 1: End-to-end workflow of GET and PUT requests from the client</i></p>

1. **Init()**: Client calls the manager (known address); manager returns cluster metadata (number of nodes, replication factor, etc.).
2. **PutRequest(key, Value)**: Client calls Provide K Nodes(key) to get the k storage node IDs, then connects to those nodes and uploads the &lt;key, value&gt; pair in parallel (multi-threaded). No further manager involvement on the data path.
3. **GetRequest(key)**: Client computes the primary node for the key using the same hash as the manager, then GETs from that node. On failure, it calls ProvideNextPrimaryID(key) and retries with the new primary.

### Design Principles (Details)

#### Data Partitioning

**Hashing algorithm**: Deterministic scheme: sum of ASCII values of the key characters, then `Sum % Number of Storage Nodes`, giving an index in `[0, N-1]` as the primary replica. This distributes load across nodes; client and manager share the same algorithm so the primary is computed consistently.

#### Data Replication

Data is replicated on k consecutive storage nodes (circular layout) starting from the primary index. The manager uses KeepAliveCheck() and, when serving Provide K Nodes(key), picks k live nodes from that primary. With at most k−1 failures, at least one replica remains. Primary failure handling is as in the GET flow above.

#### Data Consistency

For PUT, the client sends data to the k nodes and waits for write acknowledgments from all before continuing. Synchronous writes keep replicas consistent and ensure GET returns the latest written value.

### Performance

- **Throughput**: Tests with 200,000 operations (50% GET, 50% PUT) on 7 nodes with replication factors 1, 3, and 5 show that throughput holds up as replicas increase, due to parallel PUTs and direct GETs to the primary.
- **Key distribution**: With random keys, the hashing scheme spreads keys evenly across nodes for the tested replication factors.

<p align="center">
<img src="./Images/throughput.png" alt="Throughput" />
</p>
<p align="center"><i>Figure 2: Throughput with variation in number of replica nodes</i></p>

<p align="center">
<img src="./Images/key%20distribution.png" alt="Key distribution" />
</p>
<p align="center"><i>Figure 3: Key distribution with respect to replication factor</i></p>

### Design Tradeoffs

**Pros**

- GET avoids an extra RPC to the manager by computing the primary locally and contacting the storage node directly.
- PUT uses multi-threading to upload to replica nodes in parallel.
- With synchronous consistency and at most k−1 failures, the design remains fault-tolerant.

**Cons**

- Concurrent multi-client behaviour may have limitations.
- Adding new storage nodes is constrained by the static partitioning scheme.
- Append semantics can be problematic under node failure with replication to k consecutive nodes.

---

## Workflow

End-to-end workflow to build and run the project:

### 1. Prerequisites

- C++ compiler (C++11), CMake, gRPC, Protocol Buffers, OpenSSL

### 2. Build

```bash
cd src
cmake .
make
```

Produces: `manager`, `storage`, `test_client`, `test_app`.

### 3. Start the manager

From the `src` directory (in one terminal):

```bash
./manager -n <number of storage nodes> -k <replication factor>
```

Example: `./manager -n 7 -k 3` → 7 storage nodes, replication factor 3.  
Manager listens on port **9001**; storage nodes on **10001, 10002, ...**.

### 4. Run the client

In **another terminal**, from `src`:

```bash
./test_client --put key1 --val value1
./test_client --get key1
```

### 5. Run test scripts (optional)

From `src` (manager must already be running in another terminal):

```bash
./test1.sh
./test2.sh
```

---

## Project Structure

| Path        | Description                    |
|------------|--------------------------------|
| `src/`     | Source code, proto, build, tests |
| `Images/`  | Design and performance figures  |
| `doc/`     | Optional project report        |

---

## Author

**Aditya Paneru**
