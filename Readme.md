# The Octopus AI Desktop - POS Application

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/your-org/theoctopus-ai-desktop/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)](https://github.com/your-org/theoctopus-ai-desktop/releases)

## Overview

The Octopus AI Desktop is a powerful, offline-first Point of Sale (POS) desktop application designed for restaurant management. Built with Electron, React, and TypeScript, it provides a comprehensive solution for modern restaurant operations with robust offline support and seamless synchronization.

## Key Features

### 🍽️ **Restaurant Management**

- Complete menu management with category organization
- Dynamic pricing and item availability controls
- Real-time inventory tracking and low-stock alerts
- Multi-location restaurant support

### 💳 **Order Processing**

- Fast and intuitive order creation interface
- Shopping cart with modifiers and special instructions
- Multiple payment methods support
- Order history and tracking

### 🖨️ **Thermal Printer Integration**

- Native USB thermal printer support
- Automatic printer discovery and connection
- Print queue management with retry logic
- Kitchen receipt and customer receipt printing
- Real-time printer status monitoring

### 👥 **Account & User Management**

- Multi-user support with role-based access
- Shift management and tracking
- User authentication and session management
- Account-based permissions

### 📡 **Network & Sync**

- **Offline-first architecture** - continues working without internet
- Automatic background synchronization when online
- Real-time network status monitoring
- Conflict resolution for offline changes
- WebSocket support for live updates

### 🔔 **Notifications**

- Real-time notification system
- In-app notification sidebar
- System tray notifications
- Printer status alerts
- Inventory alerts

### 📊 **Inventory Management**

- Real-time stock level tracking
- Automatic inventory calculations
- Low stock warnings
- Inventory adjustment history

## System Requirements

### Windows

- **OS:** Windows 10 or later (64-bit)
- **RAM:** 4GB minimum, 8GB recommended
- **Disk Space:** 500MB free space
- **Processor:** Intel/AMD dual-core or better

### macOS

- **OS:** macOS 10.13 (High Sierra) or later
- **RAM:** 4GB minimum, 8GB recommended
- **Disk Space:** 500MB free space
- **Processor:** Intel or Apple Silicon (M1/M2)

### Linux

- **OS:** Ubuntu 18.04+, Debian 10+, Fedora 32+, or compatible
- **RAM:** 4GB minimum, 8GB recommended
- **Disk Space:** 500MB free space
- **Processor:** Intel/AMD dual-core or better
- **Architecture:** x64 or ARM64 (including Raspberry Pi)

### Additional Requirements

- **USB:** Required for thermal printer connectivity
- **Internet:** Required for initial setup and synchronization (optional for daily operations)

## Installation

### Windows

1. Download the latest `.exe` installer from the [Releases](https://github.com/your-org/theoctopus-ai-desktop/releases) page
2. Run the installer and follow the setup wizard
3. Launch "The Octopus AI Desktop" from the Start Menu or Desktop shortcut

### macOS

1. Download the latest `.dmg` file from the [Releases](https://github.com/your-org/theoctopus-ai-desktop/releases) page
2. Open the `.dmg` file and drag the application to your Applications folder
3. Launch the application from Applications
4. If prompted about security, go to System Preferences → Security & Privacy and click "Open Anyway"

### Linux (Debian/Ubuntu)

```bash
# Download the .deb package
wget https://github.com/your-org/theoctopus-ai-desktop/releases/download/v1.0.0/theoctopus-ai-desktop_1.0.0_amd64.deb

# Install the package
sudo dpkg -i theoctopus-ai-desktop_1.0.0_amd64.deb

# Install dependencies if needed
sudo apt-get install -f
```

### Raspberry Pi (ARM64)

```bash
# Download the ARM64 .deb package
wget https://github.com/your-org/theoctopus-ai-desktop/releases/download/v1.0.0/theoctopus-ai-desktop_1.0.0_arm64.deb

# Install the package
sudo dpkg -i theoctopus-ai-desktop_1.0.0_arm64.deb

# Install dependencies if needed
sudo apt-get install -f
```

## First-Time Setup

1. **Launch the Application**

   - Open The Octopus AI Desktop from your applications menu

2. **Login**

   - Enter your restaurant credentials provided by your administrator
   - The app will sync your restaurant data, menu, and inventory

3. **Configure Printer (Optional)**

   - Navigate to Settings → Printer Settings
   - Connect your thermal printer via USB
   - The app will automatically detect compatible printers
   - Test the connection with a test print

4. **Start Using**
   - You're ready to start taking orders!
   - The app works offline automatically if internet is unavailable

## Usage Guide

### Taking Orders

1. Click "New Order" or navigate to the POS interface
2. Select menu items from categories
3. Add modifiers or special instructions as needed
4. Review the shopping cart
5. Process payment and print receipt

### Managing Inventory

1. Navigate to Inventory section
2. View current stock levels with color-coded status
3. Adjust inventory quantities as needed
4. Set up low-stock alerts

### Printing Receipts

- **Customer Receipts:** Automatically printed after order completion
- **Kitchen Receipts:** Sent to kitchen printer for order preparation
- **Reprints:** Access order history to reprint any receipt
- **Test Prints:** Use Settings → Printer Settings to test printer connection

### Working Offline

The application is designed to work seamlessly offline:

- All orders can be created and processed without internet
- Data is stored locally and encrypted
- When internet returns, data syncs automatically in the background
- A network status indicator shows your connection state

## Updates

The application includes an automatic update system:

- Updates are checked automatically on startup
- You'll be notified when a new version is available
- Updates download in the background
- Restart the app to apply updates when ready

To manually check for updates:

- Navigate to Help → Check for Updates

## Printer Compatibility

### Supported Printers

- ESC/POS compatible thermal printers
- USB connected printers (USB CDC, USB HID)
- 58mm and 80mm paper width support

### Tested Printer Brands

- Epson TM series
- Star Micronics
- Citizen CT-S series
- Bixolon
- Xprinter
- Most generic ESC/POS thermal printers

### Setup Requirements

- USB connection (Bluetooth and network printers not currently supported)
- Driver installation may be required on some systems
- Administrator/root permissions may be needed for initial USB access

## Troubleshooting

### Printer Not Detected

1. Ensure printer is powered on and connected via USB
2. Check if printer drivers are installed
3. Try unplugging and reconnecting the USB cable
4. Restart the application
5. On Linux, ensure your user has permissions: `sudo usermod -a -G lp $USER`

### Connection Issues

1. Check your internet connection
2. Verify firewall settings allow the application
3. The app will continue working offline - data syncs when connection returns

### Login Problems

1. Verify your username and password
2. Ensure you have an active internet connection for initial login
3. Contact your restaurant administrator to reset credentials

### Sync Issues

1. Check network status indicator in the app
2. Ensure sufficient disk space for local storage
3. Check Settings → Sync Status for detailed information
4. Manual sync can be triggered from Settings

### Performance Issues

1. Ensure system meets minimum requirements
2. Clear old order history if database is large
3. Check for available updates
4. Restart the application

## Data & Security

### Local Data Storage

- All data is stored locally in encrypted format
- Sensitive information like credentials are securely stored
- Order history and inventory maintained locally
- Automatic backup on sync

### Privacy

- No telemetry or usage tracking
- Data only syncs with your configured restaurant server
- Offline functionality ensures no data loss

### Backup

- Data automatically backed up to server during sync
- Local data retained even after uninstall (can be manually removed)
- Export functionality available for manual backups

## Support

### Documentation

- Full documentation: [https://docs.theoctopusai.com](https://docs.theoctopusai.com)
- Video tutorials: [https://tutorials.theoctopusai.com](https://tutorials.theoctopusai.com)

### Getting Help

- **Email Support:** support@theoctopusai.com
- **Technical Issues:** Create an issue on GitHub
- **Feature Requests:** Submit via GitHub Issues or email

### Enterprise Support

For enterprise customers with dedicated support contracts:

- **Phone Support:** Available during business hours
- **Priority Response:** 24-hour response time
- **On-site Setup:** Available in select regions

## Release Notes

### Version 1.0.0 (Latest)

#### Features

- Complete POS interface with intuitive design
- Offline-first architecture with automatic sync
- USB thermal printer support with auto-discovery
- Real-time inventory tracking and alerts
- Multi-user account management with permissions
- Shopping cart with modifiers and customizations
- Network status monitoring and notifications
- Order history and reprint functionality
- Restaurant and menu management
- Shift tracking and reporting

#### Technical

- Built with Electron, React, and TypeScript
- Native USB device support
- Local SQLite database for offline storage
- WebSocket integration for real-time updates
- Automatic update system
- Cross-platform compatibility (Windows, macOS, Linux, Raspberry Pi)

## Known Issues

- Bluetooth and network printers not yet supported (USB only)
- Some printer models may require manual driver installation
- macOS first launch may require security permission approval
- Linux USB permissions need manual configuration on some distributions

## Roadmap

### Upcoming Features

- Bluetooth printer support
- Network printer (WiFi/Ethernet) support
- Advanced reporting and analytics
- Customer display support
- Multi-language support
- Kitchen display system (KDS) integration
- Table management for dine-in restaurants
- Split bill functionality
- Gift card and loyalty program integration

## License

Copyright © 2026 Quantylisis Consulting. All rights reserved.

This software is proprietary and confidential. Unauthorized copying, distribution, or modification is strictly prohibited.

## Credits

**Developed by:** Quantylisis Consulting  
**Technology Stack:** Electron, React, TypeScript, Vite  
**Printer Integration:** ESC/POS Protocol

---

For more information, visit [https://theoctopusai.com](https://theoctopusai.com)
