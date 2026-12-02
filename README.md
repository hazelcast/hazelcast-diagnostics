# Hazelcast Diagnostics Analyzer

`hz_diag_parser.py` reads a folder of Hazelcast diagnostics files, from one member or a whole cluster, and builds
**one interactive HTML report**. It also reads what else is in the folder: the members' logs and GC logs, the
clients' diagnostics and logs, thread dumps and heap dumps.

The report is a single self-contained file. The data is embedded and compressed, so the report works offline in
any current browser and can be attached to a ticket or sent by mail.

- Python 3.6 or later, nothing else to install.
- Diagnostics files, member logs and GC logs, plain or `.gz`, from any number of members and over several days.
- Logs exported from a log platform as a CSV file (Splunk, Kibana, Grafana, CloudWatch...), newest first or not.
- Jet jobs from their metrics: executions and restarts, items per second, full input queues, watermark latency.
- `Partition updates are diverged!` in the member logs: on every time chart, on both Overviews and in the console.
- Clients' diagnostics and logs, kept apart from the members. Thread dumps and heap dumps, on the same timeline.
- Charts you can zoom, filter by member and search. Measure mode gives the amount that went through any time span.
- Light and dark themes. Works on a phone.

See [`examples/sample-report.html`](examples/sample-report.html) for a report on a synthetic three-member cluster.

## Quick start

```bash
python3 hz_diag_parser.py /path/to/diagnostics out/
open out/report.html            # or xdg-open on Linux, or double-click the file
```

The input folder is searched recursively. Files that are neither diagnostics, member or client logs, GC logs, thread
dumps nor heap dumps are skipped and listed. The console prints a summary with the members, the time range, stuck
threads, saturated executors, slow operations, OutOfMemoryErrors (the JVM's and the native ones), failed starts, CP
Subsystem resets, GC pauses, the dumps and more.

```bash
# only two members, and one hour
python3 hz_diag_parser.py diag/ out/ --member 10.0.0.1:5701 --member 10.0.0.2 \
    --from "27-10-2026 15:00" --to "27-10-2026 16:00"

# a smaller report for a long capture (about 2,000 points across the time range)
python3 hz_diag_parser.py diag/ out/ --points 2000
```

## What to collect

Put everything for a cluster under one folder. A subfolder per member works best, because member logs, GC logs and
dumps can be matched to a member by the folder they are in.

```
case-1234/
  member1/   diagnostics-10.0.0.1_5701-1793075400000-000.log ...   hazelcast.log   gc.log  gc.log.0   threads-20261027-153300.txt
  member2/   diagnostics-10.0.0.2_5701-1793075420000-000.log ...   hazelcast.log   gc.log
  member3/   ...
  client1/   diagnostics-client-0-1793075500000-000.log ...   client.log   java_pid4242.hprof
```

### Diagnostics files

Diagnostics are written by every member when they are turned on, for example:

```
-Dhazelcast.diagnostics.enabled=true
-Dhazelcast.diagnostics.directory=/var/log/hazelcast
-Dhazelcast.diagnostics.operation-profiler.period.seconds=5
-Dhazelcast.diagnostics.invocation-profiler.period.seconds=5
-Dhazelcast.diagnostics.storeLatency.period.seconds=60
-Dhazelcast.diagnostics.invocation.sample.period.seconds=60
```

The metrics and the slow operation detector are on by default. They are written every minute
(`hazelcast.diagnostics.metrics.period.seconds`, `hazelcast.diagnostics.slowoperations.period.seconds`). The
operation and invocation profilers are off until their period is set, and the Latency tab needs them. The store
latency plugin is off too: `hazelcast.diagnostics.storeLatency.period.seconds` turns it on and gives the MapStore
tab, which shows how long each map's MapStore and MapLoader calls took. So is the invocation sampler:
`hazelcast.diagnostics.invocation.sample.period.seconds` turns it on and gives the Invocations tab, with the
invocations each member was waiting on at each sample (`hazelcast.diagnostics.invocation.slow.threshold.seconds`,
5 s by default, sets which ones it lists as slow).

A member is identified by its address, taken from the file name or from `thisAddress` in the file. The start time
in the file name separates its lifetimes: when a member restarts, its counters start again from zero and the report
doesn't mix them. The same file found twice is read once.

### Member logs (optional)

Add the members' own logs: `hazelcast.log`, your application's log when Hazelcast logs into it, console output,
rotated or `.gz`. These layouts are recognised:

- java.util.logging, log4j, log4j2 and logback, with an ISO-8601 or day-first date and time at the start of the line
- a date and time after a level or a prefix (`INFO  [2026-11-02 01:30:06,766] ...`), or with the month in letters
- JSON lines (logstash encoder, ECS, log4j2 JSON layout)
- the time of day alone, when the date is in the file name (`20261102-app.log`)
- console output with terminal colours

A file is read as a member log when it has a Hazelcast line (`[host]:port [cluster] [version]`) somewhere in its
first 512 MB, so a partial log, without the member's start or shutdown, works too. A log is matched to a member by
the address in its lines. A folder with member logs only, and no diagnostics, works too. The files that are not read
are listed with the reason, in the console and in the report's *Members and files*.

In an application's log, only Hazelcast's own lines (with its `[host]:port [cluster] [version]` prefix, or from a
Hazelcast logger) make the notable lines and the migrations: an application line about a SQL `merge into` or a
database connection is not a split brain or a closed member connection. OutOfMemoryError, thread starvation and clock
jumps count from any line, as they are about the whole JVM. Warnings and errors count from any line too: the
application's ERROR lines are in *Errors and warnings by message* and *Other errors* with Hazelcast's.

### Logs exported as CSV (optional)

Logs often come out of a log platform as one CSV file instead of the log files themselves: Splunk, Kibana or
OpenSearch Dashboards, Grafana, CloudWatch Logs Insights, Azure Monitor, Datadog. Put the `.csv` file (or `.tsv`,
`.gz` too) in the folder like any log; a file with another name (`.txt`, `.log`) is read the same way when it starts
like one: a quoted cell, or a header row that names the time and the line. Such a file has a row per log line, with
the time the platform has for it, the pod or host it came from, and the line itself, newest first more often than
not:

```
"2026-11-24T23:13:06.763+0100","hz-0","2026-11-24 22:13:06,763 [ INFO] [hz.member1.generic-operation.thread-0] [c.h.i.c.ClusterService]: [10.0.0.1]:5701 [dev] [5.5.0] ..."
"2026-11-24T23:13:06.734+0100","hz-0","]"
"2026-11-24T23:13:06.734+0100","hz-0","	Member [10.0.0.1]:5701 - 0d2f6a51-7c1e-4b0a-9a37-5d1f6c2e8b40 this"
"2026-11-24T23:13:06.734+0100","hz-0","Members {size:3, ver:5} ["
"2026-11-24T23:13:06.734+0100","hz-0","2026-11-24 22:13:06,734 [ INFO] [hz.member1.generic-operation.thread-0] [c.h.i.c.ClusterService]: [10.0.0.1]:5701 [dev] [5.5.0] "
```

The file is written back as plain logs first, then read like any member or client log:

- **Columns** are found by what is in them, with a header row or without, in any order. The time column holds dates
  and times: ISO 8601 with or without a zone, `Nov 24, 2026 @ 23:13:06.763`, day or month first, AM / PM, or the epoch
  in seconds, milliseconds, microseconds or nanoseconds. The line column holds the log lines. The source column holds
  a few names that each go with one member address: the pod, the host, the file. Other columns are left alone.
- **Order.** Each source is put back in the order it was logged: as it is when the file is oldest first, from its
  last row to its first when it is newest first, sorted by time when it is in no order. The lines of one record (a
  stack trace, a member list) have the same time: they are turned around too when the file has them last line first.
- **Sources.** Each pod or host in the file becomes a log of its own, named after the file and the source:
  `export.csv [hz-0]`. All the pods of a cluster can be in one file. A pod that restarted with another address, or an
  export with no source column, gives one log per member address. A member is still named by its address; its pod
  or host is next to it in the *Member* list (`10.0.0.1:5701 · hz-0`) and in *Members and files*.
- **Times** are the lines' own, as in a plain log. The time column is in the time zone of whoever exported the file,
  and it only puts the rows in order. When the lines have no date of their own, each row is a record at the time of
  the time column (indented lines, `Caused by:` and the like still go on with the row before); a header that names
  them brings the level, logger, thread and stack trace columns in. With no level in the line and no level column,
  every record counts as INFO: warnings and errors are not told apart.
- A row cut at the end of the file and rows with another number of cells are left out, and counted. The console and
  the report's *Members and files* say how each export was read: its rows, sources, order and columns.

The best export has the raw line (`_raw`, `message`, `log`), its time and the pod or host. The file is unpacked into
the system's temporary folder while the report is built, about its own size, and removed after (`TMPDIR`, or `TEMP`
on Windows, moves it).

### Clients (optional)

A client writes diagnostics too when they are turned on in its JVM (the same `hazelcast.diagnostics.*` properties),
in files named `diagnostics-client-<id>-<start>-NNN.log`. Its log lines start with the client's instance name instead
of an address: `hz.client_1 [dev] [5.5.0] ...`.

Both are read as a client, not a member. A client's diagnostics files (by their name, or by the client-only metrics
such as `invocations.pendingCalls`) and its logs go together by its instance name, on a line of their own: the
*Clients* group of the *Member* list, "client hz.client_1". The title, the *Members* count and the cluster size count
the members only ("Hazelcast cluster: 2 members + 1 client"), and the Transfer tab, which is between members, leaves
the client out. Its metrics (heap, CPU, GC...) and its log lines are charted with the members', in a colour of its own.

### GC logs (optional)

Add the members' GC logs. A date and time on every line is best:

```
# JDK 9 and later
-Xlog:gc*:file=/var/log/hazelcast/gc.log:time,uptime:filecount=10,filesize=50m

# JDK 8
-XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:/var/log/hazelcast/gc.log
```

`-Xlog:gc` works, but `-Xlog:gc*` also logs the G1 region size and the humongous regions at each GC, and the
report charts those too.

Without the `time` decoration, as with `-Xlog:gc*:file=gc.log` (its default decorations are `uptime,level,tags`),
each line has the JVM uptime only, such as `[3829.549s][info][gc] GC(13) Pause Young (Normal) ...`. The report then
places the log with its member's diagnostics:

- The `runtime.uptime` metric gives the JVM start of each of the member's lifetimes: the dump time minus the uptime.
- Each JVM run in the log (after a restart, the uptime starts again from 0) goes to the lifetime whose GC count
  (`gc.minorCount`) matches its young pauses.
- A run that matches no lifetime, for example a JVM whose diagnostics aren't there, is listed but not charted.

With GC logs alone and the uptime only, the time axis is the JVM uptime (0 is the JVM start), with one line per JVM.
The *Times from* column of the GC log files table says how each file was placed.

A GC log is matched to a member in this order:

1. The member whose diagnostics or member logs are in the same folder.
2. The member whose host name (and port) is in the GC log's file name, then in its folder names, for example
   `gc_logs_apphost101a_20261102/gc.log`.
3. The member whose files are in the nearest folder. When several are as near, the one whose lifetime started with
   that JVM, comparing the GC log's wall time minus its uptime.
4. For a log with the uptime only that none of these matched, the one member whose GC counts match its pauses.

A GC log that matches no member still gets its own line on the GC tab, but it isn't counted as a member: the title
shows it apart ("3 members + 1 GC log not linked to a member"). A folder of GC logs alone makes a report too.
Rotated files and copies of the same log are read once. The GC tab lists every file and how it was matched.

### Thread dumps and heap dumps (optional)

Add the thread dumps and heap dumps taken during the incident, from the members or the clients:

```bash
jstack -l <pid> > threads-$(date +%Y%m%d-%H%M%S).txt      # or: jcmd <pid> Thread.print, or kill -3 <pid> (console output)
jcmd <pid> GC.heap_dump /var/log/hazelcast/heap-$(date +%Y%m%d-%H%M%S).hprof
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/log/hazelcast
```

**Thread dumps** are found in files of their own and inside console output and member logs (the output of
`kill -3`). These formats are read: jstack (with or without `-l`), `jcmd Thread.print`, `jcmd Thread.dump_to_file`
(text or JSON), and the plain format applications write from `Thread.getAllStackTraces()` (a
`"name" daemon=false state=WAITING` line, then `at ...` lines). A file can hold several dumps.

**Heap dumps** are HPROF files: `.hprof`, gzipped (`jcmd GC.heap_dump -gz=1`, or `.hprof.gz`), or with no extension.
A gzipped one is unpacked first to a plain `.hprof` in the output folder (deleted when done), because reading the dump
by address, and the exact pass, need one: it needs the room for the unpacked dump with 2 GB to spare. `--heap-unpack DIR`
picks another folder; `--heap-unpack no`, or no room, reads the `.gz` in file order only: no exact figures then (which
large values are garbage, what each map and connection keeps alive), and the report says why.

**When** each was taken, in this order: the date line jstack, jcmd and `kill -3` print above the dump; the time
written in the dump (`Thread.dump_to_file` and HPROF dumps have one, in UTC, moved to the members' time zone); a date
and time in the file name (`threads-20261112-152146.txt`, taken as local time). Name the files with the date and time
when your tool prints none.

**Whose** it is, in this order: the member or client whose threads have the same names (`hz.<instance name>.`...,
taken from the thread tags in the metrics and the threads in the logs); the one whose file names have every word of
the dump's file name (`member-2.out` goes with `member-2-diagnostics-...`); the only one with files in the same
folder; for a heap dump, the one of a thread dump taken with it (same file name words, within 2 minutes). A dump
that matches none is listed as *not matched to a member*.

Each dump is a dotted line on every time chart ("3 thread dumps + 1 heap dump" when they are close), a row of
*What happened* on the Overview, and a row of the **Dumps** tab. There, a thread dump shows:

- the threads by state, and how many are doing something (not waiting for work in a pool, a queue or a selector)
- the threads with the same stack (same state, same top 12 frames), the busy ones first, each with its stack
- the contended locks: who holds each one and who waits for it
- a deadlock, as the JVM reported it, or found from the monitors the threads hold and wait for
- the threads by name (one line per pool), the threads that used the most CPU, and the whole dump

A heap dump shows the objects and classes, the classes by shallow size and by number of instances, the largest
objects, the Hazelcast classes and the GC roots. A shallow size is an object's own size, estimated from its fields
(with compressed references when the heap allows them), not what it keeps alive: for retained sizes, leak
suspects and the paths to the GC roots, open the dump in Eclipse MAT or VisualVM.

A plain `.hprof` file is read in full, whatever its size, over several processes (a few seconds per GB), and its page
starts with what an incident needs first:

- **Why it was written.** With `-XX:+HeapDumpOnOutOfMemoryError` the JVM marks the stack of the thread that could not
  get memory. A dump with that mark was written at an OutOfMemoryError; one without it was taken on request (jmap,
  jcmd, JMX).
- **The allocation that failed.** That thread's name and its stack, from the allocation down, with what each frame
  works on, read from the dump: the array being copied into a larger one, the buffer and how far it was written, the
  object being serialized with the sizes of its collections. Each object says which frames the JVM lists it under
  (its "Java frame" GC roots), so you can check where it was found. The dump does not record the size asked for: when a
  buffer was being grown, the page works it out from the growth rule of the method that grows it
  (`ByteArrayObjectDataOutput` and `ByteArrayOutputStream` double, `ArrayList` grows by half) and says it is an
  estimate.
- **The query it was answering.** When a frame works on a `QueryOperation`: the map, the predicate (as SQL would put
  it), the iteration type, the projection and aggregator, the partitions, and from its result the rows, whether a result
  size limit was set (`hazelcast.query.result.size.limit`) and about how many bytes the rows take serialized.
- **How full the heap was.** The max heap (the JVM's own value) and how much of it the objects fill. A heap that was
  not full at an OutOfMemoryError means one large request.
- **Whether the file is whole.** A dump cut short (a full disk, an interrupted copy) says so, with a map of the
  addresses that are in the file. Counts of objects are then for that part only; the sizes that the JVM keeps in each
  collection stay exact.
- **SQL cursors left open.** A client that runs a query gets the first page of its rows; the member keeps the query
  open until the client has fetched every row or closes it, with up to 4,096 rows buffered and the query's light job
  waiting while the buffer is full. A client that neither reads its results to the end nor closes them piles cursors
  up until it disconnects, and the heap grows with them. The page lists the open cursors by statement (its SQL text,
  else its columns) and by client (UUID, name, type and version, address, when its cursors were opened), with the rows
  they hold and their memory: exact by default, estimated from a sample of rows with `--heap-estimate`. A hundred open cursors or a
  tenth of the dump is red on the Overview, in *What happened* and on the Dumps tab. The fix is in the client: close
  the results it does not read to the end (Java: try-with-resources on `SqlResult`; Python:
  `with client.sql.execute(...).result() as result:` or `result.close()`).
- **CP Subsystem objects.** Every registry of semaphores, FencedLocks and CountDownLatches: the objects alive, the names
  of destroyed ones it keeps, the copies that Raft snapshots hold, and how much of the heap they take. See below.
- **What the most numerous objects hold.** A class histogram lists `byte[]`, `String` and map nodes first, whoever
  they belong to. This list follows a sample of the instances of each of the most numerous classes and tells what one
  holds (its maps, arrays and strings), times its instances. These are estimates, marked as such with a 95% range: the
  instances are counted exactly, but only 24 to 48 of each class are followed, picked at random from all over the dump
  (each standing for the instances of its part of the dump). A class where a few instances hold far more than the rest
  gets a wide range. No kind of object counts for more than the dump holds of it, but rows overlap (a value inside a
  row counts for both), so they do not add up to the dump. That estimate is what `--heap-estimate` gives, or what the
  page falls back to when the exact figures (below, the default) cannot be worked out.
- **The threads,** by stack, name and state, as for a thread dump.

A `.gz` dump is read as a stream: it gets the class lists, the OutOfMemoryError stack and the two checks below, not
the rest (unpack it for those). Each reading stops after `--heap-seconds` (120 s by default) and then covers what it
read; `--heap-seconds 0` keeps the time of the dump only.

**Exact figures, the default.** Instead of estimating what the most numerous classes hold, the parser works out exactly what
all the instances of each keep alive: every object the GC roots reach only through them, so that it would be freed if
they were all gone. That is their retained size, as Eclipse MAT has it for a set of objects (Histogram, Calculate
Precise Retained Size). The same pass works out what each map (and other data structure), each connection and each SQL
cursor keeps alive, and which large values are garbage. It goes over every reference in the dump, so it costs a few more
readings of the whole file and about 4 bytes of memory per object (2.4 GB for 600 million objects). As a guide, a 1.9 GB dump with 30 million objects
took 50 s on 2 processes; the time grows with the number of objects and shrinks with `--heap-jobs`. It stops after
`--heap-exact-minutes` (60 by default) and keeps the estimate then; `--heap-estimate` skips it (quicker on a very
large dump, and needs no extra memory). The card also says how much of the dump is garbage
(objects nothing reachable points to). When clients keep SQL cursors open, it also measures what each cursor keeps
alive: its result buffer and the light job that waits for the client (each object counts for one cursor, or for none
when something else holds it too). Retained sizes differ from the estimate where instances share what they hold:
two maps over the same values each keep only themselves alive. It needs a plain `.hprof` written in address order (not
ZGC or Shenandoah) and read whole (raise `--heap-seconds` if the first reading is cut).

Two more checks look for what most often fills a member's heap or stops its threads:

- **Hazelcast calls never woken:** each thread parked in `AbstractInvocationFuture.get` / `join` / `joinInternal`,
  with the future it waits on. A thread parked on a future that already holds its result was never woken and never
  will be (a lost wake-up); the other ones are listed as waiting for their response.
- **Large values and connections:** the byte arrays of 64 KB and more, grouped by size and content, where each copy is
  (a map, a queue, being written, a client call...) and the value itself on request; each connection's buffers, what it
  is reading, writing and has queued; the client and the requests behind it. See below.
- **Maps and other data structures:** what each one keeps alive, exactly. See below.

#### Large values and connections in a heap dump

A member keeps what it has not written to a connection yet in that connection's outbound queue, and the message it is
part-way through writing in the connection's encoder. A client that reads slower than it asks, or many calls for one
large entry at once, fill the heap with responses. Whether that costs heap depends on where the value comes from: a
`Map.Get` response holds the very bytes of the value stored on this member when the map keeps its values serialized
(`BINARY`, the default), so a thousand responses to one 5 MB value cost 5 MB; a value kept as objects (`OBJECT`), or a
response that comes back from another member, is a new copy for each response. And every open connection keeps its
receive and send buffers on the heap: `hazelcast.socket.receive.buffer.size` and `hazelcast.socket.send.buffer.size`
(128 KB each by default; `hazelcast.socket.client.*` for the clients' connections), unless `hazelcast.socket.buffer.direct`
is `true`, which moves them off the heap. Two thousand client connections hold half a gigabyte that way before any
request. In Eclipse MAT all this means the dominator tree, then OQL query after OQL query; the report does it in one go:

- **Values of the same size:** every `byte[]` of 64 KB or more, grouped by length, with how many have the same
  content (compared at their start, middle and end, 4 KB each; a checksum of all of it in a `.gz` dump), their total
  and share of the heap, and whether they are live or garbage (all live: the GC roots reach them; garbage: the next collection frees them;
  not known with `--heap-estimate`, which skips the exact pass). What each one is, when
  it is Hazelcast's serialized form: Java Serializable and its class, Compact and its type name,
  IdentifiedDataSerializable's factory and class id, JSON, String (its start in the table, the first 1,000 bytes of
  its text on hover and when the row is open, with the length of all of it). **Stored in:** the map (cache, queue...) whose
  storage holds those bytes, or holds a value with the same bytes; for a response, the map its request named.
  **Where:** stored, queued to a connection, being written to it, being read from it, kept by client calls' futures
  (a client's heap dump), the receive or send buffer of a connection, in messages that are garbage, with the message
  types (`2,000 Map.Get responses`) and the requests they answer (`Map.Get on prices`). A member's own messages are
  named too: `NormalResponse` (another member's answer to a call) and `Backup` (a write sent to a backup replica).
- **Asked for:** the call, the map and key, when and by which clients: `Map.Get on prices, key ROOT · asked for 180
  times within 2.5 s (41 s to 38 s before the dump), up to 120 in one second · by 3 clients: pricing-api-1 (100),
  pricing-api-2 (50), batch-7 (30)` (red when it is a burst of 64 MB or more in one second). Clients that share a name
  are told apart by their address: every client JVM calls its first client `hz.client_1` unless its configuration names
  it (`ClientConfig.setInstanceName`, `instance-name`), so `by 4 clients, all named hz.client_1: 10.0.1.7:41234 (25),
  ...`. The cell names three; hover it, or open the row, for all of them with their address and UUID. Copies that are garbage
  already still count: many copies of one large value made in a short while are what fills the heap between two
  collections. The requests are found in the objects still in the dump, garbage ones too. Known for certain: the
  operations whose result is the value (`GetOperation`, run on this member), the calls the value came back to from the
  member that owns it (the `Packet` held by the call's `InvocationFuture`, its `Invocation` and operation, whose
  `callerUuid` is the client's), and the client of the connection a response is queued or being written to. A response
  that is garbage is matched by its correlation id with the requests of the same id: the operations' `clientCallId`
  (smart clients) and the message tasks (their request, client, map, key and start). Every client numbers its own
  requests, so ids repeat across clients: such a match counts only when the requests known for certain name that map
  and key (or half of the responses or more agree on one) and only one client's request is left. When the requests were
  collected before the copies (they stayed in a write queue long enough to outlive them), the report says so: who asked
  is no longer in the dump; the connections' counters below are then the lead.
- **Forwarded requests:** said so, with the member they went to: `Forwarded requests: to the key's owner,
  10.0.0.4:5701`. This member did not own the key, so for each request it asked the member that does and copied the
  answer into the response to the client: each request leaves two copies here, the owner's answer (a `Packet` holding a
  `NormalResponse`: its own row, the forwarded requests' answers bringing that value) and the response. A unisocket
  client sends every request to the member it is connected to; a smart client sends it to the key's owner, unless it
  does not know the partition table yet or the partition is moving. The answers tell it even when the calls are gone,
  and a client that says how it routes its requests (5.5 and later) is shown as unisocket.
- **The value itself:** click a row. The report does not carry the value (it would get too big), only how a String or
  JSON value starts; it reads all of it from the heap dump when you ask. Choose the dump file in the page and it reads
  just those bytes from it, on your computer
  (nothing is uploaded), and saves them: `value-0x....bin` as the heap holds them and, for a String, JSON, `byte[]` or
  Java serialized object, what is in it (`.txt`, `.json`, `.data.bin`, `.ser`). Or copy the command it shows, which
  does the same where the dump is, `.gz` dumps included:

  ```
  python3 hz_diag_parser.py --value 0x7f3a1b2c00@123456789 /data/dumps/member-3.hprof
  ```

- **Connections:** how many, of which kind (Java client, Python client, member...), their buffers on the heap and their
  sizes, and per connection: its address, type, client name and version (and how it routes its requests: unisocket,
  smart or multi-member, when the client says so: 5.5 and later), its buffers, the message being read, the one
  being written, what is queued (messages, bytes, types, correlation ids), what its pipelines keep alive on their own
  (exact: their buffers and the messages only they hold), what was sent to it and received from it since it opened
  (its pipelines' `bytesWritten` and `bytesRead`, the last write and read, the average rate since the client
  connected), and its write queue in the diagnostics. The connections sent the most are always listed. The message
  tasks of that connection still in the heap show what they asked for: the call (`Map.Get`), the data structure, the
  key (a String key in full), the partition, the correlation id, and whether its response is queued or being written.

It is red when one value has 10 copies or more adding up to 64 MB or more (garbage ones included, and said so), when one connection has 64 MB or more
to send (queued and being written), or when the connections' buffers take a fifth of the heap and 256 MB or more; the
console and the Overview say it in one line:

```
ALERT : heap dump member-2.hprof (10.0.0.2:5701): 180 copies of one 6.0 MB value (String): 1.1 GB, all of them garbage
        now (the next collection frees them), 180 in messages that are garbage: the responses to Map.Get on prices,
        key ROOT; asked for 180 times within 2.5 s (41 s to 38 s before the dump), up to 120 in one second by 3
        clients: pricing-api-1 (100), pricing-api-2 (50), batch-7 (30)
ALERT : heap dump member-3.hprof (10.0.0.3:5701): 2,000 Map.Get responses (5.9 GB) to send to 10.0.1.17:30220,
        Java client pricing-api, holding the bytes of what map prefixes stores (its pipelines keep 412.0 KB alive
        on their own); its requests still in the heap: Map.Get on prefixes, key ROOT
ALERT : heap dump member-5.hprof (10.0.0.5:5701): 1,804 connections (1,800 Java clients, 4 members) keep 451.0 MB
        (37% of the heap) in their buffers: 1,804 receive buffers (225.5 MB) and 1,804 send buffers (225.5 MB) of
        128.0 KB
```

Which data structure holds a value, what is garbage and what each connection keeps alive come from the exact pass
(below): a plain `.hprof`, without `--heap-estimate`. A `.gz` dump gets the rest.

When the diagnostics of the same member have the connection's write queue (next section), each connection shows its
peak there, with a button to the Network tab, and the other way round. Clicking a row also gives the object addresses and
the OQL to continue in Eclipse MAT (`SELECT * FROM OBJECTS 0x...`). In a client's heap dump the same check shows its
connections to the members and the responses its calls keep.

#### Maps and other data structures in a heap dump

What each map, cache, replicated map, multimap, queue, list, set and ringbuffer keeps alive on this member, exactly:
every object that the GC roots reach only through its storage (all its record stores, for the primary and backup
partitions the member holds, and its container: entries, keys, values, records, indexes, its MapStore), with its
entries, the bytes per entry, and its values of 64 KB or more. A serialized value that something else holds too (a
response being sent, a query's result) counts for the data structure that stores it; one that two data structures
hold counts for neither. The console prints the largest:

```
data structures (exact): map prices 3.1 GB, 1,200,000 entries (48%), map sessions 410.2 MB, 85,000 entries (6%), ...
```

#### CP Subsystem objects in a heap dump

A CP group keeps its semaphores, FencedLocks and CountDownLatches in a registry: the objects alive, and the name of
every one that was destroyed, which it never forgets. Raft snapshots hold copies of the whole registry (the group's
last snapshot, one being written or sent to a follower, one being installed), so the same objects can be in the heap
several times. The dump's page counts them all:

```
dumps    : member-1/java_pid4242.hprof, 26-11-2026 16:19:22 (10.0.0.31:5701): heap dump of 224.0 MB, 2,600,255 objects
           written by the JVM at an OutOfMemoryError: thread hz.node1.partition-operation.thread-3 in
           ResourceRegistry.writeData, growing a byte[] of 64.0 MB
           CP objects: 5 semaphore registries (2 in use, 3 copies in Raft snapshots): 120,040 alive or copied,
           485,000 names of destroyed ones, ~87.5 MB = 52% of the objects in the dump
```

- The counts are the JVM's own, kept in each collection (`ConcurrentHashMap.baseCount` and its counter cells): they are
  exact, in a dump cut short too.
- The sizes are estimates: 24 entries of each registry are followed reference by reference (the map node, the name,
  the object with its own maps and arrays), and a name that a registry shares with its copy counts once.
- A quarter of the dump or more held by the registries, or a million destroyed names, is shown in red.
- Each registry has a bar (alive, destroyed), its role (in use, or a copy in a Raft snapshot), sample names, and its
  address to open in Eclipse MAT.

### CP objects kept (diagnostics)

When the diagnostics have the CP metrics, the CP Subsystem tab starts with what the CP groups keep:
`cp.semaphore.summary.live.count` and `cp.semaphore.summary.destroyed.count` (and the same for `lock`,
`countdownlatch`, `atomiclong`, `atomicref` and `map`).

- A destroyed CP object's name stays in its CP group until the CP Subsystem is reset. An application that creates a
  semaphore with a new name per task and destroys it makes that list grow without end.
- Every name, like every object alive, takes heap on each CP member and is written into each Raft snapshot.
- One chart per kind shows the objects alive, the destroyed names kept, and their total, over time. A table lists
  them per CP group, with the growth in the time range in view and per hour.
- 100,000 destroyed names kept is shown in amber and 1,000,000 in red, on the Overview too. The console summary has
  a line:

```
cp kept  : 1,166,181 destroyed semaphores still kept by the CP groups (their names, for ever), +361,181 since the
           first dump, 272,540 alive: they take heap on every CP member and go into every Raft snapshot
```

### OutOfMemoryError, failed starts and CP Subsystem resets

Each is a vertical line on every time chart of both sources, labelled, in its own colour, and a row of *What happened*
on the Overview (click it for its tab). The Overview has a tile for each kind found.

| Line | What it is | From |
|---|---|---|
| red, dashed: *OOME* | `java.lang.OutOfMemoryError` (heap, GC overhead, metaspace, threads...): restart the member, what it was doing may be half done | member logs |
| magenta, dashed: *native OOME* | Hazelcast's `NativeOutOfMemoryError`: the member's native (High-Density) memory was full. What needed more of it failed; the member goes on | member logs |
| amber, dotted: *start failed* | `Node creation failed`: the member did not start, whatever the cause (a `NativeOutOfMemoryError` from the free physical memory check, a configuration or licence error...). Not counted as an OutOfMemoryError | member logs |
| teal: *CP reset* | A CP Subsystem reset | member logs, diagnostics |

A CP Subsystem reset (`CPSubsystemManagementService.reset()`, from Management Center, the REST API or code) runs on the
master and wipes the CP Subsystem of every member. In the member logs, the master writes
`Resetting CP Subsystem with groupId seed: N` and every member `Local CP state is reset with groupId seed: N`: one reset
per seed, at the master's line. In the diagnostics, the master sends `ResetCPMemberOp` to every other member, and their
OperationsProfiler lists it once it has run, counted since the member started:

```
com.hazelcast.cp.internal.operation.ResetCPMemberOp[
        count=1
        totalTime(us)=16,442
        ...
```

A count that went up between two dumps places a reset between them; the members whose counts overlap in time make one
reset, drawn at the first dump that has it, and one within 2 minutes of a reset in the logs is that one. The master runs
the reset itself and never lists `ResetCPMemberOp`. A count already there at a member's first dump is a reset from before
these diagnostics: listed, not drawn. Both CP Subsystem tabs list every reset, with when it happened, how it is known,
the master, the members and the seed.

### Partition updates are diverged (member logs)

A member logs `Partition updates are diverged!` when the master sends it a partition table in which a partition has the
same version as in the member's own table, but other replicas:

```
WARNING: [10.0.0.4]:5701 [dev] [5.7.0] Partition updates are diverged! Local: Partition {ID: 0, Version: 52} [
	0:[10.0.0.1]:5701 - 0f0e0d0c-0b0a-4908-8706-050403020100
	2:[10.0.0.4]:5701 - 1f1e1d1c-1b1a-4918-9716-151413121110
], Received: Partition {ID: 0, Version: 52} [
	0:[10.0.0.4]:5701 - 1f1e1d1c-1b1a-4918-9716-151413121110
]
java.lang.IllegalStateException: Partition updates are diverged! ...
	at com.hazelcast.internal.partition.impl.InternalPartitionServiceImpl.updatePartitionsAndFinalizeMigrations(...)
```

The member applies the partitions before that one, drops the rest of the update (and the migrations it completes), and
keeps a partition table that no longer follows the master's. It can then send calls to members that no longer own the
partitions, or that left. The line comes back each time the master sends its table (every 15 s by default), until the
member applies one whole; a restart of the member gives it the master's table.

Each line, or an exception that has it as its message or cause, is read for its partition, its version and the replicas
on both sides. A member's lines less than 5 minutes apart make one episode, and each episode is:

- on every time chart of both sources, a violet line where it starts (*diverged*) and a band until its last line;
- a row of *What happened* on the Overview, and a tile on both Overviews (*Partition updates are diverged*);
- a row of the card *Partition updates are diverged* on the member logs Overview: member, from, to, lines, partitions
  and the last line (*partition 0, version 52 · local: owner 10.0.0.1:5701, replica 2 10.0.0.4:5701 · received: owner
  10.0.0.4:5701*); click it for its lines;
- a kind of notable lines and of migration lines, and an `ALERT` line in the console summary.

On the Migrations tab, `Error while executing replication operations` (the destination of a migration could not apply
its data) counts as a failed migration.

### Jet jobs (diagnostics)

The Jet engine writes metrics for each job (`module=jet`, with `job`, `exec`, `vertex`, `proc` and `ordinal` tags): one
series per job, execution, vertex, processor and edge, often thousands. They are put together per job and vertex on the
**Jet jobs** tab, and not charted one by one:

- **When each job ran**: a bar per execution, from its first metrics to its last. A new execution id for the same job is
  a restart (a member left or joined, a failure, a resume); restarts are also rows of *What happened*.
- **Items per second**: what each vertex received (a source: emitted), its processors and the members selected added up.
- **Input queue fill**: per processor `queuesSize` / `queuesCapacity`, the fullest one. A vertex whose input queues stay
  full is slower than what feeds it (the bottleneck), and holds back everything upstream.
- **Watermark latency** (`lastForwardedWmLatency`): how far behind the clock the job's event time is.
- **Bytes received from other members** (`distributedBytesIn`), **state snapshot size** (`snapshotBytes`), **async
  operations in flight** (`numInFlightOps`), **late events dropped** (`lateEventsDropped`), when the jobs have them.

With no job picked, each chart has a line per job; pick a job in the *Job* list at the top for a line per vertex. The
*Jobs* table lists every job: executions and restarts, status (*ended* when its metrics stop before the members'),
members, items read by its sources and written by its sinks, the fullest input queue and the highest watermark latency
with their vertex, bytes from other members. Click a job for its vertices. Jobs without a name (SQL queries) are named by
their id and their first source. The lines are kept for the `--top` busiest jobs (40 by default); every job is in the
table. The engine's own metrics (`jobs.submitted`, `iterationCount` per cooperative thread, which should grow by 250 or
more a second...) are below the jobs.

### Outbound write queues (diagnostics)

What a member has not written to a connection yet waits in that connection's outbound queue. The metrics give it per
connection (`tcp.connection.out.writeQueuePendingBytes` and `priorityWriteQueuePendingBytes`, `writeQueueSize`, tagged
`pipelineId=/10.0.0.3:5701->client-host/10.0.1.17:30220`). It stays near 0 and clears within a dump; when it grows to
hundreds of MB on a few connections while the others stay low, those peers read slower than they are sent to, and the
member keeps all of it on its heap until it runs out of memory. This is often the first sign, minutes before the
OutOfMemoryError.

- **Overview:** an *Outbound write queues* tile with the most waiting on one connection, red when a connection had
  64 MB or more; the connections that went over 64 MB are rows of *What happened*, at the time they did.
- **Network tab:** the bytes waiting on each connection over time (the 12 with the most), and a table of every
  connection that had 1 MB (or 1,000 frames) or more waiting at some dump: member, peer (member, client, another
  cluster), peak and when, when it went over 64 MB, its value at its last dump and whether the connection closed.
- **With a heap dump** of the same member, the table links each connection to its queue in the dump (the messages, their
  type, the client, the requests behind them), and the heap dump links back.

## Options

| Option | |
|---|---|
| `input_dir` | Folder with the diagnostics files, member and client logs (also exported as CSV), GC logs, thread and heap dumps (searched recursively, `.gz` too) |
| `output_dir` | Where `report.html` goes (default `./hz-diag-report`) |
| `-m`, `--member HOST[:PORT]` | Only these members (repeatable). A client by its name (`hz.client_1`), or `client` for every client. A folder name works for files without an address |
| `--from TIME`, `--to TIME` | Only data in this window, in the time shown in the logs: `27-10-2026 15:00`, `2026-10-27 15:00:00`, `15:00` (the first day), or a date |
| `--points max\|N` | `max` (default) keeps every metric and profiler dump. `N` merges them into about N points across the time range, for a smaller file |
| `--top N` | Per metric, chart data for the N most active maps, threads, pipelines, AtomicLongs... (default 40); lines per vertex for the N busiest Jet jobs. The others still count in the totals |
| `--budget N` | At most about N values for the per-item lines. Past that they get coarser and the rest keeps its resolution (default 8,000,000; 0 means no limit) |
| `--heap-seconds N` | At most N seconds for each way a heap dump is read (default 120): all of it by address, over worker processes (a plain `.hprof`); then in file order for its large values; and as long again for the extra passes that read the names of the connections, clients and requests and what waiting threads wait for. Past that, each covers what it read. `0` keeps only the time the dump was taken |
| `--heap-jobs N` | Worker processes that read a heap dump (default: one per CPU, 8 at most; `1` for none) |
| `--value ID[@OFFSET]` | Instead of a report: write one large value of a heap dump to `value-ID.bin` (and what is in it, for a String, JSON, `byte[]` or Java serialized object), with the input being the heap dump and the output folder the current one unless given. The Large values card gives the command for each value |
| `--heap-estimate` | Estimate what the instances of the most numerous classes and the SQL cursors left open hold, from a sample, instead of working it out exactly over the whole object graph (the default: their retained size, and what each map, connection and SQL cursor keeps alive, at the cost of a few more readings of the dump and about 4 bytes of memory per object). Without the exact pass there is no per-map figure, and the large values do not say which map holds them or which are garbage. `--heap-exact`, the old switch, is still accepted and changes nothing |
| `--heap-exact-minutes N` | At most N minutes per dump for the exact figures (default 60); past it, the estimate |
| `--heap-unpack DIR\|no` | Where a gzipped heap dump is unpacked to a plain `.hprof` for the whole-dump reading and the exact pass (default: the output folder; deleted when done; skipped when the disk would keep less than 2 GB free). `no`: read the `.gz` in file order only |
| `--colors N\|all` | How many members (or maps, operations, jobs...) a chart draws in their own colour before the rest share one grey (default 8). `all` gives each its own colour, even 20 members. The report can switch between this and all too |
| `--open` | Open the report in a browser when it's done |
| `-q`, `--quiet` | Don't print progress |

## The report

Everything follows the toolbar: the **Member** list, **Lines** (one line per member, or per map, thread, operation
and so on), **Find**, the time range and the theme.

- **Zoom:** drag across any chart; double-click or *Zoom out* to go back.
- **Measure:** switch *Drag to* to *Measure*, or hold Shift and drag. Every chart then shows what went through that
  span: bytes for byte counters, counts for other counters, average and max for sizes. You can also type the start
  and end times.
- **Pickers:** what a tab shows is picked in a row of the bar that stays at the top of the page, for example an
  operation, a WAN publisher, a CP group, a kind of data structure, a metric or a kind of GC pause.
- **Tables:** every chart has a *Table* button that lists its values.
- **Colours:** a chart draws the first 8 members (or maps, operations...) in their own colour and the rest in grey,
  `6 more in grey` in its legend. *Show each in its own colour* there, or the *Colours* button of the bar (shown when
  there are more than 8 members), gives each line its own colour in every chart, and switches back. The report
  remembers the choice in that browser; `--colors` sets what it starts with. Past about 10 colours some look alike:
  hover a line, or click a name in the legend to hide or show it, to tell which is which.

### Diagnostics tabs

| Tab | What it shows |
|---|---|
| **Overview** | Members and restarts, membership changes, slow executions, slow operations, stuck threads, saturated executors, outbound write queues, OutOfMemoryError and NativeOutOfMemoryError, diverged partition updates, members that failed to start, CP Subsystem resets, Jet jobs and their restarts, destroyed CP objects kept, longest GC pause, heap use, late heartbeats, thread and heap dumps (written at an OutOfMemoryError, CP objects, Hazelcast calls never woken, large values), and what happened when |
| **Latency** | From the operation and invocation profilers: calls per latency group, average and max latency, when each operation was slow, and a table per operation and member. You set the latency groups and the slow threshold, from 1 ms to over 8 s |
| **Slow operations** | What the slow operation detector reported: each slow invocation once, as a bar from its start to its end, with its stack trace and details. Invocations still running are marked |
| **Invocations** | From the invocation sampler: how many invocations each member was waiting on at each sample, by operation, and how many of them for longer than the slow threshold; every invocation listed as slow, once, with its data structure, partition, target and how long it stayed pending, and which ones went past their call timeout; the partitions with the most (and their partition thread on the target). Only when the sampler is on |
| **Operations** | Operation, response and executor queues, pending invocations, and executors whose pool was full while tasks waited (saturated) |
| **Threads** | Stuck IO and operation threads: idle while work waited in their queue, at two dumps in a row or more. Per-thread metrics too |
| **Dumps** | The thread dumps and heap dumps found: when each was taken and whose it is. For a thread dump, the threads with the same stack, contended locks, deadlocks, thread names, CPU and the whole dump; for a heap dump, whether it was written at an OutOfMemoryError and the failing thread's stack with what it worked on, how full the heap was and whether the file is whole, the CP Subsystem's registries, the SQL cursors left open, what the most numerous objects hold, what each map and other data structure keeps alive, its threads by stack, the Hazelcast calls never woken, the large values (where each copy is, and the value itself on request) and the connections (their buffers and the messages in them), the classes by shallow size and by instances, the largest objects, the Hazelcast classes and the GC roots. Find searches their text, stacks and class names. Only when there are dumps |
| **Network** | The outbound write queue of each connection: the bytes waiting to be written to it over time, and every connection that had 1 MB or more waiting, linked to the heap dump that holds the same queue; bytes in and out, connections and connection pipelines |
| **Transfer** | How much each member received from and sent to each peer (other members, client hosts, WAN targets), from the per-connection counters |
| **WAN** | WAN replication per publisher: outbound queues, events published, acknowledgements, failures, sync and consistency checks, WAN bytes and WAN operations |
| **Data structures** | Maps, multimaps, replicated maps, caches, queues, topics, ringbuffers, executors, PN counters... one kind and one metric at a time, with a table of every structure and every metric of the one you click |
| **Jet jobs** | Every Jet job: when each execution ran (restarts), items per second, input queue fill (the bottleneck vertex), watermark latency, bytes between members, state snapshots, per job or per vertex of the job picked; the jobs and their vertices with totals and peaks; the engine's own metrics. Only when the diagnostics have Jet metrics |
| **MapStore** | How long each map's MapStore and MapLoader methods took (load, loadAll, loadAllKeys, store, storeAll, delete, deleteAll): calls per latency group, average and max latency and when calls were slow, per map and method, plus the totals since each member started with each method's calls by duration. Queue, ringbuffer and JCache stores appear too when the diagnostics have them. Only when the store latency plugin is on |
| **System** | Heap, GC time from the metrics, CPU, load, threads, file descriptors, memory |
| **GC** | From the GC logs: every pause as a dot (young and mixed; remark, cleanup and others; caused by a humongous allocation), full GCs and evacuation failures, GCs caused by humongous allocations over time, humongous regions, heap after GC, time in pauses, the longest pauses and the GC log files |
| **Cluster** | Cluster size as each member saw it, member list changes and every event |
| **CP Subsystem** | The CP Subsystem resets; what the CP groups keep (objects alive, names of destroyed ones, their total over time, per kind and group); Raft groups (term, commits, log, snapshots, leader elections), CP members, CP objects (AtomicLong, AtomicReference, FencedLock, semaphore, CountDownLatch, CPMap, sessions) and CP operations. One CP group can be picked |
| **Configuration** | From the BuildInfo, SystemProperties and ConfigProperties sections: Hazelcast and Java versions, OS, heap and GC per member, and every Hazelcast property, system property and JVM argument side by side, with what differs between the members and what changed at a restart |
| **Other** | Every metric that fits none of the other tabs |

### Member logs tabs

When member logs (or client logs) are found, a *Source* switch adds these tabs:

| Tab | What it shows |
|---|---|
| **Overview** | Warnings and errors over time; every one of them grouped by message (*Errors and warnings by message*, which the *Errors* and *Warnings* tiles open): the lines of one level and logger whose text is the same but for its numbers, ids and addresses are one kind, with its count per member, first and last time, its exception (linked to the Exceptions tab) and some of its lines as they are; and the lines that matter: OutOfMemoryError, `Partition updates are diverged!` (with a card of its episodes), NativeOutOfMemoryError, failed starts (`Node creation failed`), CP Subsystem resets, partitions lost (`partitionId=N is completely lost!`), WAN replication problems (event queue full and events dropped, failures, warnings and errors of the WAN classes), thread starvation and clock leaps, clock jumps, suspected members, split-brain protection failures, slow and delayed operations, closed connections, lifecycle and membership, then the other errors and warnings. Lost partitions and WAN problems are also on the diagnostics Overview, and WAN problems on the WAN tab |
| **Health monitor** | The HealthMonitor lines, charted |
| **Exceptions** | Every exception, grouped by class and root cause, over time, with the stack trace of the first one; OutOfMemoryError and NativeOutOfMemoryError first, every one of them listed |
| **Migrations** | What the master logged about migrations: each migration plan (`Repartitioning cluster data`), its progress (`Remaining migration tasks`) and how it ended (completed, or failed or aborted and planned again), how long it took; lost partitions, diverged partition updates, failed migrations (also replications that failed on the destination) and promotions, and partition table changes |
| **CP Subsystem** | CP groups, Raft roles and terms, elections, sessions, persistence and resets, from the log lines |

## How the numbers are read

- **Counters** that only grow, such as `map.getCount` or `tcp.bytesReceived`, are charted as a rate per second
  between two dumps of the same lifetime. A drop, from a restart, is skipped rather than drawn as a negative rate.
- **Sizes**, such as used heap or queue sizes, are charted as the highest value in each time bin.
- **Units** are the ones the dumps give (`unit=bytes`, `ms`, `percent`...). Hazelcast logs a few sizes as a count or
  with no unit; they are read as bytes: `map.heapCost`, `map.merkleTreesCost`, `runtime.usedMemory`, `freeMemory`,
  `totalMemory`, `maxMemory`, `os.freePhysicalMemorySize`, `totalPhysicalMemorySize`, `committedVirtualMemorySize`,
  `freeSwapSpaceSize` and `totalSwapSpaceSize`. Bytes are shown with 1024-based units (1 GB = 1024 MB).
- **Unchanged metrics:** a metric that never changed is listed in the *Unchanged* table of its tab instead of drawn
  as a flat line. A data structure or thread whose value never changed is left out of that metric.
- **Profilers:** the operation and invocation profilers count calls in buckets that double in size (powers of 2 µs).
  The report keeps every bucket from 1 ms up for every interval, so the latency groups can be changed in the report.
- **Store latency** counters work like the profilers', cumulative since the member started. If
  `hazelcast.diagnostics.storeLatency.reset.period.seconds` is set, the counters are reset after some dumps: a dump
  with lower counters than the one before counts as a reset, and the totals keep what was counted before it.
- **Invocations:** the sampler's History and SlowHistory count, since the member started, one per pending
  invocation at each sample, so the growth between two dumps is the number pending at the later sample. Its list of
  slow invocations stops at 99 per dump (`hazelcast.diagnostics.invocation.slow.max.count`); the counts don't.
- **Times** are the members' server time when every member logs in the same time zone, and UTC when they don't.
  With member logs or GC logs alone, times are shown as printed.
- **Heap dumps:** the sizes are shallow sizes, estimated from each class's fields the way heap analysers do (a
  12-byte header and 4-byte references with compressed references, 8-byte references without, rounded up to 8
  bytes). Retained sizes, what an object keeps alive, need a heap analyser such as Eclipse MAT. What a registry or
  the instances of a class *hold* is an estimate from a sample, not a retained size.
- **CP objects kept:** `cp.<kind>.summary.live.count` and `destroyed.count` are sizes, charted as counts (per CP group
  the highest across members, the groups added up), not as a rate.
- **Resolution:** with `--points max`, every dump is in the report. When there are more points than pixels,
  neighbouring points are merged for drawing, and zooming in shows them all.

The *How this works* section at the bottom of every report has the details.

## Tips

- **Large captures:** use `--points` and `--budget` for a smaller report.
- **Big heap dumps:** a plain `.hprof` is read in full over one process per CPU (8 at most), in little memory: about
  7 s per GB on one CPU, so a 25 GB dump takes about half a minute on 8. The second reading, for the large values
  and the Hazelcast waits, goes in file order at about 10 s per GB and stops after `--heap-seconds` (120 s); raise it
  for a big dump when those two matter. A `.gz` dump only gets that second reading: unpack it first.
- **A dump taken with ZGC or Shenandoah** is not written in address order: its objects cannot be looked up one by
  one, so thread names, the failing thread's objects and the CP registries take a full reading each and may be
  missing on a big dump (the report says so).
- **Thread dumps with no date** (from tools that print none): put the date and time in the file name,
  `threads-20261112-152146.txt`, so they land on the timeline.
- **More items:** raise `--top` to keep chart lines for more maps, threads or AtomicLongs.
- **Per-connection details:** some need the debug metric level (`-Dhazelcast.diagnostics.metric.level=debug`), for
  example the type of each connection on the Transfer tab.
- **Long captures:** keep the members' rolled files for the whole period you need. Older files are deleted when
  the maximum number of rolled files is reached (`hazelcast.diagnostics.max.rolled.file.count`).
