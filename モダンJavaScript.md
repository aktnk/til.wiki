* DOM:Document Object Model,HTMLなどを解釈し木構造で表現したもの
  * jQuery等ではDOMを直接操作
    ```
    $('ul').append('<li>〇〇</li>');
    ```
* 仮想DOM:JavaScriptのオブジェクトで仮想的に作られたDOM。ReactやVueでは直接DOMを操作せず、JavaScript上で仮想DOMを操作し、差分（変更分のみ）をDOMに反映

* <script>タグによるJavaScriptファイルの読み込みから、Node.jsによるnpm/yarnのパッケージマネージャを使用する形になり、下記のメリットあり
  * 依存関係の解決
  * 公開されているパッケージが利用できる
* npm/yarnの基本動作
  * package.jsonからpackage-lock.json（yarn.lock)が自動生成され、依存関係を解決
  * これらに従い、パッケージのレジストリNPMから、node_modules配下に各モジュールのjsファイル等が配置される
　* node_modulesはNPMから取得できるので、GitHubにあげて管理しない

* ECMAScript:JavaScriptの標準規格、毎年一回発表されそのときの西暦を使いES20**と表記される。なおECMAは欧州電子計算機工業会（European COmputer Manufacturers Association）のこと。ES2015が多くの機能が追加され（Class構文、テンプレート文字列、アローファンクション…）、転換期となった。

* モジュールバンドラーwebpack（最近はviteもある）：開発時は別々のファイルで扱うが、最終的には複数のJavaScript、CSS、imageファイルを１つにまとめて扱う
* トランスパイらBABEL:新しいJavaScriptの記法を古い記法に変換

* SPA:Single Page Application,モダンJavaScriptはSPAが基本。HTMLは1つでJavaScriptで画面を書き換えて実現する方法。従来のようにリクエストしたHTMLを毎回取得するのではなく、最初にHTMLをうけとった後はデータだけもらい表示する。
