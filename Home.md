Welcome to the Threat-Intelligence-and-Yara-Rule-Creation wiki!

# Description
In this project, multiple suspicious file hashes were analyzed using the VirusTotal API, automated through Python scripts. Threat intelligence was extracted from the analysis results to identify common patterns among malicious files. Based on these patterns, a custom YARA rule was created to detect similar threats. The rule was then tested and validated for accuracy using known samples, showcasing skills in Python automation, threat detection, and YARA rule development.
### Program Walkthrough

1. Input Collection


   Compiled a list of suspicious file hashes (SHA-256).

   Used public and private samples from known ransomware datasets.

![hashes](https://github.com/user-attachments/assets/e0da8e04-1557-44ef-a5a7-ac7f3fe6d9e3)


2. VirusTotal API Integration


   Wrote a Python script to automate hash lookups using the VirusTotal API.

   Parsed key response fields: detection ratio, threat labels, AV engines, behavior tags.

![Threat_intel_py](https://github.com/user-attachments/assets/a296d0d4-1161-4a28-a895-15f38f357097)
![Py_return](https://github.com/user-attachments/assets/bd55f029-f54b-4535-a0c2-7b25adc65a37)

3. Threat Attribution


   Identified one sample as DarkSide Ransomware.
   
   Linked findings to threat actor FIN7 using threat intelligence sources.

   Referenced MITRE ATT&CK techniques used by DarkSide 

![Darkside_VT](https://github.com/user-attachments/assets/8ac19553-a1b7-4154-9ada-993ee374b492)

4. YARA Rule Development


   Analyzed strings, file structure, and known indicators to draft a YARA rule for DarkSide.

   Included strings found in the binary and used logic conditions for precise detection.

![Yara_rule](https://github.com/user-attachments/assets/5685f1c6-09be-461c-a86f-294b8a384e04)

5. Testing in Virtual Environment


   Ran the malware sample in a controlled VM (sandbox).

   Scanned with the YARA rule to validate detection.

![Malware_sample](https://github.com/user-attachments/assets/8f176987-44b2-4120-8774-502994ae6c96)

![kali_result](https://github.com/user-attachments/assets/6fd55ae6-91f4-49bc-89ba-ebd9e4806928)

### Outcome and Reflection
   Successfully created a working threat-hunting workflow.

   Strengthened skills in malware attribution, Python automation, and rule-based detection.

### Tools Used
   Python (requests, JSON handling)

   VirusTotal API

   YARA

   MITRE ATT&CK Framework

   Virtual Machine