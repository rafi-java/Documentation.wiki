https://github.com/rafi-java/Documentation.git

## Create a new repository on the command line
echo "# Documentation" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/rafi-java/Documentation.git
git push -u origin master

## Push an existing repository from the command line
git remote add origin https://github.com/rafi-java/Documentation.git
git push -u origin master

## Import code from another repository
You can initialize this repository with code from a Subversion, Mercurial, or TFS project.