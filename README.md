# online-banking-system
A comprehensive Java-based online banking application with secure authentication, transaction management, and administrative features.

🏦 Features
Customer Features
User Registration & Login - New customer registration with secure authentication
Two-Factor Authentication (2FA) - Optional enhanced security
Account Management - View account details and balances
Fund Transfers - Transfer money between accounts with validation
Bill Payments - Pay bills to various service providers
Mobile Recharge - Top-up mobile phone credits
Transaction History - View detailed transaction records
Session Management - Secure session handling with timeout
Administrator Features
Admin Dashboard - System overview and statistics
Customer Management - View, lock/unlock customer accounts
Customer Impersonation - Login as customer for support purposes
Account Management - Suspend, activate, or close accounts
Transaction Monitoring - Monitor and flag suspicious transactions
System Reports - Generate compliance and activity reports
User Management - Reset passwords and manage user access
Security Features
AES-256 Encryption - Data encryption for sensitive information
Password Hashing - SHA-256 with salt for password security
Session Management - Secure session tokens with timeout
Account Lockout - Protection against brute force attacks
Input Validation - Comprehensive form validation
Audit Logging - Complete transaction and access logging
🚀 Quick Start
Prerequisites
Java 11 or higher (Java 17 recommended)
Maven 3.6+ for build management
Windows/Linux/macOS operating system
Installation
Clone the repository

git clone https://github.com/Tamanna20047/online-banking-system.git
cd online-banking-system
Compile the project

mvn compile
Run the application

# Option 1: Using Maven
mvn exec:java -Dexec.mainClass="com.banking.BankingApplication"

# Option 2: Using batch file (Windows)
run-banking-app.bat

# Option 3: Using shell script (Linux/macOS)
./start-banking-system.sh
👥 Default Login Credentials
Customer Accounts
Username: john.doe | Password: password123 (No 2FA)
Username: jane.smith | Password: secure456 (2FA enabled - token: 123456)
Administrator Account
Username: admin | Password: admin123
New Customer Registration
Click "New Customer? Register Here" on the login screen
Fill out the registration form
Login with your new credentials
🏗️ Architecture
Project Structure
online-banking-system/
├── src/main/java/com/banking/
│   ├── config/          # System configuration
│   ├── exception/       # Custom exceptions
│   ├── model/          # Data models
│   ├── repository/     # Data access layer
│   ├── security/       # Security management
│   ├── service/        # Business logic
│   ├── ui/            # User interface (Swing)
│   └── util/          # Utility classes
├── src/test/java/      # Unit and integration tests
├── docs/              # Documentation
├── config/            # Configuration files
└── bin/              # Build scripts
Technology Stack
Java 11+ - Core programming language
Swing - GUI framework
Maven - Build and dependency management
XML - Data storage format
SLF4J + Logback - Logging framework
JUnit 5 - Testing framework
🔧 Development
Setting up Development Environment
IntelliJ IDEA (Recommended)
Open IntelliJ IDEA
File → Open → Select project folder
Wait for Maven import to complete
Run BankingApplication.main()
Visual Studio Code
Install "Extension Pack for Java"
Open project folder in VS Code
Open BankingApplication.java
Click "Run" button above main method
Eclipse
File → Import → Existing Maven Projects
Select project folder
Right-click project → Run As → Java Application
Building and Testing
# Compile
mvn compile

# Run tests
mvn test

# Package
mvn package

# Clean build
mvn clean compile
📊 Recent Updates
Version 2.0 Features
✅ Customer Registration - New users can register accounts
✅ Extended Session Timeout - Sessions now last 1 hour instead of 15 minutes
✅ Admin Customer Impersonation - Admins can login as customers for support
✅ Enhanced Input Validation - Better amount field handling and validation
✅ Improved UI/UX - Better focus management and field initialization
Bug Fixes
Fixed session expiring too quickly
Resolved input field issues in transaction dialogs
Improved combo box and field initialization
Enhanced error handling and user feedback
🔒 Security Considerations
For Production Use
Change default passwords immediately
Use proper database instead of XML files
Implement proper SSL/TLS encryption
Add rate limiting and DDoS protection
Use proper certificate-based 2FA
Implement proper audit logging
Add data backup and recovery procedures
Current Security Features
Password hashing with SHA-256
AES-256 data encryption
Session management with timeout
Account lockout after failed attempts
Input validation and sanitization
📝 Documentation
Installation Guide
User Manual
System Requirements
Design Documentation
Recent Fixes
🤝 Contributing
Fork the repository
Create a feature branch (git checkout -b feature/amazing-feature)
Commit your changes (git commit -m 'Add amazing feature')
Push to the branch (git push origin feature/amazing-feature)
Open a Pull Request
📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

⚠️ Disclaimer
This is a demonstration/educational project. For production use in a real banking environment, additional security measures, compliance requirements, and thorough security audits would be necessary.

📞 Support
For questions or issues:

Check the documentation
Review common issues
Open an issue on GitHub
Built with ❤️ using Java and Swing
