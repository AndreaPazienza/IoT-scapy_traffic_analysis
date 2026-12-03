# IoT Network Traffic Analysis

Challenge project for the Internet of Things course at Politecnico di Milano. The project addresses the analysis of CoAP, MQTT and MQTT-SN traffic from two packet captures, developed in Python with Scapy as Jupyter Notebooks. The repository contains the notebooks, the packet captures and the challenge report.

---

## Overview

The goal of this project was to answer eight challenge questions about IoT application-layer protocols by inspecting two packet captures. The questions cover CoAP requests and responses, MQTT-SN traffic from a local broker, and MQTT sessions, including last will messages, retained messages and wildcard subscriptions.

Wireshark was used to inspect the captures and identify the servers and brokers involved, while every answer was computed with Python scripts that filter and match packets with Scapy.

---

## Project Structure

- `Notebooks/`: Contains the Jupyter Notebooks and the packet captures.
  - `Part_A.ipynb`: Answers questions CQ1–CQ4 on CoAP and MQTT-SN traffic.
  - `Part_B.ipynb`: Answers questions CQ5–CQ8 on MQTT traffic, using both captures.
  - `Input/`: Contains the packet captures `A.pcapng` and `B.pcapng`.
- `Deliverables/`: Contains the challenge report.

---

## How to Run

1. Create and activate a Python environment with Jupyter Notebook or JupyterLab installed.
2. Install the dependencies: `scapy` and `matplotlib`.
3. Open `Notebooks/Part_A.ipynb` or `Notebooks/Part_B.ipynb` in Jupyter and update the capture paths in the setup cell so they point to `Notebooks/Input/`.
4. Execute the cells from top to bottom.

---

## Documentation

- [Challenge report](Deliverables/Report.pdf)

---

## Technologies

- Python
- Scapy
- Wireshark
- Jupyter Notebook

---

## License

This project is released under the [MIT License](LICENSE).

---

## Notes

This project was developed as part of the Internet of Things course at Politecnico di Milano. The code and report are provided for educational purposes.

---

## Acknowledgements

This project was developed in collaboration with Gabriele Clara Di Gioacchino.
