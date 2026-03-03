# KasirKita - Android Cashier Application Specification

## 1. Project Overview

**Project Name:** KasirKita (KasirKita - MSME Cashier)
**Project Type:** Native Android Application
**Core Functionality:** A lightweight, offline-first cashier application for MSMEs (UMKM) with local database storage, cloud sync options, and comprehensive sales reporting.

## 2. Technology Stack & Choices

### Framework & Language
- **Language:** Kotlin 1.9.x
- **Min SDK:** 24 (Android 7.0)
- **Target SDK:** 34 (Android 14)
- **Compile SDK:** 34

### Key Libraries/Dependencies
- **UI:** Material Design 3, Jetpack Compose
- **Database:** Room (SQLite)
- **Dependency Injection:** Hilt
- **Async:** Kotlin Coroutines + Flow
- **Navigation:** Jetpack Navigation Compose
- **Image Loading:** Coil
- **Charts:** MPAndroidChart (Compose wrapper)
- **PDF Generation:** iText/Android PDF
- **Excel Export:** Apache POI
- **Bluetooth:** Android Bluetooth API
- **Share:** Android Share Intent
- **Date/Time:** Java Time API

### State Management
- MVVM with StateFlow/SharedFlow
- Repository pattern for data layer
- Use Cases for business logic

### Architecture Pattern
- Clean Architecture (Presentation → Domain → Data)
- Single Activity with Compose Navigation

## 3. Feature List

### Dashboard (Home)
- Total sales today (amount)
- Total transactions count
- Gross profit calculation
- Best-selling products list (top 5)
- Quick stats cards

### Cashier/POS
- Scan product barcode (camera)
- Manual product search/input
- Quick product selection
- Shopping cart management
- Add/remove items
- Quantity adjustment
- Discount application
- Payment methods:
  - Cash (with change calculation)
  - Non-cash (digital payment record)
- Transaction completion with receipt

### Product Management
- Product list with search/filter
- Add new product:
  - Name
  - Category
  - Purchase price (modal)
  - Sale price (harga jual)
  - Current stock
  - Unit (pcs, kg, liter, etc)
  - Product photo (camera/gallery)
- Edit product
- Delete product
- Low stock alerts
- Barcode generation

### Shopping Cart
- Real-time cart display
- Item quantity modification
- Item removal
- Subtotal calculation
- Tax calculation (optional)
- Total calculation
- Clear cart

### Payment & Receipt
- Cash payment with change
- Non-cash payment记录
- Print receipt (Bluetooth)
- Share receipt (WhatsApp)
- PDF receipt generation
- Receipt template customization

### Expense Recording
- Add daily expenses
- Expense categories:
  - Rent
  - Utilities
  - Supplies
  - Employee salary
  - Other
- Edit/Delete expenses
- Expense summary

### Reports
- Profit & Loss (Laporan Laba/Rugi)
- Transaction history
- Date range filters
- Daily recap
- Weekly recap
- Monthly recap
- Sales graphs (bar/line charts)
- Export to Excel
- Export to PDF

### Settings
- Store name & info
- Tax rate configuration
- Receipt header/footer
- Currency format
- Cloud sync settings
- Backup to file
- Restore from file
- Data export
- App theme (light/dark)

### Security
- PIN authentication (4-6 digits)
- Auto-lock after inactivity
- Secure data storage

## 4. UI/UX Design Direction

### Overall Visual Style
- Material Design 3 (Material You)
- Clean, professional, modern
- Business-friendly aesthetic
- High contrast for readability

### Color Scheme
- Primary: Deep Blue (#1565C0)
- Secondary: Teal (#00897B)
- Accent: Orange (#FF6F00)
- Background: White/Light Gray
- Error: Red (#D32F2F)
- Success: Green (#388E3C)

### Layout Approach
- Bottom Navigation (5 tabs):
  1. Dashboard (Home)
  2. Cashier (POS)
  3. Products
  4. Reports
  5. Settings
- Card-based content
- Floating action buttons for quick actions
- Pull-to-refresh where applicable
- Search bars for filtering

### Typography
- Clear, readable fonts
- Large touch targets (48dp minimum)
- Important numbers prominently displayed

### Navigation Flow
- Splash → PIN Entry → Main (Bottom Nav)
- Modal bottom sheets for quick actions
- Full-screen dialogs for forms
