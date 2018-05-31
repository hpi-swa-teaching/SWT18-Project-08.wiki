In theory you should be able to install Pheno by simply adding the git project to your squeak. Practically there may pop up some errors. The method shown here should work fine.

1. Open an Workspace in Squeak
2. Type in
```smalltalk
Metacello new
  baseline: 'Pheno';
  repository: 'github://tom95/Pheno:master/packages';
  load: #ALL
```
3. Clone [Pheno](https://github.com/tom95/Pheno) to your PC using an external git tool.
4. Open GitBrowser in Squeak
5. Add the downloaded version of Pheno to your GitBrowser
6. switch `master` in the left coloumn (right click --> switch)
7. Click `PULL`
8. right click the latest version --> `checkout objects`