<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud-Native Java Microservices Banner" width="100%" />
</p>

# 🚀 Awesome Cloud-Native Java Microservices

## Top Cloud-Native Java Microservices Frameworks, PaaS Runtimes & Tools Ecosystem (2026)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Native-Java-Microservices/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Native-Java-Microservices?style=flat-square" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Native-Java-Microservices/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Native-Java-Microservices?style=flat-square" alt="Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Native-Java-Microservices/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Native-Java-Microservices?style=flat-square" alt="Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Native-Java-Microservices/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Native-Java-Microservices?style=flat-square" alt="License"/></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>



---



# 🚀 Awesome Cloud-Native Java Microservices



> 🌟 A curated directory of leading Commercial Cloud-Native Java Platforms, Enterprise Runtimes & Managed PaaS offerings, and open-source JVM microservices frameworks (`Spring Boot`, `Quarkus`, `Micronaut`, `Helidon`, `Vert.x`, `Ktor`, `Dropwizard`, `Open Liberty`, `Payara`), GraalVM AOT native compilers, and distributed resilience/RPC (`Resilience4j`, `gRPC-Java`, `Dapr`, `Testcontainers`) repositories.



---



## 📌 Overview



Modern **Cloud-Native Java Microservices** have undergone a generational renaissance—combining **Java 21/25 Virtual Threads (Project Loom)**, **GraalVM Ahead-of-Time (AOT) native image compilation**, **CRaC (Coordinated Restore at Checkpoint)** sub-50ms cold starts, and **Eclipse MicroProfile / Jakarta EE** standards to run ultra-dense workloads on Kubernetes and serverless platforms.



This repository tracks the modern Cloud-Native Java Microservices ecosystem across two distinct layers:

- ☁️ **SaaS / Hosted Platforms & Enterprise Commercial Distributions**: Managed PaaS runtimes, commercial JDK/GraalVM distributions, and enterprise-supported microservice application platforms (e.g., Azure Spring Apps / Container Apps, AWS App Runner / Elastic Beanstalk, Google Cloud Run, Oracle GraalVM Enterprise & Helidon Support, IBM WebSphere Liberty, VMware Tanzu Spring Enterprise, Red Hat Build of Quarkus, JetBrains Ktor / Space, Payara Enterprise, Micronaut Enterprise Support).

- 🛠️ **Open-Source GitHub Projects**: Core JVM microservices frameworks (`Spring Boot`, `Quarkus`, `Micronaut`, `Oracle Helidon`, `Eclipse Vert.x`, `Ktor`, `Dropwizard`, `Open Liberty`, `Payara Micro`), native/checkpoint engines (`GraalVM Community`, `CRaC`), resilience & distributed runtimes (`Resilience4j`, `Netflix Conductor`, `Temporal Java SDK`, `Armeria`, `Javalin`), and testing/observability tools (`Testcontainers`, `Micrometer`).



---



## 📑 Table of Contents



- [💡 Core Cloud-Native Java Microservices Concepts](#-core-cloud-native-java-microservices-concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core Cloud-Native Java Microservices Concepts



| Concept / Standard | Full Form / Mechanism | Primary Focus |

|:---|:---|:---|

| **AOT Native Image & Project Loom** | `GraalVM Native Image` + `Java Virtual Threads` + `CRaC` | ⚡ Achieving <50ms startup times, 5x–10x lower RSS memory footprints, and millions of concurrent blocking I/O threads on Kubernetes. |

| **Build-Time Dependency Injection** | Compile-Time Reflection-Free Wiring (`Quarkus`, `Micronaut`, `Spring AOT`) | 🏗️ Shifting classpath scanning, bean wiring, and proxy generation from runtime startup to build time. |

| **MicroProfile & Jakarta EE Specs** | `Health`, `Metrics`, `OpenTelemetry`, `Fault Tolerance`, `Config` & `REST` | 📡 Standardizing cloud-native liveness/readiness probes, circuit breakers, JWT security, and OTLP tracing across JVM runtimes. |



---



## 📊 Sector Overview & Market Dynamics



> **Estimated Market Size & Structure:** The global cloud-native Java microservices and enterprise JVM runtime market is estimated at **$18B–$25B+ annually** (spanning cloud PaaS, commercial JDK/GraalVM subscriptions, and enterprise middleware). The sector is **moderately concentrated** at the infrastructure layer—dominated by hyperscalers (**AWS, Microsoft Azure, Google Cloud**) and major enterprise vendors (**Oracle, IBM/Red Hat, Broadcom/VMware**) while remaining **innovatively fragmented** at the developer framework layer (**Spring Boot, Quarkus, Micronaut, Helidon, Vert.x, Ktor**).



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Cloud PaaS runtimes and Enterprise-Supported Java Microservices Platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Supported Frameworks & Runtimes | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Microsoft Azure Container Apps (& Spring Runtime)](https://microsoft.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🔷 Serverless Kubernetes PaaS with built-in Java buildpacks, managed Spring Config/Eureka components, and KEDA auto-scaling. | Spring Boot, Quarkus, Micronaut, Helidon, Jakarta EE, OpenJDK 21/25, GraalVM | **Pay-as-you-go** (vCPU-sec + GiB-sec metered; Dedicated plans from **~$0.06/hr**) | **Permanent Free Tier**: **180,000 vCPU-seconds**, 360,000 GiB-seconds & 2M HTTP requests **free/month** |

| **[AWS App Runner & Elastic Beanstalk](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 Fully managed container and JVM PaaS deploying Spring Boot, Quarkus, and Micronaut services directly from source or ECR with auto-TLS. | Spring Boot, Quarkus, Micronaut, Corretto JDK 17/21/25, Docker/GraalVM containers | **Pay-as-you-go** (Provisioned container memory **$0.007/GB-hr** + active vCPU **$0.064/vCPU-hr**) | **Permanent Free Tier**: AWS Elastic Beanstalk control plane is **free** (+750 hrs/mo EC2 free tier for 12 mos) |

| **[Google Cloud Run](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Serverless container platform running GraalVM Native Image and CRaC-enabled Java microservices with sub-second scale-to-zero. | Spring Boot, Quarkus, Micronaut, Helidon, Ktor, GraalVM Native Image, Buildpacks | **Pay-as-you-go** (**$0.000024/vCPU-second** + **$0.0000025/GiB-second** + $0.40/million requests) | **Permanent Free Tier**: **180,000 vCPU-seconds**, 360,000 GiB-seconds & **2 million requests/month** free forever |

| **[VMware Tanzu Spring (Broadcom)](https://spring.io)** | **~$800B+ Parent Market Cap** (NASDAQ: AVGO; Broadcom) | 🍃 Commercial enterprise support, extended LTS patches, CVE backports, and Tanzu Platform runtime for Spring Boot microservices. | Spring Boot, Spring Cloud, Spring Security, Spring AI, Tanzu Platform for Cloud Foundry | **Quote-based** (Per-core or per-container annual enterprise subscription; Spring Academy Pro ~$299/yr) | **Permanent Free Tier**: All **Spring Boot & Spring Cloud** open-source frameworks are 100% Apache-2.0 free |

| **[Oracle GraalVM Enterprise & Helidon Support](https://oracle.com)** | **~$400B+ Parent Market Cap** (NYSE: ORCL) | 🏛️ High-performance JIT/AOT compiler and enterprise runtime support for **Oracle Helidon**, **Micronaut**, and **Spring Boot** (included free on OCI). | Oracle Helidon SE/MP, Micronaut, Spring Boot, GraalVM Native Image, Oracle Java SE | **$15/month per employee** (Java SE Universal Subscription; **Free on Oracle Cloud Infrastructure**) | **Permanent Free Tier**: **100% Free** on Oracle Cloud Infrastructure (OCI) + **GraalVM Community Edition** free |

| **[IBM WebSphere Liberty (Commercial Open Liberty)](https://ibm.com)** | **~$200B+ Public Market Cap** (NYSE: IBM) | 🔵 Enterprise-supported commercial edition of **Open Liberty** featuring InstantOn (CRIU checkpoint restore), Jakarta EE, and MicroProfile. | Jakarta EE 10/11, Eclipse MicroProfile, Spring Boot, Semeru Runtime OpenJ9, InstantOn | **VPC / Core-based** (Starts around **~$200–$450+/VPC/month**; enterprise hybrid cloud licensing) | **Permanent Free Tier**: **Open Liberty** upstream is 100% free & open-source + **IBM Cloud Lite** free tier |

| **[Red Hat Build of Quarkus](https://redhat.com)** | **~$200B+ Parent Market Cap** (IBM subsidiary; Red Hat) | 🎩 Enterprise-hardened, FIPS-compliant distribution of **Quarkus** with long-term production support and OpenShift Serverless integration. | Quarkus, Eclipse MicroProfile, Jakarta EE, Camel Quarkus, Mandrel GraalVM Native | **Quote-based** (Included with Red Hat Runtimes / OpenShift subscriptions; per-core annual pricing) | **Permanent Free Tier**: **Red Hat Developer Subscription for Individuals** (free production-grade access) |


---

## 🛠️ Open-Source GitHub Projects

### 🏆 Top Open-Source Repositories (Ranked by Stars)

| Project | Stars | Category | Description & Key Capabilities |
|:---|:---|:---|:---|
| **[Spring Boot](https://github.com/spring-projects/spring-boot)** | <a href="https://github.com/spring-projects/spring-boot/stargazers"><img src="https://img.shields.io/github/stars/spring-projects/spring-boot?style=social&color=white" alt="Spring Boot Stars"/></a> | 🌱 Microservices Framework | De facto standard Java framework with auto-configuration, Virtual Threads, AOT native image support, and Actuator observability. |
| **[GraalVM](https://github.com/oracle/graal)** | <a href="https://github.com/oracle/graal/stargazers"><img src="https://img.shields.io/github/stars/oracle/graal?style=social&color=white" alt="GraalVM Stars"/></a> | ⚡ AOT Native Compiler | High-performance polyglot VM and Ahead-of-Time native image compiler for sub-50ms Java microservice startup. |
| **[Quarkus](https://github.com/quarkusio/quarkus)** | <a href="https://github.com/quarkusio/quarkus/stargazers"><img src="https://img.shields.io/github/stars/quarkusio/quarkus?style=social&color=white" alt="Quarkus Stars"/></a> | 🚀 Kubernetes-Native JVM | Supersonic Subatomic Java framework tailored for GraalVM & HotSpot with build-time DI and live coding. |
| **[Eclipse Vert.x](https://github.com/eclipse-vertx/vert.x)** | <a href="https://github.com/eclipse-vertx/vert.x/stargazers"><img src="https://img.shields.io/github/stars/eclipse-vertx/vert.x?style=social&color=white" alt="Vert.x Stars"/></a> | ⚡ Reactive Toolkit | Event-driven, non-blocking, polyglot reactive toolkit for high-throughput, low-latency JVM microservices. |
| **[Ktor](https://github.com/ktorio/ktor)** | <a href="https://github.com/ktorio/ktor/stargazers"><img src="https://img.shields.io/github/stars/ktorio/ktor?style=social&color=white" alt="Ktor Stars"/></a> | 🧩 Asynchronous Framework | Lightweight Kotlin/JVM framework by JetBrains for building asynchronous microservices and HTTP APIs. |
| **[Resilience4j](https://github.com/resilience4j/resilience4j)** | <a href="https://github.com/resilience4j/resilience4j/stargazers"><img src="https://img.shields.io/github/stars/resilience4j/resilience4j?style=social&color=white" alt="Resilience4j Stars"/></a> | 🛡️ Fault Tolerance | Lightweight fault-tolerance library offering Circuit Breaker, Rate Limiter, Retry, and Bulkhead patterns. |
| **[Dropwizard](https://github.com/dropwizard/dropwizard)** | <a href="https://github.com/dropwizard/dropwizard/stargazers"><img src="https://img.shields.io/github/stars/dropwizard/dropwizard?style=social&color=white" alt="Dropwizard Stars"/></a> | 🧙 Ops-Friendly Framework | Batteries-included Java framework bundling Jetty, Jersey, Jackson, and Metrics for production REST services. |
| **[Testcontainers Java](https://github.com/testcontainers/testcontainers-java)** | <a href="https://github.com/testcontainers/testcontainers-java/stargazers"><img src="https://img.shields.io/github/stars/testcontainers/testcontainers-java?style=social&color=white" alt="Testcontainers Stars"/></a> | 🧪 Integration Testing | Ephemeral Docker container testing library for databases, Kafka, Redis, and cloud services in JUnit. |
| **[Javalin](https://github.com/javalin/javalin)** | <a href="https://github.com/javalin/javalin/stargazers"><img src="https://img.shields.io/github/stars/javalin/javalin?style=social&color=white" alt="Javalin Stars"/></a> | 🪶 Lightweight Web | Simple, zero-magic Java & Kotlin web framework built on Jetty with OpenAPI and WebSockets support. |
| **[Micronaut](https://github.com/micronaut-projects/micronaut-core)** | <a href="https://github.com/micronaut-projects/micronaut-core/stargazers"><img src="https://img.shields.io/github/stars/micronaut-projects/micronaut-core?style=social&color=white" alt="Micronaut Stars"/></a> | 🏗️ Compile-Time DI | Modern, reflection-free JVM framework with ahead-of-time dependency injection and fast serverless cold starts. |
| **[Armeria](https://github.com/line/armeria)** | <a href="https://github.com/line/armeria/stargazers"><img src="https://img.shields.io/github/stars/line/armeria?style=social&color=white" alt="Armeria Stars"/></a> | 🌐 RPC / HTTP/2 | Netty-based microservice framework by LINE supporting gRPC, Thrift, HTTP/2, and REST simultaneously. |
| **[Oracle Helidon](https://github.com/helidon-io/helidon)** | <a href="https://github.com/helidon-io/helidon/stargazers"><img src="https://img.shields.io/github/stars/helidon-io/helidon?style=social&color=white" alt="Helidon Stars"/></a> | 🏛️ Virtual-Thread Native | Cloud-native Java framework built from the ground up on Java Virtual Threads (Níma) and MicroProfile. |
| **[Open Liberty](https://github.com/OpenLiberty/open-liberty)** | <a href="https://github.com/OpenLiberty/open-liberty/stargazers"><img src="https://img.shields.io/github/stars/OpenLiberty/open-liberty?style=social&color=white" alt="Open Liberty Stars"/></a> | 🔵 Jakarta EE & MicroProfile | Lightweight, composable enterprise Java runtime supporting Jakarta EE, MicroProfile, and InstantOn CRIU. |

---

## 📈 Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Cloud-Native-Java-Microservices&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Native-Java-Microservices&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Native-Java-Microservices&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Native-Java-Microservices&type=Date" />
 </picture>
</a>

---

## 💖 Support

If you find this repository helpful, please consider giving it a ⭐ on GitHub and sharing it with the Java & cloud-native community!

---

## 🤝 How to Contribute

Contributions are welcome! Please feel free to submit a Pull Request to add new Cloud-Native Java Microservices frameworks, PaaS platforms, or tools.

---

## ⚖️ Disclaimer

Pricing, free tier limits, and market valuations are approximate and subject to change by respective vendors. Always verify current pricing on official vendor websites.
