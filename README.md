# Linux Infrastructure Monitoring Lab

## Project Overview

This project implements a Linux infrastructure monitoring environment
using Docker Compose, Prometheus, Node Exporter, and Grafana.

The objective is to monitor Linux system resources, collect infrastructure
metrics, visualize system performance, and develop practical experience
with monitoring and observability tools used in production environments.

## Architecture

Ubuntu Linux VM
      |
      v
Node Exporter (Port 9100)
      |
      v
Prometheus (Port 9090)
      |
      v
Grafana (Port 3000)

## Technology Stack

- Ubuntu Linux 26.04 LTS
- Docker Engine
- Docker Compose
- Prometheus
- Node Exporter
- Grafana
- Git and GitHub

## Components

### Node Exporter
Collects Linux host-level metrics, including CPU, memory, filesystem,
and network statistics.

### Prometheus
Scrapes metrics from Node Exporter and stores them as time-series data.
The monitoring configuration defines the scrape interval and targets.

### Grafana
Provides a visualization platform for monitoring metrics through
dashboards and panels.

## Deployment

The monitoring services are deployed using Docker Compose.

Start the services:

```bash
sudo docker compose up -d
