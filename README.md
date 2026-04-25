## CS-305 Project Two - Assignment Reflection

### Client Summary
Artemis Financial is a financial services company that required improvements to the security of its web application. The primary issue was ensuring secure data transmission and protecting sensitive financial information from potential vulnerabilities. The company needed a solution that would strengthen data integrity, implement secure communication protocols, and reduce risks associated with outdated or insecure components.

---

### Strengths in Identifying Vulnerabilities
One of the strongest aspects of this project was the ability to identify vulnerabilities using OWASP Dependency-Check and interpret the results effectively. This allowed for informed decisions when addressing outdated or insecure dependencies.

Secure coding is critical because it protects sensitive data, prevents exploitation, and ensures system reliability. For a company like Artemis Financial, strong security practices help maintain customer trust, prevent financial loss, and ensure compliance with industry standards.

---

### Challenges and Helpful Aspects
The most challenging part of the vulnerability assessment process was distinguishing between true vulnerabilities and false positives in the dependency-check report. This required careful analysis to avoid unnecessary changes while still addressing legitimate risks.

The most helpful aspect was the structured process of scanning, analyzing, and validating results, which provided a clear workflow for improving application security.

---

### Layers of Security and Future Approach
Security was improved by implementing multiple layers, including:
- SHA-256 hashing for data integrity
- HTTPS using SSL/TLS for secure communication
- Refactored code for better structure and maintainability
- Static analysis using dependency-check

In the future, vulnerability assessments would include a combination of:
- Static analysis tools (e.g., OWASP Dependency-Check)
- Dynamic testing tools
- Manual code reviews
- Industry security standards and guidelines

These approaches help determine the most appropriate mitigation techniques based on the type and severity of vulnerabilities.

---

### Ensuring Functionality and Security
Functionality was verified through manual and functional testing by running the application and accessing the `/hash` endpoint to confirm correct checksum generation.

Security validation included:
- Re-running dependency-check after refactoring
- Confirming no new vulnerabilities were introduced
- Ensuring secure HTTPS communication was active

This process ensured that the application remained both functional and secure after changes were made.

---

### Tools and Practices for Future Use
Several tools and practices from this project will be valuable in future work:
- OWASP Dependency-Check for vulnerability analysis
- JUnit and JaCoCo for testing and code coverage
- Secure hashing algorithms (SHA-256)
- HTTPS configuration for secure communication
- Refactoring for improved code structure and maintainability

These tools support a secure and efficient development workflow.

---

### Portfolio Value for Employers
This project demonstrates the ability to:
- Identify and remediate software vulnerabilities
- Implement secure communication protocols
- Apply industry-standard cryptographic techniques
- Use security tools to validate application integrity
- Maintain functionality while improving security

For future employers, this project serves as a practical example of secure software development and the integration of security practices into the development lifecycle.

---

## Full Report
[View Secure Software Report (PDF)](docs/CS305_Project_Two_Report.pdf)
