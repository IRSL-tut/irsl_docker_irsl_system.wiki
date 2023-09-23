# ブラウザから使う

## 準備
- Docker (linux, windows-wsl) または docker-destkop (windows) のインストール
- docker compose 用のファイルのダウンロード（使っているシステムに応じたファイルをダウンロードしてください）
  - Linux, Windows-WSL
    - https://github.com/IRSL-tut/irsl_docker_irsl_system/raw/main/files/docker-compose-linux.yaml
  - Linux with GPU(nvidia and using nvidia-docker)
    - https://github.com/IRSL-tut/irsl_docker_irsl_system/raw/main/files/docker-compose-linux-gpu.yaml
  - Windows(Docker-desktop)
    - https://github.com/IRSL-tut/irsl_docker_irsl_system/raw/main/files/docker-compose-win.yaml

## 実行方法

ターミナル（コマンドプロンプト）にて、ダウンロードしてきたファイルを使って立ち上げてください。

```bash
docker compose -f <downloaded-compose>.yaml [ -p name ] up
```

デフォルトでは、以下のアドレスにブラウザでアクセスすると講義と同内容のjupyterと画面表示が使えます。

  - Jupyterへのアクセス
    - http://localhost:8888
  - 画面表示へのアクセス
    - http://localhost:9999/code.html

### パラメータ（環境変数の設定）
  - USER_DIR=~/docker_userdir
  - DOCKER_USER  = 0 # not working on windows(docker-desktop)
  - DOCKER_GROUP = 0 # not working on windows(docker-desktop)
  - VNC_PORT     = 9999 # port number of browser_vnc
  - JUPYTER_PORT = 8888 # port number of jupyter
  - JUPYTER_TOKEN = ''  # token (password) to login jupyter
  - DOCKER_DISPLAY = 10 #internal use
  - VGL_DISPLAY    = ${DISPLAY} #GPU only
  - REPO=irslrepo/

環境変数を設定することでポート等の設定を変更することができます。

以下が例となります。

- Example
  - VNCのポートを変更する

```bash
VNC_PORT=11111 docker compose -f <downloaded-compose>.yaml [ -p name ] up
```

### Tips

- GPUを使う場合

以下のように、Xサーバーへのルートのローカルユーザーのアクセスを許可する必要があります。

```bash
xhost +si:localuser:root
```

# ローカルマシンでの実行(Linux, Windows-wsl)
## 準備
```
git clone https://github.com/IRSL-tut/irsl_docker_irsl_system.git
cds irsl_docker_irsl_system
```

## 実行方法

以下のスクリプトを実行する

```
./run.sh --hub [OPTIONS] [ choreonoid (-- args) | assembler | jypyter | choreonoid-console | python (-- args) | ipython (-- args) ] [ -- args ]
```

### コマンド

以下のコマンドが使用できる

|コマンド|説明|
|:---:|:---|
|choreonoid|choreonoidの実行|
|assembler|RobotAssemblerの実行|
|jupyter|jupyter labの実行(ブラウザから使うと同等のjupyterへの接続ができる)|
|choreonoid-console|consoleが繋がったchoreonoidの実行|
|python|pythonの実行|
|ipython|ipythonの実行|

- **Note**

上記コマンド以外は、```--``` の後に渡すコマンドがそのまま `docker run` に渡されます。

例えば、以下でインタラクティブなbashが立ち上がります。

```
./run.sh -it -- bash
```


### オプション(OPTIONS)

以下のオプションが使用できる

| オプション | （ロング）| 説明 |
|:---:|:---:|:--- |
|-D | --devel | development イメージを使う |
|-G | --no-gpu | GPUを使用しない |
|-H | --hub | docker hub のイメージを使う |
|-N | --name | containerの名前を付ける |
|-U | --user | ホストマシンのユーザーを使う |
|-j | --jupyter-dir | jupyterで使うディレクトリ指定 |
|-p | --port | jupyterのポート番号 |
|-v | --verbose | |
|-w | --workspace | マウントされるディレクトリの指定 |
|-it | | -it オプションを付ける(bashの立ち上げ等に有効) |
| |--pull | 開始前にイメージをpullする |
| |--help | ヘルプの表示 |

- defaultで使用するイメージ(ローカルでのイメージビルドが必要)
```
repo.irsl.eiiris.tut.ac.jp/irsl_system:noetic
```
- --develオプション時
```
repo.irsl.eiiris.tut.ac.jp/irsl_system_devel:noetic
```
- --hubオプション時(DockerHubからイメージをpullできます)
```
irslrepo/irsl_system:noetic
```
