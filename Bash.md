# bash cheat sheet

## おまじない

* `set -e`すると、コマンドが失敗した時にスクリプト全体が失敗する。
* `set -x`すると、実行したコマンドが表示される。（Windowsみたい）
    * `PS4="\e[31m+\e[0m"`すると色がついてわかりやすい


## 外部ファイルを実行

```sh
# 子プロセスで実行
bash target.sh
# 同じプロセスで実行
. target.sh
```

## 実行結果を利用

```sh
files=`ls`
files=$(ls)
```

## フロー

### if

形式は以下
```sh
if some_cmd; then
  cmd_1
  cmd_2
else
  cmd_3
  cmd_4
fi;
```
`some_cmd`実行後のステータスコードが０なら then、それ以外なら elseになる。

if文のために `[`コマンドが用意されている。

```sh
[ -d "$dir_path" ]    # ディレクトリが存在する
[ -f "$file_path" ]   # ファイルが存在する
[ -z "$str" ]         # strに何もないか空文字列
[ -n "$str" ]         # -z の反対
```

## color
`\e[31m`により色が赤くなり、`\e[0m`で元に戻る。

```sh
echo "This is \e[31mdanger\e[0m task"
```
