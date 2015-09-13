# stempad 開発Wiki

## 開発者向け情報
* ソースコンパイルにはnodejs, tsc (TypeScript Compiler), uglify-js(.js最小化のため), make(GNU make) が必要。
* ソースは`src/`以下にある。
* ルートディレクトリで`make`を実行することで、TypeScriptのコンパイルおよびJavascript最小化が実行される。
* 実行可能なデモは`www/`以下に存在する。`make`を実行することで、ここにstempad.min.jsが生成される。
* `www/index.html`をブラウザで起動することで実行できる。
