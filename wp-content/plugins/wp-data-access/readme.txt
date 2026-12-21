=== WP Data Access – App Builder for Tables, Forms, Dashboards, Charts & Maps ===
Plugin URI: https://wpdataaccess.com/
Contributors: wpdataaccess, peterschulznl, maxxschulz, kimmyx, freemius
Tags: table builder, data table, datatable, app builder, dashboard
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 5.5.96
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Turn your data into WordPress apps. No code required. Tables, forms, dashboards, charts, maps, optional hooks for developers, 35+ languages.

== Description ==
**WP Data Access** transforms your WordPress site into a platform for building **data-driven applications** — without writing a single line of code.

With the **intuitive App Builder**, you can create:

* **Interactive Data Tables** – manage and display data with ease
* **Custom Data Forms** – collect and process input seamlessly
* **Dashboards, Charts & Maps** – visualize data beautifully
* **Role-Based Access** – control who can view or manage your data
* **Multilingual Support** – 35+ languages ready to use

WP Data Access is designed as a **true no-code builder**: everything works out of the box, intuitive and effortless. For those who want more, a full set of **developer hooks** makes it possible to fine-tune behavior, extend functionality, or integrate with custom workflows. Hooks are completely optional and invisible to no-code users, but a powerful bonus for developers.

== App Builder ❤️ ==
> The ultimate **data-driven Rapid Application Development tool**. Build dynamic, interactive apps in minutes with **Builders**, **Managers**, and **Wizards** — all fully customizable with Hooks.
> * Build dynamic, data-driven apps for both front-end and back-end 📱
> * Connect to local and remote databases ⚡
> * Real-time build and run capabilities 💻
> * Run apps in 35+ languages to reach a global audience 🌍

* **Table Builder** - Create powerful, interactive data tables effortlessly
  * Add static and dynamic data table filtering options 🔍
  * Real-time computed fields and aggregations for instant insights 📈
  * A Lookup Wizard to add lookups to your data table 🧙
  * Inline editing for instant updates 📝
  * Integrates with the WordPress media library for rich content 📷🎞
  * Export data tables to PDF, CSV, JSON, XML, SQL, and Excel 📄
  * Add charts and maps to your data table header and footer 📊
  * JavaScript hooks to customize data table layout and behavior 🔧
* **Form Builder** - Design forms that adapt to your workflow
  * Grid-based layouts for precise control ➕➖
  * Master-detail relationships for multi-level data structures 🔄
  * Lookup and Computed Field Wizards to add functionality instantly 🧙
  * Interactive client-side validations tied to your database constraints ✅
  * Full access to the WordPress media library 📷🎞
  * JavaScript hooks to customize business rules, validations and layout 🔧
* **Chart Builder** - Transform your data into visual insights
  * Google Charts integration 📊
  * Create charts from SQL queries 📑
  * Interactively adjustable chart configurations ✔
  * Print/export charts 🖨📄
* **Map Builder** - Visualize your data geographically
  * Google Maps integration for location-based apps 🌎
  * Query-driven location visualizations 📍
  * Interactively adjustable search radius 🔍
  * Customizable marker content and layout 📌
* **Dashboard Builder** - Centralize insights with customizable widgets
  * Combine all app types into cohesive dashboards ✅
  * Customize dashboard layouts with flexible positioning and sizing ➕➖
  * Customizable widgets presenting dynamic and static data
  * Mix real-time data with fixed information for comprehensive overviews 📊
* **Theme Builder** - Make your app truly yours
  * Personalize your app’s appearance with ease 🎨
* **App Manager** - Control your apps with confidence
  * Authorization management based on WordPress user and role principles 🔒
  * Add apps to back-end menus or front-end pages via shortcodes 🔽🌐
  * Safe mode to temporarily disable hooks without breaking functionality 🔧

[youtube https://www.youtube.com/watch?v=j0MJvuMG7k8]

== SQL Query Builder ==
> **Run and schedule SQL queries** effortlessly from your WordPress dashboard.

* Schedule queries to run automatically at defined intervals 🕝
* Run **batch jobs** for **automated data exchange** across multiple databases 🤝
* AI Assistant to generate queries and fix common errors 🤖
* Tabbed interface for running multiple queries in parallel ▶
* Save and reuse queries - privately or globally 🔄
* Built-in safeguards to protect core WordPress tables and ensure data integrity 🔒
* Visual Query Builder to create complex queries without writing SQL 🎨

== Data Explorer ==
> Take full control of your data with a **GUI-driven interface**.

* Manage local and remote data 🗺
* Perform global search and replace across multiple databases and tables 🔍
* Import SQL and CSV files, with ZIP support for handling large datasets 📄
* Export data in various formats, including SQL, CSV, JSON, and XML 📄
* Rename, copy, truncate, drop, optimize, or alter tables 👤
* Advanced table and column options, such as geolocation, and enhanced search ✔

== Premium Data Services ==
> **Connect, sync, and manage remote databases and data files.**

* Compatible with all plugin features ✅
* Premium Remote Connection Wizard 🧙
  * Remote Databases: Connect to SQL Server, Oracle, PostgreSQL, MariaDB, MySQL, and MS Access (file-based) 💻
  * Remote Data Files: Sync with CSV, JSON, and XML files for dynamic updates (e.g., Google Sheets sync) 📄

== Legacy Tools ==
> Will be replaced by the **App Builder**.

* Featuring
  * Data Tables 🔍 - Replace with Data Table app.
  * Data Forms ✅ - Replace with Data Management app or Registration Form.
  * Maps 🌎 - Replace with Map app.
  * Charts 📊 - Replace with Chart app.
  * Dashboards 🎛️ - Replace with Dashboard app.
* Use to maintain old solutions 🙏
* Use App Builder for new projects 🚀
* You can continue to use the legacy tools by staying on the latest Version 5.x ([Read more →](https://docs.legacy.wpdataaccess.com/docs/deprecating/))

== Useful Links ==
- [Plugin Website](https://wpdataaccess.com/)
- [Demos](https://wpdataaccess.com/demos/)
- [Tutorials](https://wpdataaccess.com/tutorials/)
- [App Builder Documentation](https://docs.rad.wpdataaccess.com/)
- [Video Tutorials](https://www.youtube.com/@wpdataaccess)
- [SQL Query Builder Documentation](https://docs.sql.wpdataaccess.com/)
- [Plugin Settings Documentation](https://docs.settings.wpdataaccess.com/)
- [Tool Guide Documentation](https://docs.wpdataaccess.com/)
- [Legacy Documentation](https://docs.legacy.wpdataaccess.com/)

== Installation ==
(1) Upload the WP Data Access plugin to your WordPress site
(2) Activate the plugin
(3) Navigate to the WP Data Access menu

And you're all set! 🚀

== Changelog ==

= 5.5.96 =
* Released 2026-12-10
* Added: Table analyze and optimize to Data Explorer
* Changed: Generally strip all tags for anonymous users on insert and update
* Security: Improved sanitization and escaping of substituted values in macros
* Fixed: Cannot enable HTML for all text columns
* Fixed: Invalid row count
* Fixed: Translation update requires page reload

= 5.5.95 =
* Released 2026-12-03
* Added: Detail panel support with horizontal scrollbar
* Added: Warning to Data Explorer authorization settings
* Added: Verification if column may be inserted/updated
* Changed: Admin menu icons for WordPress 7.2
* Removed: Reference columns from lookup request
* Fixed: PDF export contains malformed text on mobile devices
* Fixed: Load query from file not working
* Fixed: Where clauses validation fails on insert with null values
* Fixed: Invalid page info with server-side processing
* Fixed: Substituted values not sanitized
* Fixed: Cannot unset custom translation
* Fixed: Insufficient URL escaping

= 5.5.94 =
* Released 2026-11-19
* Changed: Toggle select all behavior
* Prepared: Admin menu icons for WordPress 7.2
* Fixed: Cannot hide dashboard title bar
* Fixed: Cannot enter data in dialog
* Fixed: Check dynamic hyperlink indexes
* Fixed: Invalid column name in WHERE clause crashes app
* Fixed: PDF export contains malformed text on Linux

= 5.5.93 =
* Released 2026-11-12
* Fixed: Apply environment variable to default where only
* Fixed: Generated value not escaped properly
* Fixed: Dashboard remembers last activated user mode
* Fixed: Modal not draggable
* Fixed: State changed when selecting maps menu in Table Builder
* Fixed: Dynamic hyperlinks no longer shown in legacy data tables
* Fixed: Text overflow in editor
* Improved editor user interface

= < 5.5.93 =
* See changelog.txt
