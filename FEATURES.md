# thrumble.garage — Complete Feature Guide

**Branded & Distributed under [Thrumble](https://thrumble.garage)**  
**Product Slug:** `thrumble/garage` (`thrumble.garage`)  
**Version:** 2.0 (Laravel 12 / PHP 8.2+)

---

## 1. Executive Overview

**thrumble.garage** is a full-lifecycle **Garage & Automobile Workshop Management ERP Suite** built for multi-brand service centers, two-wheeler and four-wheeler workshops, EV diagnostic hubs, fleet maintenance garages, and dealership service bays in India. It unifies front-desk customer reception, 360° vehicle check-in inspections, job card lifecycle state management, live service-bay Kanban monitoring, transaction-safe spare parts inventory, vendor procurement (PO/GRN), quality control (QC) sign-off, security gate passes, insurance claim tracking, and **Indian GST-compliant tax invoicing & GSTR-1 reporting** into a single web application.

### Ideal Target Business in India
- **Multi-Brand Car & SUV Workshops** (periodic maintenance, mechanical overhauls, 3D wheel alignment, AC & electrical diagnostics)
- **Two-Wheeler & EV Service Centers** (built-in vehicle types for Two-Wheeler, Passenger Car, SUV/MUV, Light Commercial Vehicle, and Electric Vehicle)
- **Fleet & Corporate Mobility Maintenance Garages** (customer credit limits, GSTIN B2B billing, outstanding receivable tracking)
- **Body Shop & Insurance Repair Garages** (accidental job cards, surveyor tracking, insurer vs. customer liability splits)

### Core Value Proposition
- **End-to-End Workshop Traceability:** Every vehicle visit flows through Appointment ➔ Digital Check-In Inspection ➔ Job Card ➔ Estimate Approval ➔ Floor Execution & Parts Issue ➔ QC Sign-off ➔ GST Invoice & Payment ➔ Security Gate Pass & Delivery.
- **Zero Stock Drift:** Row-level database locking (`lockForUpdate()`) inside atomic transactions prevents negative stock or concurrent race conditions when issuing spare parts to job cards, with an immutable `stock_ledgers` audit trail.
- **Role-Tailored Workspace:** Five distinct operational dashboard experiences (Executive Management, Service Advisory Desk, Mechanic Workbench, Inventory Hub, and Financial/GST Portal) plus a high-density **Compact ERP Mode** toggle for power users.
- **Indian Statutory & Tax Readiness:** Automated intra-state (`CGST + SGST`) vs. inter-state (`IGST`) GST calculation engine, automotive `HSN 8708` (parts) and `SAC 998729` (labour) codes, GSTIN/PAN fields, PUC & motor insurance expiry tracking, and GSTR-1 CSV export.

### Quick Codebase Metrics

| Metric | Count / Details | Source Verified |
|---|---|---|
| **Functional Modules** | 19 core ERP modules | `app/Http/Controllers/`, `app/Services/` |
| **Eloquent Models** | 44 models | `app/Models/*.php` |
| **Controllers** | 25 controllers (24 feature + base `Controller`) | `app/Http/Controllers/*.php` |
| **Service Classes** | 4 domain services (`BillingService`, `GstService`, `InventoryService`, `JobCardService`) | `app/Services/*.php` |
| **Web Routes** | 122 routes in `routes/web.php` (+ `/up` health route = 123) | `routes/web.php`, `bootstrap/app.php` |
| **Database Migrations** | 13 migration files (39 tables incl. Laravel system tables) | `database/migrations/*.php` |
| **Blade Views** | 54 `.blade.php` templates (incl. 5 print layouts) | `resources/views/` |
| **Seeded RBAC Roles** | 7 roles (6 staff demo portals + 1 `customer` role) & 25 permissions | `database/seeders/RolePermissionSeeder.php` |
| **Core Stack** | Laravel 12 (`^12.0`), PHP `^8.2`, Tailwind CSS 3, Alpine.js 3.14.8, Chart.js 4 | `composer.json`, `package.json` |

---

## 2. Technology Stack & Architecture

### Backend & Runtime (`composer.json`)
- **Framework:** Laravel Framework `^12.0` (`laravel/framework`)
- **Language:** PHP `^8.2`
- **Architecture Pattern:** MVC with a dedicated Service Layer (`app/Services/`) for state-machine transitions (`JobCardService`), transaction-safe stock mutations (`InventoryService`), GST tax math (`GstService`), and invoice/payment orchestration (`BillingService`).
- **Database Support:** Configured for **SQLite** out-of-the-box (`DB_CONNECTION=sqlite` in `.env.example`, auto-created in `post-create-project-cmd`), and compatible with **MySQL 8+ / MariaDB** via standard Laravel Eloquent migrations (`Schema::defaultStringLength(191)` set in `AppServiceProvider` for broad MySQL compatibility).
- **Session, Cache & Queue Drivers:** `SESSION_DRIVER=database`, `CACHE_STORE=database`, `QUEUE_CONNECTION=database` (migrations included for `sessions`, `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs`).
- **Installed Composer Packages (Declared vs. Active Usage):**
  - `barryvdh/laravel-dompdf` (`^3.1`): Installed in `composer.json`, though current print routes render print-ready HTML/CSS Blade views using browser `window.print()` rather than server-side PDF streaming.
  - `maatwebsite/excel` (`^4.0`): Installed in `composer.json`; current exports use native PHP `StreamedResponse` with `fputcsv()` for lightweight zero-dependency CSV downloads.
  - `livewire/livewire` (`^4.4`): Installed in `composer.json` and `@livewireStyles` / `@livewireScripts` are included in `layouts/app.blade.php`, while interactive UI components are currently built with **Alpine.js** and `fetch()` AJAX endpoints.
  - `laravel/tinker` (`^2.9`), `laravel/pail` (`^1.1`), `laravel/pint` (`^1.13`), `laravel/sail` (`^1.26`), `phpunit/phpunit` (`^11.0.1`), `fakerphp/faker` (`^1.23`), `mockery/mockery` (`^1.6`).

### Frontend & UI (`package.json` & `resources/views/layouts/app.blade.php`)
- **Templating:** Laravel Blade (54 templates)
- **CSS & Build Tooling:** Tailwind CSS `^3.4.13`, PostCSS `^8.4.47`, Autoprefixer `^10.4.20`, Vite `^6.0.11`, `laravel-vite-plugin` `^1.2.0`
- **Interactivity & Reactivity:** Alpine.js `3.14.8` (CDN) for collapsible sidebar, **Compact ERP Density Mode** (`localStorage`-persisted `compact-erp` CSS mode), live AJAX vehicle search, modals, and quick-action dropdowns; Axios `^1.7.4` configured in `resources/js/bootstrap.js`.
- **Charts & Icons:** Chart.js (`^4.6.1` in `package.json`, also loaded via CDN in `dashboard/index.blade.php`), Lucide Icons (`unpkg.com/lucide@latest`), Inter font (`fonts.bunny.net`).

### Authentication & Authorization
- **Guard:** Standard Laravel `web` session guard (`Auth::attempt`, `Auth::login`, `Auth::logout`) with `auth` and `guest` middleware groups in `routes/web.php`.
- **RBAC Schema:** `roles`, `permissions`, `permission_role` pivot, and `users.role_id` foreign key, plus role helper methods (`hasRole()`, `hasPermission()`, `isAdmin()`, `isManager()`, `isAdvisor()`, `isMechanic()`, `isInventory()`, `isAccountant()`, and `role_category` accessor) on `App\Models\User`.

---

## 3. User Roles & Access Control

### Seeded Roles (`RolePermissionSeeder`)
Seven system roles (`is_system = true`) are seeded into `roles`:

| Role Name | Slug | Role Category (`User::role_category`) | Seeded Permission Scope | Demo Account (`password`) |
|---|---|---|---|---|
| **Super Administrator** | `super_admin` | `management` | All 25 permissions + `hasPermission()` bypass | `admin@thrumble.garage` |
| **Workshop Manager** | `workshop_manager` | `management` | All 25 permissions | `manager@thrumble.garage` |
| **Service Advisor** | `service_advisor` | `advisor` | Groups: `dashboard`, `customers`, `vehicles`, `appointments`, `inspections`, `job_cards`, `estimates`, `billing` | `advisor@thrumble.garage`, `advisor2@thrumble.garage` |
| **Mechanic / Technician** | `mechanic` | `mechanic` | Slugs: `dashboard.view`, `job_cards.view`, `inspections.manage`, `quality.manage` | `mechanic@thrumble.garage`, `tech1@thrumble.garage`, `tech2@thrumble.garage`, `tech3@thrumble.garage` |
| **Inventory Manager** | `inventory_manager` | `inventory` | Groups: `dashboard`, `inventory`, `purchases` | `inventory@thrumble.garage` |
| **Accountant / Cashier** | `accountant` | `accountant` | Groups: `dashboard`, `billing`, `reports` | `accountant@thrumble.garage` |
| **Customer** | `customer` | *(defaults to `management` fallback)* | No permissions synced in seeder | *(None seeded)* |

### Granular Permissions Registry (25 Seeded Slugs across 12 Groups)
`dashboard.view` (`dashboard`); `customers.view`, `customers.create`, `customers.edit` (`customers`); `vehicles.view`, `vehicles.create`, `vehicles.edit` (`vehicles`); `appointments.view`, `appointments.manage` (`appointments`); `inspections.manage` (`inspections`); `job_cards.view`, `job_cards.create`, `job_cards.edit`, `job_cards.workflow` (`job_cards`); `estimates.view`, `estimates.manage` (`estimates`); `inventory.view`, `inventory.manage` (`inventory`); `purchases.manage` (`purchases`); `invoices.view`, `invoices.create`, `payments.collect` (`billing`); `quality.manage` (`quality`); `insurance.manage` (`insurance`); `reports.view` (`reports`); `settings.manage` (`settings`).

### Role-Based Navigation & Portal Behavior
- **Sidebar & Quick Action Filtering (`layouts/app.blade.php`):** Dynamically shows/hides navigation sections and top-bar Quick Action shortcuts based on `$user->isManager()`, `$user->isAdvisor()`, `$user->isMechanic()`, `$user->isInventory()`, and `$user->isAccountant()`.
  - *Management (`super_admin`, `workshop_manager`):* Sees all sections; `Users & RBAC Roles` is restricted in the sidebar to `$user->isAdmin()`.
  - *Service Advisor:* Sees Dashboard, Workshop Board, Appointments, Customers, Vehicles, Inspections, Job Cards, Estimates, Service Catalog, Service Packages, Quality Control, GST Invoices, Payments Received, Service Reminders.
  - *Mechanic:* Sees Mechanic Workbench, Workshop Floor Board, Inspections, My Assigned Jobs, Service Catalog, Quality Control, Spare Parts Master (for requesting/checking stock).
  - *Inventory Manager:* Sees Inventory Hub, Spare Parts Master, Stock Movement Ledger, Purchase Orders, Suppliers & Vendors.
  - *Accountant:* Sees Financial Dashboard, Customers, GST Invoices, Payments Received, Insurance Claims, Expenses, Reports & GST Analytics.
- **Implementation Note on Route Enforcement:** All ERP routes in `routes/web.php` are protected by `auth` middleware. Role separation is enforced in the UI (`layouts/app.blade.php`) and dashboard controller (`DashboardController`), while route-level permission middleware (`can:` / custom middleware) is not yet attached to individual routes in `routes/web.php` or `bootstrap/app.php`.

---

## 4. Detailed Module-by-Module Feature Breakdown

### 4.1 Authentication & Quick Demo Login
- **Controllers & Views:** `AuthController`, `resources/views/auth/login.blade.php`
- **Features:**
  - Standard email + password login with `remember` session option, session regeneration on login, and CSRF-protected logout with session invalidation (`POST /logout`).
  - **One-Click Demo Quick-Login Bar:** `GET /quick-login/{email}` and `POST /login/quick` allow instant switching across 6 demo personas (`Administrator`, `Service Advisor`, `Lead Mechanic`, `Inventory Mgr`, `Accountant`, `Manager`) directly from the login screen.

### 4.2 Multi-Branch Company, Workshop & System Settings
- **Controllers & Models:** `SettingController`, `Company`, `Branch`, `Department`, `SystemSetting`
- **Features:**
  - **Company Profile (`companies`):** Stores business name, legal name, CIN/registration number, `gstin`, `pan_number`, email, phone, website, address, city, state, postal code, country (`India`), `currency` (`INR`), `currency_symbol` (`₹`), `invoice_prefix` (`TG-`), logo path, and JSON `settings` (`tax_type`, `cgst_default`, `sgst_default`, `igst_default`, `allow_negative_stock`).
  - **Multi-Branch & Department Structure (`branches`, `departments`):** Supports multiple workshop branches (`DOWNTOWN-01` Mumbai, `HIGHWAY-02` Navi Mumbai seeded) with `is_main` and `is_active` flags, branch contact info, and branch departments (`Mechanical & Periodic`, `Body Shop & Paint`, `EV Diagnostics & Electrical`, `Quick Lube & Detailing`).
  - **System Settings (`system_settings`):** Key-value configuration helper (`SystemSetting::get()` / `SystemSetting::set()`) persisting `company_name`, `default_tax_rate`, `currency_symbol`, and `invoice_footer_note` alongside company GSTIN/PAN/state/address updates in `SettingController::update()`.
  - **UI Density & Layout Controls (`layouts/app.blade.php`):** Collapsible sidebar (`sidebarCollapsed` in `localStorage`) and **Compact ERP Mode** toggle (`compactMode` in `localStorage`) that shrinks font sizes, table cell padding, and card margins for high-density data entry.

### 4.3 Staff, Technicians & RBAC User Management
- **Controllers & Models:** `UserController`, `MechanicController`, `User`, `Role`, `Permission`, `Employee`, `EmployeeSkill`, `JobCardTimeLog`
- **Features:**
  - **Staff Directory & Creation (`UserController`):** Lists all staff with role badges, employee codes, designations, branch assignment, and hourly cost (`₹/hr`). Creates synchronized `users` + `employees` records with hashed passwords, role assignment, branch assignment, and auto-calculated monthly salary (`hourly_rate * 160`).
  - **Mechanic / Technician CRUD (`MechanicController`):** Full Create, Read, Update, and Delete for technicians (`role = mechanic`), managing `designation`, `hourly_rate`, `salary`, and status (`active`, `inactive`, `on_leave`).
  - **Safety Deletion Guard:** `MechanicController::destroy()` blocks deleting any mechanic who has active unfinished job cards (`status` not in `delivered`, `cancelled`) and reports the exact active job count.
  - **Live Floor Repair Timers (`JobCardTimeLog`):** `startTimer` (`POST /mechanics/start-timer`) starts an open time log (`started_at = now()`) linked to a `job_card_id` and optional `job_card_service_id`; `stopTimer` (`POST /mechanics/{timeLog}/stop-timer`) sets `ended_at` and calculates `duration_minutes`. Active timers render live on `mechanics/index.blade.php`.
  - **Employee Skills Schema (`employee_skills`):** Data model supports per-employee skill tags with `proficiency` (`beginner`, `intermediate`, `expert`).

### 4.4 Customer Management & Quick Registration
- **Controllers & Models:** `CustomerController`, `Customer`
- **Features:**
  - **Customer Types & Profiles:** Supports `individual`, `corporate`, and `fleet` customers with `first_name`, `last_name`, `company_name`, `phone`, `alt_phone`, `email`, `gstin`, `pan`, `address`, `city`, `state`, `pincode`, `credit_limit`, `outstanding_balance`, `status` (`active`, `inactive`, `blocked`), and `notes`.
  - **Search & Filtering:** Searches by first name, last name, company name, phone, or email, and filters by `customer_type`.
  - **360° Customer Show View (`customers/show.blade.php`):** Displays customer's vehicles, job cards, invoices, and payment history.
  - **Inline Quick Customer + Vehicle Registration (`POST /customers/quick`):** AJAX/JSON and form-capable endpoint (used from Appointment creation) that registers a new customer and optionally creates their vehicle (auto-resolving/creating `VehicleModel` by `brand_id` + `model_name`) in one step, returning JSON `{ customer, vehicle }` or redirecting back to the booking screen.

### 4.5 Vehicle Registry, Catalog & Odometer Logs
- **Controllers & Models:** `VehicleController`, `Vehicle`, `VehicleType`, `VehicleBrand`, `VehicleModel`, `VehicleOdometerLog`
- **Features:**
  - **Indian Vehicle Classification:** 5 vehicle types (`two_wheeler`, `passenger_car`, `suv`, `commercial`, `ev`), 8 seeded brands (`Maruti Suzuki`, `Hyundai`, `Tata Motors`, `Honda`, `Mahindra`, `Toyota`, `Royal Enfield`, `TVS`), and 29 seeded models with supported `fuel_types` arrays and `engine_capacity_cc`.
  - **Comprehensive Vehicle Record:** Tracks `registration_number` (unique, e.g., `MH-02-AB-1001`), `vin_chassis_number`, `engine_number`, `model_year`, `color`, `fuel_type`, `transmission` (`Manual`/`Automatic`), `current_odometer`, `last_service_date`, `insurance_company`, `insurance_policy_number`, `insurance_expiry_date`, `puc_expiry_date`, and `status` (`active`, `in_service`, `archived`).
  - **Live AJAX Search & Cascading Lookups:**
    - `GET /vehicles/search?q=...`: Searches by registration number, VIN/chassis, owner name/phone, brand, or model (returns up to 25 JSON matches with odometer, fuel type, and owner info).
    - `GET /vehicles/get-models?brand_id=...`: Cascading brand-to-model JSON endpoint.
    - `GET /vehicles/by-customer/{customerId}`: Returns all vehicles owned by a customer.
  - **Odometer Audit Trail (`vehicle_odometer_logs`):** Schema and model relationships store historical odometer readings (`reading`, `recorded_at`, `recorded_by`, `notes`). Upon Job Card `delivered` transition, `JobCardService` automatically updates `vehicle.last_service_date` and advances `vehicle.current_odometer` if `odometer_in > current_odometer`.

### 4.6 Appointment Booking & Scheduling
- **Controllers & Models:** `AppointmentController`, `Appointment`
- **Features:**
  - **Sequential Numbering:** Auto-generates `APT-YYYY-XXXX` appointment numbers.
  - **Booking Fields:** Links `customer_id`, `vehicle_id`, optional `service_bay_id`, `appointment_date`, `appointment_time`, `service_type`, `estimated_cost`, `customer_notes`, and `internal_notes`.
  - **Embedded Quick Customer/Vehicle Modal:** `appointments/create.blade.php` integrates `+ New Customer` calling `customers.quick` via AJAX so walk-in/phone bookings never leave the page.
  - **Status Lifecycle:** Filterable by `status` and `date`, supporting transitions across `scheduled`, `confirmed`, `arrived`, `in_progress`, `completed`, `cancelled`, and `no_show`.

### 4.7 Digital Vehicle Check-In & Inspection
- **Controllers & Models:** `InspectionController`, `VehicleInspection`
- **Features:**
  - **Sequential Numbering:** Auto-generates `INS-YYYY-XXXX` inspection numbers.
  - **Dual Vehicle Selector (`inspections/create.blade.php`):** Alpine.js switcher between Live AJAX Search (`vehicles.search`) and Dropdown List, auto-populating last recorded odometer and fuel type.
  - **Multi-Point Check-In Record:**
    - `odometer_reading` and `fuel_level` (`empty`, `reserve`, `25_percent`, `50_percent`, `75_percent`, `full`).
    - **Accessories Checklist:** `tool_kit_present`, `spare_wheel_present`, `jack_handle_present` booleans + `customer_items_inside` free-text inventory.
    - **JSON Structured Inspection Sections:** `exterior_checks` (wipers, lights, windshield, mirrors), `interior_checks` (AC, horn, infotainment, power windows), `mechanical_checks` (engine oil, coolant, brake fluid, battery), `tire_conditions` (FL, FR, RL, RR tread depths in mm), and `scratches_dents_data`.

### 4.8 Workshop Live Floor, Service Bays & Repair Kanban
- **Controllers & Models:** `WorkshopBoardController`, `ServiceBay`
- **Features:**
  - **Live Bay Grid:** Visualizes all service bays (`BAY-01` through `BAY-05` + custom bays) color-coded by status (`available`, `occupied`, `maintenance`), showing active vehicle registration, brand/model, and assigned lead mechanic.
  - **Create Service Bay Modal (`POST /workshop/bays`):** Allows adding new bays (General Mechanical, Two-Post Lift, Four-Post Heavy Lift, Wheel Alignment, Quick Lube, EV Bay, Paint Booth, Body Shop, Washing & Detailing, Quality Inspection) with unique uppercase bay code and initial status (supports both JSON and form POST).
  - **4-Column Repair Kanban Pipeline:** Groups active Job Cards across `estimate_approved` (*Ready for Work*), `work_in_progress` (*In Progress (On Bays)*), `quality_check` (*Quality Control (QC)*), and `ready_for_delivery` (*Ready for Delivery*) with priority badges (`urgent`, `high`, `medium`, `low`).

### 4.9 Job Card Lifecycle & Work Orders
- **Controllers, Services & Models:** `JobCardController`, `App\Services\JobCardService`, `JobCard`, `JobCardService` (model), `JobCardPart`
- **Features:**
  - **Creation & Filtering:** Generates `JC-YYYY-XXXX` numbers; captures customer, vehicle, optional appointment, service advisor, lead mechanic, service bay, `job_type` (`periodic_maintenance`, `general_repair`, `accidental`, `electrical`, etc.), `priority`, `odometer_in`, `fuel_level`, `promised_delivery_time`, `customer_complaints`, and `diagnosis_remarks`. Index supports filtering by `status`, `priority`, and search across job card number, vehicle registration, and customer name/phone.
  - **Strict State Machine (`App\Services\JobCardService::transitionStatus`):** Enforces validated transitions:
    - `draft` ➔ `pending_estimate` | `estimate_approved` | `cancelled`
    - `pending_estimate` ➔ `estimate_approved` | `cancelled`
    - `estimate_approved` ➔ `work_in_progress` | `cancelled`
    - `work_in_progress` ➔ `quality_check` | `cancelled`
    - `quality_check` ➔ `ready_for_delivery` | `work_in_progress` *(rework loop)*
    - `ready_for_delivery` ➔ `delivered`
    - `delivered` & `cancelled` ➔ *(terminal states)*
  - **Automated Side-Effects on Transition:**
    - Entering `work_in_progress`: Marks assigned `ServiceBay` as `occupied`.
    - Entering `ready_for_delivery`: Auto-generates `gate_pass_number` (`GP-YYYYMMDD-XXXX`) and `gate_pass_generated_at`.
    - Entering `delivered`: Sets `actual_delivery_time` and `delivered_at`, releases `ServiceBay` back to `available`, updates `vehicle.last_service_date`, and updates `vehicle.current_odometer` if higher.
    - Appends timestamped `remarks` to `job_cards.notes`.
  - **Line Items & Live Total Recalculation (`JobCard::recalculateTotals`):**
    - `addService`: Attaches catalog services with custom `labour_charge`, mechanic assignment, `estimated_hours`, `gst_rate`, and computed `tax_amount` + `total`.
    - `addPart`: Allocates active spare parts (`status = allocated`) at `selling_price` with `gst_rate` and `tax_amount`.
    - `issuePart` / `returnPart`: Calls `InventoryService` to issue or return parts atomically and recalculate `final_labour`, `final_parts`, and `final_grand_total`.
  - **Print Documents:** Dedicated print views for **Technician Floor Work Order** (`print_work_order.blade.php`) and **Vehicle Delivery Gate Pass** (`print_gate_pass.blade.php`).

### 4.10 Repair Estimates & Customer Quotations
- **Controllers & Models:** `EstimateController`, `RepairEstimate`, `RepairEstimateItem`
- **Features:**
  - **Quotation Generation:** Generates `EST-YYYY-XXXX` estimates linked to a Job Card, recording `subtotal_labour`, `subtotal_parts`, `discount_amount`, 18% GST calculation (`tax_amount`, `grand_total`), and itemized `RepairEstimateItem` lines (`service` & `part`).
  - **Approval & Rejection Logic (`EstimateController::approve`, `reject`):** Approving an estimate sets `status = 'approved'`, timestamps `approved_at`, and automatically advances an associated `draft` or `pending_estimate` Job Card to `estimate_approved`.
  - **Printable Quotation (`estimates/print.blade.php`):** Customer-ready quotation with GST breakdown and customer/advisor signature blocks.
  - *(See Section 9 Implementation Notes regarding route-method naming mismatch on `estimates.status` and `estimates.print`.)*

### 4.11 Service Catalog & Bundled Packages
- **Controllers & Models:** `ServiceCatalogController`, `ServicePackageController`, `ServiceCategory`, `Service`, `ServicePackage`, `ServicePackageItem`
- **Features:**
  - **Service Master (`services`):** Categorized into 6 seeded service categories (`General Maintenance`, `Brakes & Suspension`, `Tires & Wheels`, `Air Conditioning & Heating`, `Electrical & Diagnostics`, `Washing & Detailing`), each operation having a unique `code` (`SRV-XXX`), `standard_time_hours`, `standard_labour_cost` (₹), `default_gst_rate` (18%), and Indian `sac_code` (`998729`). Filterable by category and searchable by name, code, or SAC code.
  - **Service Packages (`service_packages`, `service_package_items`):** Bundles services and spare parts into fixed-price packages (e.g., `PKG-SILVER`, `PKG-GOLD`, `PKG-MONSOON`, `PKG-EXPRESS`, `PKG-EV-PLUS`) with `package_price`, `discount_percent`, `valid_days`, and optional `vehicle_type_id`.

### 4.12 Spare Parts Inventory & Stock Audit Ledger
- **Controllers, Services & Models:** `InventoryController`, `InventoryService`, `SparePartCategory`, `SparePart`, `StockLedger`
- **Features:**
  - **Spare Parts Master (`spare_parts`):** Tracks `part_number` (unique), `sku`, `barcode`, `brand`, `unit` (`Pcs`, `Litre`, `Set`, `Meter`, `Kg`, `Pair`), `purchase_price`, `selling_price`, `mrp`, `min_stock_alert`, `current_stock`, `bin_location` (e.g., `RACK-A-3`), `hsn_sac_code` (`8708`), and `gst_rate`.
  - **Catalog KPIs & Filters:** Displays Total SKUs, Low Stock Warnings (`current_stock <= min_stock_alert`), and Total Stock Valuation (`SUM(current_stock * purchase_price)`), with search (name, part #, brand, SKU), category filter, and `Low Stock Only` toggle.
  - **Transaction-Safe Stock Mutations (`InventoryService`):**
    - `issuePartToJobCard()`: Uses `DB::transaction()` + `SparePart::lockForUpdate()`, throws an exception on insufficient stock, decrements `current_stock`, marks `JobCardPart` as `issued`, and writes a negative `job_card_issue` entry to `stock_ledgers`.
    - `returnPartFromJobCard()`: Uses `lockForUpdate()`, increments `current_stock`, marks `JobCardPart` as `returned`, and writes a positive `job_card_return` entry.
    - `adjustStock()`: Manual reconciliation with reason logging (`stock_adjustment`).
  - **Immutable Stock Movement Ledger (`stock_ledgers`):** Records `transaction_type` (`purchase_in`, `job_card_issue`, `job_card_return`, `stock_adjustment`, `scrap`), `reference_type`, `reference_id`, `quantity` (+/-), `unit_cost`, `balance_after`, `remarks`, and `created_by`.

### 4.13 Suppliers & Purchase Orders (GRN Inwarding)
- **Controllers & Models:** `SupplierController`, `PurchaseController`, `Supplier`, `PurchaseOrder`, `PurchaseOrderItem`
- **Features:**
  - **Supplier Directory (`suppliers`):** Stores vendor name, company name, contact person, phone, email, `gstin`, `pan`, address, city, state, `payment_terms_days`, `outstanding_balance`, and PO count; searchable by name, company, phone, or GSTIN.
  - **Purchase Order Creation (`PurchaseController::store`):** Generates `PO-YYYY-XXXX` numbers with `order_date`, `expected_date`, spare part line item, `quantity`, `unit_price`, automatic 18% GST calculation, and `ordered` status.
  - **1-Click Goods Receipt Note / Stock Inwarding (`POST /purchases/{purchaseOrder}/receive`):** Iterates PO items, calls `InventoryService::receivePurchaseOrderStock()` (incrementing `current_stock`, updating `purchase_price`, and recording `purchase_in` in `stock_ledgers`), sets `received_quantity`, and transitions PO status to `received`.

### 4.14 Quality Control (QC) & Gate Pass Release
- **Controllers & Models:** `QualityController`, `QualityInspection`
- **Features:**
  - **7-Point Post-Repair QC Checklist:** Records `road_test_done`, `engine_sound_ok`, `brake_test_ok`, `ac_cooling_ok`, `electrical_ok`, `wheel_nut_torqued`, and `cleaning_washing_ok`, plus `passed`, `rework_required`, `rework_notes`, `inspector_id`, and `inspected_at`.
  - **Automated Workflow Routing:**
    - If `passed = true`: Transitions Job Card to `ready_for_delivery` and generates `gate_pass_number` (`GP-YYYYMMDD-XXXX`).
    - If `passed = false`: Returns Job Card to `work_in_progress` for mechanic rework.
  - **Security Gate Pass (`job_cards/print_gate_pass.blade.php`):** Printable gate release slip showing gate pass number, vehicle plate, make/model, recipient details, invoice payment clearance status, and customer/officer signature lines.

### 4.15 Indian GST Billing, Tax Invoicing & Payments
- **Controllers, Services & Models:** `InvoiceController`, `PaymentController`, `BillingService`, `GstService`, `Invoice`, `InvoiceItem`, `Payment`
- **Features:**
  - **GstService Tax Engine (`App\Services\GstService`):**
    - Intra-state mode (`$isInterState = false`): Splits total GST equally into `cgst_amount` and `sgst_amount` (`$sgst = round($totalTax - $cgst, 2)` to avoid 1-paisa rounding disparity).
    - Inter-state mode (`$isInterState = true`): Assigns full tax to `igst_amount`.
    - `calculateFromNet()`: Computes `subtotal = rate * qty`, `taxable = max(0, subtotal - discount)`, and GST breakdown across any slab (18%, 28%, etc.).
  - **1-Click Job Card to Invoice (`BillingService::createInvoiceFromJobCard`):** Atomic DB transaction that prevents duplicate invoices for a job card, assigns sequential `INV-YYYY-XXXX` numbers, converts all `JobCardService` labour lines (`SAC 998729`) and `issued`/`allocated` `JobCardPart` lines (`HSN 8708` or part's `hsn_sac_code`) into `InvoiceItem` rows, computes `subtotal_labour`, `subtotal_parts`, `cgst_amount`, `sgst_amount`, `igst_amount`, `total_tax`, `grand_total`, sets `payment_status = 'unpaid'`, and increments `customer.outstanding_balance`.
  - **Standalone / Manual Invoice Creation (`InvoiceController::store`):** Allows creating standalone invoices for a customer + vehicle without a job card.
  - **Payment Collection (`PaymentController`, `BillingService::recordPayment`):**
    - Validates `amount > 0` and `amount <= invoice->balance_due`.
    - Supports `cash`, `upi`, `card`, `net_banking`, and `cheque` with `transaction_reference` (UTR/Ref) and `notes`.
    - Generates `PAY-YYYY-XXXX` receipt numbers, updates `invoice.paid_amount`, `invoice.balance_due`, transitions `payment_status` (`partially_paid` or `paid` when balance ≤ ₹0.01), and decrements `customer.outstanding_balance`.
  - **Print Templates:** Printable GST Tax Invoice (`invoices/print.blade.php`) with company/customer GSTIN, Place of Supply, HSN/SAC column, CGST/SGST split, HDFC bank & UPI transfer box, and Official Payment Receipt (`payments/receipt.blade.php`).

### 4.16 Motor Insurance Claims & Surveyor Tracking
- **Controllers & Models:** `InsuranceController`, `InsuranceCompany`, `InsuranceClaim`
- **Features:**
  - **Insurer Master (`insurance_companies`):** Seeded with major Indian motor insurers (`ICICI Lombard`, `HDFC ERGO`, `Bajaj Allianz`, `Tata AIG`, `New India Assurance`).
  - **Claim Registration (`InsuranceController::store`):** Generates `CLM-YYYY-XXXX` claim numbers linked to `job_card_id`, `vehicle_id`, `customer_id`, and `insurance_company_id`, capturing `policy_number`, `claim_date`, `surveyor_name`, `surveyor_phone`, `estimated_claim_amount`, and `remarks`.
  - **Claim Lifecycle Schema:** Supports statuses `initiated`, `survey_scheduled`, `survey_done`, `approval_pending`, `approved`, `in_repair`, `invoice_submitted`, `settled`, `rejected` and tracks `approved_claim_amount`, `customer_liability`, and `insurance_liability`.

### 4.17 Workshop Expenses & Operational Costing
- **Controllers & Models:** `ExpenseController`, `ExpenseCategory`, `Expense`
- **Features:**
  - **Categorized Expense Register:** Seeded with 5 operational categories (`Workshop Tools & Equipment Maintenance`, `Electricity & Utility Bills`, `Staff Welfare & Refreshments`, `Stationery & Printing Consumables`, `Facility Lease & Rent`).
  - **Expense Tracking:** Generates `EXP-YYYY-XXXX` numbers recording `amount`, `expense_date`, `payment_method` (`bank_transfer`, `cash`, etc.), `payee`, `description`, and `approved_by`, with category filter and total expense rollup.

### 4.18 Customer CRM, Service Reminders & Feedback
- **Controllers & Models:** `CrmController`, `ServiceReminder`, `CustomerFeedback`
- **Features:**
  - **Service & Compliance Reminders (`service_reminders`):** Tracks `periodic_service`, `insurance_renewal`, `puc_renewal`, `general_checkup`, and `battery_check` with `due_date`, overdue highlighting, `channel` (`whatsapp`, `sms`, `email`), and statuses (`pending`, `sent`, `customer_booked`, `dismissed`).
  - **1-Click Dispatch Action (`POST /crm/reminders/{reminder}/send`):** Updates reminder `status` to `sent` and records `last_sent_at` timestamp (simulated dispatch workflow ready for external gateway hook).
  - **Customer Feedback Schema (`customer_feedback`):** Model and table store 1–5 star ratings across `rating`, `service_quality`, `staff_behavior`, `timeliness`, `value_for_money`, `comments`, and `is_resolved`.

### 4.19 Financial Reports, GSTR-1 Summary & CSV Export
- **Controllers & Views:** `ReportController`, `resources/views/reports/index.blade.php`
- **Features:**
  - **Date-Range Filtered Analytics:** Filterable by `start_date` and `end_date` (defaults to start of current month to today).
  - **GSTR-1 Tax Liability Summary:** Aggregates `taxable_amount` (B2B + B2C), `cgst_amount`, `sgst_amount`, and `grand_total` across invoices in the selected period.
  - **Operational & Financial Registers:** Collections total (`Payment::sum`), Top 10 Outstanding Customer Receivables, Mechanic Productivity Leaderboard (`completed_jobs` count per technician), Inventory Valuation (cost vs. retail), Job Card Period Statistics, and detailed Sales Register table.
  - **Streamed CSV Export (`GET /reports/export-sales-csv`):** Downloads `sales_report_{start}_{end}.csv` with columns: `Invoice #`, `Date`, `Customer Name`, `Customer GSTIN`, `Vehicle Plate`, `Taxable Value`, `CGST (9%)`, `SGST (9%)`, `Grand Total`, `Payment Status`.

---

## 5. Dashboards, Analytics, Reports & Exports

### Role-Tailored Dashboards (`DashboardController` + `resources/views/dashboard/index.blade.php`)

| Role Category | Dashboard Title | Implemented KPI Cards | Operational Widgets & Charts |
|---|---|---|---|
| **Executive / Management** (`super_admin`, `workshop_manager`) | Workshop Operations Executive Dashboard | Active Job Cards (+ total), Month Revenue (`₹`), Bay Occupancy (`%` & `X/Y Bays`), Outstanding Receivables (`₹`) | **Service Bay Live Floor** grid, **Recent Job Cards** table, **Chart.js Doughnut Chart** (`jobPipelineChart`: Pending, Approved, In Progress, Quality Check, Ready, Delivered) |
| **Service Advisor** (`service_advisor`) | Service Advisory Desk | Today's Appointments, Active In-Floor Jobs, Estimates Pending, Ready for Delivery | **Ready for Delivery & Security Gate Pass** banner (with 1-click Gate Pass print), **Today's Booked Appointments** (with Check-In link), **Estimates Pending Customer Approval** |
| **Mechanic** (`mechanic`) | Mechanic Workbench | My Active Jobs, Completed This Month, Pending QC Inspection, My Assigned Bay | **My Assigned Repair Work Orders** table (includes unassigned active jobs so technicians can pick up work) |
| **Inventory Manager** (`inventory_manager`) | Spare Parts & Inventory Hub | Low Stock Alerts, Total Stock Valuation (`₹`), Pending Part Requests, Open Purchase Orders | **Critical Low Stock Items** (with `+ New PO` link), **Parts Requisitions From Job Cards** (with 1-click `Issue` button) |
| **Accountant** (`accountant`) | Financial & Indian GST Portal | Today's Collections (`₹`), Month Invoiced Total (`₹`), Outstanding Receivables (`₹`), GST Output Tax Liability (`₹`) | **Indian GST Output Tax Breakdown** (CGST 9%, SGST 9%, IGST 18% + Export GSTR-1 CSV button), **Unpaid & Overdue Invoices**, **Recent Payment Receipts** (with print link) |

### Printable Documents & Exports
- **Tax Invoice Print View** (`invoices/print.blade.php` — A4 print layout with `@media print` CSS and `window.print()`)
- **Repair Estimate Quotation Print View** (`estimates/print.blade.php`)
- **Workshop Floor Work Order Print View** (`job_cards/print_work_order.blade.php`)
- **Vehicle Delivery Security Gate Pass Print View** (`job_cards/print_gate_pass.blade.php`)
- **Official Payment Receipt Print View** (`payments/receipt.blade.php`)
- **GSTR-1 Sales Register CSV Export** (`GET /reports/export-sales-csv` — streamed `text/csv` download)

---

## 6. Indian Business & Compliance Features

All items below are directly verified in migrations, seeders, services, controllers, and Blade views:
- **Indian Rupee (`₹`) Formatting:** Default currency `INR` / `₹` across all KPIs, estimates, job cards, parts pricing, invoices, payments, expenses, and reports.
- **Indian GST Calculation Engine (`GstService` & `BillingService`):**
  - Splits tax equally into **CGST + SGST** (e.g., 9% + 9% = 18%) for intra-state billing and **IGST** (e.g., 18%) for inter-state billing, with paisa-safe rounding (`$sgst = round($totalTax - $cgst, 2)`).
  - Supports 18% and 28% automotive GST slabs (explicitly unit-tested in `GstCalculationTest`).
  - **HSN & SAC Codes:** Defaults spare parts to **HSN `8708`** and labour services to **SAC `998729`**, printed per line item on Tax Invoices.
  - **GSTR-1 Summary & Export:** Period-wise taxable value, CGST, SGST, and customer GSTIN column in CSV export.
- **Statutory & Business Identifiers:**
  - **Company & Branch:** `gstin` (e.g., `27AABCU9603R1ZM`), `pan_number`, `registration_number` (CIN), Indian address/state/PIN code (`postal_code`).
  - **Customers & Suppliers:** `gstin`, `pan`, `pincode`, `state`.
  - **Vehicles:** Indian RTO registration format (e.g., `MH-02-AB-1001`), `vin_chassis_number`, `engine_number`, `insurance_company`, `insurance_policy_number`, `insurance_expiry_date`, and **PUC (`puc_expiry_date`)** tracking.
  - **Indian Vehicle & Parts Catalog:** Seeded with Maruti Suzuki, Hyundai, Tata Motors (incl. Nexon EV), Honda, Mahindra, Toyota, Royal Enfield, TVS, and Indian OEM part brands (Bosch, Castrol, Exide, Uno Minda, Brembo, Denso, NGK, Lumax).
- **Local Payment Modes:** Supports `cash`, `upi`, `card`, `net_banking`, and `cheque` with UTR/transaction reference tracking and invoice bank/UPI transfer details.
- **Communication Channel Tracking:** `service_reminders` supports `whatsapp`, `sms`, and `email` channel tags (with UI reminder dispatch status tracking; no external WhatsApp/SMS API client is integrated yet).

---

## 7. Data Model & Core Entities

The database consists of **13 migrations** defining **36 domain tables** (plus 3 standard Laravel infrastructure tables: `cache`/`cache_locks`, `jobs`/`job_batches`/`failed_jobs`, and `sessions`/`password_reset_tokens`) mapped across **44 Eloquent models**:

| Domain Group | Eloquent Models (`app/Models/`) | Core Relationships & Purpose |
|---|---|---|
| **Organization & Bays** | `Company`, `Branch`, `Department`, `ServiceBay`, `SystemSetting` | `Company` ➔ `branches` ➔ `departments`, `serviceBays`; `SystemSetting` stores key/value workshop settings. |
| **Auth, RBAC & HR** | `User`, `Role`, `Permission`, `Employee`, `EmployeeSkill`, `JobCardTimeLog` | `Role` ↔ `Permission` (`permission_role`); `User` ➔ `role`, `branch`, `company`, `employee`; `Employee` ➔ `skills`. |
| **CRM & Fleet** | `Customer`, `VehicleType`, `VehicleBrand`, `VehicleModel`, `Vehicle`, `VehicleOdometerLog`, `ServiceReminder`, `CustomerFeedback` | `Customer` ➔ `vehicles`, `jobCards`, `invoices`, `payments`, `appointments`; `Vehicle` ➔ `brand`, `model`, `vehicleType`, `odometerLogs`, `inspections`, `serviceReminders`. |
| **Front Desk & Floor** | `Appointment`, `VehicleInspection`, `JobCard`, `JobCardService`, `JobCardPart`, `RepairEstimate`, `RepairEstimateItem`, `QualityInspection` | `JobCard` belongs to `customer`, `vehicle`, `serviceAdvisor`, `leadMechanic`, `serviceBay`, and has many `services`, `parts`, `timeLogs`, `estimates`, plus one `qualityInspection` and one `invoice`. |
| **Services & Packages** | `ServiceCategory`, `Service`, `ServicePackage`, `ServicePackageItem` | `ServiceCategory` ➔ `services`; `ServicePackage` ➔ `items` (linking `service_id` or `spare_part_id`) and optional `vehicleType`. |
| **Inventory & Procurement** | `SparePartCategory`, `SparePart`, `StockLedger`, `Supplier`, `PurchaseOrder`, `PurchaseOrderItem` | `SparePart` ➔ `category`, `stockLedgers`, `jobCardParts`; `PurchaseOrder` ➔ `supplier`, `items` (`sparePart`). |
| **Billing & Insurance** | `Invoice`, `InvoiceItem`, `Payment`, `InsuranceCompany`, `InsuranceClaim` | `Invoice` ➔ `items`, `payments`, `jobCard`, `customer`, `vehicle`; `InsuranceClaim` ➔ `jobCard`, `vehicle`, `customer`, `insuranceCompany`. |
| **Expenses** | `ExpenseCategory`, `Expense` | `Expense` belongs to `category` (`ExpenseCategory`), `branch`, and `approver` (`User`). |

---

## 8. APIs, Automation & Integrations

- **REST / JSON AJAX Endpoints (in `routes/web.php`):**
  - `GET /vehicles/search?q=...` (`vehicles.search`): Returns JSON list of matching vehicles with owner, fuel type, and odometer.
  - `GET /vehicles/get-models?brand_id=...` (`vehicles.get-models`): Returns JSON models for a selected brand.
  - `GET /vehicles/by-customer/{customerId}` (`vehicles.by-customer`): Returns JSON vehicles owned by a customer.
  - `POST /customers/quick` (`customers.quick`): Returns HTTP `201` JSON `{ success, customer, vehicle, message }` for AJAX requests.
  - `POST /workshop/bays` (`workshop.bays.store`): Returns HTTP `201` JSON `{ success, bay, message }` for AJAX requests.
  - *Note:* There is no `routes/api.php` or Sanctum/Passport token API; all endpoints use session-authenticated `web` routes.
- **Health Check Endpoint:** Built-in Laravel `GET /up` configured in `bootstrap/app.php`.
- **Console Commands (`routes/console.php`):** Only default `php artisan inspire` is defined; no custom scheduled tasks or queued background jobs (`app/Jobs`, `app/Notifications`, `app/Mail` do not exist).
- **Automated Lifecycle Hooks (Synchronous in Services):**
  - `JobCardService`: Auto-toggles `ServiceBay.status` (`occupied` / `available`), auto-generates `gate_pass_number`, and advances `Vehicle.current_odometer` & `last_service_date` on delivery.
  - `InventoryService`: Automatically writes `StockLedger` rows on every part issue, return, PO receipt, and adjustment.
  - `BillingService`: Automatically updates `Customer.outstanding_balance` and `Invoice.payment_status` on invoice creation and payment receipt.

---

## 9. Deployment & Hosting Readiness

### Compatibility with Thrumble Managed Hosting
- **Zero-Config Local/SQLite & Standard LAMP/LEMP Ready:** Ships with `.env.example` pre-configured for `sqlite` (and commented MySQL variables `DB_DATABASE=thrumble_garage`), database-backed sessions, cache, and queues (`SESSION_DRIVER=database`, `CACHE_STORE=database`, `QUEUE_CONNECTION=database`), and `Schema::defaultStringLength(191)` in `AppServiceProvider`.
- **Rich Demo Seeder (`DatabaseSeeder` ➔ `RolePermissionSeeder` + `DemoDataSeeder`):** Seeds 1 company, 2 branches, 4 departments, 5 service bays, 7 roles, 25 permissions, 10 staff/employees, 5 vehicle types, 8 brands, 29 models, 20 customers, 30 vehicles, 6 service categories, 20 services, 5 service packages, 10 suppliers, 49 spare parts across 8 categories with opening `StockLedger` entries, 5 insurance companies, 10 appointments, 15 job cards across lifecycle states with inspections & QC records, 10 repair estimates, 10 GST invoices & payments, 5 insurance claims, 10 service reminders, 5 customer feedback records, and 8 operational expenses.
- **Automated Test Suite (`tests/`):** Includes 2 Unit test files (`GstCalculationTest`, `JobCardTransitionTest`) and 2 Feature test files (`AuthenticationAndRoleAccessTest`, `EndToEndWorkshopFlowTest`). *(Note: `vendor/` is not committed in this workspace checkout, so tests were inspected statically and not executed in this session.)*

### Implementation Notes & Observed Gaps (Verified in Code)
1. **Route-to-Controller Method Mismatches in `routes/web.php`:**
   - `EstimateController` implements `approve()`, `reject()`, and `print()`, whereas `routes/web.php` points `estimates.status` to `updateStatus`, `estimates.convert` to `convertToJobCard`, and `estimates.print` to `printEstimate` (and `estimates/show.blade.php` references `route('estimates.approve')`, which is not registered in `routes/web.php`).
   - `InventoryController` implements `adjust()` and `ledger(SparePart $sparePart)`, whereas `routes/web.php` defines `POST /inventory/{part}/adjust` ➔ `adjustStock` and `GET /inventory/ledger` (missing `{sparePart}` route parameter).
   - `InvoiceController` implements `print()`, whereas `routes/web.php` points `invoices.print` to `printInvoice`.
   - `DashboardController::switchBranch`, `JobCardController::logTime`, and `InsuranceController::updateStatus` are declared in `routes/web.php` without corresponding controller methods.
   - Several `Route::resource()` registrations (`customers`, `vehicles`, `job-cards`, `estimates`, `inventory`, `invoices`) include `edit`/`update`/`destroy`/`show` routes whose methods are partially omitted on the controllers.
2. **Installed vs. Unused Composer Packages:** `barryvdh/laravel-dompdf`, `maatwebsite/excel`, and `livewire/livewire` are listed in `composer.json`, but printing uses HTML `window.print()`, exports use PHP `StreamedResponse` CSV, and UI interactivity uses Alpine.js.
3. **RBAC & Multi-Branch Scoping:** Route-level permission middleware is not applied on `routes/web.php` (access control is currently UI/menu-driven via `User` role helpers), the `customer` role has no portal routes, and controller queries are not globally scoped by `branch_id` (all records display across branches, with `Branch::first()` used as default on creation).
4. **Stubbed / Schema-Only Features:** `CustomerFeedback`, `VehicleOdometerLog`, and `EmployeeSkill` have migrations, models, and seeders without dedicated UI controllers; `GstService` supports `isInterState` IGST, while `BillingService` and `InvoiceController` currently invoke it with default `$isInterState = false` (CGST+SGST); `CrmController::sendReminder()` updates database status without calling an external WhatsApp/SMS API; and `DashboardController` queries `RepairEstimate::where('status', 'pending_approval')` while `EstimateController` creates estimates with `status = 'sent'`.
