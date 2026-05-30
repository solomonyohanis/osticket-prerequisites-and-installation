<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

# osTicket — Prerequisites and Installation

osTicket is a widely-used open-source help desk ticketing system that streamlines customer service by routing inquiries from email, web forms, and phone calls into a simple, multi-user web-based platform, enabling agents to efficiently track, prioritize, and resolve issues while automating workflows like ticket assignment and notifications.

This project documents the full installation of osTicket v1.17.7 on a Windows 11 virtual machine running IIS as the web server and MySQL 8.0 as the database backend. Every component is installed and configured from scratch, including PHP, PHP Manager for IIS, the URL Rewrite Module, and HeidiSQL for database management.

---

## Environments and Technologies Used

- VirtualBox (Windows 11 Enterprise VM)
- Internet Information Services (IIS)
- PHP 8.4.21 (NTS Win32 x64)
- MySQL Community Server 8.0.46
- HeidiSQL 12.17
- PHP Manager 2 for IIS
- IIS URL Rewrite Module 2
- Microsoft Visual C++ 2015–2022 Redistributable

## Operating System Used

- Windows 11 Enterprise Evaluation

---

## Installation Steps Overview

- Step 1 — Review Installation Files
- Step 2 — Enable IIS with CGI
- Step 3 — Install PHP Manager for IIS
- Step 4 — Install IIS URL Rewrite Module
- Step 5 — Create C:\PHP Folder and Extract PHP
- Step 6 — Install Visual C++ Redistributable
- Step 7 — Install MySQL 8.0
- Step 8 — Register PHP in IIS Manager
- Step 9 — Deploy osTicket Files to wwwroot
- Step 10 — Enable Required PHP Extensions
- Step 11 — Rename and Configure ost-config.php
- Step 12 — Set File Permissions
- Step 13 — Install HeidiSQL and Create Database
- Step 14 — Complete osTicket Web Installation

---

## Step 1 — Review Installation Files

![Installation Files Overview](screenshots/01_installation_files_overview.png)

All required installation files were prepared in advance and placed on a shared drive (`Z:\osTicket-Installation-Files`). The folder contains 7 files: HeidiSQL, MySQL Community Installer, osTicket v1.17.7 zip, PHP 8.4.21 zip, PHP Manager for IIS, IIS URL Rewrite Module, and the Visual C++ Redistributable. Having all files ready before beginning ensures a smooth, uninterrupted installation process.

---

## Step 2 — Enable IIS with CGI

IIS (Internet Information Services) is Microsoft's built-in web server for Windows. CGI (Common Gateway Interface) must be enabled because osTicket is a PHP application — CGI tells IIS how to execute PHP files and return HTML to the browser. Without it, osTicket would either display raw code or fail entirely.

![Search Windows Features](screenshots/02_search_windows_features.png)

Open the Start menu and search for **"windows features"**. Select **"Turn Windows features on or off"** from the results to open the Windows Features panel.

![Windows Features IIS Highlighted](screenshots/03_windows_features_iis_highlighted.png)

In the Windows Features window, locate **Internet Information Services** in the list. The checkbox next to it is highlighted here, showing it is selected to be enabled.

![IIS World Wide Web Services Expanded](screenshots/04_iis_wwwroot_expanded.png)

Expand **Internet Information Services → World Wide Web Services** to reveal the sub-features. The **World Wide Web Services** node is highlighted, confirming it is selected.

![Application Development Features Expanded](screenshots/05_iis_application_dev_features_expanded.png)

Expand **World Wide Web Services → Application Development Features** to reveal individual developer options including CGI, ASP.NET, ISAPI Extensions, and others.

![CGI Checkbox Unchecked](screenshots/06_cgi_checkbox_unchecked.png)

Inside Application Development Features, the full list of available modules is visible. At this point **CGI is not yet checked** — it shows unchecked alongside ASP, ASP.NET, ISAPI Extensions, and others.

![CGI Checkbox Checked](screenshots/07_cgi_checkbox_checked.png)

The **CGI** checkbox is now checked. This is the critical step — enabling CGI allows IIS to run PHP as a FastCGI application, which is required for osTicket to function. Click **OK** to apply.

![IIS Applying Changes](screenshots/08_iis_applying_changes.png)

Windows begins applying the changes. The progress bar shows IIS being installed with the selected features including CGI. This process takes a minute or two.

![IIS Changes Complete](screenshots/09_iis_changes_complete.png)

Windows confirms: **"Windows completed the requested changes."** IIS is now installed and running on the machine with CGI enabled, ready to execute PHP scripts and serve web pages.

---

## Step 3 — Install PHP Manager for IIS

PHP Manager for IIS is a GUI plugin that allows you to register a PHP installation, switch PHP versions, enable or disable individual PHP extensions, and configure runtime settings — all without manually editing config files. It is essential for managing PHP in the IIS environment that osTicket requires.

![Installation Files PHP Manager Selected](screenshots/10_installation_files_php_manager_selected.png)

Back in the installation files folder, **PHPManagerForIIS_x64** is selected and highlighted. This is the installer that adds PHP management capability directly into the IIS Manager interface.

![PHP Manager Setup Wizard](screenshots/11_php_manager_setup_wizard.png)

The **PHP Manager 2 for IIS 2.12.0.0 Setup Wizard** opens. Click **Next** to begin the installation. No custom settings are needed — the defaults are correct.

![PHP Manager Install Complete](screenshots/12_php_manager_install_complete.png)

The wizard displays **"Completed the PHP Manager 2 for IIS 2.12.0.0 Setup Wizard."** Click **Finish**. PHP Manager is now installed and will appear inside IIS Manager on the server node.

---

## Step 4 — Install IIS URL Rewrite Module

The IIS URL Rewrite Module enables clean, user-friendly URLs by routing requests through IIS rewrite rules to the correct PHP scripts. osTicket uses URL rewriting extensively for its navigation, ticket creation, and admin panel. Without this module, links and page routing will break.

![URL Rewrite Module File Selected](screenshots/13_rewrite_module_file_selected.png)

The **rewrite_amd64_en-US** installer is highlighted in the installation files folder. The tooltip confirms the file size (5.79 MB). This is the official Microsoft IIS URL Rewrite Module 2 installer.

![URL Rewrite License Agreement](screenshots/14_url_rewrite_license_agreement.png)

The **IIS URL Rewrite Module 2 Setup** wizard opens and displays the Microsoft Software Supplemental License Terms for the URL Rewrite Module. Check the **"I accept the terms in the License Agreement"** box, then click **Install**.

![URL Rewrite Install Complete](screenshots/15_url_rewrite_install_complete.png)

The wizard shows **"Completed the IIS URL Rewrite Module 2 Setup Wizard."** Click **Finish**. The URL Rewrite module is now active inside IIS and will be visible in IIS Manager.

---

## Step 5 — Create C:\PHP Folder and Extract PHP

PHP is the scripting language that osTicket is built on. PHP for Windows is distributed as a ZIP archive and must be manually extracted to a known location. The folder `C:\PHP` is the standard path used by PHP Manager for IIS to locate the PHP executable.

![Create PHP Folder on C Drive](screenshots/16_create_php_folder_on_c_drive.png)

Navigate to the root of **Local Disk (C:)**. A new folder is being created — the name field shows **"PHP"** being typed in the rename box. This will be the home for the PHP runtime files.

![PHP Folder Created on C Drive](screenshots/17_php_folder_created_on_c_drive.png)

The **PHP** folder now appears in the C:\ root alongside the standard Windows directories (inetpub, Program Files, Windows, etc.). The folder is empty and ready to receive the extracted PHP files.

![Extract PHP ZIP Context Menu](screenshots/18_extract_php_zip_context_menu.png)

Back in the installation files folder, right-click on **php-8.4.21-nts-Win32-vs17-x64.zip** to open the context menu. Select **"Extract All..."** to begin the extraction wizard.

![Extract PHP to C:\PHP Path](screenshots/19_extract_php_to_c_php_path.png)

The **Extract Compressed (Zipped) Folders** dialog opens. The destination path has been manually set to **`C:\PHP`** — the folder just created. Click **Extract** to unzip all PHP runtime files into this directory.

![PHP Folder Contents Extracted](screenshots/20_php_folder_contents_extracted.png)

The `C:\PHP` folder now contains the full PHP runtime: subdirectories (`dev`, `ext`, `extras`, `lib`) and dozens of supporting DLL files. The `php-cgi.exe` executable (used by IIS to run PHP scripts via FastCGI) is located in this folder.

---

## Step 6 — Install Visual C++ Redistributable

PHP for Windows requires the Microsoft Visual C++ runtime libraries to execute. Without this package, PHP will fail to load because the underlying system DLLs it depends on won't be present on the machine.

![VC++ Redistributable License Agreement](screenshots/21_vcredist_license_agreement.png)

The **Microsoft Visual C++ 2015-2022 Redistributable (x64) - 14.51.36231** installer opens. Check the **"I agree to the license terms and conditions"** box, then click **Install**.

![VC++ Setup Successful](screenshots/22_vcredist_setup_successful.png)

The installer confirms **"Setup Successful."** The Visual C++ runtime is now installed system-wide. PHP will be able to load and run properly on this Windows machine.

---

## Step 7 — Install MySQL 8.0

MySQL is the relational database that osTicket uses to store all tickets, users, agents, departments, email settings, and every other piece of application data. A dedicated MySQL server must be installed and running before osTicket can be configured.

![MySQL Installer Loading](screenshots/23_mysql_installer_loading.png)

After launching **mysql-installer-community-8.0.46.0**, the MySQL Installer package manager bootstraps itself. The progress bar and message "Please wait while Windows configures MySQL Installer" shows it initializing before the main installer UI appears.

![MySQL Accounts and Roles Password](screenshots/24_mysql_accounts_and_roles_password.png)

The MySQL Installer reaches the **Accounts and Roles** configuration step. A secure root password is entered and confirmed here. The password strength indicator shows **"Medium."** This root password will be needed later when connecting HeidiSQL and during the osTicket web installation.

![MySQL Windows Service Config](screenshots/25_mysql_windows_service_config.png)

The **Windows Service** step configures MySQL to run as a background Windows service named **MySQL80**, set to start automatically at system startup. **Standard System Account** is selected, which is the recommended option for most environments.

![MySQL Apply Configuration Steps](screenshots/26_mysql_apply_configuration_steps.png)

The **Apply Configuration** step shows all actions MySQL will perform: writing the config file, updating Windows Firewall rules, adjusting the Windows service, initializing the database, updating permissions, starting the server, applying security settings, and updating the Start menu. Click **Execute**.

![MySQL Configuration Complete](screenshots/27_mysql_configuration_complete.png)

All configuration steps show green checkmarks. The confirmation reads: **"The configuration for MySQL Server 8.0.46 was successful. Click Finish to continue."** MySQL Server is fully configured and running.

![MySQL Product Configuration Done](screenshots/28_mysql_product_configuration_done.png)

The **Product Configuration** summary screen shows MySQL Server 8.0.46 with status **"Configuration complete."** Click **Next** to proceed to the final screen.

![MySQL Installation Complete](screenshots/29_mysql_installation_complete.png)

The MySQL Installer shows **"Installation Complete — The installation procedure has been completed."** Click **Finish**. MySQL Server 8.0.46 is now running as a Windows service in the background, listening on port 3306.

---

## Step 8 — Register PHP in IIS Manager

IIS does not automatically detect that PHP has been installed. PHP Manager for IIS must be used to point IIS to the `php-cgi.exe` executable, which creates a FastCGI handler mapping that tells IIS how to process `.php` files.

![Search IIS Manager](screenshots/30_search_iis_manager.png)

Search for **"Internet Information Services"** in the Start menu. The IIS Manager System app appears as the best match with an option to **"Run as administrator"** visible on the right. Open it with administrator privileges.

![IIS Manager Home PHP Manager Hover](screenshots/31_iis_manager_home_php_manager_hover.png)

The **IIS Manager** home screen opens on the server node (`DESKTOP-BPKMI6F`). The **PHP Manager** icon is visible in the IIS section with a tooltip reading *"PHP runtime configuration and settings."* Double-click PHP Manager to open it.

![IIS PHP Manager Not Registered](screenshots/32_iis_php_manager_not_registered.png)

PHP Manager opens and displays a yellow warning: **"PHP is not enabled. Register new PHP version to enable PHP via FastCGI."** PHP version, executable, and handler mapping all show "Not available." Click **"Register new PHP version"** to fix this.

![Register New PHP Version Empty](screenshots/33_register_new_php_version_empty.png)

The **Register new PHP version** dialog opens with an empty path field. The example hint shows `C:\PHP\php-cgi.exe` — exactly the path to be entered. The `...` browse button can be used to navigate to the file.

![Register PHP Path Entered](screenshots/34_register_php_path_entered.png)

The path `C:\PHP\php-cgi.exe` has been entered in the field. This points IIS to the PHP CGI executable that will handle all PHP script execution. Click **OK** to register this PHP version with IIS.

![IIS Manager Home After Registration](screenshots/35_iis_manager_home_after_registration.png)

After registering PHP, the IIS Manager home now shows the full server view with **Application Pools** and **Sites** visible in the left panel. PHP Manager no longer shows a warning — PHP is now registered and active in IIS.

---

## Step 9 — Deploy osTicket Files to wwwroot

The osTicket application files must be placed inside IIS's web root directory (`C:\inetpub\wwwroot`) so IIS can serve them to browsers. The `upload` folder from the osTicket ZIP contains all the PHP application files.

![Extract osTicket ZIP Context Menu](screenshots/36_extract_osticket_zip_context_menu.png)

Right-click on **osTicket-v1.17.7.zip** in the installation files folder and select **"Extract All..."** from the context menu to extract the osTicket application package.

![Extract osTicket to Z Drive](screenshots/37_extract_osticket_to_z_drive.png)

The extraction dialog shows the default destination path. The osTicket ZIP extracts to a folder containing two subdirectories: `scripts` (maintenance utilities) and `upload` (the web application files). The `upload` folder is what gets deployed to IIS.

![osTicket Extracted Scripts Upload Folders](screenshots/38_osticket_extracted_scripts_upload_folders.png)

After extraction, the `osTicket-v1.17.7` folder contains exactly two items: the **scripts** folder and the **upload** folder. The `upload` folder (created at 8:03 AM) holds all the PHP source code and assets that make up the osTicket application.

![inetpub wwwroot and osTicket Side by Side](screenshots/39_inetpub_wwwroot_and_osticket_side_by_side.png)

Two File Explorer windows are opened side by side: the left shows `C:\inetpub\wwwroot` (IIS's web root, currently containing only the default IIS start page files), and the right shows the extracted osTicket folder with `upload` selected. The tooltip on wwwroot confirms it contains only `iisstart` files so far.

![Dragging Upload Folder to wwwroot](screenshots/40_dragging_upload_folder_to_wwwroot.png)

The **upload** folder is being dragged from the right (osTicket extraction) into the left window (wwwroot). The "Copy to wwwroot" tooltip confirms the copy operation is in progress.

![Upload Folder Copied to wwwroot](screenshots/41_upload_folder_copied_to_wwwroot.png)

The `upload` folder has been successfully copied into `C:\inetpub\wwwroot`. It now appears alongside the default IIS `iisstart` files in the wwwroot directory.

![Upload Folder Renamed to osTicket](screenshots/42_upload_folder_renamed_to_osticket.png)

The `upload` folder has been renamed to **osTicket**. The tooltip confirms: Size 105 MB, Folders include api, apps, assets, css, images, include, js, kb, and Files include account.php, ajax.php, avatar.php, bootstrap.php, and many more. The full path is now `C:\inetpub\wwwroot\osTicket`.

![IIS Default Website with osTicket](screenshots/43_iis_default_website_with_osticket.png)

In IIS Manager, the left Connections panel now shows the tree: **DESKTOP-BPKMI6F → Sites → Default Web Site → osTicket**. The osTicket application is registered under the Default Web Site and visible to IIS.

![IIS osTicket Virtual App Home](screenshots/44_iis_osticket_virtual_app_home.png)

Clicking on the **osTicket** node in IIS Manager shows the **osTicket Home** panel listing all available IIS features for this application: PHP Manager, URL Rewrite, SSL Settings, Request Filtering, and more. osTicket is now a virtual application within IIS.

---

## Step 10 — Enable Required PHP Extensions

The osTicket installer checks for required and recommended PHP extensions when first loaded. Several needed extensions are installed with PHP but disabled by default, and must be activated through IIS PHP Manager.

![Browser osTicket Prerequisites Check](screenshots/45_browser_osticket_prerequisites_check.png)

Navigating to `http://localhost/osTicket/setup/` loads the osTicket installer prerequisites page. The Required section shows PHP v8.4.21 and MySQLi as passing. However, some Recommended extensions including Intl Extension, APCu, and Zend OPcache are failing (shown with X marks). These must be enabled before proceeding.

![IIS osTicket PHP Manager Selected](screenshots/46_iis_osticket_php_manager_selected.png)

Back in IIS Manager with the **osTicket** node selected in the left panel, the **PHP Manager** icon is highlighted in the main panel. Opening PHP Manager from within the osTicket application context ensures extensions are enabled specifically for this application.

![IIS PHP Manager Showing PHP 8.4.21](screenshots/47_iis_php_manager_showing_php8421.png)

PHP Manager now confirms: PHP version **8.4.21**, executable at `C:\PHP\php-cgi.exe`, handler mapping **Local**. The PHP Settings section shows the active config file at `C:\PHP\php.ini`. The PHP Extensions section shows 7 enabled and 37 installed. Click **"Enable or disable an extension"**.

![PHP Extensions List php_intl Disabled](screenshots/48_php_extensions_list_php_intl_disabled.png)

The PHP Extensions list shows extensions grouped by state. **php_intl.dll** is highlighted in the Disabled section. This is the PHP internationalization extension required for osTicket's localization features.

![Enable php_intl Right-Click Menu](screenshots/49_enable_php_intl_right_click_menu.png)

Right-clicking on **php_intl.dll** reveals the context menu with **Enable** highlighted in blue. Click Enable to activate this extension in the PHP runtime.

![PHP Extensions php_opcache Disabled](screenshots/50_php_extensions_php_opcache_disabled.png)

**php_opcache.dll** is now highlighted in the Disabled section. Zend OPcache caches compiled PHP bytecode in memory, dramatically improving page load performance for the osTicket application.

![Enable php_opcache Right-Click Menu](screenshots/51_enable_php_opcache_right_click_menu.png)

Right-clicking on **php_opcache.dll** shows the context menu with **Enable** highlighted. Click Enable to activate OPcache.

![PHP Extensions php_imap Disabled](screenshots/52_php_extensions_php_imap_disabled.png)

**php_imap.dll** is highlighted in the Disabled section. IMAP support allows osTicket to connect to email mailboxes, fetch incoming emails, and automatically convert them into support tickets.

![Enable php_imap Right-Click Menu](screenshots/53_enable_php_imap_right_click_menu.png)

Right-clicking on **php_imap.dll** shows the context menu with **Enable** highlighted. Click Enable to activate IMAP support for osTicket.

![PHP Extensions All Enabled State](screenshots/54_php_extensions_all_enabled_state.png)

After enabling all three extensions, the **Enabled** section now includes: php_curl.dll, php_gd.dll, php_gettext.dll, **php_imap.dll**, **php_intl.dll**, php_mbstring.dll, php_mysqli.dll, **php_opcache.dll**, php_openssl.dll, and php_soap.dll. All required extensions are active.

![Browser osTicket Prerequisites All Green](screenshots/55_browser_osticket_prereqs_all_green.png)

Refreshing the osTicket installer prerequisites page in the browser now shows nearly all extensions passing with green checkmarks — including Intl Extension and Zend OPcache Extension. Only APCu remains optional and unchecked. The installer is ready to continue. Click **Continue »**.

---

## Step 11 — Rename ost-sampleconfig.php

osTicket ships with a sample configuration file called `ost-sampleconfig.php`. This file must be renamed to `ost-config.php` so the web installer can find it and write the database connection details and settings into it during setup.

![wwwroot osTicket Folder in Explorer](screenshots/56_wwwroot_osticket_folder_in_explorer.png)

In File Explorer, `C:\inetpub\wwwroot` shows the **osTicket** folder is present alongside the default IIS files. Navigate into the osTicket folder, then into the `include` subfolder.

![osTicket Include Folder sampleconfig Highlighted](screenshots/57_osticket_include_folder_sampleconfig_highlighted.png)

Inside `C:\inetpub\wwwroot\osTicket\include\`, the file **ost-sampleconfig.php** is highlighted. This is the template configuration file that ships with osTicket. It must be renamed before the installer can use it.

![osTicket Include Folder ost-config Renamed](screenshots/58_osticket_include_folder_ost_config_renamed.png)

The file has been renamed from `ost-sampleconfig.php` to **ost-config.php**. It remains in the same `include` directory. The osTicket installer will now be able to locate and write to this configuration file.

---

## Step 12 — Set File Permissions on ost-config.php

The osTicket web installer needs write access to `ost-config.php` to save the database credentials and system settings during setup. Windows NTFS permissions must be explicitly set to allow this.

![ost-config Security Properties](screenshots/59_ost_config_security_properties.png)

Right-click **ost-config.php → Properties → Security tab**. The current groups with access include SYSTEM, Administrators, Users, IIS_IUSRS, and TrustedInstaller — all inherited from parent folders. Click **Advanced** to modify these.

![ost-config Advanced Security Inherited](screenshots/60_ost_config_advanced_security_inherited.png)

The **Advanced Security Settings** window shows the inherited permission entries. IIS_IUSRS has Read & execute, while Administrators and SYSTEM have Full control, all inherited from `C:\inetpub`. Click **Disable inheritance** to break the inheritance chain.

![Block Inheritance Dialog](screenshots/61_block_inheritance_dialog.png)

The **Block Inheritance** dialog asks what to do with the current inherited permissions. Select **"Remove all inherited permissions from this object"** to completely clear the existing permissions and start with a clean slate.

![Permissions Cleared No Groups](screenshots/62_permissions_cleared_no_groups.png)

After removing all inherited permissions, the Permission entries box is empty — no groups or users currently have access. Click **Add** to create a new explicit permission entry granting the installer access.

![Permission Entry Add New](screenshots/63_permission_entry_add_new.png)

The **Permission Entry for ost-config.php** dialog opens with all permissions unchecked and no Principal assigned. Click **"Select a principal"** to choose which user or group this permission will apply to.

![Select User Type Everyone](screenshots/64_select_user_type_everyone.png)

In the **Select User or Group** dialog, type **"Everyone"** in the object name field and click **OK**. This ensures both the IIS worker process and the web-based installer can access and write to the configuration file.

![Permission Entry Read Execute](screenshots/65_permission_entry_read_execute.png)

The Permission Entry now shows **Principal: Everyone** with **Read & execute** and **Read** checked as a starting point. For the installer to write to this file, Full control is needed — check the **Full control** checkbox.

![Permission Entry Full Control Checked](screenshots/66_permission_entry_full_control_checked.png)

All basic permission checkboxes are now checked: **Full control**, **Modify**, **Read & execute**, **Read**, and **Write**. Click **OK** to save this permission entry for Everyone.

![Advanced Security Everyone Full Control](screenshots/67_advanced_security_everyone_full_control.png)

The Advanced Security Settings window now shows a single clean entry: **Everyone — Allow — Full control — None (not inherited)**. Click **OK** and **Apply**. The ost-config.php file now has the correct permissions for the installer to write configuration data.

---

## Step 13 — Install HeidiSQL and Create the osTicket Database

HeidiSQL is a graphical MySQL client used to connect to the MySQL server and create the dedicated `osTicket` database. The osTicket web installer requires an existing empty database before it can set up the schema.

![HeidiSQL Setup License Agreement](screenshots/71_heidisql_setup_license_agreement.png)

Run **HeidiSQL_12.17.0.7270_Setup.exe**. The Setup wizard opens displaying the GNU GPL license agreement. HeidiSQL is free and open-source. Select **"I accept the agreement"** and click **Next** to proceed through installation.

![HeidiSQL Session Manager New](screenshots/72_heidisql_session_manager_new.png)

After installation, HeidiSQL opens to the **Session Manager** screen. Since no sessions exist yet, a message explains that a new session must be created to connect to a server. Click the **New** button at the bottom left to create a session.

![HeidiSQL Session Credentials Entered](screenshots/73_heidisql_session_credentials_entered.png)

A new session named "Unnamed" is configured with: **Network type:** MariaDB or MySQL (TCP/IP), **Hostname/IP:** 127.0.0.1, **User:** root, **Password:** (root password from MySQL installation), **Port:** 3306. Click **Open** to connect to the local MySQL server.

![HeidiSQL Connected Databases Listed](screenshots/74_heidisql_connected_databases_listed.png)

HeidiSQL successfully connects to MySQL 8.0.46. The left panel shows the four default system databases: `information_schema`, `mysql`, `performance_schema`, and `sys`. The status bar confirms: **Connected — MySQL 8.0.46 — Uptime: 00:47h — Idle.** The osTicket database needs to be created here.

![HeidiSQL Create New Database Menu](screenshots/75_heidisql_create_new_database_menu.png)

Right-click on the **Unnamed** server node in the left panel → **Create new → Database**. This opens the database creation dialog where the new dedicated osTicket database will be named and configured.

![HeidiSQL Create osTicket Database](screenshots/76_heidisql_create_osticket_database.png)

The **Create database** dialog opens. The name **osTicket** is entered and the Collation is set to **utf8mb4_0900_ai_ci** (MySQL 8.0's default for full Unicode support). The CREATE DATABASE SQL statement is shown at the bottom. Click **OK** to create the database.

---

## Step 14 — Complete osTicket Web Installation

With all prerequisites in place — IIS with PHP registered, MySQL running with a database, and ost-config.php configured with correct permissions — the osTicket web installer can now be completed.

![Browser osTicket Prerequisites Final Check](screenshots/68_browser_osticket_prereqs_final_check.png)

The osTicket installer prerequisites page is refreshed and now shows all required and recommended extensions passing with green checkmarks. All critical PHP extensions are enabled and the system is ready. Click **Continue »** to move to the installation form.

![osTicket Basic Installation Form Empty](screenshots/69_osticket_basic_installation_form_empty.png)

The **osTicket Basic Installation** form loads at `localhost/osTicket/setup/install.php`. The form has three sections: **System Settings** (helpdesk URL is pre-filled as `http://localhost/osTicket/`), **Admin User** (administrator account credentials), and **Database Settings** (MySQL connection information). All fields are blank and ready to be filled.

![osTicket Basic Installation Form Filled](screenshots/70_osticket_basic_installation_form_filled.png)

The System Settings section is filled with a Helpdesk Name and Default Email. The Admin User section is completed with First Name: Solomon, Last Name: Yohanis, Email Address, Username: adminuser, and a password. The Database Settings section is visible at the bottom ready to be filled.

![osTicket Install Form Database Settings](screenshots/77_osticket_install_form_database_settings.png)

The **Database Settings** section is completed: **MySQL Table Prefix:** ost\_, **MySQL Hostname:** localhost, **MySQL Database:** osTicket, **MySQL Username:** root, **MySQL Password:** (root password). All fields are complete. Click **Install Now** to execute the installation.

![osTicket Installation Congratulations](screenshots/78_osticket_installation_congratulations.png)

The installer displays: **"Congratulations! Your osTicket installation has been completed successfully."** The page lists post-install cleanup steps (remove write access from ost-config.php, delete the setup directory) and provides the key URLs: End-user portal at `http://localhost/osTicket/` and Staff Control Panel at `http://localhost/osTicket/scp`.

![osTicket Agent Login Page](screenshots/79_osticket_agent_login_page.png)

Navigating to `http://localhost/osTicket/scp/login.php` loads the **osTicket Agent Login** page. The username `adminuser` is entered along with the password set during installation. Clicking **Log In** will grant access to the osTicket Staff Control Panel, completing the installation.

---

## Installation Complete

osTicket v1.17.7 is now fully installed and operational on Windows 11 with IIS, PHP 8.4.21, and MySQL 8.0.46. The system is ready for post-installation configuration including setting up departments, help topics, agents, users, and SLA plans.

| Portal | URL |
|---|---|
| End-User Ticket Portal | `http://localhost/osTicket/` |
| Staff / Admin Control Panel | `http://localhost/osTicket/scp` |

---

*Project completed: May 29, 2026 | Platform: Windows 11 Enterprise Evaluation (VirtualBox VM)*
