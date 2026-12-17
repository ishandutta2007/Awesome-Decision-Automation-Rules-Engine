# Awesome-Decision-Automation-Rules-Engine

## Top Decision Automation & Rules Engine Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Business Rules Management Systems (BRMS), DMN Decision Engines, Policy-as-Code, Feature Flagging & Real-Time Scoring*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Decision Automation & Rules Engines**. These tools decouple complex business logic from application code using Decision Model and Notation (DMN) tables, Rete/Phreak forward-chaining inference algorithms, declarative policy-as-code engines, no-code rule builders, real-time credit/risk scoring pipelines, and auditable decision workflows across enterprise and cloud-native architectures.



**Examples** include Oracle Intelligent Advisor, FICO Blaze Advisor, Pega Decision Hub, Camunda, Drools, InRule, Decisions, Sparkling Logic, Higson, and Taktile (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, DMN execution, high-throughput rule evaluation, policy-as-code governance, and visual decision modeling — ideal for enterprise architects, backend engineers, risk/fintech teams, and workflow developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global **Business Rules Management System (BRMS)** market is valued at approximately **$1.8B–$2.5B in 2026** (within a broader **Decision Automation & Decision Intelligence** market of **$15.7B–$20.7B**), growing at an 8%–11% CAGR. The sector is **concentrated at the top**—where legacy enterprise giants like IBM, Oracle, FICO, and Pegasystems dominate regulated banking, insurance, and government deployments—while **moderately to highly fragmented in the mid-tier and specialized segments**, with cloud-native, low-code, and DMN-focused challengers (such as Camunda, Taktile, Decisions, and InRule) competing on agility and developer experience.

## SaaS/Hosted Platforms

| Product | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Red Hat Decision Manager / IBM BAMOE](https://ibm.com)** | Commercial enterprise distribution of Drools and Kogito providing long-term support, enterprise SLAs, and cloud-native business rule execution. | ~$62.8B annual revenue (IBM) | ~$10,000+/yr est. (VPC-based enterprise quote) | No self-serve SaaS free tier; free local prototyping via open-source Drools/Kogito & BAMOE VS Code tools, or sales-assisted PoC |
| **[Oracle Intelligent Advisor](https://oracle.com)** | Enterprise decision automation platform enabling policy analysts to author natural-language business rules and auditable eligibility explanations. | ~$53.0B annual revenue (Oracle) | ~$50,000+/yr est. (session/agent/API quote) | No standalone self-serve trial; 30-day OCI Free Trial ($300 credits) & free offline sample models/learning paths |
| **[FICO Blaze Advisor](https://fico.com)** | Industry-standard enterprise BRMS widely used in financial services, insurance, and retail for high-volume credit origination and fraud detection. | ~$1.7B annual revenue (FICO) | ~$150,000+/yr est. (annual enterprise license) | No public self-serve free trial; free guided demo & sales-assisted Proof of Concept (PoC) on request |
| **[Pega Customer Decision Hub](https://pega.com)** | Real-time AI-powered decisioning engine combining predictive analytics, business rules, and next-best-action arbitration. | ~$1.5B annual revenue (Pegasystems) | ~$100,000+/yr est. (enterprise cloud/scale quote) | No direct free trial for CDH; free Pega Community Edition sandbox available for core low-code platform exploration |
| **[Camunda 8 (SaaS / Enterprise DMN)](https://camunda.com)** | Cloud-native process orchestration and decision automation platform featuring high-throughput FEEL evaluation and visual DMN tables. | ~$200M ARR / $1B+ valuation | $0 (Free tier); paid starter from ~$49–$99/mo | 30-day free trial for cluster execution; permanently free Web Modeler (unlimited BPMN/DMN modeling, up to 5 seats, community support) |
| **[Taktile](https://taktile.com)** | Modern automated decisioning platform tailored for fintech and risk teams to build, backtest, A/B test, and deploy credit and fraud rules. | ~$500M–$1B est. valuation ($189M raised) | ~$50,000–$100,000+/yr est. (enterprise quote) | No self-serve free trial or free tier; custom demo & sales-led onboarding/scoping required |
| **[Decisions](https://decisions.com)** | No-code business process and rules automation platform offering visual rule designers, truth tables, scoring matrices, and workflow orchestration. | ~$15M–$58M est. ARR / ~$130M–$200M est. valuation | ~$2,000+/mo est. (tiered Bronze/Silver/Gold quote) | No self-serve free trial; custom product demo & consultation available on request |
| **[Higson](https://higson.io)** | High-performance enterprise business rules engine built in Java for insurance, banking, and telecoms with ultra-low-latency evaluation. | ~$17.4M est. annual revenue (Decerto) | $0.63/hr (AWS PAYG) or $10,000/yr (Enterprise) | Free browser/Docker local demo; 3-month free developer license or guided PoC on request |
| **[InRule Decision Platform](https://inrule.com)** | Enterprise decision platform combining a no-code business rule authoring studio, ML model integration, and explainable AI decisioning. | ~$10M–$15M est. ARR | ~$25,000+/yr est. (modular enterprise quote) | No self-serve freemium tier; evaluation license & PoC trial available upon sales request |
| **[Sparkling Logic SMARTS](https://sparklinglogic.com)** | Cloud-based decision management platform featuring visual decision modeling, RedPen predictive analytics, and automated rule discovery. | ~$1.3M est. annual revenue | ~$20,000+/yr est. (enterprise quote) | Free trial & evaluation environment available upon request via official website |



## Open-Source GitHub Projects



- **[Drools (Apache KIE)](https://github.com)**  

  Flagship open-source Business Rules Management System (BRMS) in Java implementing the Phreak inference algorithm, forward/backward chaining, DRL rule syntax, and full DMN standard support.



- **[Apache Kogito (Apache KIE)](https://github.com)**  

  Cloud-native business automation toolkit built on Drools and jBPM, compiling DMN decision models and BPMN processes into lightweight Quarkus and Spring Boot microservices.



- **[GoRules ZEN Engine](https://github.com)**  

  High-performance, cross-platform open-source business rules engine written in Rust with native bindings for Node.js, Python, Go, and Java, supporting visual JSON Decision Models (JDM).



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF general-purpose policy-as-code and decision engine using the declarative Rego language to evaluate complex authorization, compliance, and routing decisions across microservices.



- **[Camunda Zeebe & DMN Engine (Community)](https://github.com)**  

  Source-available/open-source distributed workflow and DMN decision engine featuring a native Scala FEEL (Friendly Enough Expression Language) evaluator and visual modeler.



- **[Nools / json-rules-engine](https://github.com)**  

  Lightweight, declarative open-source rules engine written in JavaScript/TypeScript where business rules are expressed in clean JSON structures for Node.js and browser apps.



- **[Easy Rules](https://github.com)**  

  Simple, lightweight Java rules engine inspired by Martin Fowler's rules engine pattern, allowing developers to define rules via annotations, MVEL, SpEL, or YAML/JSON descriptors.



- **[Clara Rules](https://github.com)**  

  Forward-chaining Rete-based rules engine written in Clojure and ClojureScript designed for immutable data structures, composable rule sets, and truth maintenance.



- **[Durable Rules](https://github.com)**  

  Polyglot open-source forward-chaining Rete rules engine implemented in C with bindings for Python, Node.js, and Ruby for real-time event stream and state correlation.



- **[OpenL Tablets](https://github.com)**  

  Open-source Business Rules Management System that treats Excel spreadsheets and Word documents directly as executable decision tables, scoring matrices, and rule repositories.



- **[DMN Modeler (`dmn-js` by Camunda)](https://github.com)**  

  Embeddable open-source web toolkit for viewing and editing DMN 1.3 decision tables, Decision Requirements Diagrams (DRDs), and literal expressions in JavaScript applications.



- **[FEEL Scala (`feel-scala`)](https://github.com)**  

  Open-source parser and interpreter for the OMG DMN Friendly Enough Expression Language (FEEL), enabling readable business expressions inside JVM decision engines.



- **[RuleBook](https://github.com)**  

  Modern, lightweight Java rules engine utilizing Java 8+ lambdas and the Chain of Responsibility pattern to build readable, type-safe decision pipelines.



- **[URule](https://github.com)**  

  Open-source Java-based business rules engine featuring a browser-based visual designer for decision tables, decision trees, scorecards, and rule flows.



- **[LiteFlow](https://github.com)**  

  Lightweight, high-performance open-source component-based rule and orchestration engine for Java supporting hot-reloading of decision scripts (Groovy, Lua, Python, QLExpress).



- **[QLExpress (Alibaba)](https://github.com)**  

  Battle-tested open-source dynamic scripting and business rules engine built by Alibaba for high-concurrency e-commerce pricing, promotions, and risk evaluation.



- **[Grule Rule Engine](https://github.com)**  

  Clean, expressive open-source Rete-inspired rules engine written in Go featuring a C/Java-like DSL for evaluating complex struct-based business logic.



- **[JsonLogic](https://github.com)**  

  Portable, language-agnostic open-source format for serializing complex boolean logic and business rules as pure JSON that can be evaluated identically on both frontend and backend.



- **[CEL (Common Expression Language - Google)](https://github.com)**  

  Fast, non-Turing-complete, memory-safe open-source expression evaluation engine used for policy decisions, validation rules, and attribute-based access checks.



- **[Cedar Policy (AWS)](https://github.com)**  

  Open-source, formally verified policy-as-code language and evaluation engine written in Rust for expressing fast, auditable fine-grained authorization decisions.



### Additional Strong Open-Source Options



- **[OpenFeature](https://github.com)** — CNCF vendor-agnostic standard and SDK ecosystem for dynamic feature flagging and runtime behavioral decisioning.

- **[Unleash](https://github.com)** — Open-source feature management and progressive delivery platform enabling real-time activation rules, user segmentation, and A/B experiments.

- **[Flagsmith](https://github.com)** — Open-source feature flag and remote configuration service with a built-in rule engine for targeting segments and multivariate tests.

- **[Experta (Pyknow)](https://github.com)** — Python library for building CLIPS-inspired forward-chaining expert systems and declarative rule engines.
