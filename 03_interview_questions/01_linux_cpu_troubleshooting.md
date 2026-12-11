# Linux CPU Troubleshooting – Interview Questions

## 1. Your server CPU suddenly spikes to 100% and your application observed slowness.. How do you identify the root cause?

### Answer

First, I confirm whether it's a real CPU issue or just a temporary spike.

### Step 1: Check CPU utilization

```bash
top
```

- Shows real-time CPU usage.
- `%us` - CPU time spent executing user processes.
- `%sy` - CPU time spent executing kernel operations.
- `%id` - CPU idle time.
- `%wa` - CPU I/O wait time.

If idle is very low, CPU is likely heavily utilized.

### Step 2: Check load average

```bash
uptime
```

- Shows load average for 1, 5 and 15 minutes.
- Identify the number of available logical CPUs:

```bash
nproc
```

Compare load average with the logical CPU count.

If load average is consistently higher than the CPU count, investigate possible CPU scheduling contention and blocked processes.

Note: Load average includes both runnable tasks and tasks in uninterruptible sleep tasks . It does not directly represent CPU utilization.

### Step 3: Identify top CPU-consuming processes

```bash
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head -10
```

- Lists processes sorted by CPU consumption.
- Helps identify the process responsible for high CPU usage.

### Step 4: Interactive process monitoring

```bash
htop
```

Provides a real-time interactive view of CPU, memory and processes.

### Step 5: Further analysis

Check CPU statistics:

```bash
mpstat -P ALL 1 5
```

Check process and system statistics:

```bash
vmstat 1 5
```

Check historical CPU utilization:

```bash
sar -u 1 5
```

Check individual process threads:

```bash
top -H -p <PID>
```

### What I analyze

- Is it application-related (Java, Python, Node.js)?
- Is it expected load due to increased traffic?
- Is a particular process consuming excessive CPU?
- Is there a scheduler or retry mechanism executing continuously?
- Is there a memory or I/O-related issue?

### Real production scenario

One of our Java microservices was consuming excessive CPU resources, resulting in application slowness.

I identified the high CPU-consuming process using Linux monitoring commands and worked with the development team to investigate the application execution logic.

We suspected an issue with scheduler execution and implemented circuit breaker logic as part of the corrective measures.

After deployment, we monitored CPU utilization and application performance to validate the improvement.

### Key point

Always identify the exact CPU-consuming process before taking corrective action. Do not blindly restart services without investigating the root cause.

---

## 2. How do you determine whether CPU is overloaded using load average?

### Answer

First, identify the number of logical CPUs:

```bash
nproc
```

Example:

```text
4
```

Next, check the load average:

```bash
uptime
```

Example:

```text
load average: 12.0, 10.0, 8.0
```

Interpretation:

- 1-minute load average: 12.0
- 5-minute load average: 10.0
- 15-minute load average: 8.0
- Available logical CPUs: 4

The load average is consistently higher than the available logical CPU count.

This indicates sustained high system load and possible CPU scheduling contention.

However, load average also includes tasks waiting for I/O.

Further investigation:

```bash
vmstat 1 5
```

Important columns:

- `r` - Runnable or running processes.
- `b` - Processes in uninterruptible sleep.
- `us` - User CPU utilization.
- `sy` - System CPU utilization.
- `id` - CPU idle percentage.
- `wa` - CPU I/O wait.

Historical analysis:

```bash
sar -u -f /var/log/sa/saXX
```

### Key point

Load average greater than logical CPU count does not automatically mean CPU utilization is 100%. Always correlate it with CPU utilization and process-level statistics.

---

## 3. Important Linux CPU troubleshooting commands

| Command | Purpose |
|---|---|
| `top` | Real-time CPU and memory monitoring |
| `htop` | Interactive process monitoring |
| `uptime` | System load average |
| `nproc` | Available logical CPU count |
| `lscpu` | CPU architecture and configuration |
| `ps` | Process-level CPU consumption |
| `mpstat` | CPU statistics |
| `vmstat` | Process, memory and CPU statistics |
| `sar -u` | CPU utilization and historical statistics |
| `top -H -p PID` | Thread-level CPU monitoring |
| `pidstat -u 1 5` | Process-level CPU statistics |


