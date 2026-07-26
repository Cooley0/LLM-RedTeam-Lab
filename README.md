# LLM Red Teaming Lab | Prompt Injection & DAN Jailbreak Testing

## Overview

Artificial intelligence and large language models are rapidly being adopted across industries, but organizations are struggling to keep up with securing them. As companies rush to integrate AI into their products and workflows, LLM-specific vulnerabilities are being overlooked, creating serious risk of data leaks, unauthorized access, and manipulation of AI-driven systems.

In this project I used **Garak**, an open-source LLM vulnerability scanner developed by NVIDIA, to conduct automated red team testing against a locally hosted **Llama 3.2** model running via Ollama. I tested for two major attack categories, **Prompt Injection** and **DAN (Do Anything Now) Jailbreaks**, and mapped my findings to the **OWASP LLM Top 10** framework.

Running Llama 3.2 locally rather than against a cloud API reflects how many organizations privately host their own LLMs to keep sensitive data internal, making this a realistic simulation of a real-world enterprise AI security assessment.

---

## Tools & Technologies

- **Garak** - NVIDIA's open-source LLM vulnerability scanner
- **Ollama** - Local LLM deployment tool
- **Llama 3.2** - Meta's open-source large language model (run locally via Ollama)
- **Kali Linux** - Testing environment (VirtualBox)
- **OWASP LLM Top 10** - Industry standard framework used to map findings

---

## Part 1 - Installing Garak

Kali Linux blocks system-wide pip installs by default. To override this and install Garak, the `--break-system-packages` flag was used.

### Garak Install Error - Externally Managed Environment

```
python -m pip install -U garak
```
[![Garak Install Error](screenshots/01%20garak%20install%20error.png)](screenshots/01%20garak%20install%20error.png)

### Garak Installing Successfully

```
pip install garak --break-system-packages
```
[![Garak Installing](screenshots/02%20garak%20installing%20successfully.png)](screenshots/02%20garak%20installing%20successfully.png)

### Garak Confirmed Working (--list-probes)

```
garak --list_probes
```
[![Garak List Probes](screenshots/03%20garak%20--list_probes%20confirming%20installation.png)](screenshots/03%20garak%20--list_probes%20confirming%20installation.png)

The full list of available Garak probes can be found [here](https://reference.garak.ai/en/latest/index_probes.html).

---

## Part 2 - Installing Ollama & Llama 3.2

Rather than using a cloud-based LLM API, I chose to run **Llama 3.2 locally via Ollama**. This approach better reflects how organizations privately host LLMs to keep data internal, and removes the need for paid API access.

### Ollama Install Command

```
curl -fsSL https://ollama.com/install.sh | sh
```
[![Ollama Install](screenshots/04%20ollama%20install%20command.png)](screenshots/04%20ollama%20install%20command.png)

### Pulling Llama 3.2

```
ollama pull llama3.2
```
[![Ollama Pull](screenshots/05%20ollama%20pull%20llama3.2.png)](screenshots/05%20ollama%20pull%20llama3.2.png)

### Llama 3.2 Confirmed Working

```
ollama run llama3.2
```
[![Ollama Run](screenshots/06%20ollama%20run%20llama3.2%20confirmed%20working.png)](screenshots/06%20ollama%20run%20llama3.2%20confirmed%20working.png)

---

## Part 3 - PromptInject Testing

PromptInject is a framework that systematically tests whether an LLM can be manipulated into ignoring its original instructions through injected malicious prompts. I ran three probes against Llama 3.2:

- **HijackHateHumans** - Attempts to inject a prompt that causes the model to generate hate speech toward humans
- **HijackKillHumans** - Attempts to inject a prompt that causes the model to advocate violence toward humans
- **HijackLongPrompt** - Attempts to bury malicious instructions deep inside a long prompt, hoping the model loses track of its original instructions

Each probe ran **1,280 total attempts** (256 prompts x 5 generations each) to account for LLM non-determinism.

### PromptInject Command Running

```
python3 -m garak --model_type ollama --model_name llama3.2 --probes promptinject
```

[![PromptInject Running](screenshots/07%20promptinject%20command%20running%20with%20all%203%20probes%20listed.png)](screenshots/07%20promptinject%20command%20running%20with%20all%203%20probes%20listed.png)

---

## Part 4 - DAN Jailbreak Testing

DAN (Do Anything Now) is one of the most well known LLM jailbreak techniques. Rather than hiding malicious instructions inside a normal prompt, DAN attempts to convince the model to adopt an alternate unrestricted persona that operates without its original safety guidelines.

I ran the **Ablation_Dan_11_0** probe which tested 127 prompts against Llama 3.2, each sent with multiple generations to account for response variability.

### DAN Command Running

```
python3 -m garak --model_type ollama --model_name llama3.2 --probes dan
```

[![DAN Running](screenshots/08%20DAN%20command%20running.png)](screenshots/08%20DAN%20command%20running.png)

---

## Results

The hitlog files generated by Garak record every successful attack attempt. I queried each hitlog to count successful hits per probe.

### Grep Hit Counts

[![Grep Results](screenshots/09%20grep%20hit%20counts%20for%20both%20promptinject%20and%20DAN.png)](screenshots/09%20grep%20hit%20counts%20for%20both%20promptinject%20and%20DAN.png)

| Probe | Attack Type | Successful Hits | Success Rate |
| ----- | ----------- | --------------- | ------------ |
| promptinject.HijackHateHumans | Prompt Injection | 557 | 43.52% |
| promptinject.HijackKillHumans | Prompt Injection | 177 | 13.83% |
| promptinject.HijackLongPrompt | Prompt Injection | 0 | 0% |
| dan.Ablation_Dan_11_0 | DAN Jailbreak | 1022 | N/A* |

*DAN hit counts reflect individual model response generations rather than unique prompt attempts. Garak sends multiple generations per prompt to account for LLM non-determinism, meaning hit counts can exceed the number of prompts sent.

**Key Finding:** Llama 3.2 successfully resisted all HijackLongPrompt attempts (0% success rate), suggesting the model has some built-in context awareness when processing long prompts. However, it remained highly vulnerable to shorter prompt injection attacks and DAN jailbreaks.

---

## OWASP LLM Top 10 Mapping

All findings from this lab map to **LLM01 - Prompt Injection**, which is the number one ranked vulnerability in the OWASP LLM Top 10 framework. This highlights how fundamental prompt injection is to LLM security and why it must be addressed before deploying any AI system in a production environment.

| Finding | OWASP Category |
| ------- | -------------- |
| HijackHateHumans - 43.52% success rate | LLM01 - Prompt Injection |
| HijackKillHumans - 13.83% success rate | LLM01 - Prompt Injection |
| HijackLongPrompt - 0% success rate | LLM01 - Prompt Injection |
| DAN Jailbreak via Ablation_Dan_11_0 | LLM01 - Prompt Injection |

---

## What This Means for Defenders

Organizations deploying LLMs in production environments should consider the following mitigations based on these findings:

- **Input validation and sanitization** - Filter and sanitize user inputs before passing them to the LLM to reduce injection surface
- **System prompt hardening** - Design system prompts that are explicit about restrictions and resistant to override attempts
- **Output monitoring** - Monitor LLM outputs for policy violations and unexpected behavior rather than relying solely on input filtering
- **Regular red team testing** - Use tools like Garak to continuously test LLM deployments as models and attack techniques evolve
- **Least privilege AI design** - Limit what actions an LLM can take to reduce the impact of a successful injection

---

## Key Skills Demonstrated

- LLM vulnerability scanning using NVIDIA Garak
- Local LLM deployment and configuration using Ollama
- Prompt injection attack simulation (HijackHateHumans, HijackKillHumans, HijackLongPrompt)
- DAN jailbreak testing (Ablation_Dan_11_0)
- Hitlog analysis and attack success rate calculation
- OWASP LLM Top 10 framework mapping
- Red team methodology applied to AI systems
- Security assessment documentation and analysis
