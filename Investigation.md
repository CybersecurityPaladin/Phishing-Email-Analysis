# Investigation

❗️Before starting, please ensure that you have read the [README.MD](README.md)

### **OVERVIEW**
This analysis examines a phishing email to identify key IOCs, verify the true file type of the attachment, and uncover any embedded malicious artifacts. The goal is to understand the attack method and extract relevant indicators for further investigation.

### **ANALYSIS**

**Step 1**  
We need to determine the email service that the message originates from. 
Field "Received" reveals the sender’s mail server as the origin.  
This is valuable information to determine the source of the email and help uncover any potential spoofing that may be occurring. 
![alt text](screenshots/1.png)

**Step 2**  
While the “Reply-To” field can also be spoofed, it often reveals the attacker’s real email address, especially in phishing emails where replies are expected.
![alt text](screenshots/2.png)

**Step 3**  
We need to detect the filetype of the email attachment so that any detected IOCs can be used for further analysis. 
**We should not trust** `Content-Type: application/pdf; name="PuzzleToCoCanDa.pdf"`, because it does not guarantee the true file type.  
![alt text](screenshots/3.png)

Between the header and the end of the email, there’s a large block of Base64-encoded data - this is the attachment itself.   
Using "Detect file type" we can see that it’s a `.zip` archive. 
![alt text](screenshots/4.png)

**Step 4**  
Once we determined that it was a ZIP file, we saved it locally, then re-uploaded it to CyberChef and applied several operations to identify IOCs.
We can identify the author’s name under the `/Author` stream. In this case, the author field reveals the name of the malicious actor. 
![alt text](screenshots/5.png)

**Step 5**  
We found nothing of interest in the ‘Drs Crown’ file, and it was determined to be a standard JPEG image.
![alt text](screenshots/6.png)

**Step 6**  
The last remaining file is called Money.xlsx. After unpacking it with the unzip command, we get a folder where we can look for anomalies. The most interesting anomalies can be found using the pattern `<t>.*</t>`, which extracts text wrapped in XML tags.  **And we find the flag!** (Based on its structure, it's Base64.)
![alt text](screenshots/7.png)

**Step 7**  
For the final question, we need to find the probable C2 domain. The best place to check is the Reply-To field in the email headers. The email contains no other suspicious domains (aside from the fake email service), so this is the most logical answer for the botnet command and control domain.
![alt text](screenshots/8.png)

### **CONCLUSION**
All identified anomalies were successfully extracted and analyzed. The investigation revealed the attacker's email service, reply-to address, true attachment type, name, location, and probable C2 domain. 

### **MITIGATION**
Email gateways should be configured to detect and alert on Reply-To addresses that differ from the From domain. File type verification must be based on content signatures, not extensions. Security teams should also monitor for Base64-encoded strings within office documents.