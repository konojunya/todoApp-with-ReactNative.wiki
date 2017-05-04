今日からtodoappをreact nativeでサクッとつくる。
その備忘録をこのwikiに残していきたいと思います。

言ってしまえば、少し前流行っていたTIL(Today I Learned)と同じようなものだと思ってください。

# What is TIL

[GithubでTILというリポジトリが流行りつつあるのかもしれない。](http://syossan.hateblo.jp/entry/2016/02/16/144305)

これは英語の通り、「今日学んだこと」をリポジトリに残していくといったものです。

毎日やれば、必然的に草もボーボーになります。

# 今日学んだこと

react-nativeは`react-native init <project name>`

で、アプリケーションの雛形をつくることができる。

動かすときは

`react-native run-ios` などとして、それぞれのシュミレータで立ち上げる。

立ち上がったアプリは、cmd+Rで再読み込できるようになっている。

参考にするページとして公式は

[React Native | A framework for building native apps using React](https://facebook.github.io/react-native/)

や、inputなら[TextInput](https://facebook.github.io/react-native/docs/textinput.html)などのようにそれぞれにドキュメントを書いてくれている。

listをつくるときは

```js
const ds = new ListView.DataSource({rowHasChanged: (r1, r2) => r1 !== r2});
```

のようにして

```js
ds.cloneWithRows([...])
```

のようにデータを作る必要があるようだ。

ES6でかいているのでアロー関数をつかって書くことができる。

`AppRegistry`というReactNativeがもっているモジュールで、コンポーネントを登録する。

```js
AppRegistry.registerComponent('todoApp', () => todoApp);
```

今後コンポーネントが増えた際や、Fluxなどを導入する場合はどうすればいいのか。

次回以降調べる必要がある。

他にも、スタイルの付け方はCSSのように書くよりNative的なUIをつくるためのスタイルをつけるようにしたほうがいいのではないか。（なにかフレームワークや、ライブラリがあるのか？）

Material-UIでつくるとWEB感がでてきてしまうので要注意
