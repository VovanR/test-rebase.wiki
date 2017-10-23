Start project
```
mkdir test-rebase
cd $_
git init
echo -e 'Edited in master\nbranch\n' >> README.md
git add README.md
git commit -m 'Init'
git remote add origin git@github.com:VovanR/test-rebase.git
git push -u origin master
```

Start **Feature 1**
```
git checkout -b feature1
echo -e 'Edited in feature\n  * feature 1\n' >> README.md
git commit -am "Feature section with feature"
git push
```
Open [pull request 1](https://github.com/VovanR/test-rebase/pull/1)

Start **Feature 2** (depends by **Feature 1**)
```
git checkout -
git checkout -b feature2
git rebase feature1
echo -e '  * feature 2 (added in feature 2)\n' >> README.md
git commit -am "Update readme with feature 2"
git push
```

Merge [Pull request 1](https://github.com/VovanR/test-rebase/pull/1)
Rebase **Feature 2**
```
git checkout feature2
git remote update
git pull --rebase origin master
git push -f
```
Merge [Pull request 2](https://github.com/VovanR/test-rebase/pull/2)

