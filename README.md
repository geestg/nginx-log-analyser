# Nginx Log Analyser

This project is a solution to the roadmap.sh challenge:
https://roadmap.sh/projects/nginx-log-analyser

It reads an Nginx access log file and outputs:
- Top 5 IP addresses
- Top 5 requested paths
- Top 5 status codes
- Top 5 user agents

## How to Run

1. Place `access.log` in the same folder as `analyze.sh`.
2. Make the script executable:
   chmod +x analyze.sh
3. Run it:
   ./analyze.sh

## Requirements
This project uses:
- awk
- sort
- uniq
- head
