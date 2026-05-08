⚖️ Smart Lawyer (Legal Bridge)
Smart Lawyer is a professional cross-platform desktop application designed for law firms and legal practitioners. Built using .NET MAUI and Blazor Hybrid, it bridges the gap between traditional legal management and modern AI-driven efficiency.

🚀 Overview
Legal Bridge provides a comprehensive suite of tools to manage court cases, legal documents, and office finances. It leverages a hybrid approach to offer the performance of a native desktop app with the flexibility of modern web UI.

🏗️ Architectural Pattern
The project is built on Clean Architecture principles, ensuring a strict separation of concerns:

Domain Layer: Core entities (Lawyers, Clients, Cases, Installments).

Infrastructure Layer: Data persistence using Entity Framework Core and SQL Server, implementing the Repository and Unit of Work patterns.

Application Layer: Business logic, DTOs, and services.

UI Layer: A seamless Blazor Hybrid interface utilizing vanilla web technologies (HTML, CSS, JS) for a clean, custom-tailored user experience.

🛠️ Key Features
Case Management: Track case statuses, court dates, and legal agendas.

Financial Suite: Manage client installments and office expenses with automated balance calculation.

Document Library: Generate PDF agendas and store legal documents efficiently.

Real-time Notifications: (Optional/Planned) Live updates on court schedules.

💻 Tech Stack
Framework: .NET 9 (MAUI & Blazor Hybrid)

Language: C# (Advanced Async/Await, Reflection)

Database: SQL Server (Custom Schemas & Stored Procedures)

Frontend: HTML5, CSS3, JavaScript, Bootstrap (Vanilla approach)
