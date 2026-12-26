# smooth

A lightweight, open-source Windows optimization utility designed to reduce unnecessary background activity, remove unwanted software, and improve your everyday computing experience.

Take control of your system with a clean interface, customizable tweaks, and built-in maintenance tools.

## Features

### System Optimization

- Apply over 40 system tweaks across 7 categories.
- Disable unnecessary background services.
- Reduce telemetry and data collection.
- Optimize system performance and responsiveness.
- Apply recommended optimization presets.
- Revert individual tweaks whenever needed.

### Debloater

- Remove unwanted pre-installed Windows applications.
- Choose which applications to keep or remove.
- Reduce unnecessary background processes.
- Free up system resources.

### System Cleaner

- Remove temporary files.
- Clear Windows Update cache.
- Clean thumbnail and prefetch caches.
- Remove Windows error reports.
- Empty the Recycle Bin.
- Preview available disk space savings before cleaning.

### System Utilities

- System File Checker (SFC).
- Deployment Image Servicing and Management (DISM).
- Disk integrity checks.
- Graphics driver restart.
- Network reset.
- Power plan management.
- Storage Sense management.

### DNS Manager

- Switch between predefined DNS providers.
- Configure custom DNS servers.
- Compare DNS response times.
- View current DNS settings.
- Flush the DNS cache.

### Application Manager

- Browse over 150 applications across multiple categories.
- Install and uninstall applications in batches.
- Manage software using WinGet or Chocolatey.

### Backup & Recovery

- Create system restore points.
- Restore previous system configurations.
- Revert individual optimization tweaks.
- Undo all applied tweaks.

### System Dashboard

- CPU and GPU information.
- Memory usage.
- Storage information.
- Windows version and system details.
- Active optimization statistics.

## Download & Installation

1. Open the **Releases** section of this repository.
2. Select the latest available release.
3. Download the Windows executable file.
4. Launch smooth.
5. Grant administrator permissions when prompted.
6. Create a system restore point before applying optimizations.
7. Select your preferred tweaks and apply them.

## System Requirements

| Requirement | Specification |
|-------------|---------------|
| Operating System | Windows 10 / Windows 11 |
| Platform | Windows only |
| Permissions | Administrator privileges for system changes |
| Internet Connection | Required for online features and application downloads |

## Why smooth?

Windows comes with numerous built-in applications, background services, and optional features that may consume resources unnecessarily.

smooth brings system optimization and maintenance tools together in a single application, making it easier to configure Windows according to your needs.

Whether you use your computer for gaming, productivity, development, or everyday tasks, smooth gives you greater control over your system.

## Frequently Asked Questions

### Is smooth free?

Yes. smooth is free and open source.

### Will smooth improve my performance?

Performance improvements depend on your hardware, existing system configuration, and the optimizations you apply. Results may vary between systems.

### Can I undo changes?

Yes. Applied optimization tweaks can be reverted individually or collectively. You can also use a previously created system restore point.

Deleted files and removed applications may require separate recovery or reinstallation.

### Why does smooth require administrator permissions?

Administrator privileges are required to modify protected system settings, manage Windows services, and create system restore points.

### Does smooth support other operating systems?

No. smooth is designed exclusively for Windows 10 and Windows 11.

### Do I need technical knowledge?

Basic computer knowledge is sufficient for recommended presets. Advanced users can customize individual settings according to their preferences.

## Building from Source

### Prerequisites

- Windows 10 or Windows 11
- Node.js 22 or higher
- pnpm

### Install Dependencies

```bash
pnpm install
```

### Development

```bash
pnpm dev
```

### Production Build

```bash
pnpm build
```

Compiled application files will be available in the `dist` directory.

## Contributing

Contributions are welcome.

You can help improve smooth by:

- Reporting bugs.
- Suggesting new features.
- Adding optimization tweaks.
- Improving the user interface.
- Improving documentation.
- Reviewing and improving existing code.

## Disclaimer

smooth modifies Windows system settings. Some optimizations may affect system stability, application compatibility, or specific Windows features.

Always back up important data and create a system restore point before applying changes.

Use this software at your own risk.

## License

This project is licensed under the Apache License 2.0.

See the LICENSE file for details.
