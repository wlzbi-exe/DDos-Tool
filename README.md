# DDos-Tool
multi‑threaded HTTP/HTTPS + UDP flood with live stats. For authorized security testing and networking education only. Unauthorized use is illegal.

```markdown
# DDoS Attack Tool (Educational Purpose)

**⚠️ WARNING: This tool is for educational and authorized testing purposes only. Unauthorized use of this tool against any system without explicit permission is illegal and unethical. The authors and contributors are not responsible for any misuse.**

---

## 📖 Description

This is a multi-threaded DDoS (Distributed Denial of Service) attack simulation tool written in Python. It supports both HTTP(S) and UDP flooding attacks, uses random user‑agents to mimic legitimate traffic, and displays real‑time statistics via a rich console interface.

The tool is designed to demonstrate basic networking concepts, multi‑threading, and socket programming. It should **never** be used on production systems without explicit written consent.

---

## ✨ Features

- **HTTP/HTTPS Flood** – Sends GET requests with random user‑agents.
- **UDP Flood** – Sends random payloads to the target port.
- **Multi‑threading** – Configurable number of threads for each attack type.
- **Live Statistics** – Displays sent packets, failures, and errors in a clean console UI.
- **SSL Support** – Automatically detects HTTPS and wraps sockets with SSL.
- **Domain Resolution** – Resolves domain names to IP addresses.

---

## 🛠 Requirements

- Python 3.6+
- Required packages:
  - `rich`
  - `fake-useragent`

You can install dependencies via pip:

```bash
pip install rich fake-useragent
```

---

📦 Installation

Clone the repository and navigate into the directory:

```bash
git clone https://github.com/yourusername/ddos-tool.git
cd ddos-tool
```

Install the required packages (see above).

---

🚀 Usage

Run the script:

```bash
python ddos_tool.py
```

You will be prompted to enter the target website link (e.g., https://example.com). The tool will automatically resolve the domain, detect the protocol (HTTP/HTTPS), and start the attack with 200 threads (100 HTTP, 100 UDP).

Example:

```bash
Enter website link: https://example.com
```

The console will display real‑time statistics:

```
        Target: 93.184.216.34:443
            DDos Tool-Stats
        ——————————
        • Sent   1234
        • Failed 0
        • Error  5
        ——————————
        BY @rejerks | WLZBI
```

---

⚙️ Configuration

You can modify the number of threads by editing the loop ranges in the __main__ section:

```python
# HTTP threads
for _ in range(100):   # change 100 to desired count
    threading.Thread(target=http_attack, args=(ip, port, use_ssl), daemon=True).start()

# UDP threads
for _ in range(100):   # change 100 to desired count
    threading.Thread(target=udp_attack, args=(ip, port), daemon=True).start()
```

---

📊 Statistics

· Sent – Total number of packets successfully sent.
· Failed – Number of packets that failed to send (not currently used).
· Error – Number of exceptions caught during send/connect.

---

⚠️ Important Disclaimer

This tool is provided as‑is for educational purposes only. The author does not condone, support, or encourage any illegal activities. Using this tool against any system without explicit permission is a violation of computer fraud and abuse laws in many jurisdictions.

By using this tool, you agree that you are solely responsible for your actions and that the author will not be held liable for any damages or legal consequences.

---

📄 License

This project is licensed under the MIT License – see the LICENSE file for details.

---

👤 Author

· @rejerks – original code
· WLZBI – contributor

---

📬 Contact

For questions or suggestions, please open an issue on GitHub or reach out to the repository owner.

---

Remember: With great power comes great responsibility. Use this knowledge wisely and always stay on the right side of the law.

```
