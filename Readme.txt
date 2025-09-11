cd desktop
mkdir Dalagon_IT120_Act1
cd Dalagon_IT120_Act1
touch Profile.txt Education.txt Background.txt Readme.txt Test.py
nano Profile.txt
nano Education.txt
nano Background.txt
nano Test.py
git init
git add .
git config user,name "Zylcee"
git config user.email "zylceedalagon@gmail.com"
git commit -m "Initial commit with base files"
git checkout -b Dalagon_B1
nano Profile.txt
nano Readme.txt
git add .
git commit -m "Updated Profile.txt and Readme.txt in Branch1"
git checkout master
git checkout -b Dalagon_B2
nano Education.txt
nano Readme.txt
git add .
git commit -m "Updated Education.txt and Readme.tx in Branch2"
git checkout master
git checkout -b Dalagon_B3
nano Background.txt
rm Test.py
nano Readme.txt
git add .
git commit -m "Updated Background.txt, Readme.txt, and removed Test.py on Branch3"
