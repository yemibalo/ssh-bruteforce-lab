# ssh-bruteforce-lab
Home SOC lab: Simulated SSH brute-force attack using kali and Metasploitable 2, analyzed with Splunk
This project simulates an SSH brute-force attack in a controlled home lab and demonstrates detection using splink. The objective was to generate authentication logs from a simulated attack and analyze them using a SIEM platform.
LAB environment:
-Attacker: Kali Linux
-victim: Metasploitable 2 
-SIEM: Splunk (ubuntu vm)
-Network: Isolated virtual lab network

what was done :
1. Verified SSh service on the target machine.
2. generated multiple failed SSH login attempts from kali linux.
3. captured authentication logs (auth.log).
4. uploaded logs into splunk.
5. Queried failed login attempts: "index=* "failed passweord"
6. Built a dashboard panrl to visualize brute-force activity.

Why legacy SSH Algorithms were required 
Metasploitable 2 is intentionally outdated and runs an old version of openSSH.
Modern linux distributions like kali and ubuntu disable older cryptographic algorithms by default because they are considered insecure. when attempting to connect, the SSH client and server could not agree on a secure algorithm, resulting in connection errors. To successfully connect within this controlled lab environment, i used the "oHostKeyAlgorithms=+ssh-rsa ", "-oKexAlgorithms=+diffie-hellman-group1-sha1". These options temporarily allow deprecated key exchange and host key algorithms required by the legacy SSH server.

OUTCOME: 
This lab demonstrates an end-to-end security workflow: 
Attack simulation - Log Analysis - Detection - Visuaization
Screenshots are available in screenshots folder.

