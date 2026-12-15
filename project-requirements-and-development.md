# 🛠️ Project Requirements and Development

[⬅️ Back to Exam Overview](README.md) · [📝 Written Exam](written-exam.md) · [🛠️ Project Requirements and Development](project-requirements-and-development.md) · [🏅 Project Evaluation](project-evaluation.md) · [🎓 Internship & Thesis](internship-thesis.md)

This document describes the project: workflow, proposal (**Phase 1**), design and implementation (**Phase 2**), and GitHub repository requirements. The final discussion and evaluation (**Phase 3**) are described in [Project Evaluation](project-evaluation.md).

## 💼 Project Information

Projects are executed by groups of **up to three/four students**, who should:

1. Identify the application scenario (e.g., industrial, drones).
2. Select devices to model/emulate or prototype (e.g., presence sensors, cameras, switches) from the instructor list; define new ones if needed; or integrate existing physical assets/simulators.
3. Define the functional objectives (e.g., energy consumption calculation in a production line).
4. Submit scenario description for approval using the provided Word template (**Phase 1**).
5. Design the software architecture (protocols, data formats, component responsibilities) and document it in the GitHub repository (**Phase 2**).
6. Develop the scenario and application in a GitHub repository.
7. Discuss the project at the oral exam directly on the GitHub repository (README, design documentation, code) with a live demo (**Phase 3**, see [Project Evaluation](project-evaluation.md)).

## 📊 Project Flow Summary

![](images/project_flow_1.png)

## 🔄 Project Shared with "Distributed Control systems" Class

**Shared Project Option (with "Distributed Control Systems")**

You may (optional) use **one common project topic** for:

- **Distributed and Internet of Things Software Architectures**
- **Distributed Control Systems** (Prof. Sabattini & Prof. Villani)

**🔑 Key Points**

- **Optional**: Sharing the topic is allowed, not required.
- **Separate Evaluation**: Each course assesses the project independently against its own requirements.
- **Mandatory Communication**: Send an email declaring the shared topic using the official **project template** (released during the dedicated Project Presentation Session).
- **Distinct Deliverables**: For each course, develop and document the specific required aspects (scope, design focus, artifacts).
- **Topic Flexibility**: Provided examples are illustrative only; custom topics are permitted.

**✅ Action Steps**

1. Select a topic (shared or course‑specific).
2. Fill the official template.
3. Email the template to the instructor to request approval.
4. Tailor documentation/deliverables per course requirements.

**Reminder**: Approval is required before proceeding. Example topics are not limiting; propose your own if justified.

### 💡 Example Shared Topics

![](images/shared_project_1.png)

![](images/shared_project_2.png)

![](images/shared_project_3.png)

![](images/shared_project_4.png)

## 🚀 Project Definition

The **student** should prepare and submit a **project proposal** (including **topic** and **specifications**) via **email** following the required points (next sections). Proceeding to development is allowed only after **teacher approval**. Feedback may request **modifications** or **integrations**.  

Project approval is meant to properly balance the scope and complexity of the work with the available time and resources. Sometimes projects that are too ambitious or too simplistic and the approval process helps to adjust them accordingly.

> **Note:** Project discussions are not permitted without explicit **authorization** and **confirmation** of the agreed **specifications**.

## 📋 Project Proposal – Phase 1

Students must submit a **Word document** (instructor template) containing:

- **List of Participants**: Name Surname, Email, Student ID
- **Project Title**
- **Shared with Distributed Control Systems?** (Yes/No)
- **Application Scenario Description** (e.g., industrial, smart home, drones)
- **IoT Smart Objects (Emulated)**: Description and functionality; sensors/actuators (e.g., presence sensor, alarm siren). An example list is provided to give you inspiration about potential devices and their functionalities.
- **Data Collector & Manager**: Description and functionality
- **Scope Clarification**: Specify **what** the project intends to achieve (goals, expected behavior), not **how** it will be implemented. The **how** (design, protocols, architecture, implementation details) is addressed in **Phase 2**

**Project Proposal Files:**

- 🗂️ Project Template (Word): [Link](files/disa_project_proposal_template.docx)
- 🗂️ Device Example List (PDF): [Link](files/example_device_specs.pdf)


> **Note:** In the project proposal, focus on clear, goal‑oriented specifications; avoid design or implementation details at this stage.

### 🏗️ Project Structure

![](images/project_structure.png)

The above figure illustrates the main components and data flows of a typical IoT software architecture for the project. Those components and flows should be described in the proposal and implemented in the project.

Some additional details about each component and data flow are provided below.

**🔧 Components**

**- 📱 IoT Devices (emulated/simulated)**
    - Small programs that publish telemetry and accept commands/configuration; no physical hardware required.
    - Each device has a unique ID, type, and declared capabilities (sensors/actuators).

**- 🖥️ Data Collector & Manager (backend service)**
    - Central service that ingests telemetry, validates and stores state/history, evaluates rules, computes KPIs, and issues actions to devices.
    - Maintains the device registry and configuration.
    - Exposes northbound APIs for Apps/Observers and southbound interfaces for devices.

**- 👁️ Apps & Observers (clients)**
    - Tools and apps used to visualize data, test APIs, and configure behavior (e.g., Postman, MQTT Explorer, a simple Python dashboard, or a small web UI).
    - Read system state/metrics and change configuration via the Manager.

**🔄 Data Flows**

**- 📤 Telemetry (Device → Manager)**
    - Devices periodically or event‑driven publish measurements/events (include deviceId, timestamp, payload).

**- 📥 Actions/Downlink (Manager → Device)**
    - Manager sends control commands and configuration updates (e.g., setpoint, on/off, sampling rate), optionally with correlation IDs.

**- 🔍 Read/Query-Subscribe (Apps → Manager)**
    - Clients query current state, history, and KPIs or subscribe to updates/alerts.

**- ⚙️ Configure (Apps → Manager)**
    - Clients manage rules, thresholds, device registry, and parameters through the Manager.

**✅ Minimum demonstrable scenario**

- Emulated devices (the number depends on the target scenario and its complexity).
- One Data Collector & Manager service.
- One App/Observer that reads data and updates configuration.
- One closed loop where a rule in the Manager triggers an action back to a device.

### 🎨 Additional Design Considerations

The student(s) will need to:

- **🌍 Identify and Describe the Application Scenario**:
    - Examples include **Smart Home**, **Smart City**, **Industrial**, etc.

- **🔌 Select Devices to Model/Emulate**:
    - Choose from a list provided by the instructor (e.g., **presence sensors**, **cameras**, **switches**).
    - New devices can be defined if necessary.

- **🖥️ Emulation of Devices**:
 
    - All devices can be emulated as discussed in class.
    - To achieve the maximum grade, physical implementation using **Arduino** or other prototyping boards is **not required**.
    - If a student is interested in physically building one or more devices, this should be mentioned in the proposal as it will be considered a **plus**.

- **🎯 Define and Describe Envisioned Functionalities**:
    - Clearly outline the functionalities within the target scenario.

- **📊 Include a Data Collector & Manager Component**:
    - This independent component is responsible for:
        - Reading data from sensors.
        - Modifying the environment by interacting with actuators (e.g., calculating consumption within a **Smart Home**) according to the project goals and designed behaviors.

- **📱 Apps & Observers**:
    - Demonstrate that the project is operational.
    - Can include:
        - Custom code with simple examples.
        - Existing applications such as **PostMan**, **MQTT Explorer**, or an already existing simulator.

- **📬 Proposal Submission**:
    - The proposal should focus on high-level functionalities, target goals, and envisioned components.
    - Avoid implementation details at this stage (these will be addressed in **Phase 2**).
    - Submit the proposal to the teacher for approval using the **Word template** provided on **Moodle**.

## 🛠️ Project Implementation – Phase 2

The project should involve the following components:

- **🐍 Emulated Python IoT Smart Objects**:
    - **Quantity**: Specify the number of emulated smart objects.
    - **Functionalities**: Describe the functionalities each object is mapping.

- **🌐 Adopted Protocols & Data Format**:
    - **Protocols**: Identify the protocols used (e.g., **MQTT**, **HTTP**).
    - **Data Format**: Specify the data format (e.g., **JSON**).
    - **Communication**: Explain how applications and components communicate within the scenario.

- **🔗 Interaction of IoT Devices and Architectural Components**:
    - Describe how IoT devices and other architectural components interact and communicate.

- **🏛️ Software Architecture Pattern – Microservices (mandatory)**:
    - The system **must** be designed as a **distributed architecture based on microservices**: monolithic architectures are **not accepted**.
    - **Decomposition**: Identify the microservices and explain how the system was decomposed (responsibility of each microservice, boundaries, owned data).
    - **Interaction**: Describe how microservices communicate with each other and with IoT devices and apps (e.g., REST/HTTP, MQTT, event-driven publish/subscribe), and justify the choice.
    - **Justification**: Explain why this decomposition was chosen and which alternatives were considered.

- **🧩 Internal Software Pattern of Each Microservice**:
    - For **each microservice**, choose and declare the **software pattern** adopted in its internal design among **Layered**, **Microkernel**, or **Event-Driven**.
    - **Justification**: Explain why that pattern fits the responsibility of the microservice. Different microservices may adopt different patterns.
    - 💡 **Tip**: since the microservices of the project are typically simple and focused on a single responsibility, a **Layered** architecture is usually a good and sufficient choice. Adopt **Microkernel** or **Event-Driven** when the microservice actually benefits from them (e.g., pluggable extensions, or asynchronous event processing), and motivate the choice.
    - Show how the pattern is reflected in the code structure (modules, packages, classes).
    - Use as reference the **Laboratories on Software Architectures & Patterns** and related materials on the dedicated repositories and in particular focus on Microservices and Containerization labs.

- **💾 Software Applications & Components**:
    - List the applications and components developed within the project, distinguishing **microservices**, **emulated IoT devices**, and **apps/observers**.
    - Specify how each microservice is deployed as a **container**, and provide reasoning.

- **🎬 Demo Applications/Components**:
    - Provide examples of applications/components that demonstrate the system's functionality.

## 📂 GitHub Project Structure and Presentation

The project is **presented and discussed directly through its GitHub repository** (no slides): the repository is the only project deliverable and the reference material for the oral discussion (see [Project Evaluation](project-evaluation.md)).

**🔓 Repository Access:**

- The GitHub repository must be **public**.
- All **project members** must be added as **collaborators** to the repository.

**📝 Documentation:**

The whole project must be documented through **Markdown files**, with a **main `README.md`** in the root folder of the repository. The main README is the **entry point** of the project and must contain:

- **Project Overview**: a summary of the specifications of the approved proposal (application scenario, Smart Objects, Data Collector & Manager functionalities).
- **Architecture Diagram**: components, adopted protocols, and data flows.
- **Main Features**: the implemented functionalities and the main design choices.
- **How to Run**: prerequisites, installation and start-up with [uv](https://docs.astral.sh/uv/), configuration, and demo execution.

## ⏰ Submission Timeline

- Ensure the GitHub repository is complete and accessible to the instructor for intermediate checks before the final discussion.
