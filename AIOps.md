# AIOps Overview
AIOps is the application of AI and machine learning to IT and observability data. Opni AIOps offers the following features:
- Log Anomaly Detection. 
- Metric Data Analysis (Work In Progress)
- Root Cause Detection (Work In Progress)

# Log Anomaly Detection
The goal of log anomaly detection is to apply machine-learning technologies to structure log data and detect anomalous logs. Opni AIOps incorporates an advanced deep learning and a log templatization method and offers:
- Pretrained models for logs of the Kubernetes control plane, Rancher, and Longhorn.
- [Workload Log Anomaly Detection](https://github.com/rancher/opni/wiki/Workload-Anomaly-Detection). Ability to learn and self train models based on your workload logs (if 1+ GPU is available on the cluster)

## Architecture Diagram
![Log Anomaly Detection](https://user-images.githubusercontent.com/4568163/213557460-b4a0d33c-a6e9-4187-8973-0934e1928540.png)
### Design Docs of Services
TODO

## Key Technologies
This section will walk through a few key technologies that Opni Log Anomaly Detection based on.

### Deep Learning Model
Opni AIOps utilizes transformers to build a self-supervised learning model that formulates the masked word prediction task as masked language modeling. This model is then applied to log anomaly detection in unsupervised scenario, and it can also be further fine-tuned with downstream log-anomaly-detection task with ground-truth data. 
<img width="410" alt="opni-dl" src="https://user-images.githubusercontent.com/4568163/213577468-9c672645-6e26-40aa-84aa-1b1559a3a7f0.png">


### Log Parsing/Templatization
Log parsing is the very first step of log analysis. It transforms unstructured log messages into structured events, namely log templates. Opni AIOps built the log templatization module on top of an open-sourced project [Drain3](https://github.com/logpai/Drain3), which  is an online log template miner that can extract templates from streaming log messages.
<img width="690" alt="log parsing" src="https://user-images.githubusercontent.com/4568163/213577557-13701c65-6569-4a58-a136-81aac2774356.png">

