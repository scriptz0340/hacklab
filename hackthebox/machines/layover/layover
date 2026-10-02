#!/bin/bash

# Colors
CYAN='\033[1;36m'
WHITE='\033[1;37m'
GREEN='\033[1;32m'
YELLOW='\033[1;33m'
RED='\033[1;31m'
RESET='\033[0m'

clear

echo -e "${CYAN}"
cat <<'EOF'
██╗      █████╗ ██╗   ██╗ ██████╗ ██╗   ██╗███████╗██████╗
██║     ██╔══██╗╚██╗ ██╔╝██╔═══██╗██║   ██║██╔════╝██╔══██╗
██║     ███████║ ╚████╔╝ ██║   ██║██║   ██║█████╗  ██████╔╝
██║     ██╔══██║  ╚██╔╝  ██║   ██║╚██╗ ██╔╝██╔══╝  ██╔══██╗
███████╗██║  ██║   ██║   ╚██████╔╝ ╚████╔╝ ███████╗██║  ██║
╚══════╝╚═╝  ╚═╝   ╚═╝    ╚═════╝   ╚═══╝  ╚══════╝╚═╝  ╚═╝
EOF

echo -e "${WHITE}                    [ HTB • LAYOVER ]${RESET}"
echo -e "${CYAN}                    [    exploit    ]${RESET}"
echo

echo -e "${GREEN}[+] Targeting Layover...${RESET}"
echo -e "${YELLOW}[*] Initializing...${RESET}"

# script starts
username1="contractor"
password1="Contractor2026!"

ip="10.129.153.206"

echo -e "${YELLOW}[*] Scanning ports. This may take a while...${RESET}"
#nmap -vvv -p- $ip > layover.portscan
#nmap -sC -sV $ip -p 3389 >> layover.portscan 
echo -e "${GREEN}[+] Results stored in layover.portscan! ${RESET}"

echo -e "${YELLOW}[*] Attempting RDP connection... ${RESET}"
if xfreerdp /v:"$ip":3389 /u:"$username1" /p:"$password1"; then
	echo -e "${GREEN}[+] Connection successful! ${RESET}"
else
	echo -e "${RED}[+] Connection failed! ${RESET}"
fi
