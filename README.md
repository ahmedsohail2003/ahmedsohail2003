# Ahmed Sohail Butt

Computer Science student at Wilfrid Laurier University building practical systems across robotics & embodied AI, data engineering, cloud infrastructure, and payments.

I enjoy the part of software delivery where a loosely defined problem becomes clear requirements, measurable success criteria, and working software.

🌐 **Portfolio: [ahmedsohail2003.github.io](https://ahmedsohail2003.github.io/)** — all projects by discipline, with the five-part WorkCell series at [/workcell](https://ahmedsohail2003.github.io/workcell/).

## 🤖 Physical AI: one simulated industrial work-cell, five learning approaches

**One robot (SO-ARM100 in MuJoCo), one manipulation task, taught five different ways — with honest measurement throughout.** Every project below shares the same simulated work-cell, publishes its datasets/models, and reports failures as carefully as successes.

| WorkCell series | Approach | Headline result |
|---|---|---|
| [Part A · Sim2Cell](https://github.com/ahmedsohail2003/workcell-partA-imitation) | Imitation learning (ACT) + domain randomization | **90% success, 87–100% robust under randomization** — incl. finding & correcting a false "0% collapse" caused by an eval-harness rendering bug + a [claim-by-claim ACT-paper reproduction report](https://github.com/ahmedsohail2003/workcell-partA-imitation/blob/master/docs/ACT_REPRODUCTION.md) |
| [Part B · TalkToTheCell](https://github.com/ahmedsohail2003/workcell-partB-vla) | Vision-language-action (SmolVLA 450M fine-tune, free-tier GPU) | **0% → 90%**, commanded in natural language; the same dataset moved ACT −15 and SmolVLA +35 — a two-sided architecture-vs-data study |
| [Part C · GraspSight](https://github.com/ahmedsohail2003/workcell-partC-grasping) | Classical perception: RGB-D → point cloud → 6-DoF pose → grasp | **20/20 end-to-end picks**, 0.58 mm ICP pose error, 0.32 mm hand-eye calibration |
| [Part D · PolicyForge](https://github.com/ahmedsohail2003/workcell-partD-rl) | Reinforcement learning + from-scratch world model | World-model planner solves Reach in **8k env steps (37× fewer than PPO)**; contact-rich Lift solved via a 4-stage reward-design study |
| [Part E · CellOps](https://github.com/ahmedsohail2003/workcell-partE-ros2) | ROS 2: SLAM + Nav2, C++ grasp service | **12/12 Nav2 goals** on a self-built SLAM map; Part C's estimator ported to C++ at **0.000 mm parity, 3.3× faster**, served over ROS 2 |
| [Datasets & models](https://huggingface.co/ahmedsohail2003) | 4 published LeRobot datasets + 5 model cards on 🤗 | Every result above is reproducible from public artifacts |

**Upstream open source:** root-caused and fixed an unsafe video-backend selection bug in [LeRobot](https://github.com/huggingface/lerobot), **merged upstream** as a co-authored commit after maintainer review ([#4307](https://github.com/huggingface/lerobot/pull/4307), superseding my [#4177](https://github.com/huggingface/lerobot/pull/4177)); a second fix for Windows Hub path normalization is under review ([#4174](https://github.com/huggingface/lerobot/pull/4174)), plus independent Windows verification of [#4121](https://github.com/huggingface/lerobot/pull/4121).

## Featured work

### [Business Intelligence Platform](https://github.com/ahmedsohail2003/YPYW-Business-Intelligence)

An end-to-end data product for a residential painting business:

- 22 functional requirements, user flows, and measurable acceptance criteria
- Python ETL with pandas, SQLAlchemy, watchdog, and automated tests
- Azure SQL provisioned through Bicep and Azure CLI
- Typed SQL reporting views and a .NET Blazor/Dapper analytics dashboard
- Privacy-safe, fixed-seed synthetic demo data

### [Multi-Agent Adversarial AI System](https://github.com/ahmedsohail2003/Multi-Agent-Adversarial-Game)

A four-person academic project comparing symbolic and generative AI agents:

- Simple, Minimax, Alpha-Beta, and Gemini-powered players
- My ownership: Gemini prompt construction, response validation, corrective re-prompting, and evaluation
- Metrics for search nodes, real API requests, first-try validity, and retries
- Python test suite and GitHub Actions CI

### [Transfer Platform](https://github.com/ahmedsohail2003/transfer-platform)

An educational e-Transfer-style system built as two Spring Boot microservices:

- REST-based account and transfer services with separate data ownership
- Account, amount, currency, and insufficient-funds validation
- Saga-style compensation when a credit fails after a debit
- 45 JUnit, Mockito, and MockMvc tests
- OpenAPI, Docker Compose, Kubernetes, and CI

## Tools I work with

**Languages:** Python, SQL, Java, C#/.NET, JavaScript, C/C++

**Robotics & ML:** PyTorch, LeRobot, Hugging Face, MuJoCo, RL (PPO/SAC), world models, VLA fine-tuning (SmolVLA), 6-DoF grasping, sim-to-real methodology

**AI and data:** Google GenAI SDK, prompt engineering, pandas, NumPy, SQLAlchemy, ETL pipelines, statistical evaluation

**Cloud and backend:** Azure SQL, Bicep, Azure CLI, Spring Boot, REST APIs, Dapper, Docker, Kubernetes

**Delivery:** Requirements analysis, user flows, acceptance criteria, technical documentation, relational modelling, Git/GitHub

## Currently focused on

- Building AI prototypes with observable quality and explicit fallback behaviour
- Designing trustworthy data workflows from raw ingestion through decision-ready reporting
- Learning distributed-systems and payments concepts through testable projects

## Contact

- Email: [ahmedsohaill2003@gmail.com](mailto:ahmedsohaill2003@gmail.com)
- GitHub: [@ahmedsohail2003](https://github.com/ahmedsohail2003)
