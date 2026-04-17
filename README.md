# Infrastructure Monitoring Stack with Prometheus & Grafana📊🚀

This project demonstrates a centralized monitoring solution for server infrastructure. It uses Prometheus to collect system metrics, Node Exporter to expose hardware/OS statistics, and Grafana to visualize the data through professional-grade dashboards.


## 🛠️ Tech Stack

* **Monitoring:** Prometheus
* **Visualization:** Grafana
* **Metrics Exporter:** Node Exporter
* **Containerization:** Docker & Docker Compose

## 🏗️ System Architecture
The monitoring stack is composed of three main services running in a unified Docker network:

Node Exporter: A Prometheus exporter for hardware and OS metrics. It runs on the host machine (or as a container) and exposes metrics like CPU, Memory, and Disk usage on port 9100.

Prometheus: The core time-series database. It is configured to "scrape" (pull) metrics from the Node Exporter every 15 seconds.

Grafana: The visualization layer. It connects to Prometheus as a data source and displays the collected metrics on a web-based dashboard.

🚀 How to Run
1. Prerequisites

Ensure you have Docker and Docker Compose installed on your system.

2. Setup

Clone this repository and navigate to the project folder:

Bash
git clone https://github.com/HirukaWarnakula/hiru-monitoring-stack.git
cd hiru-monitoring-stack
3. Launch the Stack

Run the following command to start all services in detached mode:

Bash
docker-compose up -d
4. Access the Dashboards

Prometheus: http://localhost:9090

Grafana: http://localhost:3000 (Default Credentials: admin / admin)

📊 Dashboard Configuration
In this project, I used the Node Exporter Full (ID: 1860) dashboard from Grafana Labs.

Key Features Observed:

Real-time CPU Usage: Breakdown of system, user, and iowait loads.

Memory Management: Tracking of used, free, and cached RAM.

Network Traffic: Monitoring incoming and outgoing data packets.

Disk I/O: Visualizing read/write operations and disk space.

Preview
![Grafana Dashboard](dashboard.jpeg)



Developed by Hiruka Warnakula - Aspiring DevOps Engineer.