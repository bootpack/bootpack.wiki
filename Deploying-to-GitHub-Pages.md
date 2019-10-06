After a release branch has been merged into master and a release has been created:
```
git checkout master
npm install
npm run build
echo "dist/" >> .gitignore
git worktree add dist gh-pages
cd dist
git add .
git commit -m "vX.X.X"
git push origin gh-pages
```