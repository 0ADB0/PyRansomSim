# PyRansomSim

PyRansomSim is a lightweight, strictly controlled ransomware simulator built with Python. It is designed for Purple Teams and security researchers to safely test their Endpoint Detection and Response (EDR) solutions, File Integrity Monitors (FIM), and incident response playbooks.

Unlike actual malware, PyRansomSim only operates on a user-specified directory, safely storing the decryption key locally to ensure zero data loss.

## Concept

When deployed, PyRansomSim will:
1. Traverse the specified target directory.
2. Encrypt files using symmetric AES encryption (via `cryptography.fernet`).
3. Drop a dummy ransom note (`README_RECOVER_FILES.txt`) to simulate threat actor behavior.
4. Allow full recovery of files using the generated `simulation_key.key`.

## Installation

Clone the repository and install the required dependencies:

```bash
git clone [https://github.com/0ADB0/PyRansomSim.git](https://github.com/0ADB0/PyRansomSim.git)
cd PyRansomSim
pip install cryptography
Usage
Warning: Always run this on a dedicated test folder containing dummy data. Do not point it at critical system directories.

1. Encrypt a Directory
Point the script to a test folder to begin the encryption simulation.

Bash
python3 pyransomsim.py --target ./my_test_folder
2. Decrypt a Directory
To restore the files to their original state, use the --decrypt flag. Ensure that simulation_key.key is present in the working directory.

Bash
python3 pyransomsim.py --target ./my_test_folder --decrypt
Disclaimer
This tool is explicitly created for educational purposes, security training, and authorized Purple Team assessments. The author is not responsible for any accidental data loss or misuse of this tool. Always test in isolated environments.