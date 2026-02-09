# Automated Platform Surveillance System

## 📌 Overview

The Automated Platform Surveillance System is a Python-based system monitoring and automation tool designed to continuously track system performance and process activities. The application periodically collects system statistics, generates detailed log reports, and stores them for administrative monitoring and analysis.

The tool provides real-time insights into CPU usage, RAM utilization, disk usage, network activity, and running processes, making it useful for system administrators, developers, and IT support teams.

---

## 🚀 Features

* Real-time CPU monitoring
* RAM utilization tracking
* Disk usage analysis for all partitions
* Network statistics monitoring
* Running process surveillance
* Process CPU and Memory usage tracking
* Automated log generation with timestamps
* Scheduled execution using automation scripting
* Command-line based monitoring utility
* Detailed system reporting for analysis

---

## 🛠️ Tech Stack

* Python
* psutil
* OS Module
* Schedule Library
* Time Module
* Automation Scripting

---

## 📂 Project Structure

```text
Automated-Platform-Surveillance-System/
│
├── PlatformSurveillance.py
├── SurveillanceLogs/
│   ├── YK_2026-02-07_21-00-00.log
│   ├── YK_2026-02-07_21-05-00.log
│   └── ...
│
├── README.md
├── LICENSE
└── requirements.txt
```

---

## ⚙️ Working Process

At a fixed interval (for example, every 5 minutes), the application automatically:

1. Creates a log directory if it does not exist.
2. Generates a timestamp-based log file.
3. Collects system performance information.
4. Collects running process details.
5. Stores the information in a log file.
6. Repeats the process continuously until terminated.

---

## 📊 System Monitoring Features

### CPU Monitoring

Tracks overall CPU utilization percentage.

```python
psutil.cpu_percent()
```

### RAM Monitoring

Tracks current memory utilization.

```python
memory = psutil.virtual_memory()
memory.percent
```

### Disk Monitoring

Scans all available partitions and records usage statistics.

```python
for partition in psutil.disk_partitions():
    usage = psutil.disk_usage(partition.mountpoint)
```

### Network Monitoring

Tracks total data sent and received.

```python
network = psutil.net_io_counters()
```

Metrics Collected:

* Bytes Sent
* Bytes Received

---

## 🔍 Process Surveillance

The application scans all active processes and collects:

* Process ID (PID)
* Process Name
* Username
* Process Status
* Process Start Time
* CPU Utilization Percentage
* Memory Utilization Percentage

Example:

```python
info = proc.as_dict(
    attrs=[
        "pid",
        "name",
        "username",
        "status",
        "create_time"
    ]
)
```

---

## 📝 Sample Log Report

```text
--------------------------------------------------
---- YK Platform Surveillance System -----
Log Created At : Tue Feb 09 12:00:00 2026
--------------------------------------------------

SYSTEM REPORT

CPU Usage : 18 %

RAM Usage : 54 %

Disk Usage

C:\ -> 67 % used
D:\ -> 43 % used

Network Statistics

Sent : 210.45 MB
Received : 510.72 MB

--------------------------------------------------

PROCESS REPORT

PID : 2340
Name : chrome.exe
User : YK
Status : running
CPU % : 4.3
Memory % : 2.1

--------------------------------------------------
```

---

## ⏰ Scheduling Automation

The Schedule library is used to automate monitoring.

Example:

```python
schedule.every(5).minutes.do(
    CreateLog,
    "SurveillanceLogs"
)
```

This will generate a new surveillance report every 5 minutes.

---

## ▶️ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/Automated-Platform-Surveillance-System.git
cd Automated-Platform-Surveillance-System
```

### Install Dependencies

```bash
pip install psutil schedule
```

---

## ▶️ Usage

### Display Help

```bash
python PlatformSurveillance.py --h
```

### Display Usage

```bash
python PlatformSurveillance.py --u
```

### Run Monitoring

```bash
python PlatformSurveillance.py 5 SurveillanceLogs
```

Where:

| Parameter        | Description                       |
| ---------------- | --------------------------------- |
| 5                | Time interval in minutes          |
| SurveillanceLogs | Directory to store generated logs |

---

## 📁 Generated Log Files

Example:

```text
SurveillanceLogs/

YK_2026-02-09_10-00-00.log
YK_2026-02-09_10-05-00.log
YK_2026-02-09_10-10-00.log
```

Each log contains:

* System Performance Snapshot
* CPU Usage
* RAM Usage
* Disk Usage
* Network Statistics
* Complete Process Report

---

## 🎯 Use Cases

* Server Monitoring
* System Administration
* Infrastructure Surveillance
* Performance Analysis
* Resource Utilization Tracking
* Process Monitoring
* Automated Health Checks
* IT Support Operations

---

## 📈 Future Enhancements

* Email-based report delivery
* Real-time dashboard using Flask
* Web-based monitoring interface
* Alert generation for high CPU/RAM usage
* Database storage for historical logs
* Graphical performance analytics
* Docker container support

---

## 👨‍💻 Author

**YK**

Developed as a Python Automation Project demonstrating:

* System Monitoring
* Process Surveillance
* Task Scheduling
* Logging Mechanisms
* Automation Scripting
* Performance Analysis
* System Administration Utilities

---

## 📄 License

This project is licensed under the MIT License.
