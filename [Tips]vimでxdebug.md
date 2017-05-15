## 前提

* このdotfilesを使っていること
* xdebug入っていること( `php -m | xdebug` で確認)

## 設定

conf.d/xdebug.ini
```
xdebug.remote_autostart=1
xdebug.remote_enable=1
xdebug.remote_handler=dbgp
xdebug.remote_host=localhost
xdebug.remote_port=10000
```

## 使い方

| Key | Description |
|:---:| ----------- |
| F2  | Step Over   |
| F3  | Step In     |
| F4  | Step Out    |
| F5  | Launch      |
| F7  | Quit        |
| F9  | Go to breakpoint |
| F10 | Breakpoint  |
| :VdebugEval [code] / F11 | Show [code] eval in watch window. / F11 turns back. |