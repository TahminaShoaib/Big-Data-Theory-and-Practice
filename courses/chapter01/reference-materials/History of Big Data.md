# What Is Big Data? From GFS to Dataflow: A Map of 12 Years of Big Data Ecosystem Evolution

Before formally beginning our examination of individual research papers, I would like you to answer a question: what exactly is "**big data**" technology? Does processing 100GB of data count as big data technology? If not, does processing 1TB of data qualify?

Nearly ten years have passed since the term "**big data**" became popular. Over that decade, different people have devised their own explanations of big data according to their needs. Some explanations are quite specific, coming from engineers writing `Java` code on the front lines, who say that processing data with `Hadoop` constitutes big data. Other explanations sound grander, coming from speakers in the marketplace who make their living inventing buzzwords. They say that being able to collect and process all the data constitutes big data, whereas collecting only a portion of the data or sampling it during processing does not.

In fact, to learn big data well, we first need to return to its foundations and clarify what big data encompasses from a technical perspective. In today's lesson, therefore, I will help you understand big data technology from two perspectives: its **core principles** and its **historical evolution**.

Understanding these two aspects will give you a comprehensive understanding of big data technology. On the one hand, this understanding will allow you to keep your technical development work centered on the core principles of big data technology without losing sight of them. On the other hand, as you learn each subsequent topic, it will help you establish connections with other parts of the subject and deepen your understanding of big data technology.

Let us first examine the core principles of big data.

## Core Principles of Big Data Technology

First, consider how `Wikipedia` defines it. "Big data" is a term referring to datasets that are too large or complex for traditional data-processing application software to handle adequately. In other words, data for which existing technical methods no longer work and new methods must be employed is called big data. However, this definition also seems rather vague and descriptive, and does not tell us precisely which technologies fall within the scope of "big data" technology.

In my view, the core principles of "big data" technology are actually very clear and can essentially be summarized in three fundamental technical principles.

**The first is technology for distributed data-processing clusters that can scale to more than one thousand servers.**

Before the concept of "big data" emerged, traditional parallel database technologies were already attempting to process massive amounts of data. For example, `Teradata`, founded in `1979`, specializes in data warehousing. Its company name itself indicates that it already aimed to process terabyte-scale data at that time. However, individual clusters in these parallel databases typically consisted of only a few dozen servers.

It was only after `Google` published its `GFS` paper in `2003` that we first saw thousands of nodes within a single cluster. This order-of-magnitude change in cluster size raised data-processing capabilities to a new level. Because clusters can scale to thousands or even tens of thousands of nodes, we can now process petabyte-scale data. Consequently, applications such as WeChat and `Facebook`, with daily active users on the order of one billion, can comfortably handle their daily data.

Of course, this order-of-magnitude change also introduced numerous new technical challenges. The various technical solutions developed to address these challenges constitute our "big data" technologies.

**The second is that these clusters of thousands of nodes are built using inexpensive PC architectures.**

In fact, the hardware used in big data clusters running in data centers today is fundamentally the same as the laptop I am using to write this lesson. Data centers may have more powerful CPUs, larger memories, and more hard drives, but I could build a comparable cluster using several computers at home.

"Big data" technology does not require supercomputers such as **Sunway TaihuLight**, `IBM` mainframes, minicomputers such as Sun's `SPARC`, or dedicated storage equipment from `EMC`. At the hardware level, big data technology is built entirely on open `PC` architectures, enabling any startup to establish its own cluster relatively easily.

Furthermore, because expensive proprietary hardware or storage equipment is unnecessary, big data technology can spread readily among companies of all sizes. Any interested programmer can develop, test, and contribute code using a personal `PC`, resulting in an exceptionally thriving technological ecosystem.

**The final principle is treating the data center as a computer (Datacenter as a Computer).**

The goal of big data technology is for developers to perceive not a cluster of one thousand servers, but a single virtual "computer." Once the various big data frameworks have been deployed, developers can write their code as though programming a single computer, without having to concern themselves with issues such as system availability and data consistency.

All big data frameworks aim to make processing massive amounts of data straightforward, even for engineers without knowledge of the underlying big data technologies.

![Data Center](images/ch01-1.webp)

Large clusters make processing massive amounts of data **possible**; open PC architectures make it **inexpensive**; and effective encapsulation and abstraction make it **easy**. These are the foundations that enable virtually anyone to use big data technology today. These three core technical principles truly catalyzed the development of big data technology and made the entire technological ecosystem exceptionally prosperous.

## The Origins and Evolution of Big Data Technology

At this point, you may ask where these three core technical principles came from. They certainly did not appear out of nowhere through some "**deus ex machina**."

In fact, the flourishing development of the entire big data field can be attributed to real requirements encountered by Google. The vast majority of the big data technologies we see today originated in papers published by Google and subsequently evolved into open-source systems that benefited the entire industry. In this sense, Google was the Prometheus of the big data field.

During this process, however, technological development did not proceed in a straight upward trajectory:

- **There were disputes**. For example, after the `MapReduce` paper was published, prominent database scientist **David DeWitt** published an article entitled "**MapReduce : A major step backwards**," criticizing MapReduce as a regression compared with parallel databases.

- **There were compromises**. For example, `Bigtable` supported neither cross-row transactions nor `SQL`. It was only with the publication of `MegaStore` five years later that these two issues began to be addressed.

- **There were also unsuccessful attempts**, notably `Sawzall` and `Pig`. Before publishing the MapReduce paper, Google had already introduced Sawzall, a domain-specific language (DSL) for writing MapReduce jobs. Yahoo also completed its corresponding open-source implementation, Apache Pig, relatively early. However, ten years later, our mainstream choices are SQL or DataFrame interfaces. Pig now has relatively few users, and Google has not been heard mentioning Sawzall again.

Thus, the development of big data technology is a typical example of technological engineering evolution. By following this history, we can examine engineers' exploration and selection of technologies, as well as the choices that history ultimately revealed to be correct.

Next, let us examine the historical development of big data technology and understand why each of these papers and open-source systems emerged.

### Origins of the Requirements

I believe there was a historical inevitability to Google's role in igniting the development of big data.

As a search engine, Google faced greater data-related challenges than any other Internet company. An e-commerce company such as Amazon or a web portal such as Yahoo only needed to store data associated with its own website. Google, by contrast, needed to crawl and store web page data from all websites.

Moreover, storing the data was not sufficient. As early as 1999, Google's two founders published the PageRank paper. This meant that Google did not simply rank search results according to keywords appearing on web pages; instead, it had to perform many rounds of iterative computation based on backlink relationships among pages before determining their final rankings. Continually increasing search request volumes also required Google to provide rapidly responding online services.

### The Three Foundational Systems and Their Infrastructure

Faced with these three requirements—storage, computation, and online services—Google published three influential papers in 2003, 2004, and 2006, respectively. These are commonly referred to as the three foundational systems of big data: **GFS**, **MapReduce**, and **Bigtable**.

The GFS paper, published in 2003, primarily addressed **data storage**. As a distributed file system comprising thousands of nodes, it enabled Google to store all the data it needed relatively easily.

The MapReduce paper, published in 2004, primarily addressed **data computation**. Drawing inspiration from Lisp, Google used two simple functions, **Map** and **Reduce**, to abstract computation over massive datasets. This meant that people processing data no longer needed extensive expertise in distributed systems development. Google's PageRank algorithm could also be implemented through multiple iterations of MapReduce.

Consequently, whether storing data with GFS or processing it with MapReduce, system throughput was no longer a problem because all data reads and writes were sequential. However, neither system adequately addressed high-performance random data reads and writes.

To address this problem, Bigtable, published in 2006, entered the historical stage. It used GFS directly as its underlying storage, managed cluster partitioning and scheduling, and employed the underlying MemTable + SSTable storage format to address high-performance random reads and writes in large clusters using mechanical hard drives.

The following figure illustrates the technical advantages and disadvantages of Google's three foundational systems with respect to these three types of problems.

![The Three Foundational Systems](images/ch01-2.webp)

At this point, the papers on GFS, MapReduce, and Bigtable had completed the architectural designs for the three core areas of "storage," "computation," and "real-time services." However, these three papers also depended on two infrastructure components.

The first was distributed locking to ensure data consistency. To address this issue, in the same year that Google published Bigtable, it also published its paper on the Chubby lock service, which implemented the Paxos algorithm. I will explain that paper in detail in the foundational knowledge lesson on the distributed lock service Chubby.

The second concerned how to serialize data and how distributed systems communicate with one another. Google did not discuss this issue in the preceding papers. Therefore, in the foundational knowledge lesson entitled "Serialization with Thrift: Do We Need to Predict the Future to Be Backward Compatible?", we will examine the Thrift-related paper published by Facebook in 2007.

> **Additional information**: In fact, HBase, the open-source implementation of Bigtable, uses Thrift as its protocol for communicating with external systems written in multiple languages. Twitter also open-sourced elephant-bird, enabling MapReduce on Hadoop to use Thrift conveniently for data serialization.

![Big Data Systems](images/ch01-3.webp)

### OLAP and OLTP Databases

GFS, MapReduce, and Bigtable ignited development throughout the industry, but the evolution of the entire big data field had only just begun. In fact, GFS, MapReduce, and Bigtable were all still relatively rudimentary system designs at that time.

Let us first examine MapReduce. As a computation engine, it began evolving in the following directions.

> **Supplementary note**: Regarding GFS as a storage system, Google did not publish a paper on its successor, the **Colossus system**. Furthermore, the consistency issues requiring optimization in GFS were thoroughly explained during the evolution from Bigtable to Spanner, so we will set GFS aside for the moment in this course.

**The first direction was the programming model.** The MapReduce programming model still required engineers to write programs. Its direction of evolution was therefore to further lower the barrier to writing MapReduce jobs through a DSL.

Although Google published Sawzall and Yahoo implemented Pig, the eventual winner in the first stage of this field was Hive, published by Facebook in 2009. Through HQL, a language largely similar to SQL, Hive significantly lowered the barrier to data processing and became the de facto standard for big data warehousing.

**The next direction was the execution engine.** Although Hive presented a SQL-like interface, its underlying execution still consisted of individual MapReduce jobs. Consequently, it had high latency and could not serve as an interactive system for data analysts. In 2010, Google published its paper on Dremel, an interactive query engine employing columnar data storage combined with parallel database techniques. Dremel thus not only provided a SQL interface, but also replaced MapReduce as the execution engine.

**The final direction concerned multiple rounds of iteration.** In the MapReduce model, each MapReduce job requires one round of disk reads and writes, and data exchanged between Map and Reduce must also first be written to disk. Consequently, both relatively complex Hive SQL queries and machine learning algorithms requiring hundreds of iterations waste considerable disk I/O.

In the same year that the Dremel paper appeared, **Matei Zaharia**, a doctoral student at Berkeley, published the Spark paper. By placing data in memory rather than on disk, Spark substantially improved distributed data computation performance.

At this point, we can see that the entire technology community was continuously optimizing and improving computation performance around MapReduce. Hive, Dremel, and Spark fundamentally advanced MapReduce from the respective perspectives of easier programming, faster query responses, and faster single-round and multi-round iterative computation.

Having examined the evolution of MapReduce, let us turn to the other branch of development: Bigtable.

As a database for online services, Bigtable evolved as follows:

- **The first issues were transactions and schemas.** In 2011, Google published the MegaStore paper. Built on top of Bigtable, MegaStore implemented a SQL-like interface, provided schemas, and supported simple cross-row transactions. Whereas Bigtable sacrificed various relational database features to achieve scalability, MegaStore began gradually restoring relational database capabilities on top of Bigtable.

- **The next issues were geographically distributed active-active operation and cross-data-center deployment.** Google's Spanner, published in 2012, could achieve "global consistency." This essentially addressed both issues and provided us with a "global database" for the first time.

![Big Data Systems](images/ch01-4.webp)

The figure above illustrates how MapReduce and Bigtable evolved step by step through the milestones discussed earlier. In essence, whereas MapReduce's iterative evolution continuously optimized OLAP-style data-processing performance, Bigtable's evolution acquired additional relational database capabilities while preserving scalability.

### Evolution of Abstractions for Real-Time Data Processing

From MapReduce to Dremel, data query response times were substantially reduced. However, the data being computed remained fixed and predetermined, meaning that systems often exhibited data latency ranging from several minutes to several hours.

To address this problem, **stream processing** entered the historical stage.

First, **Yahoo** published the S4 paper in 2010 and open-sourced S4 in 2011. At almost the same time, **Twitter** engineer **Nathan Marz** single-handedly open-sourced Storm, which became the industry's de facto standard for a considerable period. Like GFS, Storm also supported **at-least-once** data processing. Furthermore, based on Storm and MapReduce, Nathan proposed the **Lambda architecture**, which can be regarded as the first big data processing architecture coordinating stream and batch processing.

Next, in 2011, the Kafka paper was published. Initially, Kafka was simply a message queue and appeared to be more of a replacement for data transmission components such as Scribe. However, because messages sent through Kafka could achieve **exactly-once** semantics, people began considering whether Kafka itself could address the message duplication problem that Storm handled inadequately. Kafka gradually evolved to provide real-time data processing solutions such as Kafka Streams. Subsequently, in 2014, Kafka author **Jay Kreps** proposed the **Kappa architecture**, which can be described as the first generation of unified stream-and-batch big data processing architectures.

At this point, you may notice that Google appears to have played little role in big data stream processing. Indeed, in this field, Google's papers on FlumeJava and MillWheel did not have the same influence as its three foundational systems or Spanner.

However, in 2015, Google published its Dataflow model, which can be regarded as the best synthesis and abstraction of stream processing models. To the present day, Dataflow has become a genuinely unified stream-and-batch big data processing architecture. The subsequently open-sourced Flink and Apache Beam were implemented entirely according to the Dataflow model.

![Big Data Systems](images/ch01-5.webp)

I have prepared the following figure specifically to illustrate the relationships and chronological connections among these papers. When you find a particular paper confusing, you can consult the corresponding preceding and subsequent papers to understand the origins and evolution of the problem it addresses.

![Big Data Systems](images/ch01-6.webp)

### Resource Scheduling Across All Servers

With the rapid development of the big data field, data centers now contain increasing numbers of servers, and our requirements for data consistency are becoming increasingly stringent.

To address consistency problems, distributed locks based on the Paxos protocol were introduced. However, Paxos performance was poor, leading to the subsequent development of the Multi-Paxos protocol.

The next problem was that Paxos was difficult to understand, resulting in the emergence of the more readily understandable Raft algorithm. The etcd system on which Kubernetes depends is implemented using the Raft protocol. In the subsequent resource scheduling section, we will examine how the Raft protocol is implemented and what the underlying infrastructure on which modern distributed systems depend looks like.

Moreover, precisely because data centers contained increasing numbers of servers, existing system deployment methods became increasingly wasteful.

Previously, a computing cluster would generally have exclusive use of a set of servers, and much of the time our server resources remained idle. This was not particularly important when there were very few servers, but with hundreds or even thousands of servers, the cost of wasted hardware and electricity became unbearable.

Consequently, maximizing hardware resource utilization became an essential requirement. Our perspective on distributed systems therefore shifted from virtual machines to containers, which also explains the origin of Kubernetes. In the subsequent resource scheduling section, we will explore Kubernetes in depth as a more abstract and comprehensive resource management and scheduling system.

## Summary

Finally, I have listed below the research papers that will be examined in this course, for use as an index.

| Name | Paper Source | Publication Year |
|------|----------|----------|
| GFS | The Google File System | 2003 |
| MapReduce | MapReduce: Simplified data processing on large cluster | 2004 |
| Bigtable | Bigtable: A distributed storage system for structured data | 2006 |
| Chubby | The Chubby lock service for loosely-coupled distributed system | 2006 |
| Thrift | Thrift:Scalable cross-language services implementation | 2009 |
| Hive | Hive: a warehousing solution over a map-reduce framework | 2009 |
| Dremel | Dremel: interactive analysis of web-scale datasets | 2010 |
| Spark | Spark: Cluster computing with working sets | 2010 |
| Megastore | Megastore: Providing scalable, highly available storage for interactive services | 2011 |
| Spanner | Spanner: Google's globally distributed database | 2012 |
| S4 | S4: Distributed stream computing platform | 2010 |
| Storm | Storm@Twitter | 2014 |
| Kafka | Kafka: A distributed messaging system for log processing | 2011 |
| Dataflow | The dataflow model: a practical approach to balancing correctness, latency, and cost in massive-scale, unbounded, out-of-order data processing | 2015 |
| RAFT | In search of an understandable consensus algorithm | 2014 |
| Borg | Large-scale cluster management at Google with Borg | 2015 |
| Kubernetes | Borg, Omega, and Kubernetes | 2016 |

The dozen or so papers mentioned in this lesson represent only the tip of the iceberg in the development of big data over the 12 years from 2003 to 2015.

Many other papers are also worth reading. For example, in connection with Bigtable, you can read the papers on Cassandra and Dynamo, which take somewhat different approaches to distributed data. In connection with Borg and Kubernetes, you can examine the paper on the Mesos scheduling system.

Articles such as "100 Papers on Open-Source Big Data Architecture" are also available online. If you wish to pursue the big data field in depth, you can selectively read additional papers from such collections.

## Recommended Reading

If you feel that today's lesson has left you wanting to learn more, I recommend reading the survey article ["Big Data: A Survey"](../../../paper/Chen%20et%20al.%20-%202014%20-%20Big%20Data%20A%20Survey.pdf), which will give you a more comprehensive and in-depth understanding of big data technology. In addition, after completing this course, if you wish to explore additional big data technologies in greater depth, you can use the references in Big Data: A Survey as a roadmap for studying further cited papers.

## Post-Lesson Reflection

Apart from these papers, which other research papers and open-source frameworks do you think have made important contributions to the development of the big data field? What important problems do you think they primarily addressed?
