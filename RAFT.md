The following are detailed, deep notes from MIT 6.824 Lecture 6 on Raft. These notes are structured to explain the **What**, **Why**, **When**, and **How** of every major concept discussed in the lecture, suitable for Git storage and future reference.

---

# 📚 Detailed Deep Notes: Fault Tolerance & Raft (MIT 6.824 Lecture 6)

## 1. Context: The Single Point of Failure Problem

Before introducing Raft, the lecture establishes the context of previous systems (MapReduce, GFS, VMware FT).

### **What** is the pattern?

Most early distributed systems replicate data/computation but rely on a **single coordinator (Master)** to make critical decisions (e.g., who is the primary?).

* **MapReduce:** Replicates computation but has a single Master.
* **GFS:** Replicates chunks but has a single Master.
* **VMware FT:** Replicates execution but relies on a Test-and-Set server (effectively a single point of decision).

### **Why** is this a problem?

Having a single decision-maker avoids disagreement, but it introduces a **Single Point of Failure (SPOF)**. If the master fails, the system stops. The "heart" of fault tolerance is often pushed into this single entity.

### **The Goal**

We need a way to replace the single master automatically if it fails, without introducing inconsistencies. This leads to the **Split Brain** problem.

---

## 2. The Split Brain Problem

### **What** is it?

Split Brain occurs when a network partition (or failure) causes two different parts of a cluster to think *they* are the active master/primary. Both accept client operations independently, leading to divergent, unrecoverable states.

### **How** does it happen?

* Imagine a 2-server system (S1 and S2).
* The network link between them breaks.
* Client A talks to S1; S1 thinks S2 is dead and proceeds alone.
* Client B talks to S2; S2 thinks S1 is dead and proceeds alone.
* **Result:** Both servers act as the "Master," leading to data corruption.

### **Historical Solutions (Why they weren't enough)**

1. **Network that cannot fail:** Extremely expensive hardware redundancy (used in mainframes).
2. **Human Intervention:** If a server stops responding, a human manually decides which one to kill and which to promote. (Too slow for modern systems).

---

## 3. The Solution: Majority Vote (Quorums)

### **What** is Majority Vote?

Instead of requiring "all" servers to agree or letting "any" server act alone, the system requires a **Majority** (more than half) of servers to agree on any critical step.

### **Why** does it work?

* **Mathematical Guarantee:** Any two majorities overlap by at least one server.
* If Partition A has a majority, Partition B *cannot* have a majority.
* This prevents Split Brain because only one side can ever make progress.

### **How** is it implemented?

* **Server Count:** Use an odd number of servers (e.g., 3, 5, 7).
* **Formula:** To tolerate  failures, you need  servers.
* 3 servers tolerate 1 failure.
* 5 servers tolerate 2 failures.


* **Constraint:** A server can vote for only one decision per term/round.

---

## 4. Introduction to Raft

### **What** is Raft?

Raft is a consensus algorithm presented as a library. It manages a **replicated log** ensuring that all nodes in a distributed system eventually store the same commands in the same order.

### **Architecture**

* **Application Layer:** (e.g., Key-Value Store) maintains the state (hash table).
* **Raft Layer:** Manages the Log and communication.
* **The Flow:**
1. Client sends command to Leader's App.
2. App sends command to Raft.
3. Raft replicates command to Followers.
4. Once committed, Raft tells App to execute.
5. App executes and replies to Client.



---

## 5. The Log

### **What** is the Log?

A strictly ordered sequence of entries. Each entry contains a command (e.g., `PUT x=1`) and a Term number.

### **Why** is the Log the central focus?

1. **Ordering:** It allows the Leader to assign a strict serial order to concurrent client requests.
2. **Tentative Storage:** Followers store commands here before they know if they are committed (safe to execute).
3. **Retransmission Buffer:** If a follower misses messages, the Leader can re-read from its log to resend.
4. **Persistence:** The log is written to disk. If a server crashes and reboots, it replays the log to restore its state.

---

## 6. Leader Election

### **When** does it happen?

* When the system starts.
* When the current Leader fails (or network packets are lost).

### **Why** have a Leader?

* **Efficiency:** A leader allows the system to reach consensus in a single round-trip of messages. Leaderless systems (like original Paxos) often require two rounds.
* **Simplicity:** It is easier to reason about a system where one entity manages the order.

### **How** does Election work? (The Mechanism)

1. **Heartbeats:** The Leader periodically sends empty `AppendEntries` RPCs to all followers.
2. **Election Timer:** Every follower has a countdown timer.
* If the timer hits zero without hearing from a Leader, the follower assumes the Leader is dead.


3. **Becoming a Candidate:**
* Follower increments `CurrentTerm`.
* Votes for itself.
* Sends `RequestVote` RPCs to all other servers.


4. **Winning:**
* If a Candidate receives votes from a majority of the cluster, it becomes Leader.
* It immediately sends Heartbeats to assert authority and stop other elections.



### **The Randomized Election Timer (Crucial Detail)**

* **The Problem:** If all servers wake up at the exact same time (e.g., after a power outage), they all vote for themselves. No one gets a majority. This is a "Split Vote."
* **The Solution:** Randomized Timeouts.
* Each server picks a random timeout (e.g., between 300ms and 600ms).
* One server will naturally timeout *first*, start an election, and win before the others wake up.
* **Note:** The random timeout creates a "staggering" effect that resolves conflicts.



---

## 7. Log Replication (Normal Operation)

### **How** does a command get processed?

1. **Client Request:** Client sends `PUT z=5` to Leader.
2. **Append (Local):** Leader adds entry to its own log.
3. **Replicate (RPC):** Leader sends `AppendEntries` with the new command to all Followers.
4. **Ack:** Followers append to their logs and reply "Success".
5. **Commit:** Once the Leader sees "Success" from a **majority** (itself + at least one other in a 3-node cluster):
* It considers the entry **Committed**.
* It executes the command (applies to state machine).
* It replies to the Client.


6. **Notify:** Leader piggybacks the "Commit Index" on the next heartbeat to Followers.
7. **Follower Execute:** Followers see the Log is committed, so they execute the command on their local state machines.

---

## 8. Handling Log Inconsistencies & Safety

### **When** do logs diverge?

* If a Leader crashes after sending an entry to *some* but not *all* followers.
* If a Leader crashes *before* committing an entry.
* Old leaders waking up after partitions.

### **The Golden Rule of Safety**

**Raft never deletes committed entries.** If an entry is committed, it must be present in the logs of all future leaders.

### **How** Raft resolves conflicts:

* Raft enforces that the **Leader's Log is Truth**.
* If a Follower's log disagrees with the Leader's (e.g., the Follower has an uncommitted entry from an old term):
* The Leader forces the Follower to duplicate the Leader's log.
* The Follower overwrites its conflicting entries with the Leader's entries.


* **Correction Mechanism:** The `AppendEntries` RPC contains a consistency check (`PrevLogIndex`, `PrevLogTerm`). If the Follower doesn't have the matching previous entry, it rejects the request, and the Leader backs up to find the common point.

---

## Summary of Key Mechanisms

| Mechanism | Purpose |
| --- | --- |
| **Majority Vote** | Prevents Split Brain (2 leaders). |
| **Terms** | logical clock to detect obsolete information (old leaders). |
| **Heartbeats** | Prevents followers from starting new elections. |
| **Random Timers** | Prevents split votes (infinite election loops). |
| **Log** | Ensures all replicas execute commands in the same order. |
| **Commit Index** | Tells followers when it is safe to execute a command. |
