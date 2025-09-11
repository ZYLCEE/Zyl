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
git config user.name "Zylcee"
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
git commit -m "Updated Education.txt and Readme.txt in Branch2"
git checkout master
git checkout -b Dalagon_B3
nano Background.txt
rm Test.py
nano Readme.txt
git add .
git commit -m "Updated Background.txt, Readme.txt, and removed Test.py in Branch3"
git checkout master
git checkout -b Dalagon_B4
rm Test.py
nano Readme.txt
git add .
git commit -m "All commands added and Test.py remove in Branch4"
git remote add origin https://github,com/ZYLCEE/Zyl.git
git push -u origin master
git push -u origin Dalagon_B1
git push -u origin Dalagon_B2
git push -u origin Dalagon_B3
git push -u origin Dalagon_B4
