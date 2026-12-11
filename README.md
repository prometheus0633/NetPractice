*This project has been created as part of the 42 curriculum by obouchou.*

# NetPractice

## Description
NetPractice is a general practical exercise in the 42 curriculum designed to introduce the fundamental concepts of networking. The goal of the project is to configure small-scale networks to ensure successful communication between devices.

Through a series of 10 increasingly difficult levels, this project simulates real-world networking scenarios. It requires the manual configuration of routing tables, IP addresses, and subnet masks to resolve connectivity issues. By solving these puzzles, the user gains a solid understanding of how data traverses the Internet, from local area networks (LANs) to wide area networks (WANs).

**Key Learning Objectives:**
* Understanding IP addressing (Classes, CIDR notation).
* Mastering Subnetting (calculating network IDs, broadcast addresses, and usable ranges).
* Configuring Routing Tables (Next Hop, Default Gateways).

## Instructions

### How to Run
This project uses a lightweight training interface provided by the subject.

1.  **Launch the Interface:**
    Simply open the `index.html` file located in the root of the repository using any modern web browser.

2.  **Playing the Levels:**
    * The interface presents 10 distinct levels.
    * Click on devices to configure their IPs and masks.
    * Click on routers to configure their routing tables.
    * Press "Check" to simulate the network traffic. If all required pings succeed, the level is validated.

### Exporting Configurations
Once a level is successfully solved, you must export your solution:
1.  Click the **"Get Config"** (or export) button in the interface.
2.  This will generate a configuration file specific to that level.
3.  Save the file to your local machine.

### Submission Requirements
To submit the project, you must organize your repository as follows:
* Ensure that the **10 exported configuration files** (one for each level) are placed at the **root** of your Git repository.
* File names usually follow the format required by the subject (e.g., `level1`, `level2`, etc.).

## Resources

### Networking Concepts
This project relies heavily on the following core networking concepts:
* **TCP/IP Model:** Understanding the Internet and Transport layers.
* **IP Addressing & CIDR:** Converting between subnet masks and CIDR notation (e.g., `/24` vs `255.255.255.0`).
* **Subnetting:** Calculating network boundaries, host ranges, and the specific role of the Network ID and Broadcast Address.
* **Routing:** The logic of "Longest Prefix Match," Static Routing, and Default Gateways (`0.0.0.0/0`).
* **Hardware:** The difference between **Switches** (Layer 2, MAC-based) and **Routers** (Layer 3, IP-based).


### References
* [Cisco Networking Academy - Subnetting](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html) - Official guide on IP addressing and subnetting.
* [Computer Networking: A Top-Down Approach](https://gaia.cs.umass.edu/kurose_ross/online_lectures.htm) - Classic academic resource for OSI and TCP/IP models.
* [IP Subnet Calculator](https://www.calculator.net/ip-subnet-calculator.html) - Useful for verifying manual calculations during training.
* [NetworkChuck - CCNA Course](https://www.youtube.com/c/NetworkChuck):** A highly recommended video series for visual learners, covering subnetting, IP addressing, and the OSI model in an accessible way.

### AI Usage
As permitted by the subject guidelines, AI tools were used to assist in the learning process for this project.

* **Tools Used:** [Specify tool, e.g., ChatGPT / Gemini]
* **Usage Description:**
    * **Concept Clarification:** AI was used to explain complex theoretical concepts, specifically the "Longest Prefix Match" rule in routing tables and the specific math behind `/30` and `/31` subnet masks.
    * **Error Debugging:** When levels failed (KO), AI helped analyze the logic of the "Return Path" (ensuring the destination knows how to reply to the source), which is a common pitfall in levels 9 and 10.
    * **Quiz Generation:** AI was used to generate practice quizzes to test knowledge on OSI layers and binary subnet calculations before attempting the final levels.
    * *Note: AI was not used to generate the final configuration files directly; all solutions were manually entered and verified.*