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

<img width="1920" height="955" alt="01_installation_files_overview" src="https://github.com/user-attachments/assets/0465e003-a1f9-41b1-ae0a-9aa45af8a781" />

All required installation files were prepared in advance and placed on a shared drive (`Z:\osTicket-Installation-Files`). The folder contains 7 files: HeidiSQL, MySQL Community Installer, osTicket v1.17.7 zip, PHP 8.4.21 zip, PHP Manager for IIS, IIS URL Rewrite Module, and the Visual C++ Redistributable. Having all files ready before beginning ensures a smooth, uninterrupted installation process.

---

## Step 2 — Enable IIS with CGI

IIS (Internet Information Services) is Microsoft's built-in web server for Windows. CGI (Common Gateway Interface) must be enabled because osTicket is a PHP application — CGI tells IIS how to execute PHP files and return HTML to the browser. Without it, osTicket would either display raw code or fail entirely.


<img width="1920" height="955" alt="02_search_windows_features" src="https://github.com/user-attachments/assets/6b53fde7-e6f6-4d85-9987-07da214b8b97" />

Open the Start menu and search for **"windows features"**. Select **"Turn Windows features on or off"** from the results to open the Windows Features panel.

<img width="1920" height="955" alt="03_windows_features_iis_highlighted" src="https://github.com/user-attachments/assets/6246256e-0177-400e-aebb-709b42a23cc8" />

In the Windows Features window, locate **Internet Information Services** in the list. The checkbox next to it is highlighted here, showing it is selected to be enabled.

<img width="1920" height="955" alt="04_iis_wwwroot_expanded" src="https://github.com/user-attachments/assets/c45ba6fa-d1ff-4b3c-8b77-dba1cd9f78a8" />

Expand **Internet Information Services → World Wide Web Services** to reveal the sub-features. The **World Wide Web Services** node is highlighted, confirming it is selected.

<img width="1920" height="955" alt="05_iis_application_dev_features_expanded" src="https://github.com/user-attachments/assets/eb5d4c29-1c76-48dc-a4cc-b0374f39908b" />

Expand **World Wide Web Services → Application Development Features** to reveal individual developer options including CGI, ASP.NET, ISAPI Extensions, and others.

<img width="1920" height="955" alt="06_cgi_checkbox_unchecked" src="https://github.com/user-attachments/assets/a159cefa-c56a-490b-97e4-6e59a8ec3a4a" />

Inside Application Development Features, the full list of available modules is visible. At this point **CGI is not yet checked** — it shows unchecked alongside ASP, ASP.NET, ISAPI Extensions, and others.

<img width="1920" height="955" alt="07_cgi_checkbox_checked" src="https://github.com/user-attachments/assets/c49b6199-40f4-4c97-a363-102716467d0a" />

The **CGI** checkbox is now checked. This is the critical step — enabling CGI allows IIS to run PHP as a FastCGI application, which is required for osTicket to function. Click **OK** to apply.

<img width="1920" height="955" alt="08_iis_applying_changes" src="https://github.com/user-attachments/assets/e16323f7-4581-46f8-8469-21f47d9de912" />

Windows begins applying the changes. The progress bar shows IIS being installed with the selected features including CGI. This process takes a minute or two.

<img width="1920" height="955" alt="09_iis_changes_complete" src="https://github.com/user-attachments/assets/b885e3ec-5d6d-4f56-a5a5-b69dd24e6318" />

Windows confirms: **"Windows completed the requested changes."** IIS is now installed and running on the machine with CGI enabled, ready to execute PHP scripts and serve web pages.

---

## Step 3 — Install PHP Manager for IIS

PHP Manager for IIS is a GUI plugin that allows you to register a PHP installation, switch PHP versions, enable or disable individual PHP extensions, and configure runtime settings — all without manually editing config files. It is essential for managing PHP in the IIS environment that osTicket requires.

<img width="1920" height="955" alt="10_installation_files_php_manager_selected" src="https://github.com/user-attachments/assets/c453dc4e-aa0b-4b1c-8174-6e3edb1c905b" />

Back in the installation files folder, **PHPManagerForIIS_x64** is selected and highlighted. This is the installer that adds PHP management capability directly into the IIS Manager interface.

<img width="1920" height="955" alt="11_php_manager_setup_wizard" src="https://github.com/user-attachments/assets/2980c65f-4f7f-42e3-b1fc-309f091a0402" />

The **PHP Manager 2 for IIS 2.12.0.0 Setup Wizard** opens. Click **Next** to begin the installation. No custom settings are needed — the defaults are correct.

<img width="1920" height="955" alt="12_php_manager_install_complete" src="https://github.com/user-attachments/assets/6e3bd307-fedf-42c1-b40b-9c13f8337b84" />

The wizard displays **"Completed the PHP Manager 2 for IIS 2.12.0.0 Setup Wizard."** Click **Finish**. PHP Manager is now installed and will appear inside IIS Manager on the server node.

---

## Step 4 — Install IIS URL Rewrite Module

The IIS URL Rewrite Module enables clean, user-friendly URLs by routing requests through IIS rewrite rules to the correct PHP scripts. osTicket uses URL rewriting extensively for its navigation, ticket creation, and admin panel. Without this module, links and page routing will break.

<img width="1920" height="955" alt="13_rewrite_module_file_selected" src="https://github.com/user-attachments/assets/35f737bb-095a-4a4b-812b-6b6a7d06724e" />

The **rewrite_amd64_en-US** installer is highlighted in the installation files folder. The tooltip confirms the file size (5.79 MB). This is the official Microsoft IIS URL Rewrite Module 2 installer.

<img width="1920" height="955" alt="14_url_rewrite_license_agreement" src="https://github.com/user-attachments/assets/b5d2d529-38dc-46ad-8154-38f56e3e934e" />

The **IIS URL Rewrite Module 2 Setup** wizard opens and displays the Microsoft Software Supplemental License Terms for the URL Rewrite Module. Check the **"I accept the terms in the License Agreement"** box, then click **Install**.

<img width="1920" height="955" alt="15_url_rewrite_install_complete" src="https://github.com/user-attachments/assets/76e9c90d-c697-4167-9a2f-2877b5167859" />

The wizard shows **"Completed the IIS URL Rewrite Module 2 Setup Wizard."** Click **Finish**. The URL Rewrite module is now active inside IIS and will be visible in IIS Manager.

---

## Step 5 — Create C:\PHP Folder and Extract PHP

PHP is the scripting language that osTicket is built on. PHP for Windows is distributed as a ZIP archive and must be manually extracted to a known location. The folder `C:\PHP` is the standard path used by PHP Manager for IIS to locate the PHP executable.

<img width="1920" height="955" alt="16_create_php_folder_on_c_drive" src="https://github.com/user-attachments/assets/86180634-cc0e-47ac-82f7-6f19c68fcc86" />

Navigate to the root of **Local Disk (C:)**. A new folder is being created — the name field shows **"PHP"** being typed in the rename box. This will be the home for the PHP runtime files.

<img width="1920" height="955" alt="17_php_folder_created_on_c_drive" src="https://github.com/user-attachments/assets/17c5cb14-a0f3-4e54-a2d1-9be0b9077a19" />

The **PHP** folder now appears in the C:\ root alongside the standard Windows directories (inetpub, Program Files, Windows, etc.). The folder is empty and ready to receive the extracted PHP files.

<img width="1920" height="955" alt="18_extract_php_zip_context_menu" src="https://github.com/user-attachments/assets/82fd0adf-0493-4d67-99c7-6f71eb832703" />

Back in the installation files folder, right-click on **php-8.4.21-nts-Win32-vs17-x64.zip** to open the context menu. Select **"Extract All..."** to begin the extraction wizard.

<img width="1920" height="955" alt="19_extract_php_to_c_php_path" src="https://github.com/user-attachments/assets/ff042d41-0ebd-4515-a408-571bd3002e8b" />

The **Extract Compressed (Zipped) Folders** dialog opens. The destination path has been manually set to **`C:\PHP`** — the folder just created. Click **Extract** to unzip all PHP runtime files into this directory.

<img width="1920" height="955" alt="20_php_folder_contents_extracted" src="https://github.com/user-attachments/assets/de82311a-8411-4046-a357-82c408e77632" />

The `C:\PHP` folder now contains the full PHP runtime: subdirectories (`dev`, `ext`, `extras`, `lib`) and dozens of supporting DLL files. The `php-cgi.exe` executable (used by IIS to run PHP scripts via FastCGI) is located in this folder.

---

## Step 6 — Install Visual C++ Redistributable

PHP for Windows requires the Microsoft Visual C++ runtime libraries to execute. Without this package, PHP will fail to load because the underlying system DLLs it depends on won't be present on the machine.

<img width="1920" height="955" alt="21_vcredist_license_agreement" src="https://github.com/user-attachments/assets/78e263ed-29ac-44a8-903c-79dea3bb4e4b" />

The **Microsoft Visual C++ 2015-2022 Redistributable (x64) - 14.51.36231** installer opens. Check the **"I agree to the license terms and conditions"** box, then click **Install**.

<img width="1920" height="955" alt="22_vcredist_setup_successful" src="https://github.com/user-attachments/assets/0f7d08d4-2f67-4738-befd-664fa1b484b2" />

The installer confirms **"Setup Successful."** The Visual C++ runtime is now installed system-wide. PHP will be able to load and run properly on this Windows machine.

---

## Step 7 — Install MySQL 8.0

MySQL is the relational database that osTicket uses to store all tickets, users, agents, departments, email settings, and every other piece of application data. A dedicated MySQL server must be installed and running before osTicket can be configured.

<img width="1920" height="955" alt="23_mysql_installer_loading" src="https://github.com/user-attachments/assets/060ac107-83a8-463c-9549-b111c4d55fa1" />

After launching **mysql-installer-community-8.0.46.0**, the MySQL Installer package manager bootstraps itself. The progress bar and message "Please wait while Windows configures MySQL Installer" shows it initializing before the main installer UI appears.

<img width="1920" height="955" alt="24_mysql_accounts_and_roles_password" src="https://github.com/user-attachments/assets/0f7d293b-bbd0-41cc-a9aa-402455d9b45e" />

The MySQL Installer reaches the **Accounts and Roles** configuration step. A secure root password is entered and confirmed here. The password strength indicator shows **"Medium."** This root password will be needed later when connecting HeidiSQL and during the osTicket web installation.

<img width="1920" height="955" alt="25_mysql_windows_service_config" src="https://github.com/user-attachments/assets/4ef9f5c5-524a-4a85-9daa-168ab207e818" />

The **Windows Service** step configures MySQL to run as a background Windows service named **MySQL80**, set to start automatically at system startup. **Standard System Account** is selected, which is the recommended option for most environments.

<img width="1920" height="955" alt="26_mysql_apply_configuration_steps" src="https://github.com/user-attachments/assets/a85e0811-aa2e-41af-9237-387c73b1477c" />

The **Apply Configuration** step shows all actions MySQL will perform: writing the config file, updating Windows Firewall rules, adjusting the Windows service, initializing the database, updating permissions, starting the server, applying security settings, and updating the Start menu. Click **Execute**.

<img width="1920" height="955" alt="27_mysql_configuration_complete" src="https://github.com/user-attachments/assets/11f973f0-f6cb-44e0-852e-29837615a111" />

All configuration steps show green checkmarks. The confirmation reads: **"The configuration for MySQL Server 8.0.46 was successful. Click Finish to continue."** MySQL Server is fully configured and running.

<img width="1920" height="955" alt="28_mysql_product_configuration_done" src="https://github.com/user-attachments/assets/71e75840-0e3f-4650-8508-7f9ea5efa1e8" />

The **Product Configuration** summary screen shows MySQL Server 8.0.46 with status **"Configuration complete."** Click **Next** to proceed to the final screen.

<img width="1920" height="955" alt="29_mysql_installation_complete" src="https://github.com/user-attachments/assets/2f83b33a-74ea-4194-98f1-1c9d18dbdbd9" />

The MySQL Installer shows **"Installation Complete — The installation procedure has been completed."** Click **Finish**. MySQL Server 8.0.46 is now running as a Windows service in the background, listening on port 3306.

---

## Step 8 — Register PHP in IIS Manager

IIS does not automatically detect that PHP has been installed. PHP Manager for IIS must be used to point IIS to the `php-cgi.exe` executable, which creates a FastCGI handler mapping that tells IIS how to process `.php` files.

<img width="1920" height="955" alt="30_search_iis_manager" src="https://github.com/user-attachments/assets/0df19e98-80f7-45be-8804-0e22297f2d2f" />

Search for **"Internet Information Services"** in the Start menu. The IIS Manager System app appears as the best match with an option to **"Run as administrator"** visible on the right. Open it with administrator privileges.

<img width="1920" height="955" alt="31_iis_manager_home_php_manager_hover" src="https://github.com/user-attachments/assets/9483cf6e-4cc8-4974-a1a0-475253b26cea" />

The **IIS Manager** home screen opens on the server node (`DESKTOP-BPKMI6F`). The **PHP Manager** icon is visible in the IIS section with a tooltip reading *"PHP runtime configuration and settings."* Double-click PHP Manager to open it.

<img width="1920" height="955" alt="32_iis_php_manager_not_registered" src="https://github.com/user-attachments/assets/bde61934-2a06-4360-a339-59f6f87e36bb" />

PHP Manager opens and displays a yellow warning: **"PHP is not enabled. Register new PHP version to enable PHP via FastCGI."** PHP version, executable, and handler mapping all show "Not available." Click **"Register new PHP version"** to fix this.

<img width="1920" height="955" alt="33_register_new_php_version_empty" src="https://github.com/user-attachments/assets/555170b5-384e-4630-be37-4f17b2580f6e" />

The **Register new PHP version** dialog opens with an empty path field. The example hint shows `C:\PHP\php-cgi.exe` — exactly the path to be entered. The `...` browse button can be used to navigate to the file.

<img width="1920" height="955" alt="34_register_php_path_entered" src="https://github.com/user-attachments/assets/a8f2643d-8889-4d4c-9aa5-e452d3be051c" />

The path `C:\PHP\php-cgi.exe` has been entered in the field. This points IIS to the PHP CGI executable that will handle all PHP script execution. Click **OK** to register this PHP version with IIS.

<img width="1920" height="955" alt="35_iis_manager_home_after_registration" src="https://github.com/user-attachments/assets/4f68f068-afb6-417e-a5e6-04e39eab8faa" />

After registering PHP, the IIS Manager home now shows the full server view with **Application Pools** and **Sites** visible in the left panel. PHP Manager no longer shows a warning — PHP is now registered and active in IIS.

---

## Step 9 — Deploy osTicket Files to wwwroot

The osTicket application files must be placed inside IIS's web root directory (`C:\inetpub\wwwroot`) so IIS can serve them to browsers. The `upload` folder from the osTicket ZIP contains all the PHP application files.

<img width="1920" height="955" alt="36_extract_osticket_zip_context_menu" src="https://github.com/user-attachments/assets/8a1a1971-5a83-46eb-be9c-017b801dde9b" />

Right-click on **osTicket-v1.17.7.zip** in the installation files folder and select **"Extract All..."** from the context menu to extract the osTicket application package.

<img width="1920" height="955" alt="37_extract_osticket_to_z_drive" src="https://github.com/user-attachments/assets/5d00ac20-39ef-4938-be3d-9727f33c6511" />

The extraction dialog shows the default destination path. The osTicket ZIP extracts to a folder containing two subdirectories: `scripts` (maintenance utilities) and `upload` (the web application files). The `upload` folder is what gets deployed to IIS.

<img width="1920" height="955" alt="38_osticket_extracted_scripts_upload_folders" src="https://github.com/user-attachments/assets/876818e7-f11a-4d58-9751-9c6ef4def66e" />

After extraction, the `osTicket-v1.17.7` folder contains exactly two items: the **scripts** folder and the **upload** folder. The `upload` folder (created at 8:03 AM) holds all the PHP source code and assets that make up the osTicket application.

<img width="1920" height="955" alt="39_inetpub_wwwroot_and_osticket_side_by_side" src="https://github.com/user-attachments/assets/7af81382-b18d-4052-839e-3bf5e8bbc475" />

Two File Explorer windows are opened side by side: the left shows `C:\inetpub\wwwroot` (IIS's web root, currently containing only the default IIS start page files), and the right shows the extracted osTicket folder with `upload` selected. The tooltip on wwwroot confirms it contains only `iisstart` files so far.

<img width="1920" height="955" alt="40_dragging_upload_folder_to_wwwroot" src="https://github.com/user-attachments/assets/13abb2f6-959d-4daa-b86e-c28d51898423" />

The **upload** folder is being dragged from the right (osTicket extraction) into the left window (wwwroot). The "Copy to wwwroot" tooltip confirms the copy operation is in progress.

<img width="1920" height="955" alt="41_upload_folder_copied_to_wwwroot" src="https://github.com/user-attachments/assets/c680fed6-f6b5-42f7-842a-3b1642f962a2" />

The `upload` folder has been successfully copied into `C:\inetpub\wwwroot`. It now appears alongside the default IIS `iisstart` files in the wwwroot directory.

<img width="1920" height="955" alt="42_upload_folder_renamed_to_osticket" src="https://github.com/user-attachments/assets/17c47106-0f94-48ad-993b-e001d51ef727" />

The `upload` folder has been renamed to **osTicket**. The tooltip confirms: Size 105 MB, Folders include api, apps, assets, css, images, include, js, kb, and Files include account.php, ajax.php, avatar.php, bootstrap.php, and many more. The full path is now `C:\inetpub\wwwroot\osTicket`.

<img width="1920" height="955" alt="43_iis_default_website_with_osticket" src="https://github.com/user-attachments/assets/7763432a-4485-4c66-a1a6-ab5ac764f92f" />

In IIS Manager, the left Connections panel now shows the tree: **DESKTOP-BPKMI6F → Sites → Default Web Site → osTicket**. The osTicket application is registered under the Default Web Site and visible to IIS.

<img width="1920" height="955" alt="44_iis_osticket_virtual_app_home" src="https://github.com/user-attachments/assets/7c4b0706-fc92-499a-9fe3-ea197936ce60" />

Clicking on the **osTicket** node in IIS Manager shows the **osTicket Home** panel listing all available IIS features for this application: PHP Manager, URL Rewrite, SSL Settings, Request Filtering, and more. osTicket is now a virtual application within IIS.

---

## Step 10 — Enable Required PHP Extensions

The osTicket installer checks for required and recommended PHP extensions when first loaded. Several needed extensions are installed with PHP but disabled by default, and must be activated through IIS PHP Manager.

<img width="1920" height="955" alt="45_browser_osticket_prerequisites_check" src="https://github.com/user-attachments/assets/c855a921-d7b1-4c21-adf6-09f1831939d3" />

Navigating to `http://localhost/osTicket/setup/` loads the osTicket installer prerequisites page. The Required section shows PHP v8.4.21 and MySQLi as passing. However, some Recommended extensions including Intl Extension, APCu, and Zend OPcache are failing (shown with X marks). These must be enabled before proceeding.

<img width="1920" height="955" alt="46_iis_osticket_php_manager_selected" src="https://github.com/user-attachments/assets/e7314ca2-d26e-46c4-b349-b051ff45bcf5" />

Back in IIS Manager with the **osTicket** node selected in the left panel, the **PHP Manager** icon is highlighted in the main panel. Opening PHP Manager from within the osTicket application context ensures extensions are enabled specifically for this application.

<img width="1920" height="955" alt="47_iis_php_manager_showing_php8421" src="https://github.com/user-attachments/assets/079287f5-4b13-4d98-ad44-636ca5b1921d" />

PHP Manager now confirms: PHP version **8.4.21**, executable at `C:\PHP\php-cgi.exe`, handler mapping **Local**. The PHP Settings section shows the active config file at `C:\PHP\php.ini`. The PHP Extensions section shows 7 enabled and 37 installed. Click **"Enable or disable an extension"**.

<img width="1920" height="955" alt="48_php_extensions_list_php_intl_disabled" src="https://github.com/user-attachments/assets/7e7d07c9-651e-423a-a81b-d8fe973b4ba5" />

The PHP Extensions list shows extensions grouped by state. **php_intl.dll** is highlighted in the Disabled section. This is the PHP internationalization extension required for osTicket's localization features.

<img width="1920" height="955" alt="49_enable_php_intl_right_click_menu" src="https://github.com/user-attachments/assets/278ac41f-b0d0-4377-be18-fc08b943daa5" />

Right-clicking on **php_intl.dll** reveals the context menu with **Enable** highlighted in blue. Click Enable to activate this extension in the PHP runtime.

<img width="1920" height="955" alt="50_php_extensions_php_opcache_disabled" src="https://github.com/user-attachments/assets/4f2d664b-f6ef-43bf-a60a-be4fca3bda8e" />

**php_opcache.dll** is now highlighted in the Disabled section. Zend OPcache caches compiled PHP bytecode in memory, dramatically improving page load performance for the osTicket application.

<img width="1920" height="955" alt="51_enable_php_opcache_right_click_menu" src="https://github.com/user-attachments/assets/3026a932-3021-4cea-9407-ebdfc3c5d709" />

Right-clicking on **php_opcache.dll** shows the context menu with **Enable** highlighted. Click Enable to activate OPcache.

<img width="1920" height="955" alt="52_php_extensions_php_imap_disabled" src="https://github.com/user-attachments/assets/182db4e6-d8e5-44f2-b94f-8b6bd54487e1" />

**php_imap.dll** is highlighted in the Disabled section. IMAP support allows osTicket to connect to email mailboxes, fetch incoming emails, and automatically convert them into support tickets.

<img width="1920" height="955" alt="53_enable_php_imap_right_click_menu" src="https://github.com/user-attachments/assets/b346a8e5-9268-4cd2-b7a6-9c1728a854d0" />

Right-clicking on **php_imap.dll** shows the context menu with **Enable** highlighted. Click Enable to activate IMAP support for osTicket.

<img width="1920" height="955" alt="54_php_extensions_all_enabled_state" src="https://github.com/user-attachments/assets/19ff6830-e305-4b08-bed4-4ee87f5de141" />

After enabling all three extensions, the **Enabled** section now includes: php_curl.dll, php_gd.dll, php_gettext.dll, **php_imap.dll**, **php_intl.dll**, php_mbstring.dll, php_mysqli.dll, **php_opcache.dll**, php_openssl.dll, and php_soap.dll. All required extensions are active.

<img width="1920" height="955" alt="55_browser_osticket_prereqs_all_green" src="https://github.com/user-attachments/assets/cb36ea9c-12ac-48cc-9986-447b9a54ffc1" />

Refreshing the osTicket installer prerequisites page in the browser now shows nearly all extensions passing with green checkmarks — including Intl Extension and Zend OPcache Extension. Only APCu remains optional and unchecked. The installer is ready to continue. Click **Continue »**.

---

## Step 11 — Rename ost-sampleconfig.php

osTicket ships with a sample configuration file called `ost-sampleconfig.php`. This file must be renamed to `ost-config.php` so the web installer can find it and write the database connection details and settings into it during setup.

<img width="1920" height="955" alt="56_wwwroot_osticket_folder_in_explorer" src="https://github.com/user-attachments/assets/cd74b168-739b-42e6-95a5-2c4bd329c149" />

In File Explorer, `C:\inetpub\wwwroot` shows the **osTicket** folder is present alongside the default IIS files. Navigate into the osTicket folder, then into the `include` subfolder.

<img width="1920" height="955" alt="57_osticket_include_folder_sampleconfig_highlighted" src="https://github.com/user-attachments/assets/526748c2-5a17-43b5-8173-98e92d345634" />

Inside `C:\inetpub\wwwroot\osTicket\include\`, the file **ost-sampleconfig.php** is highlighted. This is the template configuration file that ships with osTicket. It must be renamed before the installer can use it.

<img width="1920" height="955" alt="58_osticket_include_folder_ost_config_renamed" src="https://github.com/user-attachments/assets/3dc7145e-5e4f-4b5f-9e3e-c98ee428d166" />

The file has been renamed from `ost-sampleconfig.php` to **ost-config.php**. It remains in the same `include` directory. The osTicket installer will now be able to locate and write to this configuration file.

---

## Step 12 — Set File Permissions on ost-config.php

The osTicket web installer needs write access to `ost-config.php` to save the database credentials and system settings during setup. Windows NTFS permissions must be explicitly set to allow this.

<img width="1920" height="955" alt="59_ost_config_security_properties" src="https://github.com/user-attachments/assets/ad6f1ded-d466-47a9-a1d8-fae4e1d6484f" />

Right-click **ost-config.php → Properties → Security tab**. The current groups with access include SYSTEM, Administrators, Users, IIS_IUSRS, and TrustedInstaller — all inherited from parent folders. Click **Advanced** to modify these.

<img width="1920" height="955" alt="60_ost_config_advanced_security_inherited" src="https://github.com/user-attachments/assets/3f8a1666-a47e-4106-93d7-a9327307cf8e" />

The **Advanced Security Settings** window shows the inherited permission entries. IIS_IUSRS has Read & execute, while Administrators and SYSTEM have Full control, all inherited from `C:\inetpub`. Click **Disable inheritance** to break the inheritance chain.

<img width="1920" height="955" alt="61_block_inheritance_dialog" src="https://github.com/user-attachments/assets/bd7d18eb-32f5-4e1b-9383-597cc0fae704" />

The **Block Inheritance** dialog asks what to do with the current inherited permissions. Select **"Remove all inherited permissions from this object"** to completely clear the existing permissions and start with a clean slate.

<img width="1920" height="955" alt="62_permissions_cleared_no_groups" src="https://github.com/user-attachments/assets/af85ec67-8bf9-4616-ae04-2cfc65dae8c4" />

After removing all inherited permissions, the Permission entries box is empty — no groups or users currently have access. Click **Add** to create a new explicit permission entry granting the installer access.

<img width="1920" height="955" alt="63_permission_entry_add_new" src="https://github.com/user-attachments/assets/480879cb-dc6f-4c72-af8c-efd098e0d968" />

The **Permission Entry for ost-config.php** dialog opens with all permissions unchecked and no Principal assigned. Click **"Select a principal"** to choose which user or group this permission will apply to.

<img width="1920" height="955" alt="64_select_user_type_everyone" src="https://github.com/user-attachments/assets/f9e8f28d-bfaa-4e03-8e67-d29ddfac8a25" />

In the **Select User or Group** dialog, type **"Everyone"** in the object name field and click **OK**. This ensures both the IIS worker process and the web-based installer can access and write to the configuration file.

<img width="1920" height="955" alt="65_permission_entry_read_execute" src="https://github.com/user-attachments/assets/e1935231-6153-4bf6-8a01-118eebc5e9bb" />

The Permission Entry now shows **Principal: Everyone** with **Read & execute** and **Read** checked as a starting point. For the installer to write to this file, Full control is needed — check the **Full control** checkbox.

<img width="1920" height="955" alt="66_permission_entry_full_control_checked" src="https://github.com/user-attachments/assets/371855d2-eda2-4072-9d0e-abf4f958ea6a" />

All basic permission checkboxes are now checked: **Full control**, **Modify**, **Read & execute**, **Read**, and **Write**. Click **OK** to save this permission entry for Everyone.

<img width="1920" height="955" alt="67_advanced_security_everyone_full_control" src="https://github.com/user-attachments/assets/c0edf104-6d43-4aad-918b-5255527273e1" />

The Advanced Security Settings window now shows a single clean entry: **Everyone — Allow — Full control — None (not inherited)**. Click **OK** and **Apply**. The ost-config.php file now has the correct permissions for the installer to write configuration data.

---

## Step 13 — Install HeidiSQL and Create the osTicket Database

HeidiSQL is a graphical MySQL client used to connect to the MySQL server and create the dedicated `osTicket` database. The osTicket web installer requires an existing empty database before it can set up the schema.

<img width="1920" height="955" alt="71_heidisql_setup_license_agreement" src="https://github.com/user-attachments/assets/d8cfa689-7c1c-483b-8757-65dec5bd7e1e" />

Run **HeidiSQL_12.17.0.7270_Setup.exe**. The Setup wizard opens displaying the GNU GPL license agreement. HeidiSQL is free and open-source. Select **"I accept the agreement"** and click **Next** to proceed through installation.

<img width="1920" height="955" alt="72_heidisql_session_manager_new" src="https://github.com/user-attachments/assets/6affdcb8-945e-43df-8784-63f2e88bc2f1" />

After installation, HeidiSQL opens to the **Session Manager** screen. Since no sessions exist yet, a message explains that a new session must be created to connect to a server. Click the **New** button at the bottom left to create a session.

<img width="1920" height="955" alt="73_heidisql_session_credentials_entered" src="https://github.com/user-attachments/assets/58789543-0f49-411a-8f45-98fa82645f01" />

A new session named "Unnamed" is configured with: **Network type:** MariaDB or MySQL (TCP/IP), **Hostname/IP:** 127.0.0.1, **User:** root, **Password:** (root password from MySQL installation), **Port:** 3306. Click **Open** to connect to the local MySQL server.

<img width="1920" height="955" alt="74_heidisql_connected_databases_listed" src="https://github.com/user-attachments/assets/1bd78c43-2d69-469e-88e0-e1a8592f25cf" />

HeidiSQL successfully connects to MySQL 8.0.46. The left panel shows the four default system databases: `information_schema`, `mysql`, `performance_schema`, and `sys`. The status bar confirms: **Connected — MySQL 8.0.46 — Uptime: 00:47h — Idle.** The osTicket database needs to be created here.

<img width="1920" height="955" alt="75_heidisql_create_new_database_menu" src="https://github.com/user-attachments/assets/ed90371e-7b58-4203-8bef-ec1e00dd4761" />

Right-click on the **Unnamed** server node in the left panel → **Create new → Database**. This opens the database creation dialog where the new dedicated osTicket database will be named and configured.

<img width="1920" height="955" alt="76_heidisql_create_osticket_database" src="https://github.com/user-attachments/assets/57d34bc2-303c-4afc-a8ed-32a195892ffb" />

The **Create database** dialog opens. The name **osTicket** is entered and the Collation is set to **utf8mb4_0900_ai_ci** (MySQL 8.0's default for full Unicode support). The CREATE DATABASE SQL statement is shown at the bottom. Click **OK** to create the database.

---

## Step 14 — Complete osTicket Web Installation

With all prerequisites in place — IIS with PHP registered, MySQL running with a database, and ost-config.php configured with correct permissions — the osTicket web installer can now be completed.

<img width="1920" height="955" alt="68_browser_osticket_prereqs_final_check" src="https://github.com/user-attachments/assets/643f1fe9-95b2-4815-9230-c76e5758609a" />

The osTicket installer prerequisites page is refreshed and now shows all required and recommended extensions passing with green checkmarks. All critical PHP extensions are enabled and the system is ready. Click **Continue »** to move to the installation form.

<img width="1920" height="955" alt="69_osticket_basic_installation_form_empty" src="https://github.com/user-attachments/assets/838cadd2-6c63-4fef-b0cc-ca8e842aec40" />

The **osTicket Basic Installation** form loads at `localhost/osTicket/setup/install.php`. The form has three sections: **System Settings** (helpdesk URL is pre-filled as `http://localhost/osTicket/`), **Admin User** (administrator account credentials), and **Database Settings** (MySQL connection information). All fields are blank and ready to be filled.

<img width="1920" height="955" alt="70_osticket_basic_installation_form_filled" src="https://github.com/user-attachments/assets/a2cfd371-32de-42cf-9d3d-dffe04f23e29" />

The System Settings section is filled with a Helpdesk Name and Default Email. The Admin User section is completed with First Name: Solomon, Last Name: Yohanis, Email Address, Username: adminuser, and a password. The Database Settings section is visible at the bottom ready to be filled.

<img width="1920" height="955" alt="77_osticket_install_form_database_settings" src="https://github.com/user-attachments/assets/25c46420-c32c-40ee-af83-e74ea3a8e2d8" />

The **Database Settings** section is completed: **MySQL Table Prefix:** ost\_, **MySQL Hostname:** localhost, **MySQL Database:** osTicket, **MySQL Username:** root, **MySQL Password:** (root password). All fields are complete. Click **Install Now** to execute the installation.

<img width="1920" height="955" alt="78_osticket_installation_congratulations" src="https://github.com/user-attachments/assets/f9a8a991-9318-4d71-b51f-fb934dd9e347" />

The installer displays: **"Congratulations! Your osTicket installation has been completed successfully."** The page lists post-install cleanup steps (remove write access from ost-config.php, delete the setup directory) and provides the key URLs: End-user portal at `http://localhost/osTicket/` and Staff Control Panel at `http://localhost/osTicket/scp`.

<img width="1920" height="955" alt="79_osticket_agent_login_page" src="https://github.com/user-attachments/assets/b3f2dc2b-f1e4-4a77-9109-04c29a678514" />

Navigating to `http://localhost/osTicket/scp/login.php` loads the **osTicket Agent Login** page. The username `adminuser` is entered along with the password set during installation. Clicking **Log In** will grant access to the osTicket Staff Control Panel, completing the installation.

---

## Installation Complete

osTicket v1.17.7 is now fully installed and operational on Windows 11 with IIS, PHP 8.4.21, and MySQL 8.0.46. The system is ready for post-installation configuration including setting up departments, help topics, agents, users, and SLA plans.

| Portal | URL |
|---|---|
| End-User Ticket Portal | `http://localhost/osTicket/` |
| Staff / Admin Control Panel | `http://localhost/osTicket/scp` |

---
## Conclusion
This project demonstrated the full installation of osTicket on Windows 11 using IIS, PHP, and MySQL. Key skills practiced include configuring IIS with CGI, registering PHP via FastCGI, managing MySQL databases with HeidiSQL, deploying a PHP web application to a web server, and configuring Windows NTFS file permissions.

