### qit pull with with stash and rebase: quickly merge changes from the origin

To pull with rebase the latest changes from the origin, run:
```bash
git stash && git pull --rebase && git stash pop && make clean && qmake && make -j5 all
```