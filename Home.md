# MacでDevHubの動作環境を作る
brew を予めインストールしておく

## nodeのインストール
<pre>
  $  brew install node
  $  npm -v
  $  vi ~/.bashrc
  $  source ~/.bashrc
  $  node -v
</pre>

## mongodbのインストール
<pre>
  $ brew install mongodb
  $ ln -sfv /usr/local/opt/mongodb/*.plist ~/Library/LaunchAgents
  $ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mongodb.plist
  $ mongod
</pre>

## DevHubの取得
<pre>
  $ git clone git@github.com:volpe28v/DevHub.git
  $ cd DevHub/
  $ npm install
</pre>

## DevHub の起動
<pre>
  $ node app.js -p 3000 -d devhub_db -t title
</pre>
