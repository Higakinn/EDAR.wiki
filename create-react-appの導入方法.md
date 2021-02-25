1. Dockerfile docker-compose.ymlの作成
Dockerfile
```
# docker-hubからベースのdocker imageをpull
FROM node:12.16.1

# コンテナ内で作業するディレクトリを指定
WORKDIR /usr/src/edar
```
docker-compose.yml
```
version: "3"
services:
  react:
    build:
      context: .
    volumes:
      - ./src/edar/:/usr/src/edar/
      - /usr/src/edar/node_modules
    ports:
      - 3000:3000
```


2. `$ docker-compose up -d --build`でdocker imageをbuildして、コンテナを立ち上げる。

3. `$ docker-compose exec react bash`にてコンテナ内に入る。

4. `# npx create-react-app --template typescript edar`でreactプロジェクトインストール。`--template typescritpt`でtypescriptが使えるプロジェクトを生成。
プロジェクト名は大文字は使えないと怒られたので小文字を使用。

5. コンテナ内にreact appがインストールされる。マウントされているので、ホスト側でもインストールされていることが確認できる。

6. Dockerfileを修正。
```
# docker-hubからベースのdocker imageをpull
FROM node:12.16.1

# コンテナ内で作業するディレクトリを指定
WORKDIR /usr/src/edar

# ローカルファイルを全部作業用ディレクトリにコピー（package.jsonとyarn.lockだけでよい？）
COPY ./src/edar .
# パッケージのインストール(node_modulesの中がインストールされる）
RUN yarn install
# コンテナを起動する際に実行されるコマンド
ENTRYPOINT [ "yarn", "start" ]
```
7. `.env`ファイルを作成し、`CHOKIDAR_USEPOLLING=true`を記述する。
これを記述しないとhot reload（saveするだけで更新される機能）が使えない。

8. `$ docker-compose up -d --build`を実行。
Dockerfileより`$ yarn start`が実行されているので、ローカルサーバーが立ち上がる。

9. [http://localhost:3000](http://localhost:3000)でreactアプリにアクセスができることを確認。