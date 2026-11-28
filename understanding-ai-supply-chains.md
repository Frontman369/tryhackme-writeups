# Understanding AI Supply Chains

## Overview

In this TryHackMe room, I explored how traditional software supply chain risks carry over into artificial intelligence and introduce new attack surfaces. At the core of every supply chain attack is exploited trust: instead of attacking a target directly, attackers compromise a component, library, or model that an application already trusts.

This room maps to two primary security frameworks:
* **OWASP Top 10 for LLM Applications:** LLM03 (Supply Chain Vulnerabilities)
* **MITRE ATLAS:** AML.T0010 (ML Supply Chain Compromise)

## Traditional Software vs. AI Supply Chains

A software supply chain is the network of third-party libraries, tools, and build pipelines an application relies on. Running a command like `pip install` automatically pulls in **transitive dependencies** (packages required by your direct dependencies, such as `filelock` being pulled in alongside `torch`). Every link in that chain is a potential entry point. Notable historical examples include the 2020 SolarWinds build compromise and the 2021 Log4Shell vulnerability in `Log4j`.

AI supply chains expand this risk because they introduce **trained models**. A pre-trained model is not just source code; it combines neural network architecture, massive training datasets, training configurations, and serialized weights. Unlike standard code, pickle-based model files (`.pkl`, `.pt`, `.bin`) contain serialized objects that can execute arbitrary code the moment they are loaded with `model.load()`.

Using **transfer learning** and fine-tuning saves teams weeks of compute by adapting existing base models. However, research shows that backdoors embedded during pre-training can survive fine-tuning, meaning one poisoned foundation model can compromise every downstream application built on top of it.

## Core Components and Consumption Models

An AI pipeline relies on four interconnected components, each creating an implicit trust relationship:

1. **Models:** Pre-trained weights and architectures sourced from platforms like Hugging Face Hub or PyTorch Hub (e.g., `bert-base-uncased`, `gpt2`).
2. **Datasets:** Training and evaluation data from sources like Kaggle, Hugging Face Datasets, or web scrapes (e.g., ImageNet, Common Crawl).
3. **Frameworks:** Machine learning libraries used to build and run models, such as PyTorch, TensorFlow, and `scikit-learn`.
4. **Dependencies:** Supporting packages like `NumPy`, `SciPy`, `Pillow`, and `tokenizers`.

Organizations typically consume these models in two ways:
* **Downloading Model Files:** Weights cross directly into your infrastructure. File format dictates immediate execution risk:
  * `.pkl`, `.pt`, `.bin`: Use Python's `pickle` serialization and can execute malicious code upon loading.
  * `.safetensors`: Stores raw weight tensors without executable code, preventing serialization exploits.
  * `.h5`: Keras format that avoids pickle but can still harbor executable logic inside model layers.
  * `.gguf`: Dominant format for local LLMs (LLaMA, Mistral, Qwen). It avoids serialization exploits, though third-party quantization and weight-level backdoors remain risks.
* **Calling Hosted APIs:** Services like OpenAI, Anthropic, or OpenRouter keep model files off your infrastructure, returning only JSON responses. While this avoids local file execution, you still implicitly trust the provider's data curation, hosting security, and silent model updates.

## The Four Attack Surface Layers

Attackers do not need to control an entire pipeline; compromising a single checkpoint is enough, and multiple layers can be chained together in one repository:

* **Model Layer:** Exploits occur at the serialization level (code runs on load), architecture level (malicious logic in model layers runs on prediction), or weights level (altered parameters trigger hidden behaviors on specific inputs). Removing executable code via formats like `.safetensors` stops serialization attacks but does not protect against architecture or weight manipulation.
* **Dependency Layer:** Attackers use dependency confusion, typosquatting, and malicious packages disguised with legitimate-looking documentation.
* **Data Layer:** Data poisoning corrupts training sets. Replacing just 0.1% of training samples can implant a reliable backdoor without hurting normal model accuracy, while denial-of-service poisoning can work at 0.001%.
* **Infrastructure Layer:** Attackers compromise model hubs, inject steps into CI/CD pipelines, or steal maintainer credentials to push malicious updates through trusted accounts.

## Real-World Supply Chain Incidents

Reviewing past incidents showed how these attack layers play out in practice:

* **PyTorch Dependency Confusion (December 2022):** An attacker uploaded a malicious `torchtriton` package to PyPI matching an internal nightly build dependency. `pip` prioritized the public package, exfiltrating SSH keys, Git configs, and `/etc/passwd` via encrypted DNS. ([PyTorch Blog](https://pytorch.org/blog/compromised-nightly-dependency/))
* **Hugging Face Token Exposure and Malicious Models (2023-2024):** Researchers uncovered over 1,500 exposed Hugging Face API tokens (655 with write access) capable of altering legitimate repositories ([Lasso Security](https://www.lasso.security/blog/1500-huggingface-api-tokens-were-exposed-leaving-millions-of-meta-llama-bloom-and-pythia-users-for-supply-chain-attacks)). Separately, around 100 functional models were found hosting silent pickle backdoors ([JFrog Security Research](https://jfrog.com/blog/data-scientists-targeted-by-malicious-hugging-face-ml-models-with-silent-backdoor/)).
* **Ultralytics Build Pipeline Compromise (December 2024):** Attackers injected malicious code into the GitHub Actions workflow for Ultralytics, embedding a cryptominer directly into official PyPI releases of the YOLO library. ([PyPI Blog](https://blog.pypi.org/posts/2024-12-11-ultralytics-attack-analysis/))
* **@solana/web3.js Compromise (December 2024):** Stolen maintainer npm credentials allowed attackers to publish backdoored package versions that stole wallet private keys, causing roughly $130,000 to $184,000 in losses within hours. ([Anza Blog](https://www.anza.xyz/blog/web3-js-exploit-root-cause-analysis))
* **NullifAI Scanner Evasion (February 2025):** Researchers found malformed pickle files that bypassed Hugging Face's automated security scanners due to parsing edge cases while still executing malicious payloads when loaded locally. ([ReversingLabs Blog](https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face))

## Practical Exercise: Evaluating a Model Repository

In the lab scenario, I acted as a developer vetting a proposed model (`trustworthy-ai-models/bert-sentiment-classifier`) against a verified baseline (`google-bert/bert-base-uncased`) before running `pip install` or `model.load()`. Evaluating a repository requires checking several trust signals together:

* **Model Card:** Check whether documentation is thorough, transparent about training data, or unusually sparse.
* **Files Tab:** Inspect the weight formats (e.g., unsafe `.pkl`/`.bin` vs. `.safetensors`) and look for platform warnings.
* **Security Tab:** Review automated scan results, keeping in mind that clean scans do not guarantee safety.
* **Repository Metadata:** Verify the publisher's organization status, account age, and download volume.
* **Community Tab:** Look for user discussions, bug reports, or security warnings.

## Key Takeaways

* **Model files can act as executable code:** Formats relying on Python `pickle` execute at load time, making format selection a primary security control.
* **SafeTensors is not a silver bullet:** While `.safetensors` eliminates serialization exploits, it does not prevent architecture-level logic or poisoned weights.
* **Automated platform scanners can be bypassed:** As demonstrated by the NullifAI technique, malformed files can evade static scanning and still execute locally.
* **Infrastructure compromises defeat surface checks:** When maintainer credentials or CI/CD pipelines are hijacked, malicious updates arrive through fully trusted channels.
* **Transitive dependencies expand your attack surface:** You inherit the security risk of every sub-dependency installed automatically alongside your primary frameworks.
