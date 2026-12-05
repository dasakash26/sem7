# 8. Distributed file systems

The **Google File System (GFS)** stores a file in pieces called **chunks** across many machines. An application opens a pathname as usual. The GFS client finds the chunks and transfers the bytes directly with the servers that store them.

## Why Google designed GFS this way

- **Large files and long reads.** Multi-gigabyte files are common. Data-processing jobs typically read large ranges in sequence. GFS prioritizes **sustained bandwidth**, the rate at which an entire job can move data. It also supports small random reads.
- **Mostly append writes.** Programs typically add new data to the end of a file, often with several writers appending concurrently. GFS supports random overwrites, while its design favors appends and sequential access.
- **Component failures are routine.** If each of 1,000 machines fails about once every 1,000 days on average, the cluster sees about one machine failure per day. GFS runs on commodity Linux machines and builds in failure detection, replication and recovery.
- **Familiar interface.** Applications use a linked GFS client library for operations such as create, open, read, write, close and delete. Files have pathnames in a directory hierarchy. The interface is only partially POSIX-compatible and also offers operations such as record append.

**PYQ · 2025 CO5(i).** What design principles help GFS meet Google's large-scale data-processing needs?

## The client, master and chunkservers

| Component | What it does |
|---|---|
| **Client library** | Converts a file request into chunk requests. Finds replica locations through the master and transfers file bytes directly with chunkservers. |
| **Master** | Manages the directory namespace, access permissions, file-to-chunk mappings, replica placement, leases and repairs. |
| **Chunkserver** | Stores each local chunk replica as a Linux file and serves reads and writes. |

![GFS architecture showing separate control and data paths](assets/gfs-architecture-lecture.png)

*Thin arrows locate chunks and coordinate servers. The thick arrow carries the file bytes.*

- **One master with a cluster-wide view** can choose replica placement and coordinate repairs. Direct transfers and cached locations keep bulk data traffic off the master as the cluster grows.

### Chunks, handles and replicas

- **Chunk index.** A file is divided into **64 MB chunks**. The index is the chunk's position within that file, starting at zero.
- **Chunk handle.** The master assigns each chunk a unique, immutable **64-bit ID**. Chunkservers use this handle to identify the chunk.
- **Replicas.** Each chunk normally has **three copies** on different chunkservers. GFS can distribute, move or repair individual chunks, and several servers can serve different parts of the same file.
- **Why 64 MB?** A large chunk covers more of a sequential read. The client makes fewer location requests, can reuse a TCP connection longer, and the master stores fewer metadata entries.
- **Trade-offs.** Large chunks can cause fragmentation or concentrate traffic when many clients read the same chunk. GFS can add replicas to spread traffic for a hot chunk.

**PYQ · 2025 CO5(ii, vi).** How does GFS balance scalability and fault tolerance? How does chunk size affect performance and resource use?

## How the master remembers where data is

| Metadata kept in memory                                                | How the master recovers it                                                       |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| **File and chunk namespaces.** Directory entries and chunk identities. | Load the checkpoint and replay later operation-log records.                      |
| **File-to-chunk mappings.** Which handles make up each file, in order. | Load the checkpoint and replay later operation-log records.                      |
| **Replica locations.** Which chunkservers currently hold each handle.  | Poll the chunkservers at startup, then refresh the inventory through heartbeats. |

- **Operation log.** The master writes metadata changes to a persistent, replicated log before updating its in-memory state. The log orders changes such as creating a file or updating its chunk mapping.
- **Checkpoints.** The master periodically saves a snapshot of persistent metadata. Recovery loads the checkpoint and replays only newer log entries.
- **Heartbeats.** The master sends instructions and collects current state. Chunkservers report their identities, free space, chunk health and changes such as added or deleted replicas. This keeps location information current as machines fail, restart or join.
- **Compact metadata.** Filename-prefix compression and a small amount of metadata per chunk let the master keep this information in memory and scan it quickly for repair, rebalancing and garbage collection.

**PYQ · 2025 CO5(iv).** Where and how does the GFS master store metadata?

## Reading a file

1. **Find the chunk index and offset.** The client converts the starting file offset into a chunk index and an offset within that chunk.
2. **Look up the replica locations.** On a cache miss, the client sends the filename and chunk index to the master and gets back the chunk handle and replica locations. The master can include nearby chunks to save later lookups.
3. **Read directly from a chunkserver.** The client sends the handle and requested byte range to a nearby replica. If the server is unavailable or no longer has the chunk, the client can try another replica.
4. **Assemble the result.** If the read crosses a chunk boundary, the client fetches the next piece and combines the bytes in file order.

The GFS client caches **chunk locations**. For the streaming workload, it fetches file bytes from the chunkservers as needed.

### Worked example: a read reaches the next chunk

**Question.** Using 64 MB chunks, a client starts reading at 62 MB from the beginning of a file and asks for 6 MB. Which parts does it request?

**Solution.** The first chunk contains $64-62=2$ MB from the starting offset to its end. The remaining $6-2=4$ MB starts at the beginning of the second chunk.

**Result.** Read **2 MB at offset 62 MB in the first chunk**, then **4 MB at offset zero in the second chunk**.

## Writing a chunk

- **Mutation.** An operation that changes a chunk, such as a write or an append.
- **Primary and secondaries.** The master grants one replica a temporary **lease**, making it the primary for that chunk. All other replicas are secondaries. The primary assigns sequence numbers so every replica applies concurrent mutations in the same order.
- **Lease expiry.** The initial lease lasts **60 seconds** and can be extended through heartbeats while the chunk is active. Once the lease expires, the master can grant it to another replica.

![GFS write diagram showing the data and control flows](assets/gfs-write-flow-lecture.png)

*Thick arrows carry bytes through the pipeline. Thin arrows carry requests and replies. The steps below match the arrow numbers.*

1. **Client → master.** Ask which replica holds the lease and where the other replicas are.
2. **Master → client.** Return the primary and all secondary locations. The client can cache this reply.
3. **Client → replicas.** Push the bytes to all replicas, often through a pipeline. Each replica buffers the bytes and acknowledges receiving them. The pipeline can reach a secondary before the primary.
4. **Client → primary.** Once the replicas acknowledge receiving the data, ask the primary to apply the buffered write. The primary assigns a sequence number and applies the change locally.
5. **Primary → secondaries.** Forward the ordered mutation request. Each secondary applies its own buffered copy of the bytes in the primary's sequence order.
6. **Secondaries → primary.** Report whether the operation completed.
7. **Primary → client.** Report the outcome. The client can retry when a write fails.

**Who sends the mutation to the secondary?** The **client** supplies the bytes through the data pipeline. The **primary** sends the instruction to apply those bytes in a particular order.

**PYQ · 2025 CO5(vii).** How is a write operation performed in GFS?

## What readers can see

| Operation | What GFS guarantees |
|---|---|
| **Namespace change**, such as creating a file | The master makes the change atomic and uses its operation log to place namespace changes in a single order. |
| **Data mutation**, such as a chunk write | The primary orders mutations for its chunk. A region is **consistent** when reads from different replicas return the same bytes. A write that fails after only some replicas apply it can leave the region inconsistent. |
| **Record append** | GFS chooses the offset. On success, the record is written **at least once**. If an attempt wrote the record and the client retried, the record can appear more than once. Applications check for duplicates and inconsistent regions. |

**PYQ · 2025 CO5(v).** How do replication and consistency work in GFS, and what trade-offs affect availability and durability?

## Keeping the system available

### Replica placement and repair

![Copies of chunks distributed across two racks](assets/gfs-rack-placement.png)

*Squares of the same color represent copies of one chunk. Copies on another rack can remain available if one rack fails.*

- **Place copies across racks.** A rack failure can take down several chunkservers together. Spreading replicas across racks protects against this and distributes read traffic, at the cost of cross-rack traffic on writes.
- **Restore missing copies.** When a chunk falls below its target replica count, the master tells a chunkserver to copy it directly from a surviving replica.
- **Rebalance and relieve hotspots.** The master moves chunks away from heavily used servers and can add copies of an unusually popular chunk to spread its read traffic.

### Detect corruption and recover the master

- **Check blocks during reads.** A chunk is split into **64 KB blocks** for integrity checks. A **32-bit checksum** per block lets a chunkserver detect corrupted data. A healthy replica supplies the replacement bytes.
- **Restart quickly.** Master and chunkservers are designed to restore their state and restart quickly after a failure. An external service starts a replacement master, which uses replicated checkpoints and logs to recover the namespace and file-to-chunk mappings.
- **Serve reads during master downtime.** A shadow master can offer read-only access while the primary master is unavailable.

**PYQ · 2025 CO5(iii).** Which mechanisms let GFS handle hardware failures and minimize downtime?

### Garbage collection

1. **Hide the file.** On deletion, the master marks the file and hides it for **three days**, allowing recovery from an accidental deletion.
2. **Remove the metadata.** A later background scan removes the expired file's metadata. Its chunks are now orphaned if no file references them.
3. **Remove the replicas.** Chunkservers learn through heartbeats which orphaned replicas they can delete. Cleaning up in batches spreads the cost across the regular background scans.

## Distributed file caching and naming

- **Naming and transparency.** A pathname is a logical name that the system maps to stored objects. A location-transparent name can stay the same when a file migrates. A host-qualified name exposes the server. An immutable file keeps the same contents once created, so a cached copy of that version stays valid.
- **Cache placement.** Client memory gives the fastest repeat access. Client disk keeps a bigger cache across restarts. A server-side memory cache saves disk I/O, while each remote access still crosses the network. Blocks avoid fetching unused data. Read-ahead helps sequential reads, and write-back batches updates at the cost of delayed visibility and possible loss before flushing.
- **Cache consistency.** A client can validate a cached copy by checking a server version or change attribute, then discard or refresh a stale copy. Polling or validation at open costs messages but keeps the server from needing to notify every caching client on each write. A server that tracks caching clients can instead send invalidations or recall an outstanding delegation before another client performs a conflicting access.
- **NFSv4 example.** A client can use the server's change attribute to check whether a cached copy is stale. With a delegation, it can handle permitted operations locally. On a conflict the server can send `CB_RECALL`, and a client holding a write delegation flushes modified data as needed and returns the delegation.

```text
Client A caches a file under a delegation
    → Client B opens it with conflicting access
    → Server recalls A's delegation
    → A flushes any required writes and returns the delegation
```

**Caching and replication.** A cache saves transfer time for repeated access. Replicas also keep data available after a server fails. Once data is stored in several places, each design needs rules for which updates clients can see.

**Examples of distributed file services.** GFS, NFS, Andrew File System (AFS), and the file service in NetWare all provide access to files across machines. Their naming, sharing and cache behavior depend on the protocol.

## Course material

- [Google File System slides](sources/01_Google_File_System.pdf)
- [2025 past paper, CO5](../10_Past_Questions/sources/Distributed%20Computing%20sem%20paper.pdf)
- [NFSv4 cache validation and delegations, RFC 7530](https://www.rfc-editor.org/rfc/rfc7530.html#section-10)
