# Hi, I'm Martina Panini 🤖🦾
**AI Engineer | M.Sc. in Artificial Intelligence Systems, University of Trento | Robotics & Automation**

I am an AI Engineer specializing in Robotics. My work focuses on developing autonomous systems that perceive, reason, plan and interact with the physical world.

---

### 🛠️ Core Engineering Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Robotics & Control** | **ROS / ROS 2**, **URDF**, **Pinocchio**, Kinematic & Dynamic Modeling, Task-Space Control, Motion Planning |
| **Planning & Agents** | **PDDL / HDDL**, **PlanSys2**, BDI Architectures |
| **Artificial Intelligence** | **PyTorch**, **Transformers**, **LLM Adaptation)**, **RAG**, Physics-Informed ML, Symbolic Regression |
| **Computer Vision** | **OpenCV**, Object Detection, Feature Extraction, Vision-Language Models |
| **Software & DevOps** | **Python**, **C++**, **TypeScript**, **JavaScript**, **React Native (Expo)**, **Supabase**, **SQL (PostgreSQL)**, **Git**, **Docker** |

---

### 🏆 Selected Projects

#### 🧬 Master's Thesis: Bioprinting Parameter Optimization via Physics-Informed Neural Networks
*Physics-Informed ML, Bioprinting · University of Trento · Private repository*

**Problem:** in extrusion bioprinting, finding the right printing parameters for a given biomaterial ink still relies on costly and time-consuming trial and error.

**Objectives:**
* Predict print quality from ink composition and process parameters (*forward model*).
* Recommend the parameters most likely to achieve a desired printing outcome (*inverse model*).

**Methodology:**
* Three-stage cascade (rheology → flow rate → printability) for alginate-hyaluronic acid hydrogels, built in **PyTorch**.
* Physics embedded in the architecture through rheological laws, dimensionless scaling and **symbolic regression (PySR)**, with neural networks learning residual corrections.
* Validation on ink compositions unseen during training (leave-one-group-out).
* Inverse search over candidate parameters, with feasibility filters and ranking.

#### 🥗 [MacroFriendly](https://github.com/macrofriendly/macrofriendly) — *in development*
*Mobile, Backend, AI Integration · Personal project*
* Building an iOS/Android pantry app with brand-exact macros and whole-portion meal planning.
* Set up the **Expo (React Native) + TypeScript** app, its design system, and a **Supabase** backend with Row Level Security, tests and CI.
* Next: an **MCP connector** so AI assistants such as Claude, ChatGPT and Gemini can read the pantry and propose meals.

#### 🦒 [Giraffe Robot: 5-DoF Manipulator Control](https://github.com/MartinaPanini/Giraffe_Robot)
*Robotics, Kinematics, Dynamics*
* Modeled and controlled a 5-DoF robot that automates microphone handling in Q&A sessions.
* Implemented task-space control, polynomial trajectories and null-space redundancy resolution.
* Built with **Python**, **ROS**, **URDF** and **Pinocchio**.

#### 🗺️ [Robot Planning](https://github.com/matteogrisenti/robot_planning)
*Robotics, Motion Planning · Team project*
* Benchmarked combinatorial (including cell decomposition) and sampling-based (**PRM, RRT, RRT\***) planners in a target rescue scenario.
* Built with **ROS** and **Docker**.

#### 🏛️ [Interplanetary Museum Vault: Automated Planning](https://github.com/MartinaPanini/Automated_Planning)
*AI Planning, Robotics*
* Solved classical, optimal, hierarchical (HTN) and temporal planning problems in **PDDL/HDDL**.
* Integrated the temporal domain into **ROS 2** with **PlanSys2** and C++ lifecycle nodes, containerized with **Docker**.

#### 🤝 [BDI Autonomous Agent](https://github.com/MartinaPanini/BDI-Autonomous-Agent)
*Autonomous & Multi-Agent Systems*
* Belief-Desire-Intention agent in **JavaScript** that plays the Deliveroo.js game.
* Includes A* search, PDDL planning and communication between agents.

#### 💬 [Natural Language Understanding](https://github.com/MartinaPanini/NLUproject)
*NLP, Deep Learning*
* Fine-tuned **BERT** for joint Intent Classification and Slot Filling, reaching 97.8% accuracy.

#### 🥤 [Monster Energy Can Recognition](https://github.com/MartinaPanini/MonsterRecognition)
*Computer Vision, Machine Learning*
* Pipeline that detects cans and classifies them using color histograms and text recognition (**OpenCV**, **EasyOCR**).

---

### 📊 Experience & Education
* **AI Consultant**: AI training and operations automation for startups and businesses.
* **Thesis Intern, BioTech Lab, University of Trento**: developed my Master's thesis project from scratch, combining laboratory work with model development.
* **Industrial AI Intern, Fondazione Bruno Kessler (FBK):** developed predictive maintenance pipelines in **Python** (**Pandas/NumPy**) for vibration signal analysis in automated industrial systems.
* **M.Sc. in Artificial Intelligence Systems, University of Trento:** coursework included Machine Learning, Deep Learning and AI applied to Robotics.

---

### 📫 Connect with me
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/martina-panini/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:martina.panini07@gmail.com)
