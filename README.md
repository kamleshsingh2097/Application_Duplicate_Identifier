# 🧠 Application Duplicate Identifier

### Problem Code: JP-001  
**Programming Language:** Java / Python  
**Author:** Kamlesh Singh  

---

## 📜 Problem Statement

Design and develop a **Java/Python application** to identify and remove duplicate applications based on **content (not based on filename, file type, or timestamp)**.  
Additionally, the system should organize applications into **categories** based on predefined rules.

---

## 🎯 Objective

The goal of this project is to build an **intelligent application management tool** that can:
- Identify and eliminate redundant application installations using **content-based comparison**.
- Categorize applications automatically using **rule-based logic**.

This approach ensures that duplicates are accurately detected even if they differ in name, type, or modification date.

---

## 🧩 Key Features

1. **🔍 Content-Based Duplicate Detection**  
   - Uses cryptographic hashing algorithms (e.g., SHA-256 or MD5) to analyze file content.  
   - Detects duplicates regardless of filename, file type, or timestamp.

2. **⚙️ Rule-Based Categorization**  
   - Supports predefined categorization rules defined in JSON/YAML format.  
   - Organizes applications into logical groups (e.g., “System Utilities”, “Media Players”, “Development Tools”, etc.).  

3. **🗑️ Duplicate Removal**  
   - Allows users to review identified duplicates.  
   - Users can choose which duplicates to delete via command-line or UI.

4. **📁 Configurable Directory Scanning**  
   - Lets users specify which directories to scan for applications.

5. **🧾 Logging & Reporting**  
   - Generates logs and reports for duplicate detection, removal, and categorization processes.

---

## ⚒️ Tools & Libraries

### 🐍 For Python Implementation
- `os` – for file system traversal  
- `hashlib` – for content hashing (SHA-256/MD5)  
- `json` or `yaml` – for defining categorization rules  
- `rule-engine` *(optional)* – for complex rule-based categorization  
- `argparse` – for command-line argument handling  
- `logging` – for activity logs  

### ☕ For Java Implementation
- **JDK** (Java Development Kit)  
- **Apache Commons IO** – for file handling utilities  
- **Apache Commons Codec** – for SHA-256/MD5 hashing  
- **Drools (optional)** – for rule-based categorization  
- **Log4j** – for logging  

---

## ⚙️ How It Works

1. **Scan Directories**  
   - Recursively scans user-specified directories to find application files.  

2. **Generate Hashes**  
   - Calculates cryptographic hashes of each file’s content.  
   - Identifies duplicates by comparing identical hashes.  

3. **Categorize Applications**  
   - Reads predefined rules from a `rules.json` or `rules.yaml` file.  
   - Categorizes each application accordingly.  

4. **Display & Remove Duplicates**  
   - Presents a list of duplicate applications.  
   - Users can confirm which duplicates to delete.

5. **Generate Report**  
   - Logs details of duplicates found, removed, and categorized.

---

## 🧪 Example Directory Structure

