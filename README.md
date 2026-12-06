<p align="center"> <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10 | 11" /> <img src="https://img.shields.io/badge/Platform-x64-555555?style=for-the-badge&logo=windows11&logoColor=white" alt="x64" /> <img src="https://img.shields.io/badge/.NET-WPF-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET WPF" /> <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License" /> <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" alt="Status" /> </p> <h1 align="center">🛠️ WinTool</h1> <p align="center"> <b>A lightweight Windows optimization and administration toolkit in one simple app.</b> </p> <p align="center"> <i>No more hunting across scattered utilities — everything lives in one window.</i> </p> <p align="center"> <i>Made by <a href="https://github.com/andrewtuff">@andrewtuff</a></i> </p>
📖 Table of Contents
✨ Introduction
🚀 Features
📸 Screenshots
💻 System Requirements
📥 Installation
▶️ Usage
🛡️ Safety & Recovery
🧩 Architecture & Tech Stack
🗺️ Roadmap
🤝 Contributing
🐞 Reporting Bugs
📜 License
👨‍💻 Made by
💖 Acknowledgments
✨ Introduction

WinTool is a Windows desktop application built with .NET (WPF) that brings together everyday system optimization and administration tasks:

🧹 Cleaning up and streamlining the system
⚡ Tuning performance and power settings
🌐 Checking and diagnosing network connectivity
🔐 Managing startup programs and user accounts

WinTool aims to be simpler than hunting down individual tools, and safer by creating a restore point before changes are applied.

🚀 Features
⚡ 1. Performance Optimization
🔄 Automatic System Restore Point creation before changes
🚦 Manage startup programs that run with Windows
🔋 Adjust Power Management settings (balanced / high performance / power saver)
⚠️ Other optimizations (services, visual effects, memory): to be added if applicable
🌐 2. Network & Diagnostics
🔍 View IP addresses (local and public)
🧭 DNS lookup and reverse DNS lookup
📡 Ping to test connectivity
⚠️ To confirm: traceroute, DNS flush, adapter information
👤 3. System Administration
👥 Manage user accounts (⚠️ to confirm: add/remove users)
🖨️ To confirm: printer or driver management
📤 Export data or reports (⚠️ to confirm formats: CSV, TXT…)
🎨 4. User Experience
🌍 Multi-language support (⚠️ confirm language list)
🌗 Light / dark theme (⚠️ confirm)
🪶 Lightweight, portable single-file build (⚠️ confirm)
📸 Screenshots
Main Window	Optimization	Network
docs/screenshot-main.png	docs/screenshot-optimize.png	docs/screenshot-network.png

📷 Add real screenshots to the docs/ folder to make this README more engaging.

💻 System Requirements
Component	Minimum
🪟 Operating System	Windows 10 (21H2+) or Windows 11
🧠 Architecture	x64 (64-bit)
💾 Disk Space	~150 MB free
🔑 Privileges	Administrator (required for some features)
📦 Runtime	⚠️ State whether .NET is bundled or requires the .NET Desktop Runtime
📥 Installation
Option 1: Download a prebuilt release (recommended) ⭐
Go to the Releases page
Download the latest WinTool.exe
Right-click → Run as administrator
Option 2: Build from source 🔧
powershell
git clone https://github.com/andrewtuff/Window-Tool.git
cd Window-Tool
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true

📂 Output location: bin\Release\net8.0-windows\win-x64\publish\WinTool.exe

⚠️ Adjust net8.0-windows to match your project's target framework.

▶️ Usage
🚀 Launch WinTool (run as Administrator)
🧭 Select a feature group from the left sidebar
✅ Check the tasks you want to run
▶️ Click Apply / Run
📋 Review the results in the log panel

💡 Tip: Always create a restore point before applying major changes.

🛡️ Safety & Recovery

⚠️ Important: System changes can affect your computer. Read each option carefully before applying it.

✅ Creates a restore point before modifying configuration
✅ Does not collect personal data (⚠️ confirm)
✅ Open source — you can review the code yourself
🔁 If something goes wrong, open System Restore in Windows to roll back
🧩 Architecture & Tech Stack
Component	Technology
🖥️ UI	WPF (XAML)
⚙️ Language	C# (.NET)
🔧 System tasks	PowerShell, Windows APIs
📦 Packaging	Single-file, self-contained
WinTool/
├── 📁 src/            # C# source code
├── 📁 docs/           # Screenshots and documentation
├── 📁 resources/      # Icons, language files
├── 📄 README.md
└── 📄 LICENSE
🗺️ Roadmap
[x] 🔄 Create restore points
[x] 🚦 Manage startup programs
[x] 🌐 IP / DNS / Ping diagnostics
[ ] 🧹 Clean temporary files
[ ] 🔌 Plugin / extension modules
[ ] 🌍 Additional language support
[ ] 🔄 Automatic update checks
🤝 Contributing

Contributions are welcome! 🎉

🍴 Fork the repository
🌿 Create a branch: git checkout -b feature/your-feature
💾 Commit your changes: git commit -m "Add: your feature"
📤 Push: git push origin feature/your-feature
🔃 Open a Pull Request
🐞 Reporting Bugs

Found a bug? Please open an Issue and include:

🪟 Your Windows version and build number
🔢 WinTool version
📝 Steps to reproduce the problem
🖼️ Screenshots or error messages, if available
📜 License

This project is licensed under the MIT License. See the LICENSE file for details. (⚠️ change if you use a different license)

👨‍💻 Made by

Made with ❤️ by @andrewtuff

<p align="center"> <a href="https://github.com/andrewtuff"> <img src="https://img.shields.io/badge/Made%20by-%40andrewtuff-181717?style=for-the-badge&logo=github&logoColor=white" alt="Made by @andrewtuff" /> </a> </p>
💖 Acknowledgments
🙏 Thanks to the open-source community and the developers of the tools this project draws inspiration from
🎨 Badges provided by shields.io
<p align="center"> <b>If WinTool helped you, consider giving it a ⭐ on GitHub!</b> </p>
