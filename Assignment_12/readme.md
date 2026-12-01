# Assignment 12: Advanced Nmap

## Objective
The goal of this assignment was to perform a comprehensive Nmap scan to discover hidden services on the target machine, specifically looking for a flag located on higher ports.

## Target
- **IP Address:** `192.168.31.236`

## Tools Used
- **Nmap** (Network Mapper)

## Methodology

### 1. Advanced Scanning
To ensure no services were missed, I used a full TCP port scan with aggressive service detection and default scripts:

```bash
sudo nmap -p- -sV -sC -A -T4 192.168.31.236
