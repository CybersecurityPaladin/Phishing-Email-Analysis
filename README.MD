# Phishing | Email Analysis

### **DISCLAIMER**
<img src="screenshots/DISCLAIMER.png" width="200">

### **OVERVIEW**
This is a companion README for the detailed walkthrough. It provides a high-level summary of the investigation conducted on *The Planet's Prestige* challenge from Blue Team Labs Online.

### **SCENARIO**
CoCanDa, known as 'The Heaven of the Universe', is in crisis. Citizens are being abducted by a mysterious force. After an emergency meeting, the Planetary President discovers his daughter is missing. Two days pass with no clues. On the third day, a CoCanDa representative on Earth receives a suspicious email.

### **WORKFLOW**
1. **Email header analysis** — identified sender service and Reply-To address
2. **Attachment inspection** — detected true file type (ZIP) despite PDF masquerading
3. **Archive extraction** — recovered three files from the ZIP
4. **Metadata analysis** — extracted attacker name from document properties
5. **Spreadsheet examination** — discovered Base64-encoded location within XML structure
6. **C2 domain identification** — isolated unique domain from email headers

### **TOOLS**
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![CyberChef](https://img.shields.io/badge/CyberChef-black?style=for-the-badge&logo)
![Windows](https://img.shields.io/badge/windows-blue?style=for-the-badge&logo)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox)



### **HOW TO USE**

➣ Read the full Investigation for step-by-step analysis.  
➣ Use this README as a quick reference for IOCs and tools.  

**Enjoy your reading!**  
[Click to read <Investigation.md>](Investigation.md)

