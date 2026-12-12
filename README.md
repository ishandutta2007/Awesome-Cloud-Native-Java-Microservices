# Awesome-Cloud-Native-Java-Microservices

# Top Cloud-Native Java Microservices Tools Ecosystem

<p align="center">
  <a href="https://github.com"><img src="https://shields.io✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
  <img src="https://shields.io" alt="Stars"/>
  <img src="https://shields.io" alt="Forks"/>
  <img src="https://shields.io" alt="Issues"/>
  <img src="https://shields.io" alt="License"/>
  <img src="https://shields.io" alt="PRs Welcome"/>
  <a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>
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

> Enterprise Java powers over **35% of global cloud-native backend microservices** in 2026, propelled by rapid enterprise upgrades to **Java 21/25 LTS**, **Spring Boot 3.x/4.x**, **Quarkus**, **Micronaut**, and **Oracle Helidon 4**. Commercial cloud PaaS and enterprise runtime subscriptions (**Microsoft Azure**, **AWS**, **Google Cloud**, **Oracle GraalVM**, **IBM WebSphere Liberty**, **VMware Tanzu Spring**, **Red Hat Runtimes**, **Payara Enterprise**) anchor regulated production workloads, while open-source frameworks (**Spring Boot**, **Quarkus**, **Vert.x**, **Micronaut**, **Ktor**, **Open Liberty**, **Helidon**, **Testcontainers**) drive global developer velocity.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud PaaS runtimes and Enterprise-Supported Java Microservices Platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Supported Frameworks & Runtimes | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Microsoft Azure Container Apps (& Spring Runtime)](https://microsoft.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🔷 Serverless Kubernetes PaaS with built-in Java buildpacks, managed Spring Config/Eureka components, and KEDA auto-scaling. | Spring Boot, Quarkus, Micronaut, Helidon, Jakarta EE, OpenJDK 21/25, GraalVM | **Pay-as-you-go** (vCPU-sec + GiB-sec metered; Dedicated plans from **~$0.06/hr**) | **Permanent Free Tier**: **180,000 vCPU-seconds**, 360,000 GiB-seconds & 2M HTTP requests **free/month** |
| **[AWS App Runner & Elastic Beanstalk](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 Fully managed container and JVM PaaS deploying Spring Boot, Quarkus, and Micronaut services directly from source or ECR with auto-TLS. | Spring Boot, Quarkus, Micronaut, Corretto JDK 17/21/25, Docker/GraalVM containers | **Pay-as-you-go** (Provisioned container memory **$0.007/GB-hr** + active vCPU **$0.064/vCPU-hr**) | **Permanent Free Tier**: AWS Elastic Beanstalk control plane is **free** (+750 hrs/mo EC2 free tier for 12 mos) |
| **[Google Cloud Run](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Serverless container platform running GraalVM Native Image and CRaC-enabled Java microservices with sub-second scale-to-zero. | Spring Boot, Quarkus, Micronaut, Helidon, Ktor, GraalVM Native Image, Buildpacks | **Pay-as-you-go** (**$0.000024/vCPU-second** + **$0.0000025/GiB-second** + $0.40/million requests) | **Permanent Free Tier**: **180,000 vCPU-seconds**, 360,000 GiB-seconds & **2 million requests/month** free forever |
| **[Oracle GraalVM Enterprise & Helidon Support](https://oracle.com)** | **~$400B+ Parent Market Cap** (NYSE: ORCL) | 🏛️ High-performance JIT/AOT compiler and enterprise runtime support for **Oracle Helidon**, **Micronaut**, and **Spring Boot** (included free on OCI). | Oracle Helidon SE/MP, Micronaut, Spring Boot, GraalVM Native Image, Oracle Java SE | **$15/month per employee** (Java SE Universal Subscription; **Free on Oracle Cloud Infrastructure**) | **Permanent Free Tier**: **100% Free** on Oracle Cloud Infrastructure (OCI) + **GraalVM Community Edition** free |
| **[IBM WebSphere Liberty (Commercial Open Liberty)](https://ibm.com)** | **~$200B+ Public Market Cap** (NYSE: IBM) | 🔵 Enterprise-supported commercial edition of **Open Liberty** featuring InstantOn (CRIU checkpoint restore), Jakarta EE, and MicroProfile. | Jakarta EE 10/11, Eclipse MicroProfile, Spring Boot, Semeru Runtime OpenJ9, InstantOn | **VPC / Core-based** (Starts around **~$200–$450+/VPC/month**; enterprise hybrid cloud licensing) | **Permanent Free Tier**: **Open Liberty** upstream is 100% free & open-source + **IBM Cloud Lite** free tier |
| **[VMware Tanzu Spring (Broadcom)](https://spring.io)** | **~$800B+ Parent Market Cap** (NASDAQ: AVGO; Broadcom) | 🍃 Commercial enterprise support, extended LTS patches, CVE backports, and Tanzu Platform runtime for Spring Boot microservices. | Spring Boot, Spring Cloud, Spring Security, Spring AI, Tanzu Platform for Cloud Foundry | **Quote-based** (Per-core or per-container annual enterprise subscription; Spring Academy Pro ~$299/yr) | **Permanent Free Tier**: All **Spring Boot & Spring Cloud** open-source frameworks are 100% Apache-2.0 free |
| **[Red Hat Build of Quarkus](https://redhat.com)** | **~$200B+ Parent Market Cap** (IBM subsidiary; Red Hat) | 🎩 Enterprise-hardened, FIPS-compliant distribution of **Quarkus** with long-term production support and OpenShift Serverless integration. | Quarkus, Eclipse MicroProfile, Jakarta EE, Camel Quarkus, Mandrel GraalVM Native | **Quote-based** (Included with Red Hat Runtimes / OpenShift subscriptions; per-core annual pricing) | **Permanent Free Tier**: **Red Hat Developer Subscription for Individuals** (free production-grade access) |
