1. Beide Branches lokal updaten und in den `master` wechseln
```
git checkout bugfix
git pull
git checkout master
git pull
```
2. Lokal mergen, und dabei ggf. Konflikte lösen
```
git merge bugfix -m "Merge branch 'bugfix'"
```
3. In den `temp`-Branch pushen
```
git push origin master:temp
```
4. Abwarten bis beim [`temp`-Branch](https://github.com/redaxo/redaxo/tree/temp) der grüne Haken beim Merge-Commit erscheint
5. In den `master`-Branch pushen
```
git push origin master
```