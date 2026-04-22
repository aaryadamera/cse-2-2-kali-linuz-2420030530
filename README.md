Project - THE 'KILL-SWITCH' for Shadow AI

* ABSTRACT *
The rapid adoption of AI tools such as chatbots and intelligent assistants in workplaces has led to the emergence of “Shadow AI,” where employees use unauthorized AI platforms without organizational approval. This practice introduces significant security and privacy risks, including the leakage of sensitive information such as API keys, passwords, personally identifiable information (PII), and confidential business data.
This project proposes a “Kill-Switch for Shadow AI,” a security-focused system designed to prevent unintended data exposure. The solution operates as a Data Loss Prevention (DLP) mechanism that intercepts user prompts before they are sent to AI tools. It analyzes the input using pattern detection techniques, identifies sensitive data through regular expressions, and automatically redacts such information.
The system ensures that only sanitized and secure prompts are forwarded to AI platforms, thereby minimizing the risk of data breaches. Implemented using Python and demonstrated in a controlled environment, the solution provides an effective and practical approach to enabling safe AI usage within organizations. This project highlights the importance of integrating security measures alongside AI adoption to protect organizational data and maintain user privacy.

* PROBLEM STATEMENT *
Organizations are increasingly facing security risks due to the use of unauthorized AI tools (Shadow AI) by employees. When users input sensitive information such as API keys, passwords, emails, or confidential company data into these tools, it may be stored, exposed, or misused. This leads to data breaches, privacy violations, and loss of organizational trust. There is a need for a system that can monitor and prevent sensitive data from being shared with external AI platforms.

* OBJECTIVES *
1.	To detect the use of unauthorized AI tools (Shadow AI). 
2.	To identify sensitive data such as API keys, passwords, emails, and phone numbers. 
3.	To prevent data leakage by intercepting user prompts. 
4.	To automatically redact sensitive information before sending data to AI tools. 
5.	To ensure secure and safe usage of AI within organizations.

* Flowchart (Project Structure): *

 Start
  ↓
User enters prompt (may contain data)
  ↓
Prompt intercepted by Kill-Switch System
  ↓
Scan prompt for sensitive data (using Regex)
  ↓
Is sensitive data detected?
  ├── No →
  │       No sensitive data found
  │       ↓
  │   Forward original prompt to AI tool
  │       ↓
  │   Prompt is safe
  │       ↓
  │       End
  │
  └── Yes →
          Sensitive data found
          (API keys, emails, passwords, phone numbers, PII)
          ↓
          Redact sensitive data [REDACTED]
          ↓
          Forward cleaned prompt to AI tool
          ↓
          Only safe prompt is sent
          ↓
          End



* CONCLUSION *
The “Kill-Switch for Shadow AI” project successfully addresses the growing concern of data leakage caused by unauthorized AI tool usage. By implementing a prompt monitoring and redaction system, sensitive information is detected and removed before being shared with AI platforms. This ensures data privacy, enhances organizational security, and enables safe adoption of AI technologies. The solution is simple, efficient, and can be further expanded for real-world enterprise applications.

* HARDWARE REQUIREMENTS *
1.	Computer/Laptop 
2.	Minimum 4GB RAM 
3.	Processor: Intel i3 or above 
4.	Keyboard and Display 
5.	Internet connection (for AI tool interaction)

* SOFTWARE REQUIRMENTS *
1.	Operating System: Kali Linux / Windows / Linux 
2.	Programming Language: Python 
3.	Libraries: Regex (re module in Python) 
4.	Terminal/Command Line Interface 
