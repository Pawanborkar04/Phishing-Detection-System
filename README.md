# Phishing Detection System – PhishGuard Pro

## 1. Project Overview

PhishGuard Pro is a web-based security application designed to detect and identify potential phishing attacks. It analyzes URLs, emails, SMS messages, and suspicious financial or banking-related information to identify possible cyber threats.

The system helps users identify potentially harmful links and messages before interacting with them. It uses multiple detection techniques to classify inputs into different risk categories, helping users make safer decisions online.

## 2. Why Did We Build This Project?

Nowadays, cybercrime and online fraud are increasing rapidly. Attackers use fake websites, fraudulent emails, suspicious SMS messages, and banking-related scams to steal sensitive user information.

Many users cannot easily distinguish between legitimate and fraudulent links or messages.

To address this problem, we developed PhishGuard Pro to provide a simple and accessible platform that analyzes suspicious digital content and helps users recognize potential phishing attacks.

## 3. Main Purpose of the Project

The main purpose of this project is to improve online security by detecting and identifying potential phishing activities.

The system aims to:

- Detect suspicious and phishing URLs.
- Analyze email content and identify suspicious messages.
- Identify potentially fraudulent SMS messages.
- Recognize suspicious financial and banking-related information.
- Display security results based on risk classification.
- Maintain scan history for future reference.
- Help users improve awareness of online security threats.

## 4. Project Objectives

- Provide a user-friendly phishing detection platform.
- Reduce the risk of online fraud and phishing attacks.
- Analyze different types of digital content.
- Store scan results securely in a database.
- Provide users with clear and understandable security reports.
- Support better cybersecurity awareness.

## 5. Key Features

- **URL Detection:** Analyzes URLs and identifies suspicious characteristics.
- **Email Detection:** Examines email sender information, subject, and message content.
- **SMS Detection:** Identifies suspicious links and potentially fraudulent SMS messages.
- **Banking Security:** Checks suspicious financial and banking-related information.
- **Scan History:** Maintains records of previous scans.
- **Dashboard:** Displays security statistics and recent activities.
- **Admin Panel:** Supports monitoring of users and system activities.
- **Security Reports:** Provides scan results for better understanding.
- **Risk Classification:** Categorizes results into Safe, Suspicious, and Phishing/Risky categories.

## 6. Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript
- Tailwind CSS

### Backend
- Python
- Flask Framework

### Database
- MySQL

### Development Tools
- Visual Studio Code
- Git
- GitHub
- Postman

## 7. How Does the Project Work?

1. The user opens the PhishGuard Pro web application.
2. The user selects the type of scan, such as URL, Email, SMS, or Banking.
3. The user enters the required information.
4. The frontend sends the input to the Python Flask backend.
5. The backend analyzes the submitted information using detection rules and validation techniques.
6. The system generates a security classification.
7. The result is displayed to the user.
8. Scan information is stored in the MySQL database for history and reporting.

## 8. System Architecture

The project follows a three-layer architecture:

**Presentation Layer:** HTML, CSS, JavaScript, and Tailwind CSS provide the user interface.

**Application Layer:** Python Flask handles application logic, input processing, and phishing detection.

**Database Layer:** MySQL stores user information, scan records, and related application data.

## 9. Project Applications / Uses

- Helps users identify potentially malicious websites.
- Supports awareness of email and SMS phishing attacks.
- Helps users recognize suspicious banking-related messages.
- Can be used as an educational cybersecurity project.
- Demonstrates how web technologies can be applied to security-related problems.

## 10. Future Enhancements

- Integrate machine learning models for improved phishing detection.
- Integrate real-time threat intelligence APIs.
- Improve detection accuracy using larger phishing datasets.
- Add browser extension support.
- Implement advanced security monitoring and notifications.
- Enhance reporting and threat analysis capabilities.

## 11. Project Structure

```text
Phishing-Detection-System/
│
├── TY_B1_phishingDetectionSystem/
│   ├── static/
│   ├── templates/
│   ├── app.py
│   ├── config.py
│   ├── phish.sql
│   └── Blackbook Org.pdf
│
├── LICENSE
└── README.md
```

## 12. Conclusion

PhishGuard Pro is a cybersecurity-focused web application developed to help identify potential phishing threats across different digital communication channels.

The project demonstrates the practical implementation of frontend development, backend programming, database management,
