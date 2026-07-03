# vLLM Hosting Guide
## Deploying a Fine-Tuned Qwen2.5 Model on a VPS using vLLM

---

# Overview

This document explains how to deploy the fine-tuned **Qwen2.5-3B-Instruct + LoRA Adapter** on an Ubuntu VPS using **vLLM**.

The deployment exposes an OpenAI-compatible API that can be consumed by a mobile app, web application, or backend service.

---

# Architecture

```
                User
                  │
                  ▼
          Mobile App / Website
                  │
               HTTPS
                  │
                  ▼
             FastAPI Backend
                  │
                  ▼
              vLLM Server
                  │
                  ▼
      Qwen2.5-3B + LoRA Adapter
                  │
                  ▼
           Generated Response
```

---

# What is vLLM?

vLLM is an optimized inference engine designed specifically for Large Language Models.

It provides:

- High throughput
- Low latency
- Efficient GPU memory usage
- Continuous batching
- OpenAI-compatible REST API

Unlike Hugging Face Transformers, vLLM is designed for serving models in production.

---

# VPS Requirements

## Minimum (Testing)

- Ubuntu 22.04 LTS
- 8 CPU Cores
- 32 GB RAM
- NVIDIA GPU (16 GB VRAM)
- CUDA 12+
- Python 3.10+

Recommended GPU:

- NVIDIA T4
- NVIDIA L4
- NVIDIA A10G
- NVIDIA A100

---

# System Update

```bash
sudo apt update
sudo apt upgrade -y
```

---

# Install Python

```bash
sudo apt install python3 python3-pip python3-venv git -y
```

Verify:

```bash
python3 --version
```

---

# Install NVIDIA Drivers

Verify GPU:

```bash
nvidia-smi
```

If CUDA is not installed, install the appropriate NVIDIA Driver and CUDA Toolkit.

Verify CUDA:

```bash
nvcc --version
```

---

# Create Virtual Environment

```bash
python3 -m venv venv
```

Activate:

```bash
source venv/bin/activate
```

---

# Install Required Packages

```bash
pip install torch torchvision
pip install transformers
pip install peft
pip install accelerate
pip install vllm
```

---

# Download Base Model

Download the base model from Hugging Face:

```
Qwen/Qwen2.5-3B-Instruct
```

The LoRA adapter created during fine-tuning should also be available.

Example directory:

```
models/
    adapter_model.safetensors
    adapter_config.json
```

---

# Loading the Fine-Tuned Model

The deployed model consists of:

```
Base Qwen2.5 Model
+
LoRA Adapter
```

The LoRA adapter modifies only a small percentage of model parameters while keeping the original model frozen.

---

# Start vLLM Server

```bash
python -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen2.5-3B-Instruct \
    --enable-lora \
    --lora-modules vedaz=./models
```

By default the API starts on:

```
http://localhost:8000
```

---

# Test the API

```bash
curl http://localhost:8000/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{
  "model": "vedaz",
  "messages": [
    {
      "role": "user",
      "content": "Meri job kab lagegi?"
    }
  ]
}'
```

Example response:

```json
{
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "Astrology cannot guarantee when a job will come, but..."
      }
    }
  ]
}
```

---

# Integrating with FastAPI

```
User
  ↓
FastAPI
  ↓
vLLM
  ↓
Qwen2.5 + LoRA
```

FastAPI handles:

- Authentication
- User management
- Chat history
- Rate limiting
- Safety middleware

vLLM handles:

- Text generation

---

# Reverse Proxy (Nginx)

Install:

```bash
sudo apt install nginx -y
```

Configure Nginx to forward requests from:

```
https://api.example.com  →  localhost:8000
```

Benefits:

- HTTPS termination
- SSL certificates
- Better security
- Compression

---

# Running as a Service

Create `/etc/systemd/system/vllm.service`:

```ini
[Unit]
Description=vLLM API Server
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/project

ExecStart=/home/ubuntu/venv/bin/python \
    -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen2.5-3B-Instruct \
    --enable-lora \
    --lora-modules vedaz=./models

Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl enable vllm
sudo systemctl start vllm
```

Check status:

```bash
sudo systemctl status vllm
```

---

# Monitoring

GPU usage:

```bash
nvidia-smi
```

CPU and memory:

```bash
htop
```

Live logs:

```bash
journalctl -u vllm -f
```

---

# Security Recommendations

- Enable HTTPS via Nginx + Let's Encrypt
- Keep API keys in environment variables, never in code
- Enable request logging for audit trails
- Apply rate limiting at the Nginx or FastAPI layer
- Restrict firewall to only expose ports 80 and 443 publicly
- Do not expose the vLLM port (8000) directly to the internet

---

# Production Workflow

```
User
  ↓
Mobile App
  ↓
HTTPS
  ↓
Nginx
  ↓
FastAPI
  ↓
vLLM
  ↓
Qwen2.5-3B + LoRA Adapter
  ↓
Generated Response
```

---

# Conclusion

The fine-tuned model is deployed by loading the original **Qwen2.5-3B-Instruct** model together with the trained **LoRA adapter** inside **vLLM**. vLLM serves the model efficiently through an OpenAI-compatible API, making it suitable for production deployment in applications such as Vedaz's AI astrology assistant.
