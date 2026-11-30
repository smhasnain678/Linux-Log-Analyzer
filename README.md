# Linux Log Analyzer & Security Monitor

A Bash-based Linux log analysis tool that analyzes authentication and application logs, identifies suspicious login activity, and generates timestamped or custom reports.

## Features

- Analyze Linux authentication log files.
- Count total log entries.
- Detect failed and successful login attempts.
- Display failed login attempts by IP address and username.
- Analyze failed login timestamps.
- Identify suspicious users and IP addresses using a configurable threshold.
- Count INFO, ERROR, and WARNING messages.
- Display error and warning log entries.
- Show recent log activity and the latest log entry.
- Display the most common log messages.
- Generate automatic timestamped reports.
- Save reports to a custom file path.
- Validate command-line arguments and report paths.

## Project Structure

```text
Linux-Log-Analyzer/
├── log_analyzer.sh
├── logs/
│   └── sample_auth.log
├── reports/
├── README.md
└── .gitignore
```

## Requirements

The project uses standard Linux command-line utilities:

- Bash
- awk
- grep
- sort
- uniq
- wc
- tail
- tee

No additional software installation is required on a typical Linux system.

## Installation

Clone the repository:

```bash
git clone git@github.com:smhasnain678/Linux-Log-Analyzer.git
```

Move into the project directory:

```bash
cd Linux-Log-Analyzer
```

Make the script executable:

```bash
chmod +x log_analyzer.sh
```

## Usage

Run with the default sample log:

```bash
./log_analyzer.sh
```

Specify a log file:

```bash
./log_analyzer.sh logs/sample_auth.log
```

Set a custom suspicious activity threshold:

```bash
./log_analyzer.sh --threshold 5
```

Specify a custom report path:

```bash
./log_analyzer.sh --report reports/custom_report.txt
```

Combine options:

```bash
./log_analyzer.sh logs/sample_auth.log --threshold 3 --report reports/security_report.txt
```

Display help:

```bash
./log_analyzer.sh --help
```

## Report Generation

By default, reports are saved in the `reports/` directory with a timestamped filename.

Example:

```text
reports/log_report_2026-11-30_21-30-00.txt
```

You can also specify a custom report filename and directory using `--report`.

## Example Analysis

Using the included sample authentication log, the analyzer identifies:

- Total log entries: 10
- Failed login attempts: 4
- Successful login attempts: 2
- Application errors: 2
- Application warnings: 2
- Suspicious user: root
- Suspicious IP: 192.168.1.20

These values represent the included sample log, not a live server.

## Learning Objectives

This project provides practical experience with:

- Linux command-line tools
- Bash scripting and automation
- Log file analysis
- Text processing with awk and grep
- Command-line argument handling
- Conditional statements and loops
- Linux file permissions
- Report generation
- Git and GitHub version control

## Limitations

- The included sample log is used for demonstration.
- Log parsing is designed around the sample SSH authentication log format.
- The script performs analysis and generates reports; it does not automatically block suspicious IP addresses.
- Results depend on the structure and content of the supplied log file.

## Future Improvements

Possible extensions include:

- Live log monitoring
- Email alerts
- Automated log rotation
- Support for additional log formats

These are future enhancements and are not part of the current project scope.

## Author

**Muhammad Hasnain**

GitHub: [smhasnain678](https://github.com/smhasnain678)

---

*Built as a hands-on Linux and DevOps learning project.*
