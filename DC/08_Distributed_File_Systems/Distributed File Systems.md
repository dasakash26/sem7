# 8. Distributed file systems

The supplied lecture uses the original **Google File System (GFS)** to show how one file can span many machines. A program works with a pathname. GFS finds the pieces of the file and sends the program to machines that hold them.

## Why Google designed GFS this way

Google’s workloads use very large files, often several gigabytes. Programs commonly scan large ranges or append new data at the end. GFS supports small files and small random reads, but the design favors high **sustained bandwidth**, meaning bytes transferred per second over a long job.

Failures are ordinary at this scale. If each of 1,000 machines fails once every 1,000 days on average, the cluster sees about one machine failure per day. The system therefore uses ordinary Linux machines and makes recovery part of daily operation.

GFS offers familiar operations such as create, open, read, write, close and delete. Files live in a directory hierarchy. The application uses a linked GFS client library and can use GFS-specific behavior such as record append.

## The client, master and chunkservers

![GFS architecture showing separate control and data paths](assets/gfs-architecture-lecture.png)

*Follow the thin arrows to find the data and the thick arrow to transfer it.*

- The **client library** works out which piece of the file the application needs.
- The **master** manages names, access permissions, placement, leases and repair. A single master can use its view of the whole cluster when choosing where chunks should go.
- **Chunkservers** store the bytes. Each copy of a chunk is an ordinary Linux file on a chunkserver.

GFS divides a file into **64 MB chunks**. Each chunk gets a unique, immutable **64-bit handle**. Normally three chunkservers store copies of each chunk. Splitting a file lets several machines handle different parts and lets GFS move or repair just the affected chunks. Replication lets another copy serve the same bytes if a machine fails.

Large chunks mean fewer records in the master’s memory and fewer trips to ask for locations. A client reading a long range can reuse a TCP connection. Large chunks can also lead to fragmentation or concentrate traffic when many clients want one chunk.

## How the master remembers where data is

| What the master keeps in memory | How it recovers the information |
|---|---|
| File and chunk names, including the directory namespace | Reload persistent metadata. |
| Which chunks make up each file | Reload persistent metadata. |
| Which chunkservers currently hold each replica | Ask the chunkservers at startup, then keep the answer current through heartbeats. |

The first two rows describe what the file *is*. The third describes where copies *are now*. A remembered address may be out of date after a disk fails or a machine leaves. Asking the chunkservers gives the master a current inventory.

The master records metadata changes in a replicated **operation log** before updating its in-memory state. A **checkpoint** saves a copy of that metadata so recovery can load it and replay only the later log records. Compact records and prefix compression of filenames save memory. The master can scan this information to balance load, replace missing copies and find data ready for deletion.

The master also sends instructions and collects state through **heartbeats**. A chunkserver identifies itself and reports details such as free space, chunk health, added replicas or completed deletions.

## Reading a file

Suppose the application asks for some bytes starting at a file offset. The client first works out which chunk contains that byte and how far it lies into the chunk.

1. If the location is not cached, the client sends the file name and chunk index to the master. The master returns the chunk handle and replica locations. It may return locations for several nearby chunks at once.
2. The client uses the handle and the desired byte range to read directly from a chunkserver. If the copy is unavailable, it can try another replica.
3. If the read spans a boundary, the client fetches the next chunk and joins the pieces in file order.

### Worked example: a read reaches the next chunk

**Question.** Using 64 MB chunks, a client starts reading at 62 MB from the beginning of a file and asks for 6 MB. Which parts does it request?

**Solution.** There are $64-62=2$ MB left in the first chunk. The rest of the read is $6-2=4$ MB, starting at the beginning of the next chunk. The client uses the appropriate handle and byte range for each part.

**Result.** Read **2 MB at offset 62 MB in the first chunk**, then **4 MB at offset zero in the next chunk**.

The client caches **where chunks are**. The lecture’s streaming design does not depend on client-side caching of file contents.

## Writing a chunk

A **mutation** changes a chunk, for example by writing or appending to it. The master grants a temporary **lease** to one replica, making it the chunk’s **primary**. The others are **secondaries**. The primary chooses the order of changes for that chunk. The lease starts at 60 seconds, can be extended through heartbeat messages, and can be reassigned after expiry.

![GFS write diagram showing the data and control flows](assets/gfs-write-flow-lecture.png)

*Follow the thick path for the bytes and the numbered control arrows for the write requests and replies.*

1. **Find the replicas.** The client asks the master which replica is primary and where the secondaries are.
2. **Send the bytes.** The client pushes the data to the replicas. Each stores it temporarily in its buffer and acknowledges receipt. The data can travel through the replicas in a pipeline.
3. **Order the write.** Once the replicas have received the bytes, the client asks the primary to apply the write. The primary picks a sequence number and applies the change.
4. **Apply the same order everywhere.** The primary sends the ordered write request to the secondaries. They apply their buffered data in that order and report back. The primary sends the result to the client. The client can retry a failed operation.

The client supplies the bytes to the non-primary chunkservers. The primary supplies the instruction that tells them which buffered change to apply and in what order.

The handwritten write walkthrough uses conflicting wording about acknowledgements and the master’s log. The sequence above follows the numbered write diagram and the lecture’s metadata section. The master’s log orders namespace and metadata changes. The primary orders ordinary data mutations to its own chunk.

## What readers can see

The single master orders namespace changes and makes them **atomic**. A data region is **consistent** if clients reading it from different replicas see the same bytes. This can be harder to guarantee when several clients change data or a write fails partway through.

With **record append**, the system chooses the append location. A successful append writes the record at least once, so a retry can leave more than one copy. Applications have to check what they read for repeated records or inconsistent regions.

## Keeping the system available

| Problem | How GFS handles it |
|---|---|
| A server or rack fails | Place chunk copies across machines and racks. This also spreads read traffic and uses bandwidth from multiple racks. |
| Too few copies remain | The master tells a chunkserver to copy the chunk from a surviving replica. |
| Storage becomes uneven | Move chunks from heavily used servers to less used ones. |
| One chunk receives unusually heavy traffic | Add replicas for that chunk so more servers can serve requests. |
| A disk block is damaged | Check a 32-bit checksum for each 64 KB block. The checksum detects the damage and another replica can supply the data. |
| The master fails | Use replicated logs and checkpoints to recover. Infrastructure outside GFS starts the replacement. A shadow master can provide read-only access. |

**Deleting files.** The master first hides the file for three days. A later scan removes its metadata. Chunkservers learn through heartbeats which orphaned chunks they can delete. This lets GFS batch cleanup and gives users a chance to recover accidental deletions.

## Course material

[Google File System lecture](sources/01_Google_File_System.pdf)
