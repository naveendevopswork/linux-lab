# Production Incident: MongoDB Terminated by Linux OOM Killer

## 1. Incident Summary

MongoDB unexpectedly stopped running on the UAT server.

During investigation, it was identified that the Linux kernel OOM (Out Of Memory) killer terminated the MongoDB process due to memory pressure.

Multiple application environments and services were running simultaneously.

## 2. Environment Details

- Environment: UAT/Staging/Demo
- Operating System: Linux
- Database: MongoDB
- Other Services: Java, MariaDB, RabbitMQ, Apache HTTPD
- Application Environments: X/Y UAT, Staging and Demo

## 3. Initial Observations

- MongoDB service unexpectedly stopped.
- Kernel logs indicated that the OOM killer terminated the MongoDB process.
- Multiple Java application services were running simultaneously.
- Memory consumption across application services required investigation.
- Server memory and process utilization were collected for further analysis.

## 4. Memory Utilization Analysis

The following command was used to check overall server memory:

```bash
free -h
```

Sample memory output:

| Memory Metric | Usage |
|---|---:|
| Total RAM | 125 GB |
| Used RAM | 74 GB |
| Free RAM | 16 GB |
| Buff/Cache | 34 GB |
| Available RAM | 50 GB |
| Total Swap | 19 GB |
| Used Swap | 4 GB |

## 5. Linux Troubleshooting Commands

### Identify High Memory-Consuming Processes

```bash
ps aux --sort=-%mem | head -10
```

### Check Specific Process Memory

```bash
ps -p <PID> -o pid,%mem,rss,vsz,cmd
```

### Monitor Memory Utilization

```bash
vmstat 1 5
```

### Check Kernel OOM Logs

```bash
dmesg -T | grep -i -E 'oom|killed process|out of memory'
```

Alternative:

```bash
journalctl -k | grep -i -E 'oom|killed process'
```

## 6. Java Memory Configuration Review

Java heap configurations should be reviewed across all running Java services.

| JVM Parameter | Description |
|---|---|
| -Xms | Initial heap size |
| -Xmx | Maximum heap size |
| -Xss | Per-thread stack size |

Check JVM configuration:

```bash
jcmd <PID> VM.flags
```

Check Java process memory:

```bash
ps -p <PID> -o pid,%mem,rss,vsz,nlwp,cmd
```

The combined maximum heap allocation of all Java services should be considered along with native memory, thread stacks, database memory and operating system requirements.

## 7. Possible Contributing Factors

- Multiple Java services running simultaneously.
- Potentially excessive JVM heap allocation.
- Concurrent execution of multiple application environments.
- Memory consumption by MongoDB, MariaDB and RabbitMQ.
- Native memory and Java thread-stack consumption.
- Overall server memory pressure.

These are possible contributing factors and require further investigation before confirming the root cause.

## 8. Technical Conclusion

MongoDB was terminated by the Linux kernel OOM killer during a memory-pressure event.

The combined memory consumption of multiple application services may have contributed to the incident.

Java services' initial and maximum heap configurations (-Xms and -Xmx) need to be reviewed to identify whether excessive heap allocation contributed to the overall memory pressure.

Further analysis of JVM configurations, process memory utilization and historical system memory data is required to establish the exact root cause.

## 9. Preventive Actions

1. Review JVM -Xms and -Xmx configurations for all Java services.
2. Monitor memory consumption of MongoDB and Java processes.
3. Review the number of application environments running simultaneously.
4. Configure memory utilization alerts.
5. Monitor server memory and swap utilization.
6. Collect historical memory utilization data for future analysis.
7. Coordinate with the Development team for JVM memory configuration review.

## 10. Sample Memory Monitoring Alert Script

The following Bash script checks server memory utilization and generates Nagios-compatible alert status codes.

File: `check_memory.sh`

```bash
#!/bin/bash

WARNING=80
CRITICAL=90

MEMORY_USAGE=$(free | awk '/Mem:/ {printf "%.0f", ($3/$2)*100}')

if [ "$MEMORY_USAGE" -ge "$CRITICAL" ]; then
    echo "CRITICAL - Memory usage is ${MEMORY_USAGE}%"
    exit 2

elif [ "$MEMORY_USAGE" -ge "$WARNING" ]; then
    echo "WARNING - Memory usage is ${MEMORY_USAGE}%"
    exit 1

else
    echo "OK - Memory usage is ${MEMORY_USAGE}%"
    exit 0
fi
```
### Sample Output

```text
OK - Memory usage is 65%
```

```text
WARNING - Memory usage is 85%
```

```text
CRITICAL - Memory usage is 92%
```

### Nagios Core Monitoring Configuration

Configured a memory utilization alert in Nagios Core using a memory-check plugin to monitor application server memory utilization.

- Warning threshold: 80%
- Critical threshold: 90%
- Monitoring status: OK / WARNING / CRITICAL
- Nagios Core is installed on a separate monitoring server.

Nagios monitoring is configured to identify high memory utilization and generate alerts when the defined thresholds are exceeded.

