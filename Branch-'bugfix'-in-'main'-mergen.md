1. Beide Branches lokal updaten und in den `main`-Branch wechseln
```
git checkout bugfix
git pull
git checkout main
git pull
```
2. Lokal mergen, und dabei ggf. Konflikte lösen
```
git merge bugfix -m "Merge branch 'bugfix'"
```
3. In den `temp`-Branch pushen
```
git push origin main:temp
```
4. Abwarten bis beim [`temp`-Branch](https://github.com/redaxo/redaxo/tree/temp) der grüne Haken beim Merge-Commit erscheint
5. In den `main`-Branch pushen
```
git push origin main
```