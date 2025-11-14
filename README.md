# Unitree Go2 - Hardcoded Keys

---

**Author**: CSDF lab in Sungkyunkwan Univ. Republic of Korea ([[csdf.lab@gmail.com](mailto:csdf.lab@gmail.com)](mailto:csdf.lab@gmail.com))
**Date**: October 1, 2025

## Overview

---

While conducting security/digital forensics research on Unitree Go2 devices, we discovered several vulnerabilities related to hard-coded keys within the device. We present the process by which these vulnerabilities were discovered.

## Table of Contents

---

- How to attach a firmware
- Hardcoded Key in ROS Interface / RSA Certificate
    - Findings
    - Affected Scope
    - Vulnerability Classification
- Hardcoded API Key
    - Findings
    - Affected Scope
    - Vulnerability Classification

## How to attach a firmware

---

https://theroboverse.com/freebot-jailbreak-go2-g1/

https://github.com/Bin4ry/UniPwn?tab=readme-ov-file

Access to the device’s firmware required root privileges. Leveraging previously disclosed information, we obtained root access on our own unit and performed read-only extraction of the internal firmware.

## Hardcoded Key in ROS Interface / RSA Certificate

### Findings

---

<img width="1126" height="298" alt="1_1" src="https://github.com/user-attachments/assets/767f6761-6f4c-4ad9-8261-8d626a26b7a7" />

This device uses the ROS (Robot Operating System) interface for internal control and telemetry.

<img width="154" height="91" alt="1_2" src="https://github.com/user-attachments/assets/75f047bd-08d1-4524-8dcb-23bd43411523" />

<img width="1019" height="593" alt="1" src="https://github.com/user-attachments/assets/ff328dc6-953b-41ff-b533-0741cf4e7090" />


During firmware analysis, we found three *.crt files under **`unitree/etc/ds`** that embed both the public and private key in plaintext.

<img width="1948" height="226" alt="2" src="https://github.com/user-attachments/assets/5923a289-9330-46bb-ba30-7c30fd71cb7d" />

The certificate is technically valid, but its validity window is abnormally long. Both the issuer and subject map to vendor-specific identifiers, indicating a private (non–public CA) certificate.

<img width="1443" height="645" alt="3" src="https://github.com/user-attachments/assets/87f3b1a6-99c0-4730-b2b2-3883873f0dd4" />


Under **`unitree/etc/CycloneDDS_noshm.xml`**, it shows that the ROS messaging path explicitly references the certificate/key files.

<img width="1473" height="325" alt="4" src="https://github.com/user-attachments/assets/55d5cc43-4160-428e-b95c-7907b20f2b8b" />

<img width="1762" height="127" alt="5" src="https://github.com/user-attachments/assets/4c509146-07ae-4733-80ec-95cb611efe69" />

The keypair relationship was confirmed via fingerprint matching and successful sign/verify of temporary data.

Also the file permissions are `0644`, making it readable by non-privileged users.

### Affected Scope

---

The same artifacts were observed on version 1.0.2, indicating the issue likely exists across at least 1.0.2–1.1.7.

### Vulnerability Classification

---

While we have not conducted experiments to demonstrate exploits, there are clear risks like integrity compromise(forge/resign ROS messages), MITM attacks.

This issue is corresponds to CWE-321: Use of Hard-coded Cryptographic Key.

## Hardcoded API Key

---

### Findings

---

<img width="2000" height="900" alt="6" src="https://github.com/user-attachments/assets/ca1c3aa1-d05c-46c5-9129-8c8fecbb0616" />


![7](https://github.com/user-attachments/assets/54b3435f-d0b3-4907-b746-9f1cdfe8f25b)


The Go2 model features a Lively Pet mode. Can access to Function → Lively Pet.

Lively pet mode provides the ability for the device and user to interact through like voice recognition.

<img width="254" height="391" alt="8" src="https://github.com/user-attachments/assets/dc35faff-5ae0-4f75-a4ed-45226743336b" />

Under `/unitree/module/pet_go/LightRAG/examples/`, multiple Python scripts configure different LLM providers for the `LightRAG` library for Lively Pet mode.

<img width="1090" height="801" alt="9" src="https://github.com/user-attachments/assets/460ec5e4-9d09-42ce-bbe1-852eea84564e" />


In `lightrag_openai_demo.py`, the API key is hard-coded for LLM calls.

### Affected Scope

---

The feature is currently disabled, and it's believed to have been used for developer testing. However, the credentials remain in the artifact and are extractable. This poses a risk of trust, even without evidence.

### Vulnerability Classification

---

This functionality is not currently enabled, the presence of a hard-coded key in the distributed firmware means the secret is readily extractable.

This issue is corresponds to CWE-798: Use of Hard-coded Credentials.
