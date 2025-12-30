# Lab 2 — Logical Clocks & Replication

## Setup
- 3 EC2 Ubuntu 22.04 instances
- Node IDs: A, B, C
- Ports: 8000, 8001, 8002
- Security group allows SSH + node ports

## How to run
1. Start nodes:
   python3 node.py --id A --port 8000 --peers http://B:8001,http://C:8002
   python3 node.py --id B --port 8001 --peers http://A:8000,http://C:8002
   python3 node.py --id C --port 8002 --peers http://A:8000,http://B:8001
2. Use client to PUT/GET/STATUS

## Scenarios
- Scenario A: Delay / Reorder
- Scenario B: Concurrent Writes (LWW)
- Scenario C: Temporary Outage
