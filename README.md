# Recon-Automation-Wrapper-

import subprocess 
import sys  

domain = input("Enter domain: " ) 

commands = {
    "WHOIS" ["nslookup", domain], 
    "DNS Lookup" ["nslookup", domain],
    "Traceroute":["tracert"if sys.platform == "win32" else "traceroute", domain], 
    }

for name, cmd in commands.items():
    print(f"\n === {name} ===")
    try: 
        output = subprocess.check_output(cmd, stderr=subprocess.STOUT, text=True)
        print(output)
    except Exception as e: 
        print(f"Error running {name}: {e}")
