# ⚙️ RTS — Modular Servicing, Diagnostics & Automation Ecosystem (`@LordAthis`)

<p>
  <a href="https://github.com/LordAthis/RTS">
    <img src="https://img.shields.io/badge/GitHub-RTS_Hub-181717?style=for-the-badge&logo=github" alt="RTS Repo" />
  </a>
  &nbsp;|&nbsp; <a href="../README.md">🇬🇧 Profile</a> &nbsp;|&nbsp; <a href="../README.hu.md">🇭🇺 Profil</a>
</p>

---

## 🇬🇧 English Overview

**[RTS](https://github.com/LordAthis/RTS)** is an umbrella IT servicing, diagnostics, security hardening, and deployment automation ecosystem spanning **18+ modular public GitHub repositories**. Each component can be used independently or orchestrated together.

### 💎 RTS Central GUI Application (Closed-Source / Commercial Edition — Coming Soon)

While the underlying modules are open-source, the **RTS Central Hub (`.exe`)** is a dedicated **closed-source, upcoming commercial edition** designed to unify the entire workflow into a single polished interface:

* 🖥️ **Clean, Unified Graphical Interface (GUI):** Launch, configure, and monitor all RTS modules from one place with built-in descriptions and guidance.
* 🔄 **Automated Updates:** Automatically pulls the latest module updates directly from GitHub.
* 📧 **Automated Log & Error Reporting:** Integrates with [DiagMailer](https://github.com/LordAthis/DiagMailer) to compile and email diagnostic logs and reports.
* ⚡ **Workflow Automation:** Streamlines repetitive servicing, maintenance, and deployment tasks for technicians and power users.

### 🧩 Public RTS Modules (`modules.json`)

| Category | Module / Repo | Description |
| :--- | :--- | :--- |
| **🛡️ Security** | **[IWS](https://github.com/LordAthis/IWS)** | *Increase Windows Security* — Windows security hardening toolkit with GUI installer ([Details](./IWS.md)). |
| **🛠️ System & Deep Settings** | **[DeepSysTools (DST)](https://github.com/LordAthis/DeepSysTools)** | Simplifies access to deeply hidden and legacy Windows system settings, diagnostics, and repair tools. |
| **🔧 Hardware** | **[HardwareConflict-Resolver (HCR)](https://github.com/LordAthis/HardwareConflict-Resolver)** | Detects and resolves hardware, driver, and service conflicts ([Details](./HardwareConflict-Resolver.md)). |
| **🌐 Network** | **[Network-Tools](https://github.com/LordAthis/Network-Tools)** | Cross-platform network utilities (Windows, Linux, macOS + Android app) ([Details](./Network-Tools.md)). |
| **🧹 Cleanup & Bloatware** | **[Bloatware-Killer (BT)](https://github.com/LordAthis/Bloatware-Killer)** | Removes unwanted preinstalled software (bloatware). |
| **🧹 Cleanup** | **[CleanupTools](https://github.com/LordAthis/CleanupTools)** | General Windows system cleanup toolkit. |
| **🕹️ Retro Cleanup** | **[CleanupTools-Retro (CleanR)](https://github.com/LordAthis/CleanupTools-Retro)** | System cleanup for retro OSes (Windows XP / Win7) with a `.bat` menu. |
| **🔑 Registry** | **[WinRegTools](https://github.com/LordAthis/WinRegTools)** | Registry configuration toolkit with retro-compatibility fallback down to XP / 2000 / NT4. |
| **🔑 Registry** | **[SystemHive-Optimizer (SHO)](https://github.com/LordAthis/SystemHive-Optimizer)** | Registry hive optimization utility. |
| **🚀 Setup & Maintenance** | **[SetUpER](https://github.com/LordAthis/SetUpER)** | Automated post-install configuration script for fresh PCs. |
| **🚀 Maintenance** | **[User_Reset_Win](https://github.com/LordAthis/User_Reset_Win)** | Automated Windows user profile reset and system maintenance toolkit. |
| **⚙️ System** | **[win11_stop.bat](https://github.com/LordAthis/win11_stop.bat)** | Win11 Update Blocker — prevents forced Windows 11 updates. |
| **⚙️ System** | **[Defrager](https://github.com/LordAthis/Defrager)** | Disk defragmentation utility. |
| **💾 Data & Diagnostics** | **[RescueData.ps1](https://github.com/LordAthis/RescueData.ps1)** | Intelligent data rescue and merging script. |
| **📧 Diagnostics** | **[DiagMailer](https://github.com/LordAthis/DiagMailer)** | Diagnostic report compiler and email sender (used by RTS for error/log reporting). |
| **🧪 Hardware *(In Dev)*** | **[A_T_I](https://github.com/LordAthis/A_T_I)** | *All Tests Informatical Pieces* — hardware, boot, and drive diagnostics collection. |
| **🔒 Browser** | **[CleanBrave_WinReg](https://github.com/LordAthis/CleanBrave_WinReg)** / **[BrowserLockdown](https://github.com/LordAthis/BrowserLockdown)** | Brave debloating & unified browser hardening ([Details](./BrowserLockdown.md)). |
| **🔖 Browser *(Planned)*** | **[all_bookmark_to_one](https://github.com/LordAthis/all_bookmark_to_one)** | Merging and organizing browser bookmarks *(planning / README phase)*. |
| **🧩 Utilities** | **[MotwCleaner](https://github.com/LordAthis/MotwCleaner)** & **[CoffeTime](https://github.com/LordAthis/CoffeTime)** | Multilingual MOTW unblocker (Hu/En/De/Fr) and activity simulator. |

---

## 🇭🇺 Magyar összefoglaló

Az **[RTS](https://github.com/LordAthis/RTS)** egy **18+ nyilvános, moduláris GitHub-repót** összefogó informatikai szervizelési, diagnosztikai, biztonsági és telepítés-automatizálási ökoszisztéma. Az egyes modulok önállóan is használhatók, de együtt alkotnak teljes rendszert.

### 💎 RTS Központi Alkalmazás (Zárt forrású / Prémium verzió — Hamarosan elérhető!)

Míg a háttérben futó modulok nyílt forráskódúak, az **RTS Központi `.exe` alkalmazás** zárt forrású, hamarosan megvásárolható kiadás lesz, amely egyetlen profi felületen fogja össze a teljes ökoszisztémát:

* 🖥️ **Egységes, letisztult grafikus felület (GUI):** Az összes RTS-modul kényelmes elérése beépített leírásokkal és útmutatókkal.
* 🔄 **Automatikus frissítéskezelés:** Képes automatikusan letölteni a legújabb modul-frissítéseket.
* 📧 **E-mailes napló- és hibajelentés-küldés:** A [DiagMailer](https://github.com/LordAthis/DiagMailer) segítségével automatikusan összeállítja és elküldi a LOG-okat és diagnosztikai riportokat.
* ⚡ **Automatizálható munkafolyamatok:** Jelentősen gyorsítja a szervizelési, karbantartási és telepítési feladatokat.

### 🧩 Nyilvános RTS-modulok (`modules.json`)

| Kategória | Modul / Repó | Leírás |
| :--- | :--- | :--- |
| **🛡️ Biztonság** | **[IWS](https://github.com/LordAthis/IWS)** | *Increase Windows Security* — Windows biztonsági hardening eszköztár GUI telepítővel ([Részletek](./IWS.md)). |
| **🛠️ Rendszer & Mély beállítások** | **[DeepSysTools (DST)](https://github.com/LordAthis/DeepSysTools)** | A Windows mélyebben elrejtett és régebbi beállításainak elérését, diagnosztikáját és javítását könnyíti meg. |
| **🔧 Hardver** | **[HardwareConflict-Resolver (HCR)](https://github.com/LordAthis/HardwareConflict-Resolver)** | Hardver-, driver- és szolgáltatás-ütközés felderítő és javító ([Részletek](./HardwareConflict-Resolver.md)). |
| **🌐 Hálózat** | **[Network-Tools](https://github.com/LordAthis/Network-Tools)** | Hálózati segédeszközök (Windows, Linux, macOS + Android app) ([Részletek](./Network-Tools.md)). |
| **🧹 Takarítás** | **[Bloatware-Killer (BT)](https://github.com/LordAthis/Bloatware-Killer)** | Felesleges előtelepített szoftverek (bloatware) eltávolítása. |
| **🧹 Takarítás** | **[CleanupTools](https://github.com/LordAthis/CleanupTools)** | Általános Windows rendszer-takarítási eszközkészlet. |
| **🕹️ Retro takarítás** | **[CleanupTools-Retro (CleanR)](https://github.com/LordAthis/CleanupTools-Retro)** | Rendszer-takarítás retro rendszerekre (XP / Win7), `.bat` menüvel. |
| **🔑 Registry** | **[WinRegTools](https://github.com/LordAthis/WinRegTools)** | Registry-alapú beállító eszközkészlet, retro-kompatibilis (XP / 2000 / NT4-ig fallback). |
| **🔑 Registry** | **[SystemHive-Optimizer (SHO)](https://github.com/LordAthis/SystemHive-Optimizer)** | Registry hive optimalizáló eszköz. |
| **🚀 Telepítés & Karbantartás** | **[SetUpER](https://github.com/LordAthis/SetUpER)** | Új gép / friss telepítés utáni automatikus beállító szkript. |
| **🚀 Karbantartás** | **[User_Reset_Win](https://github.com/LordAthis/User_Reset_Win)** | Windows felhasználói profil- és rendszerkarbantartó automatizálási eszköztár. |
| **⚙️ Rendszer** | **[win11_stop.bat](https://github.com/LordAthis/win11_stop.bat)** | Win11 Update Blocker — Windows 11 kényszerített frissítés tiltása. |
| **⚙️ Rendszer** | **[Defrager](https://github.com/LordAthis/Defrager)** | Lemez-töredezettségmentesítő eszköz. |
| **💾 Adatmentés** | **[RescueData.ps1](https://github.com/LordAthis/RescueData.ps1)** | Intelligens adatmentő és összefésülő szkript. |
| **📧 Diagnosztika** | **[DiagMailer](https://github.com/LordAthis/DiagMailer)** | Diagnosztikai riport összeállító és e-mail küldő eszköz (az RTS hibajelentéseihez is). |
| **🧪 Hardver *(Fejlesztés alatt)*** | **[A_T_I](https://github.com/LordAthis/A_T_I)** | *All Tests Informatical Pieces* — hardver/boot/meghajtó diagnosztikai gyűjtemény. |
| **🔒 Böngésző** | **[CleanBrave_WinReg](https://github.com/LordAthis/CleanBrave_WinReg)** / **[BrowserLockdown](https://github.com/LordAthis/BrowserLockdown)** | Brave tisztítás és összevont böngésző-megerősítés ([Részletek](./BrowserLockdown.md)). |
| **🔖 Böngésző *(Tervben)*** | **[all_bookmark_to_one](https://github.com/LordAthis/all_bookmark_to_one)** | Böngésző könyvjelzők összefésülése és rendezése *(még csak terv/README)*. |
| **🧩 Segédprogramok** | **[MotwCleaner](https://github.com/LordAthis/MotwCleaner)** és **[CoffeTime](https://github.com/LordAthis/CoffeTime)** | Többnyelvű MOTW eltávolító (Hu/En/De/Fr) és aktivitás-szimulátor. |
