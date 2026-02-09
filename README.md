**# digital-rupee-cbdc
Permissioned CBDC simulation using R3 Corda
**Part 1 – Create the Repository on GitHub (Browser)

Open this link in your browser:
👉 https://github.com/new

Fill:

Owner: kiranfocuz

Repository name: digital-rupee-cbdc

Description: Permissioned CBDC simulation using R3 Corda

Select Public

✅ Check Add a README file (important for easy clone)

Click Create repository

Now your repo exists at:
👉 https://github.com/kiranfocuz/digital-rupee-cbdc

Part 2 – Download (Clone) the Repo to Your WSL

In your WSL terminal:

cd ~
git clone https://github.com/kiranfocuz/digital-rupee-cbdc.git


Enter the folder:

cd digital-rupee-cbdc
ls


You should see:

README.md

Part 3 – Copy Your Existing Project Into This Repo

Your project is here:

~/corda-projects/digital-rupee


Copy everything into the new repo:

cp -r ~/corda-projects/digital-rupee/* ~/digital-rupee-cbdc/
cd ~/digital-rupee-cbdc

Part 4 – Add .gitignore (Critical for Corda)
nano .gitignore


Paste:

.gradle/
build/
!gradle/wrapper/gradle-wrapper.jar

build/nodes/
*.log
*.pem
*.jks
persistence.mv.db
persistence.trace.db
corda.jar

.idea/
*.iml
*.jar
.DS_Store


Save.

Part 5 – Push Your Project to GitHub
git add .
git commit -m "Initial commit: Digital Rupee CBDC on Corda"
git push

Final Result

Your project is now:

🌍 Live on GitHub
https://github.com/kiranfocuz/digital-rupee-cbdc

📥 Downloaded locally at
~/digital-rupee-cbdc

Pro Tip (Professional)

From now on, whenever you change code:

git add .
git commit -m "Explain what you changed"
git push


That’s it — you now have a real open-source blockchain project under your name.
