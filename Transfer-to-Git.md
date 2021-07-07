#Transfer Docker-File to Git

## First Upload
echo "# SAPDocker" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/langeRhein/SAPDocker.git
git push -u origin master
