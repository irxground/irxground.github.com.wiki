## Networkをきれいにするために

### pull --rebase
```
git pull --rebase
```
により、pullしたときにmergeされない。
```
[branch "master"]
    rebase = true
```
とすることでオプションをつけなくても自動的にrebaseされる
