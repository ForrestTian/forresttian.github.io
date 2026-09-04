# if I update my html, update the website with via git push,

git status
git add index.html
git commit -m "Update personal website"
git push


#If you also changed images or other files:

git status
git add .
git commit -m "Update personal website"
git pull --rebase origin main
git push origin main
