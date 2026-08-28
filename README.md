# NIR Version Viewer

NIR Version Viewer is a Windows-based utility that automates version detection and reporting for NICE Inform Recorder components.

## Features
- Automated version detection across 100+ Recorder components
- Windows Registry scanning
- Extraction of installation paths and system metadata
- Parsing of system uninstall entries
- Automatic detection of installed Recorder components
- Structured reports for auditing and troubleshooting

## Tech Stack
- C#
- .NET Framework 4.8
- Windows Registry

## Workflow
```text
Windows System
      ↓
Registry + Uninstall Entry Scanning
      ↓
Installed Component Detection
      ↓
Version & Metadata Extraction
      ↓
Structured Version Report
```

## Key Outcome
Automated component version identification and reporting, reducing manual effort during auditing and troubleshooting.
