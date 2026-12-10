Step 1: Finding the unsafe settings

I reviewed insecure-compose.yaml and searched it line by line for risky settings. It runs the web container in privileged mode, which gives it almost full access to the host. It also runs the app as root, and it writes the database passwords directly in the file.

The database port 3306 is open to the outside, and the web port is open on all network interfaces. There is no read-only filesystem, no dropped capabilities and no no-new-privileges setting. I saved the results in evidence/step1-*.txt and Step1.png

Step 2: Hardening the setup and proving it works
Issues I hit along the way

My first curl failed on port 8000. My .env sets APP_PORT=8080, so I used 8080 and got 200 OK. I also hit errors because I used Linux commands on PowerShell, and because the evidence folder didn't exist yet. I switched to PowerShell commands and created the folder.

Step 3: Scan findings
I judged the three findings by whether they are reachable and whether a fix exists, not only by severity. SYNTHETIC-1 (critical) is reachable by public requests and has a patch, so I decided to fix it now. SYNTHETIC-2 (high) is a build-only compiler. I checked the runtime image with which gcc cc and found no compiler, so I accept it and will recheck if the image changes.

SYNTHETIC-3 (medium) has no patch and unknown reachability, so I investigate it and remove the library if it is unused. For owners, I put Tvisha for each finding. The evidence is in Step3.png and evidence/step3-*.txt

