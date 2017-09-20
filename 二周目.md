C:\視窗程式electron\wp106a\example\01-hello\a> electron .
開始檔案時的方法
```
const {app, BrowserWindow} = require('electron')
// const electron = require('electron')
// const app = electron.app
// const BrowserWindow = electron.BrowserWindow
function createWindow () {
  var win = new BrowserWindow({width: 800, height: 600})//開出一個寬800、高600的窗口
  win.loadURL('file://' + __dirname + '/index.html')
}

app.on('ready', createWindow)
// 等app載入後開啟createWindow
// app ready 後開啟
```

```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8"> <!--要指定UTF-8不然很容易出現亂碼-->
    <title>Hello World!</title>
  </head>
  <body>
    <h1>Hello World!</h1>
    We are using node <script>document.write(process.versions.node)</script>, <!--process.versions.node取出node的版本-->
    Chrome <script>document.write(process.versions.chrome)</script>,          <!--process.versions.chrome取出chrome的版本-->
    and Electron <script>document.write(process.versions.electron)</script>.  <!--process.versions.electron取出electron的版本-->
  </body>
</html>
```