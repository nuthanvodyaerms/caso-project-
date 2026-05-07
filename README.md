🔥 Chaos Lab
Chaos Lab is a containerized environment for experimenting with system stress testing, resource monitoring, and observability using Docker, Flask, Nginx, Prometheus, Grafana, Node Exporter, and cAdvisor.

It simulates disk, CPU, and memory pressure inside Nginx containers, exposes metrics via a Flask app, and visualizes them with Prometheus + Grafana.

📁 Project Structure
Code
chaos-lab
├── docker-compose.yaml        # Orchestration of all services
├── flask-app                  # Flask monitoring app
│   ├── Dockerfile
│   ├── app.py
│   ├── requirements.txt
│   └── templates/index.html
├── nginx                      # Stress-testing Nginx service
│   ├── Dockerfile
│   ├── nginx.conf
│   └── stress.sh
├── prometheus                 # Prometheus configuration
│   └── prometheus.yml
└── real-data                  # Persistent data directories
🚀 Services
nginx1 & nginx2  
Containers running Nginx with stress.sh to generate CPU, memory, and disk load.

flask-app  
Collects system stats (files, disk size, CPU, memory, disk usage) and exposes them at / and /metrics.

prometheus  
Scrapes metrics from Flask, Node Exporter, and cAdvisor.

grafana  
Visualizes metrics with dashboards. Default login: admin / admin123.

node-exporter  
Exposes host-level metrics.

cAdvisor  
Provides container-level resource usage.

⚙️ Setup & Run
Clone the repo:

bash
git clone https://github.com/your-repo/chaos-lab.git
cd chaos-lab
Start services:

bash
docker-compose up --build
Access dashboards: