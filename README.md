DVLD - Driving & Vehicle Licensing Department System (Still Under Development)

A comprehensive desktop application designed to automate and manage the operations of a national driving and vehicle licensing department. This system streamlines the process of applying for, testing, and issuing driving licenses while maintaining a rigorous audit trail of person and user data.
🚀 Overview

The DVLD project is a robust management solution built to handle complex business rules associated with driving regulations. It manages everything from initial person registration and vision tests to the issuance of international licenses and the management of detained licenses.
✨ Key Features
👤 Person & User Management

    Centralized Registry: Manage personal details (National ID, contact info, photos) for all applicants.

    RBAC (Role-Based Access Control): Secure login system with different permission levels for administrators and clerks.

📝 Application Processing

    License Classes: Support for various license types (Small Bus, Heavy Truck, Motorcycle, etc.).

    Application Tracking: Monitor the status of applications (New, Cancelled, Completed).

    Dynamic Fees: Automated calculation of application and test fees.

🧪 Testing System

    Three-Tier Evaluation: Integrated management for Vision Tests, Written Tests, and Practical Street Tests.

    Appointment Scheduling: Manage test slots and retake attempts.

🪪 License Management

    Issue/Renew: Logic for issuing first-time licenses and renewing expired ones.

    Replacement: Handle "Lost" or "Damaged" license requests.

    International Licenses: Issue international permits based on valid local licenses.

    Detain/Release: System for flagging and releasing licenses based on legal violations.

🛠️ Tech Stack

    Language: C# / .NET Framework

    Database: Microsoft SQL Server

    Architecture: 3-Tier Architecture (Data Access, Business Logic, and UI Layers)

    UI: Windows Forms (WinForms)

📸 System Workflow

    Person Registration: Ensure the applicant exists in the system.

    Application: Create a New Local Driving License Application.

    Tests: Pass Vision, Written, and Street tests in sequence.

    Issuance: System generates the license and records the driver's history.
