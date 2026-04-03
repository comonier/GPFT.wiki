# 🚀 Getting Started

Follow these steps to get **GPFT** up and running on your Minecraft server.

### 📋 Prerequisites
Before installing GPFT, ensure your server meets the following requirements:
*   **Minecraft Version:** 1.21 or higher (Paper/Purpur recommended).
*   **Java Version:** Java 21.
*   **Dependency:** [GriefPrevention](https://spigotmc.org) must be installed and active.

### 📥 Installation
1.  **Download** the latest `.jar` file from the [Releases](https://github.com) section.
2.  **Upload** the file to your server's `plugins/` folder.
3.  **Restart** your server to generate the default configuration files.
4.  (Optional) Configure your database in `config.yml` if you prefer **MySQL** over local storage.

### 🏁 First Steps for Players
Once installed, players can start managing their claims immediately:
1.  Stand inside your **GriefPrevention claim**.
2.  Type `/gpft`, `/flag`, or `/flags`.
3.  Click on the icons in the GUI to toggle permissions for visitors or environmental effects.
4.  If a module is shown as **Red Glass**, it means the server administrator has disabled that feature globally.

### 🛡️ Administrative Setup
As an admin, you should:
*   Review `modules.yml` to decide which flags should be available to players.
*   Adjust `config.yml` to set the default state of flags for newly created claims.
*   Configure the **Entry Notifications** (Title, ActionBar, etc.) to match your server's style.

### 🆘 Troubleshooting
*   **GUI won't open:** Ensure you are standing inside a claim that you own or have admin permissions.
*   **Flags not working:** Check if GriefPrevention is running correctly by typing `/plugins`.
*   **Database errors:** Double-check your MySQL credentials in `config.yml`.
