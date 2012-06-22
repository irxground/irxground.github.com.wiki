# HTML 5
HTML5がバズワード化しそうなので、自分の中でまとめる

## HTML parser

**valid** でないHTMLをどのようにパースするか定めた。
これにより間違ったHTMLであってもブラウザ間での差異が（ある程度）なくなる。

## HTML Forms
`<form>`要素がかなり強化された。
例えば`<input type=number>`で数値用入力欄になる。
`<input name=id required>`など、validationもかなり強化され、クライアント側でのチェックが容易になった。

## HTML Semantics
`<section>`要素や`<article>`要素など文書の意味をタグに持たせられるようになった。
`<section>`により、`<h1>`と`<h2>`を使い分けなくてもよくなったのがかなり大きい。（特にブログなどで）
`<header>`, `<nav>`, `<aside>`などは間違った内容を紹介している記事が多いので注意。

さらに、HTML5の外だが、[microformats](http://microformats.org/), [schema.org](http://schema.org/) などの利用により
これは「人」である「イベント」である、などといった情報を埋め込めるようになった。

## CSS3
CSS3は完全にHTML5の仕様外だが、「HTML5」という語が新技術という意味で使われる際には含まれる。
CSS3は各機能がモジュールとして分けられ、それぞれで仕様策定を進めているのが素晴らしい。
世の中ではHTML要素の回転などがもてはやされているが、それ以外にもいろいろたくさんある。

## Javascript
HTML5がFlashに置き換わるといっているのはだいたいここらへんの技術。
それほど詳しくないので詳細はそのうち

## 参考

- [HTML5 タグリファレンス](http://www.html5.jp/tag/index.html)
- [HTML5 Specification](http://www.w3.org/TR/html5/)
- [WAI-ARIA intro](http://www.w3.org/WAI/intro/aria)
- [WAI-ARIA](http://www.w3.org/TR/wai-aria/)
- [HTML5 WAI-ARIA](http://www.w3.org/TR/html5/wai-aria.html) -- 要素の属性の値の初期値の定義




