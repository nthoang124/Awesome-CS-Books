# Google Classic BigTable, Spanner, and F1 Paper Notes

# BigTable

Bigtable is a distributed storage system for managing structured data that is designed to scale to a very large size: petabytes of data across thousands of commodity servers. Many projects at Google store data in Bigtable, including web indexing, Google Earth, and Google Finance.

Bigtable is built on several other pieces of Google infrastructure. Bigtable uses the distributed Google File System (GFS) to store log and data files. A Bigtable cluster typically operates in a shared pool of machines that run a wide variety of other distributed applications, and Bigtable processes often share the same machines with processes from other applications. Bigtable depends on a cluster management system for scheduling jobs, managing resources on shared machines, dealing with machine failures, and monitoring machine status.

## System Architecture

Bigtable consists of three major components: a library that is linked into every client, one master server, and many tablet servers.
Bigtable splits tables into tablets, each typically around 100–200 MB in size; once a tablet exceeds this range, it is split into smaller tablets or merged into larger ones. Each tablet server manages a set of tablets, handles read and write requests to the tablets that it has loaded, and splits tablets that have grown too large. Tablet servers can be dynamically added to (or removed from) a cluster to accommodate changes in workloads. Note that a tablet server does not actually store data permanently itself; rather, it acts as a proxy between Bigtable and GFS, where client data operations are indirectly routed to GFS through the tablet server. The master is responsible for assigning tablets to tablet servers, detecting the addition and expiration of tablet servers, balancing tablet-server load, and garbage collection of files in GFS. In addition, it handles schema changes such as table and column family creations. Note that the master does not store any tablets, serve any data, or provide tablet location information.
When clients need to read or write data, they communicate directly with tablet servers. Because clients do not rely on the master for tablet location information, most clients never communicate with the master, keeping the master lightly loaded in practice.
In summary, the master server is mainly responsible for: assigning tablets to tablet servers, detecting newly added or expired tablet servers, load-balancing tablet servers, and garbage-collecting files stored in GFS, as well as handling schema modifications such as creating tables and column families.

Bigtable also relies on a highly available and persistent distributed lock service called Chubby. A Chubby service consists of five active replicas, one of which is elected to be the master and actively serve requests. The replicas use the Paxos algorithm to maintain consistency. Chubby provides a namespace that consists of directories and small files; each directory or file can be used as a lock. A Chubby client must maintain a session with Chubby; if a client's session expires, it loses any locks and open handles.

## Storage Structure

Consider a table fragment from an example storing web pages:

![](https://ww1.sinaimg.cn/large/007rAy9hly1fzz6uqvl1kj30fd03sab1.jpg)

Bigtable maintains data in lexicographic order by row key. The row range for a table is dynamically partitioned. Each row range is called a "tablet," which is the unit of distribution and load balancing. Access control and both disk and memory accounting are performed at the column family level.

Each row name is a reversed URL. The `contents` column family holds the web page contents, and the `anchor` column family stores the text of any anchors that reference the page (Alex's note: if you are unfamiliar with HTML anchors, look it up on Google). CNN's home page is referenced by both the Sports Illustrated and MY-look home pages, so the row contains columns named `anchor:cnnsi.com` and `anchor:my.look.ca`. Each anchor link has only a single version (Alex's note: timestamps identify column versions; `t9` and `t8` identify the versions of the two anchor links, respectively), whereas the `contents` column has three versions, identified by timestamps `t3`, `t5`, and `t6`.

Different versions of data are indexed by timestamp. Bigtable timestamps are 64-bit integers.
They can be assigned by Bigtable, in which case they represent "real time" in microseconds/milliseconds, or explicitly assigned by client applications. Applications that need to avoid collisions must generate unique timestamps themselves. Different versions of a cell are stored in decreasing timestamp order, so that the most recent versions can always be read first. To make the management of versioned data less onerous, we support two per-column-family settings that tell Bigtable to garbage-collect cell versions automatically. The client can specify either that only the last *n* versions of a cell be kept, or that only new-enough versions be kept.

## Tablet Location

A three-level hierarchy analogous to that of a B+ tree is used to store tablet location information.

![](https://ww1.sinaimg.cn/large/007rAy9hly1fzz6uqvl1kj30fd03sab1.jpg)

The first level is a file stored in Chubby that contains the location of the root tablet. This Chubby file is part of the Chubby service; if Chubby becomes unavailable, the location of the root tablet is lost and the entire Bigtable becomes unavailable.
The second level is the root tablet itself. The root tablet is actually the first tablet of the `METADATA` table, storing the locations of all other tablets in the `METADATA` table. The root tablet is special: it is never split, ensuring that the location hierarchy has no more than three levels.
The third level consists of the other `METADATA` tablets, which together with the root tablet form the complete `METADATA` table. Each `METADATA` tablet contains the locations of a set of user tablets.

## GFS and SSTable

Tablet data is ultimately written to GFS, where its physical representation consists of a set of SSTable files. The figure below illustrates the basic read and write operations.

![](https://ww1.sinaimg.cn/large/007rAy9hly1fzz6uqvl1kj30fd03sab1.jpg)

An SSTable provides a persistent, ordered immutable map from keys to values, where both keys and values are arbitrary byte strings. Internally, each SSTable contains a sequence of blocks (typically each block is 64 KB in size, though this is configurable). A block index (stored at the end of the SSTable) is used to locate blocks; the index is loaded into memory when the SSTable is opened. A lookup can be performed with a single disk seek: we first find the appropriate block by performing a binary search in the in-memory index, and then read the appropriate block from disk. Optionally, an SSTable can be completely mapped into memory, eliminating the need for disk accesses altogether.

A cluster consists of a master server and tablet servers; the master assigns tablets to tablet servers, while actual data serving is handled entirely by tablet servers. However, do not mistakenly think that tablet servers actually store the persistent data themselves (aside from in-memory memtable data)—only GFS knows the physical locations of the data. When the master assigns a tablet to a tablet server, the tablet server receives the list of SSTable filenames belonging to that tablet, uses indexing mechanisms to determine which SSTable contains the requested data, and reads the SSTable data from GFS, where that SSTable may be distributed across several chunkservers.

# Todos

- https://www.jianshu.com/p/cbdf895f9019
- https://www.jianshu.com/p/a42dbbdf9706?utm_campaign=maleskine&utm_content=note&utm_medium=seo_notes&utm_source=recommendation
