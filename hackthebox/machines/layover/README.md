# Layover
## season 12 machine #1 

(Im still working on solving this machine so i will continue to update this README and add a writeup)

In this directory are some scripts and a writeup for how i solved the machine

## Usage

1. Simply connect to htb with the seasonal vpn and start the machine. Give it about 5 minutes to boot up. 
2. run the layover script (Bash shell script). This will connect you to another machine through RDP. 
3. Navigate to the terminal of that machine and type sudo -s and enter 'Contractor2026!' as the password when prompted to become root.
4. Run 'nano payload' and copy paste the contents of the payload script and save the file. 
5. Run './payload' and let tcpdump collect data for atleast 2 minutes (dont be alarmed when you see it hanging. It is listening for network traffic. Press CTRL + C to stop the scan and allow the script to continue. 
6. The script will output some credentials along with a URL and an enpoint to use them on.

 
