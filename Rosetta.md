- Apple では 2006　年から Intel 製のCPUを使用してきたが、2020年から ARM ベースの M1チップを採用したMacをリリースした
  - M1 mac, ARM mac と呼ばれたりする
- Rosetta は現在 ver2 である
  - v1 は 2004年にPowerPCから Intel PC へ移行した際に使用されたもの
  - v2 は 2020年にIntelアーキテクチャから Apple Silicon に移行する際に使用されているもの
- M1 mac からアプリーケーションを開くと、Intel や Universal の種類が確認できる
  - Intel は x86_64 のアーキテクチャのみを持っているもので、Intel プロセッサのみに対応している
  - Universal は x86_64 と　arm64 のアーキテクチャ両方を持っているもの

<img src="https://user-images.githubusercontent.com/19812756/219923528-5fd16d8e-9211-46db-a52c-f859c8db6d50.png" width=300>

- アプリーケーションは arm64 に対応しつつあるが、中には Intel アーキテクチャにしか対応していないものが依然としてある
  - そのときに、x86_64 から arm64 へバイナリを変換してくれるものが「Rosetta2」である 
- ターミナルを Rosetta2 を使いながら開くときは、ターミナル.app の情報を見るから「Rosettaを使用して開く」のチェックボックスをつける
  - Rosetta を使用していると `uname -m` で `x86_64` と表示される

![image](https://user-images.githubusercontent.com/19812756/219925598-3c1daf5c-cee3-4462-99e4-2bf539537e7f.png)

### アーキテクチャの確認
```
$ uname -a
Darwin macmini.local 21.6.0 Darwin Kernel Version 21.6.0: Mon Aug 22 20:20:05 PDT 2022; root:xnu-8020.140.49~2/RELEASE_ARM64_T8101 x86_64
```

### アプリーケーション

- Terminal が 「Rosettaを使用して開く」になっていても、例えば VSCode のようにターミナルを使用するアプリーケーションでもチェックボックスを入れておく必要がある
  - Terminal では動作するのに、VSCode のターミナルでは動作しない、というような問題が生じる場合がある。どちらかに使用しておくこと