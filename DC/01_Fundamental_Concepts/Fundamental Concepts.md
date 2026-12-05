# 1. Fundamental concepts

A **distributed system** is a group of independent computers that cooperate over a network. Each can run its own programs and store its own data. They coordinate by exchanging messages. To the user, they can present one service, such as a banking system shared by many branches.

**Distributed computing** studies how to solve problems using that cooperation. It asks how to divide work, pass messages and combine results. **Distributed systems** also asks how to build and manage the service itself, including what happens when a machine fails during the work.

## Why distribute computation?

| Goal | How distribution helps |
|---|---|
| Share resources | A workstation can use a printer, disk or spare processing power on another machine. |
| Increase throughput | Separate machines can process different parts of a job at the same time. |
| Tolerate failures | Redundant components can keep the service available or help it recover. |
| Scale the service | Adding machines can provide capacity for more work or users. |
| Serve work that already spans locations | Banks keep local records while branches and ATMs coordinate transfers across sites. |

A service is **fault tolerant** if it can handle failures without doing the wrong thing. **Availability** is about continuing to serve or resuming service. **Recoverability** lets a failed component restart and rejoin. Other design goals include consistent results under overlapping work, predictable response times and controlled access to resources.

## System organization

![Comparison of shared-memory and networked processors](assets/tightly-vs-loosely-coupled.png)

*Compare where the memory sits and how processors share information.*

In a **tightly coupled system**, several processors share one primary address space. They can use shared memory to communicate. In a **loosely coupled system**, each computer has its own memory and communicates across a network. The communication mechanism determines what an algorithm can assume about access and delay.

Operating systems manage resources such as processors, memory, devices and data. They also give programs an interface that hides hardware details.

| Approach | What the user or application sees |
|---|---|
| **Distributed operating system** | A single system view. The OS can automatically assign jobs and manage resources across compatible machines. |
| **Network operating system** | Separate machines that offer their local services to remote clients. |
| **Middleware** | A software layer between applications and local operating systems. It gives applications a common interface across different machines and networks. |

A distributed system connects users to resources, hides distribution details, supports **openness** through common interfaces, and **scales** as demand grows.

**Distributed and parallel computing.** Parallel computing divides work to run parts at the same time, for example several cores multiplying different blocks of a matrix. Distributed computing coordinates independent computers over a network, for example replicas serving a shared file system. A cluster can do both when its machines process different parts of the same job in parallel. Separate failure, communication delay and the lack of shared physical memory shape the distributed design.

## Transparency

**Transparency** means the system hides some detail of distribution so the user can work with the service as a whole. Each form hides something different.

| Form | What it hides |
|---|---|
| **Access** | Differences in how local and remote data are represented or accessed. |
| **Location** | Where a resource is stored. A user can refer to it by the same name from different locations. |
| **Replication** | The fact that several copies exist. The copies help availability or keep data close to users. |
| **Failure** | Some link, storage or machine failures. A crashed machine and a slow one can look alike to a remote observer. |
| **Migration** | Movement of a resource or process. Its name stays the same and messages can still reach it. |
| **Concurrency** | Concurrent use of shared resources. The system controls event order and shared access while avoiding indefinite waits. |
| **Performance** | Automatic changes in the arrangement of resources to improve speed. |
| **Scaling** | Growth in the number of users, machines or resources without disrupting users’ work. |

## What makes scaling difficult?

- **Size.** More clients can overload one server. Where possible, let machines make local decisions or perform work on the client. Some services still need a central point.
- **Geography.** A design that waits for every reply on a fast campus network can become slow across long distances. Finding a service can also be harder when local broadcast is unavailable.
- **Administration.** Different organizations can have different security, cost and resource-sharing policies.

Avoid designing around assumptions that the network is always reliable and secure, that latency and communication cost are negligible, or that bandwidth is unlimited. Topology can change, machines can differ, and participants can be governed by different administrators.

## Communication, timing, and failure models

An algorithm needs to say what it assumes. A complete graph lets any machine contact any other directly. In a ring or tree, information may have to pass through intermediate machines. A channel may guarantee delivery in sending order, called **FIFO**, or permit messages to arrive out of order.

A **synchronous** model provides known bounds on communication and processing. In an **asynchronous** model, the algorithm cannot rely on a fixed deadline for a message or process step. A timeout can therefore report a slow process as failed, or delay detection of a genuine failure.

![Three cases for a request and its reply over an unreliable network](assets/unreliable-network-interface.png)

*The missing reply looks the same to the sender even when the receiver already did the work.*

Suppose a client asks a server to do something and sees no response. The request might have been lost, or the server might have completed it and lost its reply. In the second case, sending the request again could repeat the action. This is one reason recovery decisions need more evidence than silence.

| Fault model | What it permits                                                               |
| ----------- | ----------------------------------------------------------------------------- |
| Crash       | A process stops executing.                                                    |
| Fail-stop   | A process stops, and the model lets other processes detect the stop reliably. |
| Omission    | A process or channel can fail to send, receive or deliver a message.          |
| Byzantine   | A process can behave arbitrarily, including giving inconsistent answers.      |

## Measuring an algorithm

**Message complexity** counts how many messages are sent. **Bit complexity** counts how much information they carry. An algorithm can send fewer messages while using more bits if each message is large. **Time complexity** counts rounds in a synchronous model. In an asynchronous model, specify the timing measure, since communication has no shared round clock or guaranteed wall-clock deadline.

These assumptions shape the algorithms that follow. A clock helps establish event order, a snapshot captures in-transit work, and an election picks a coordinator. If messages are delayed or a machine fails, each method needs a rule for what the other machines can safely conclude.

## Course material

[Introduction to Distributed Computing](sources/01_Introduction-DC.pdf)
