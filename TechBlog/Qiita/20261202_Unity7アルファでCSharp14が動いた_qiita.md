---
title: 'Unity 7 アルファ実測。書き換えなしで最大 18 倍、C# 14 で書けば GC もゼロ'
tags:
  - Unity
  - CSharp
  - dotnet
  - CoreCLR
  - Unity7
private: true
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: false
---

Unity 7 のアルファで、Unity の C# がついに .NET 10 と C# 14 で動くようになりました。これはうれしい！ エディタと PC 向けのプレイヤーは、長く使われてきた Mono から、.NET 本家のランタイムである CoreCLR に変わります。

手元の Windows で測ってみたら、6000.3 と同じコードを 1 行も書き換えずに、最大 18 倍も速くなったんです(ボックス化の処理で、26.2 → 1.48 ns/要素)。測った 8 つの処理は、すべて 1.3 倍以上速くなり、遅くなった処理はありませんでした。正直、ここまで差が出るとは思っていませんでした。

![同じ従来のコードを 6000.3 Mono と 7000 CoreCLR で動かしたところ](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_wave_mono_vs_coreclr.gif?v=2)

*左が 6000.3 Mono、右が 7000 CoreCLR です。どちらも同じ従来のコードで、9 万頂点の Mesh を毎フレーム書き換えています(常駐データ 300MB)。左はインクリメンタル GC を切った設定です。左右は別々の走行を並べたもので、同時刻ではありません。*

差は目でも見えます。9 万頂点の Mesh を毎フレーム書き換えるデモで、6000.3 では GC のたびに 1 フレームが約 50 ms 止まりました。同じ条件で 7000 の CoreCLR は、GC が起きたフレームも 16.8 ms のままでした。

ただ、いいことばかりでもありません。ゴミ(GC のもとになる割り当て)そのものは、ランタイムを替えても減りません。ここは C# 14 までの書き方に変えると 0 になります。この記事では、どこが勝手に速くなり、どこを書き換えるとよいのかを、8 つの処理で測りました。

数値はアルファ版(7000.0.0a23)で、1 回の計測の目安です。対象は PC プラットフォーム(Windows)だけで、スマートフォンの実機では測っていません。6000.3 の GC のカクつきは、インクリメンタル GC を切ったときの値で、既定の設定ではほとんど見えません(「波打つ Mesh で見る GC のカクつき」の節で詳しく書きます)。また、スマホ向けのビルドで使う IL2CPP では、Unity 7 になっても従来の書き方は速くなりませんでした(「IL2CPP では事情が違う」の節)。

この記事で分かること:

- ランタイムを Mono から CoreCLR に替えるだけで、何が速くなり、何が残るか
- どの書き方に変えると割り当てが 0 になり、要素数がいくつから効くか
- IL2CPP では何が違うか
- GC のゴミが画面のカクつきとして見える条件と、Unity 7 の CoreCLR で何が変わるか

---

## 先に: IL2CPP と CoreCLR は何が違うのか

ちょっと脱線して、先に違いを整理しておきます。この記事では、Unity 6000.3 の Mono / IL2CPP と、Unity 7 の CoreCLR / IL2CPP を比べます。違いはビルドの仕方だけではありません。実行中の仕組み(いつ機械語にするか、GC がどう動くか)にもあります。

| 項目 | IL2CPP | CoreCLR(Unity 7) |
|:---|:---|:---|
| いつ機械語にするか | ビルド時に C# を C++ に変換して機械語にします(AOT)。実行中に作り直すことはありません | ビルドでは中間言語(IL)のまま入れ、実行中に .NET の JIT が機械語にします。よく通る道筋を見て、作り直すこともあります |
| GC(ゴミ集め) | Unity の GC(Boehm)です。ヒープ全体をたどります。インクリメンタル GC は、その作業を数フレームに分けて目立たなくする仕組みです | .NET の世代別 GC です。作られたばかりのゴミを先に片付けます |
| 主な使われ方 | iOS・Android・ゲーム機などです(iOS は実行中のコード生成、つまり JIT を許していません) | Unity 7 アルファでは PC など一部のプラットフォームです。今回の Windows のビルドでは既定でした |

6000.3 の Mono は JIT で動きますが、GC は IL2CPP と同じ Boehm です。

この違いを、記事の数値に当てはめるとこうなります。

1. 従来の書き方のままで 7000 CoreCLR が最大 18 倍速いのは、JIT の最適化と .NET 10 のランタイム改善が効くためと考えられます(どこまでがどちらによるものかは、切り分けていません)。
2. 割り当て量がどのランタイムでも変わらないのは、コードが配列を作る以上、どのランタイムでも作られるからです。
3. 波打つ Mesh で GC のカクつきが CoreCLR だけ出なかったのは、世代別 GC か、ヒープ全体をたどる GC かの違いによると考えられます(推測です)。

スマートフォンでは、少し話が変わります。スマホ向けのビルドは IL2CPP なので、CoreCLR の JIT と世代別 GC の恩恵は受けません。7000 IL2CPP の従来の書き方は、6000.3 IL2CPP とほぼ同じ速さでした(S1 で 39.5 から 32.9 ns/要素)。一方、書き方を変えたときの効果は、表の 9 行中 9 行で、7000 IL2CPP の方が 7000 CoreCLR より大きくなりました(詳しくは「IL2CPP では事情が違う」の節にあります)。つまり、スマホでこそ書き方を変える意味があると言えそうです。ただし、今回 IL2CPP は Windows のビルドで測っており、iOS / Android の実機では測っていません。

---

## 結果の要約

7000 CoreCLR の N=1 万での値です(S3 と S4 も N=1 万)。従来の書き方と、選んだ新しい書き方を並べます。

| 処理 | 従来 B/回 | 新しい書き方 B/回 | 従来 ns/要素 | 新しい書き方 ns/要素 | 新しい書き方 | 使える環境 |
|:---|---:|---:|---:|---:|:---|:---|
| S1 引数 `params` | 400 KB | 0 B | 2.56 | 1.19 | C# 13 `params ReadOnlySpan<T>` | 7000 のみ |
| S2 LINQ | 192 B | 0 B | 1.5 | 0.532 | `ReadOnlySpan` の `for` | 6000.3 でも可 |
| S3 文字列の組み立て | 1.47 MB | 512 KB | 90.3 | 56.4 | `TryFormat` | 6000.3 でも可 |
| S4 文字列の分解 | 400 KB | 0 B | 9.94 | 6.8 | `ReadOnlySpan<char>` の `IndexOf` | 6000.3 でも可 |
| S5 ボックス化 | 240 KB | 0 B | 1.48 | 0.554 | ジェネリクスの制約 | 6000.3 でも可 |
| S6 一時リスト | 46.4 KB | 0 B | 1.02 | 1.4 | `ArrayPool<T>` | 6000.3 でも可 |
| S7 クロージャ | 880 KB | 0 B | 21.8 | 3.08 | `Span<T>.Contains` | 7000 のみ |
| S8 `lock` | 0 B | 0 B | 13.4 | 12 | `System.Threading.Lock` | 7000 のみ |

S6 は、新しい書き方の方が遅くなっています(S6 の節で触れます)。

![N=1 万での書き方ごとの割り当て量と時間(7000 CoreCLR)](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_cs_summary_variants.png)

*N=1 万での比較(7000 CoreCLR)。左が 1 回あたりの割り当て量、右が 1 要素あたりの時間で、どちらも対数軸です。legacy が従来、legacy_interp が `$""` に書き換えただけのもの、improved9 が C# 9 で書ける改善、modern が C# 13 / .NET 9 以降の書き方です。*

### 同じ従来のコードでも実行環境で変わる

次に、書き換えをしない従来の書き方だけを 4 構成で比べます。6000.3 Mono から 7000 CoreCLR に変わるだけで、何が変わるでしょうか。

N=1 万の ns/要素です(S3 と S4 も N=1 万)。

| 処理 | 6000.3 Mono | 6000.3 IL2CPP | 7000 CoreCLR | 7000 IL2CPP | Mono → CoreCLR |
|:---|---:|---:|---:|---:|---:|
| S1 `params` | 39.3 | 39.5 | 2.56 | 32.9 | 15 倍 |
| S2 LINQ | 4.08 | 4.71 | 1.5 | 14.2 | 2.7 倍 |
| S3 文字列の組み立て | 416 | 394 | 90.3 | 306 | 4.6 倍 |
| S4 文字列の分解 | 88.1 | 71.5 | 9.94 | 61.3 | 8.9 倍 |
| S5 ボックス化 | 26.2 | 34.5 | 1.48 | 32.8 | 18 倍 |
| S6 一時リスト | 3.03 | 2.73 | 1.02 | 2.6 | 3.0 倍 |
| S7 クロージャ | 136 | 115 | 21.8 | 106 | 6.2 倍 |
| S8 `lock` | 17.8 | 59.6 | 13.4 | 62.9 | 1.3 倍 |

従来のコードのままで、7000 CoreCLR の方が 6000.3 Mono より速く、差は 1.3〜18 倍でした。何も書き換えていないのに、です。こちらは何も努力していないので、手柄はぜんぶランタイムのものです。差が最も大きいのは S5 ボックス化 の 18 倍で、次が S1 `params` の 15 倍です。小さな呼び出しを大量に繰り返す処理で、差が大きく出るわけです。差が出る N は、時間については全処理で最小の N=10 から出ていて、データ量が少なくても効きます。ただし、N が小さいところは固定の費用が混ざるので、倍率は参考程度に見てください。

割り当て量の方は、S1、S3、S4、S5、S7 の従来の書き方で、Mono と CoreCLR の割り当て量が同じ桁でした(最大で 1.8 倍の差。測り方が違うので桁だけ見てください)。ランタイムが変わっても、従来の書き方の割り当てが自動で消えることはありません。ゴミだけは律儀に出し続けてくれます。後の節「.NET 10 のランタイム改善との対応」で挙げた、小さな配列とデリゲートのスタック割り当てが効くなら、S1(`params` の配列)、S5(ボックス)、S7(デリゲート)の割り当てが減るはずですが、この計測では 3 つとも残っていました。理由は調べていません。

![従来の書き方の時間を 4 構成で比べたもの(N=1 万)](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_cs_summary_runtimes.png)

Game 画面にも同じ計測をグラフで出しています。次は S7 の画面を 4 構成で並べたものです(左上 6000.3 Mono、右上 6000.3 IL2CPP、左下 7000 CoreCLR、右下 7000 IL2CPP)。画面の数値は録画用に別に走らせた回のもので、本文の表(1 周目の計測)とは少し違います。

![S7 の Game 画面を 4 構成で並べたもの](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_cs_game_S7_2x2.jpg)

ここまでの数値は、アルファ版(7000.0.0a23)、Windows マシン 1 台、1 回の計測の値です。倍率は目安として読んでください。割り当て量は構成によって測り方が違います。条件の詳細は次の節に書きました。

---

## 波打つ Mesh で見る GC のカクつき

ここまでは数字ばかりで、ちょっと味気なかったですよね。GC のゴミが画面でどう見えるのかを、Mesh のデモで確かめます。

![7000 IL2CPP で、従来の書き方(左)と改善した書き方(右)](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_wave_il2cpp_noinc.gif)

*7000 IL2CPP、インクリメンタル GC なし、常駐データ 300MB。左が従来の書き方、右が改善した書き方です。左は下のグラフの赤い線(GC が起きたフレーム)が 33 ms の線を越えて立ち、そのフレームは約 65 ms でした。右は GC が 0 回です。左右は別々の走行を並べたものです。*

### デモの内容

9 万頂点の Mesh を使い、毎フレーム波の高さを計算して頂点に書き戻します。ちなみに、アルファ版のビルドは URP を入れないとカメラに何も映らず、最初は真っ黒な画面を撮っていました(笑)。書き方は 2 つです。

- 従来: `mesh.vertices` の get と set を毎フレーム使います。毎フレーム約 1,056 KB の配列が割り当てられます
- 改善: 配列を使い回し、`Span` で計算して `SetVertices` で書き戻します。割り当ては 0 B です。この改善は 6000.3(C# 9)でも書けます

### 条件

- Windows の player ビルドで、vsync あり(60fps)です
- 常駐データは 300MB です。実際のゲームの生きたオブジェクトに相当し、約 629 万オブジェクトになります
- 1 走行は 60 秒で、3 周の中央値を取りました
- カクつきは、フレーム時間が大きく伸びたフレームです。GC と重なったものを数えています
- winpc(Windows)で、2026-12-03 に計測しました

余談ですが、Windows のモニターが消えていると vsync のタイミングが崩れて、フレーム時間の計測が使えなくなりました。モニターを点けっぱなしにして測り直しています。

### インクリメンタル GC を切ると、GC のたびにカクつく

6000.3 と 7000 の IL2CPP と Mono は、Player Settings の Use incremental GC を切ったビルドです。7000 CoreCLR はもともと Unity のインクリメンタル GC ではなく、.NET の世代別 GC で動きます。

| 構成 | 書き方 | GC 回数/分 | GC が起きたフレームの平均 | GC と重なったカクつき(回/60 秒) |
|:---|:---|---:|---:|---:|
| 6000.3 Mono | 従来 | 25 | 49.0 ms | 25 |
| 6000.3 IL2CPP | 従来 | 20 | 55.6 ms | 20 |
| 7000 IL2CPP | 従来 | 19 | 65.1 ms | 19 |
| 7000 CoreCLR | 従来 | 14 | 16.8 ms | 0 |
| 全構成 | 改善 | 0 | なし | 0 |

### 既定の設定(インクリメンタル GC あり)では見えにくい

こちらは既定の設定です。従来の書き方の GC 回数/分は、6000.3 Mono が 52、6000.3 IL2CPP が 41、7000 IL2CPP が 40、7000 CoreCLR が 13 でした。GC が起きたフレームの平均は 16.7〜18.0 ms、GC と重なったカクつきは 0〜1 回です。改善した書き方は、全構成で GC 0 回でした。

既定ではインクリメンタル GC が GC の仕事を数フレームの空き時間に分けるので、カクつきとして見えません。隠すのが上手なだけで、GC はちゃんと働いています。ただし、空き時間を使い切る重いゲームや、インクリメンタル GC を切ったプロジェクトでは、上の表のように見えます。分けた分の空き時間は GC のために使われていますが、その量は測っていないので、既定の設定が無害かどうかは分かりません。

### 分かったこと

- 従来の書き方は、インクリメンタル GC なしでは GC のたびにカクつきます。約 3 秒に 1 回、1 フレームが 49〜65 ms になりました
- 7000 の CoreCLR は、同じ従来の書き方でも GC が起きたフレームが 16.8 ms のままでした。世代別 GC が新しいゴミだけを先に片付けるためと考えられます(推測です。確かめていません)
- 改善した書き方は、どの構成でも GC 0 回でした。スマホで使う IL2CPP では、Unity 7 でも従来の書き方のカクつきが残るので、書き方を変える意味があります

### 注意点

- GC と関係のないカクつきは、どの書き方にもありました。60 秒で数十回ありました。原因は調べていません。改善で消えるのは GC によるカクつきだけです
- 同期が外れた走行(フレーム間隔の測定が無効)が計 5 本あり、除外しました。6000.3 Mono の従来の書き方は 3 周のうち 2 周が無効で、表の 6000.3 Mono の従来の行は 1 周分の値です
- GIF と静止画の左右は別々の走行を並べたもので、同時刻ではありません
- アルファ版での計測です

### コードの所在

リポジトリ [dsgarage/Unity7URPBench](https://github.com/dsgarage/Unity7URPBench) の `CsBench/Runtime/Wave/` にあります。`WaveVariants.cs` に 2 つの書き方が入っています。Issue は #5 です。

---

## 計測の条件

ビルドしたリリースのプレイヤーで測っています。エディタでは測っていません。

ちなみに、アルファ版の player ビルドは、使っていないと判断したアセンブリを削ります。そのせいで、新しい書き方を入れた dll が丸ごと消えていたことがありました。`[assembly: AlwaysLinkAssembly]` を付けて止めています。

今回は PC プラットフォームだけを対象にしました。IL2CPP も Windows 向けのビルドで測っています。iOS / Android の実機での計測は、この記事の範囲外です。


| 構成 | Unity | スクリプトバックエンド | 言語バージョン |
|:---|:---|:---|:---|
| 6000.3 Mono | 6000.3.28f1 | Mono | C# 9 |
| 6000.3 IL2CPP | 6000.3.28f1 | IL2CPP | C# 9 |
| 7000 CoreCLR | 7000.0.0a23 | CoreCLR(.NET 10.0.10-dev) | C# 14 |
| 7000 IL2CPP | 7000.0.0a23 | IL2CPP | C# 14 |

- 実行名は cs-20261202-1 です。マシンは Windows 10(RTX 4060 Ti、メモリ 32GB)で、この記事の検証に使ったものと同じです
- 規模 N は 10、100、1,000、1 万、10 万、100 万の 6 段階です。文字列を扱う S3 と S4 だけは 10 万までです
- **1 回の計測です。** 3 周の予定でしたが、計測中にマシンが OS ごと再起動したため、1 周分しかありません。6000.3 IL2CPP の一部の行だけ 2 周目の途中までの値が混ざります。時間の数値にはぶれがありえます(同じ構成で隣の N と比べて 2 倍近く外れた点があり、本文で触れます)
- 割り当て量の測り方が構成で違います。CoreCLR は `GC.GetAllocatedBytesForCurrentThread()` で正確に取れます。Mono と IL2CPP はこの API が使えないため、GC を止めてヒープの増え方を測る方式で、粒度が粗くなります。**構成をまたいだ割り当て量の比較は桁だけ見てください。** 同じ構成の中で従来と新しい書き方を比べるのは有効です
- 7000.0.0a23 はアルファ版で、公式は最適化を次の LTS に回すとしています。数値はこの版での値です。時間はマシンにも依存します

表の見方です。

- B/回: 処理を 1 回行ったときの割り当て量です。KB は 1,000 B、MB は 1,000,000 B で数えています
- ns/要素: 処理 1 回の時間を N で割った値です。S7 は問い合わせ 1 回、S8 は `lock` 1 回あたりになります
- GC/1000万要素: 要素数にして 1000 万個ぶん処理したときの GC の回数です(`GC.CollectionCount(0)` の増分で、世代 1 や 2 の GC も数えに入ります)
- 差が出る N: 従来と新しい書き方の差が、割り当て量なら 1 回あたり 1,024 B 以上、時間なら 1.10 倍以上になる最小の N です。時間は、それより大きい N のすべてで 1.10 倍以上のときだけ採用しています

### 計測コードの所在

計測コードと結果は、公開リポジトリ [dsgarage/Unity7URPBench](https://github.com/dsgarage/Unity7URPBench) にあります。従来の書き方は `CsBench/`、新しい書き方は `CsBenchModern/` で、この記事の結果は `results-cs/cs-20261202-1/` です。

---

## 書き方ごとの詳しい比較

ここからが本題です。同じ処理を従来の書き方と新しい書き方で書き分けて、割り当て(GC の元になるヒープの使用量)と時間がどう変わるかを処理ごとに見ます。気になっていたのは、従来の書き方だと何が起きていて、C# 14 までの機能でどう減らせるのか、そしてどのくらいのデータ量から差が出るのか、の 3 点です。

先に断っておくと、今回割り当ての差を生んだのは、C# 9(`static` ラムダ)、C# 10(補間文字列ハンドラ)、C# 13(`params ReadOnlySpan<T>`)と、`Span` まわりの API です。C# 14 固有の機能は計測していません。`field` キーワードは補助用のバッキングフィールドを書かずに済み、collection expression や primary constructor はデータを持つだけのクラスを短く書けます。これらは主に書きやすさの機能です。C# 14 には、`Span<T>` と `ReadOnlySpan<T>` の暗黙変換が増えるという、性能に関わる機能もありますが([What's new in C# 14(Microsoft Learn)](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-14))、今回は測っていません。C# 9 で書けるものは、Unity 6000.3 でも使えます。

S2 と S8 は割り当ての話が小さいので、この節の最後にまとめます。S1、S3、S4、S5、S6、S7 は、それぞれ従来のコード、起きていること、新しいコード、実測の順に見ます。

### 引数の `params`(S1)

従来の書き方です。`params int[]` を受け取るメソッドを N 回呼びます。

```csharp
static int Sum4(params int[] xs)
{
    int s = 0;
    for (int i = 0; i < xs.Length; i++) s += xs[i];
    return s;
}

for (int i = 0; i < n; i++) t += Sum4(i, i + 1, i + 2, i + 3);
```

値を並べて渡すと、コンパイラが呼び出しのたびに `new int[4]` を作って渡します。7000 CoreCLR の実測では、1 回の呼び出しで 40 B の割り当てでした(N=100 で 4 KB、N=100 万で 40 MB)。配列は呼び出しの直後に不要になるので、そのまま GC の仕事になります。1000 万回呼ぶと、GC が約 26 回起きていました。

.NET 10 のランタイムの改善には、小さな配列をスタックに置く最適化(エスケープ解析)が含まれます(後の節の一覧)。このコードでは、少なくとも割り当てが消えた形跡はありませんでした。

新しい書き方です。`params` の型を `ReadOnlySpan<int>` に変えます。呼び出し側は変更しません。

```csharp
static int Sum4(params ReadOnlySpan<int> xs)   // C# 13
{
    int s = 0;
    for (int i = 0; i < xs.Length; i++) s += xs[i];
    return s;
}
```

引数を並べたとき、コンパイラがヒープ上の配列ではなく、スタック上の領域を作って `Span` として渡します。実測では全 N で 0 B でした。

| 書き方 | B/回 N=100 | B/回 N=1 万 | B/回 N=100 万 | ns/要素 N=100 | ns/要素 N=1 万 | ns/要素 N=100 万 | GC/1000万要素 N=100 万 |
|:---|---:|---:|---:|---:|---:|---:|---:|
| 従来 | 4 KB | 400 KB | 40 MB | 2.79 | 2.56 | 2.57 | 26 |
| C# 13・.NET 9 の改善 | 0 B | 0 B | 0 B | 1.12 | 1.19 | 1.02 | 0 |

時間は、従来が 2.56〜2.79 ns/要素、新しい書き方が 1.02〜1.19 ns/要素です。倍率は、N=100 で 2.5 倍、N=1 万で 2.2 倍でした。

データ規模の話です。割り当ては N=100 から差がはっきり出ます(1 回あたり 4 KB と 0 B)。時間は、N=10 万の新しい書き方だけが 2.39 ns/要素と外れていて(ほかの N は 1.02〜1.34)、機械的な判定ではそこで 1.10 倍の連続が途切れ、時間の差が出る N は N=100 万 になっています。1 回の計測なので、この外れが本物か偶然かは言えません。外れを除けば、N=10 から差があります。

IL2CPP では事情が違います(「IL2CPP では事情が違う」の節)。7000 IL2CPP では、従来が 32.9 ns/要素、新しい書き方が 8.71 ns/要素でした。

![S1 の規模ごとの割り当て量と時間(7000 CoreCLR)](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_cs_coreclr_S1.png)

### 文字列の組み立て(S3)

従来の書き方です。`string.Format` で 1 要素ぶんの文字列を作り、`StringBuilder` に足します。

```csharp
var sb = new StringBuilder();
for (int i = 0; i < n; i++)
    sb.Append(string.Format("{0},{1:F2};", i, i * 0.5f));
var s = sb.ToString();
```

`string.Format` は引数を `object` で受けるため、`int` と `float` がボックス化(ヒープへのコピー)され、引数を入れる `object[]` も作られます。そのうえで一時的な文字列が 1 つできて、`StringBuilder` にコピーされます。7000 CoreCLR では 1 要素あたり 131 B でした(N=100 で 13.1 KB、N=10 万で 16.2 MB)。N=10 万の 1 回の処理で、世代 0 以上の GC が約 1.1 回起きている計算です(114 回/1000万要素 × 10 万 ÷ 1000万)。

新しい書き方は 2 つあります。1 つ目は `$""` の補間に書き換えるだけの方法です。

```csharp
for (int i = 0; i < n; i++)
    sb.Append($"{i},{i * 0.5f:F2};");
```

C# 10 以降のコンパイラは、`StringBuilder.Append` に渡す補間文字列を、中間の文字列やボックス化を作らない専用のハンドラ(`AppendInterpolatedStringHandler`)に変換します。.NET 6 以降の `StringBuilder` が前提です。

2 つ目は C# 9 でも書ける `TryFormat` です。`stackalloc` した領域に数値を書き出して、そのまま `Append` します。

```csharp
Span<char> buf = stackalloc char[32];
for (int i = 0; i < n; i++)
{
    i.TryFormat(buf, out int w, default, CultureInfo.InvariantCulture);
    sb.Append((ReadOnlySpan<char>)buf.Slice(0, w)); sb.Append(',');
    (i * 0.5f).TryFormat(buf, out w, "F2", CultureInfo.InvariantCulture);
    sb.Append((ReadOnlySpan<char>)buf.Slice(0, w)); sb.Append(';');
}
```

| 書き方 | B/回 N=100 | B/回 N=1 万 | B/回 N=10 万 | ns/要素 N=100 | ns/要素 N=1 万 | ns/要素 N=10 万 | GC/1000万要素 N=10 万 |
|:---|---:|---:|---:|---:|---:|---:|---:|
| 従来(`string.Format`) | 13.1 KB | 1.47 MB | 16.2 MB | 62.7 | 90.3 | 99.9 | 114 |
| `$""` の補間 | 4.32 KB | 512 KB | 5.89 MB | 36.1 | 54 | 64 | 42 |
| `TryFormat` | 4.32 KB | 512 KB | 5.89 MB | 35.8 | 56.4 | 65.4 | 40 |

割り当て量は、補間も `TryFormat` も 1 要素あたり約 43 B で、従来の約 131 B の 3.0 分の 1 でした。N=100 では、補間と `TryFormat` はまったく同じ 4.32 KB でした。残りの約 43 B は、`StringBuilder` の内部バッファと最後に `ToString()` で作る結果の文字列だと考えられます(内訳は測っていません)。この部分は書き方では減りません。

ここは地味に面白いところなんですが、同じ `$""` のコードでも、コンパイラによって結果が変わります。6000.3 Mono の N=100 では、`$""` の補間も従来の `string.Format` も 16.3 KB で同じでした。C# 9 のコンパイラが `$""` を `string.Format` に変換するためです。7000 の C# 14 コンパイラでは、`string.Format` を `$""` に書き換えるだけで 4.32 KB になります。

時間は、N=1 万で従来が 90.3 ns/要素、補間が 54、`TryFormat` が 56.4 でした。補間と `TryFormat` はほぼ同じです。

どの N から差が出るかです。補間・`TryFormat` とも、7000 CoreCLR では割り当てが N=100 から、時間は N=10 から差が出ました。N=10 の割り当ての差は、補間で 352 B、`TryFormat` で 880 B にとどまり、1,024 B に届きません。

![S3 の規模ごとの割り当て量と時間(7000 CoreCLR)](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_cs_coreclr_S3.png)

### 文字列の分解(S4)

従来の書き方です。カンマ区切りの文字列を `Split` で分けて、1 つずつ `int.Parse` します。

```csharp
string[] parts = line.Split(',');
for (int i = 0; i < parts.Length; i++) s += int.Parse(parts[i], CultureInfo.InvariantCulture);
```

`Split` は、要素の数だけ部分文字列を作り、それを入れる配列も作ります。7000 CoreCLR では 1 要素あたり約 40 B でした(N=100 で 4.02 KB、N=10 万で 4 MB)。

N=10 万の従来の書き方だけ、時間が 38.2 ns/要素で、N=1 万の 9.94 ns/要素から跳ね上がっています。配列が 85,000 B を超えて大きなオブジェクト用のヒープ(LOH)に置かれたことが関係している可能性がありますが、確認していません。新しい書き方は N=10 万でも 6.87 ns/要素でした。

新しい書き方は 2 つです。1 つ目は C# 9 でも書ける、`ReadOnlySpan<char>` を `IndexOf` で切り出す方法です。

```csharp
ReadOnlySpan<char> rest = line;
while (true)
{
    int k = rest.IndexOf(',');
    var tok = k < 0 ? rest : rest.Slice(0, k);
    s += int.Parse(tok, NumberStyles.Integer, CultureInfo.InvariantCulture);
    if (k < 0) break;
    rest = rest.Slice(k + 1);
}
```

2 つ目は .NET 9 で入った `MemoryExtensions.Split` です。7000 の CoreCLR と IL2CPP だけで使えます。

```csharp
ReadOnlySpan<char> span = line;
foreach (Range r in span.Split(','))
    s += int.Parse(span[r], CultureInfo.InvariantCulture);
```

どちらも文字列を切り出さず、元の文字列の範囲(`Span` や `Range`)だけを持ち回るので、割り当ては 0 です。

| 書き方 | B/回 N=100 | B/回 N=1 万 | B/回 N=10 万 | ns/要素 N=100 | ns/要素 N=1 万 | ns/要素 N=10 万 | GC/1000万要素 N=10 万 |
|:---|---:|---:|---:|---:|---:|---:|---:|
| 従来(`Split`) | 4.02 KB | 400 KB | 4 MB | 9.38 | 9.94 | 38.2 | 28 |
| `IndexOf` で切り出し | 0 B | 0 B | 0 B | 6.1 | 6.8 | 6.87 | 0 |
| `MemoryExtensions.Split` | 0 B | 0 B | 0 B | 6.59 | 7.3 | 7.16 | 0 |

時間は N=1 万で、従来が 9.94 ns/要素、`IndexOf` が 6.8、`MemoryExtensions.Split` が 7.3 でした。`MemoryExtensions.Split` よりも `IndexOf` の方がやや速く、手で書く価値はあります。

データ規模の話です。1 回あたりの割り当て量の差が 1,024 B を超えるのは N=100 からです。時間は N=10 以上のすべての N で、`IndexOf` の方法 の方が 1.10 倍以上速くなっています。`MemoryExtensions.Split` も同じ結果でした。

![S4 の規模ごとの割り当て量と時間(7000 CoreCLR)](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_cs_coreclr_S4.png)

### ボックス化(S5)

従来の書き方です。構造体 `Rect` を、インターフェース型の引数で受けるメソッドに渡します。

```csharp
public interface IShape { long Area(); }
public struct Rect : IShape { /* W, H, Area() */ }

static long AreaOf(IShape s) => s.Area();

for (int i = 0; i < n; i++) t += AreaOf(new Rect(i & 1023, 3));
```

構造体をインターフェース型に変換するとボックス化が起きて、構造体のコピーがヒープに作られます。7000 CoreCLR では 1 回あたり 24 B で、N=100 万なら 24 MB です。

新しい書き方は、ジェネリクスの制約を使います。C# 9 でも書けます。

```csharp
static long AreaOf<T>(T s) where T : struct, IShape => s.Area();
```

`T` を構造体のまま受けるので、呼び出しでボックス化しません。実測は 0 B です。

| 書き方 | B/回 N=100 | B/回 N=1 万 | B/回 N=100 万 | ns/要素 N=100 | ns/要素 N=1 万 | ns/要素 N=100 万 | GC/1000万要素 N=100 万 |
|:---|---:|---:|---:|---:|---:|---:|---:|
| 従来 | 2.4 KB | 240 KB | 24 MB | 2.77 | 1.48 | 1.46 | 15 |
| ジェネリクスの制約 | 0 B | 0 B | 0 B | 0.623 | 0.554 | 0.565 | 0 |

時間は N=1 万で、従来が 1.48 ns/要素、新しい書き方が 0.554 ns/要素です。従来は N=100 で 2.77、N=10 万で 2.74 ns/要素と、ほかの N(1.46〜1.67)から外れていますが、どの N でも新しい書き方の方が 2 倍以上速くなっています。

規模との関係です。1 回あたりの割り当て量の差が 1,024 B を超えるのは N=100 からです。時間は N=10 以上のすべての N で、新しい書き方の方が 1.10 倍以上速くなっています。6000.3 Mono では、同じ書き方で従来 26.2 ns/要素、新しい書き方 0.662 ns/要素(N=1 万)と、差が約 40 倍になります(「結果の要約」の 4 構成の表)。

![S5 の規模ごとの割り当て量と時間(7000 CoreCLR)](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_cs_coreclr_S5.png)

### 一時リスト(S6)

従来の書き方です。条件に合う要素を `List<int>` に集めて、`ToArray()` で配列にして使います。

```csharp
var list = new List<int>();
for (int i = 0; i < data.Length; i++)
    if (data[i] % 3 == 0) list.Add(data[i]);
int[] arr = list.ToArray();
```

`List<int>` は、中の配列がいっぱいになるたびに倍の大きさの配列を作り直してコピーします。そのうえ `ToArray()` でもう 1 本配列を作ります。7000 CoreCLR では、N=1 万で 46.4 KB、N=100 万で 5.53 MB の割り当てでした。

新しい書き方は 2 つです。1 つ目は `ArrayPool<int>.Shared` から借りて返す方法で、C# 9 でも書けます。

```csharp
int[] buf = ArrayPool<int>.Shared.Rent(data.Length);
int c = 0;
for (int i = 0; i < data.Length; i++)
    if (data[i] % 3 == 0) buf[c++] = data[i];
// buf[0..c) を使う
ArrayPool<int>.Shared.Return(buf);
```

2 つ目は、`List<int>` を使い回して、読むときに `CollectionsMarshal.AsSpan` で中の配列を `Span` として直接見る方法です(.NET 5 以降の API なので 7000 のみ)。

```csharp
_reuse.Clear();                     // _reuse は Setup で new List<int>(n) して使い回す
for (int i = 0; i < data.Length; i++)
    if (data[i] % 3 == 0) _reuse.Add(data[i]);
Span<int> span = CollectionsMarshal.AsSpan(_reuse);
```

どちらも、ウォームアップ後の計測では新しい配列を作らないので 0 B です。返し忘れると配列が戻らず効果が消える点には注意が要ります。

| 書き方 | B/回 N=100 | B/回 N=1 万 | B/回 N=100 万 | ns/要素 N=100 | ns/要素 N=1 万 | ns/要素 N=100 万 | GC/1000万要素 N=100 万 |
|:---|---:|---:|---:|---:|---:|---:|---:|
| 従来 | 504 B | 46.4 KB | 5.53 MB | 2.1 | 1.02 | 1.49 | 2 |
| `ArrayPool` | 0 B | 0 B | 0 B | 1.39 | 1.4 | 1.4 | 0 |
| `List` の使い回し + `AsSpan` | 0 B | 0 B | 0 B | 0.853 | 1.51 | 1.43 | 0 |

この処理は、割り当てが減っても時間は縮みませんでした。7000 CoreCLR の N=1 万で、従来が 1.02 ns/要素、`ArrayPool` が 1.4、`List` の使い回しが 1.51 です。1.10 倍以上の差が続く N はなく(時間の差が出る N はなし)、どちらが速いかが N によって入れ替わります。N=100 では従来が 2.1、`ArrayPool` が 1.39 で `ArrayPool` が速く、N=1 万では逆に従来の方が速くなっています。割り当ての差は N=1,000 から出ます。6000.3 Mono では、従来が 3.03 ns/要素、`ArrayPool` が 1.34 ns/要素と、時間でも 2 倍以上の差が出ます。CoreCLR の方が `List` まわりが速く、削れる時間が残っていないと見えます(仮説です)。

つまり S6 は、GC を減らしたいときの書き換えで、速くなる話にはならなかったわけです。割り当てをゼロにしたのに従来の方が速い、というちょっと拍子抜けする結果です。

![S6 の規模ごとの割り当て量と時間(7000 CoreCLR)](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_cs_coreclr_S6.png)

### クロージャ(S7)

従来の書き方です。ループの中の変数 `target` を条件に含むラムダを、`Array.Exists` に渡します。N は問い合わせの回数で、毎回 64 要素の配列を探します。

```csharp
for (int q = 0; q < n; q++)
{
    int target = q % 192;
    if (Array.Exists(data, x => x == target)) hits++;
}
```

ラムダが `target` を使うので、コンパイラは `target` を入れるクロージャのオブジェクトと、`Predicate` のデリゲートを問い合わせのたびに作ります。7000 CoreCLR では 1 回あたり 88 B で、N=100 万なら 88 MB です。1000 万回の問い合わせで、GC は約 56 回でした。

新しい書き方は 2 つです。1 つ目は C# 9 の `static` ラムダで、`target` は引数として渡します。ラムダが何も捕まえないので、デリゲートは 1 度だけ作られて使い回されます。

```csharp
static bool Exists<TState>(int[] a, TState st, Func<int, TState, bool> p)
{ for (int i = 0; i < a.Length; i++) if (p(a[i], st)) return true; return false; }

if (Exists(data, target, static (x, t) => x == t)) hits++;
```

2 つ目は `Span<T>.Contains` です。7000 の CoreCLR と IL2CPP で測りました。

```csharp
if (data.AsSpan().Contains(target)) hits++;
```

`Contains` は内部で SIMD(1 命令で複数の要素を比べる命令)を使って探すので、割り当てが 0 なのに加えて、探す処理そのものが速くなります。

| 書き方 | B/回 N=100 | B/回 N=1 万 | B/回 N=100 万 | ns/要素 N=100 | ns/要素 N=1 万 | ns/要素 N=100 万 | GC/1000万要素 N=100 万 |
|:---|---:|---:|---:|---:|---:|---:|---:|
| 従来 | 8.8 KB | 880 KB | 88 MB | 18.4 | 21.8 | 22 | 56 |
| `static` ラムダ | 0 B | 0 B | 0 B | 13.2 | 18.7 | 18.7 | 0 |
| `Span.Contains` | 0 B | 0 B | 0 B | 2.84 | 3.08 | 3.08 | 0 |

時間は N=1 万で、従来が 21.8 ns/要素、`static` ラムダが 18.7、`Span.Contains` が 3.08 です。`static` ラムダは割り当てを 0 にしますが、時間の短縮は 1.2 倍ほどにとどまります。`Span.Contains` は 7.1 倍です。

`static` ラムダと `Span.Contains` は、差が出る N が同じでした。1 回あたりの割り当て量の差が 1,024 B を超えるのは N=100 からです。時間は N=10 以上のすべての N で、`Span.Contains` の方が 1.10 倍以上速くなっています。

![S7 の規模ごとの割り当て量と時間(7000 CoreCLR)](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_cs_coreclr_S7.png)

### LINQ(S2)と `lock`(S8)

S2 は、`_data.Where(x => x > threshold).Select(x => (long)x * 2).Sum()` を、`ReadOnlySpan<int>` の `for` ループに書き換えたものです。LINQ の割り当ては N に比例せず、7000 CoreCLR では N によらず 1 回あたり 192 B です(クロージャ、デリゲート 2 つ、反復子 2 つの分と考えられます)。時間は N=1 万で、LINQ が 1.5 ns/要素、`for` ループが 0.532 ns/要素でした。割り当ては 1 回あたり固定で小さいので、毎フレーム 1 回呼んでも 1 秒で 11.5 KB ほど(60 を掛けた換算)で、GC の原因としては小さい部類です。N=10 の処理を 100 万回呼ぶ使い方(1000 万要素ぶん)では、GC が 12 回出ていました。効くとすれば、割り当てよりも 2.8 倍の時間差の方です。

S8 は、`lock (object)` を `System.Threading.Lock` に変えたものです。7000 CoreCLR では、どちらも割り当ては 0 B でした。時間は N によらず、従来が 13.4 ns/回、`Lock` が 12 ns/回で、約 1.1 倍の差です。CoreCLR では GC の話ではなく、小さな時間の改善にとどまります。

---

## IL2CPP では事情が違う

ここは注意してほしいところです。Unity 7 になっても、IL2CPP で動かす従来の書き方は速くなりません。S1 は 7000 IL2CPP で 32.9 ns/要素と、7000 CoreCLR の 2.56 ns/要素の約 13 倍かかります(N=1 万)。6000.3 IL2CPP の 39.5 ns/要素から、ほとんど変わっていません。S5 も 6000.3 IL2CPP が 34.5、7000 IL2CPP が 32.8 ns/要素です。番号が上がっただけでは、速くはなってくれないようです。

IL2CPP は C++ に変換してからビルドするので、実行時に JIT が最適化することがありません。同じ書き方の従来 → 新しい書き方で、N=1 万の時間の倍率(従来 ÷ 新しい書き方)を 4 構成で並べます。`-` は、その構成では使えない書き方です。

| 処理 | 新しい書き方 | 6000.3 Mono | 6000.3 IL2CPP | 7000 CoreCLR | 7000 IL2CPP |
|:---|:---|---:|---:|---:|---:|
| S1 `params` | `params ReadOnlySpan` | - | - | 2.2 倍 | 3.8 倍 |
| S2 LINQ | `for` ループ | 6.0 倍 | 8.0 倍 | 2.8 倍 | 23 倍 |
| S3 文字列の組み立て | `TryFormat` | 1.7 倍 | 1.8 倍 | 1.6 倍 | 1.9 倍 |
| S4 文字列の分解 | `IndexOf` | 3.3 倍 | 0.8 倍 | 1.5 倍 | 2.6 倍 |
| S5 ボックス化 | ジェネリクスの制約 | 40 倍 | 7.1 倍 | 2.7 倍 | 7.9 倍 |
| S6 一時リスト | `ArrayPool` | 2.3 倍 | 2.1 倍 | 0.7 倍 | 1.9 倍 |
| S7 クロージャ | `static` ラムダ | 1.5 倍 | 2.1 倍 | 1.2 倍 | 1.9 倍 |
| S7 クロージャ | `Span.Contains` | - | - | 7.1 倍 | 8.7 倍 |
| S8 `lock` | `Lock` | - | - | 1.1 倍 | 3.8 倍 |

1 を下回っている値(例: S4 の `IndexOf` が 6000.3 IL2CPP で 0.78 倍、S6 の `ArrayPool` が 7000 CoreCLR で 0.73 倍)は、新しい書き方の方が遅かったという意味です。割り当てを 0 にしても時間が縮むとは限りません。

7000 IL2CPP だけの特徴を 2 つ挙げます。1 つ目は S8 です。`lock` を `System.Threading.Lock` に変えると、7000 CoreCLR では 1.1 倍ほどの差でしたが、7000 IL2CPP では 62.9 ns/回から 16.8 ns/回へと、3.8 倍になりました。IL2CPP の `lock (object)` は 62.9 ns/回と、7000 CoreCLR の 13.4 ns/回の 4.7 倍かかっています。2 つ目は S1 です。7000 IL2CPP では従来が 32.9 ns/要素、`params ReadOnlySpan` が 8.71 ns/要素で、3.8 倍速くなりました。ただし新しい書き方でも、7000 CoreCLR の 1.19 ns/要素の約 7.3 倍かかっています。JIT が呼び出しを展開(インライン化)するかどうかの差かもしれませんが、確認していません(仮説です)。

全体としては、新しい書き方の倍率が 7000 IL2CPP の方が 7000 CoreCLR より大きい行が、表の 9 行中 9 行ありました。7000 CoreCLR では、従来の書き方の時点で JIT がある程度速くしてくれていて、書き換えで取れる分が小さいのかもしれません(仮説です)。IL2CPP を使うビルドでは、書き換えの効果が出やすい傾向が、この計測では見えました。

![7000 IL2CPP の S8](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_cs_il2cpp_S8.png)

![7000 IL2CPP の S1](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_cs_il2cpp_S1.png)

Unity 6000.3 のユーザーが C# 9 の範囲で書き換えられるものは、表の左 2 列(6000.3 Mono と 6000.3 IL2CPP)の倍率が参考になります。S5(ボックス化)は Mono で 40 倍、IL2CPP で 7.1 倍、S2(LINQ)は Mono で 6.0 倍、IL2CPP で 8.0 倍でした。

---

## .NET 10 のランタイム改善との対応

.NET 10 のランタイムに入った改善は、Microsoft Learn の .NET 10 のランタイムの変更点によると次のとおりです。

- 構造体の引数をレジスタで渡す最適化
- 配列に対するインターフェースメソッド呼び出しの devirtualize(仮想呼び出しの解消)
- 配列の列挙の de-abstraction(抽象化の除去)
- 小さな配列とデリゲートのスタック割り当て(エスケープ解析)
- インライン化の改善
- Arm64 の write barrier の改善(GC の停止が 8〜20% 超改善)

この計測では、個々の改善を切り分けていないので、どれが効いたかは分かりません。分かったのは次の 2 点です。

- 従来のコードのままでも、7000 CoreCLR は 6000.3 Mono より速い(上の表)
- エスケープ解析が効くはずの S1・S5・S7 の従来の書き方では、割り当てが 7000 CoreCLR でも残った

Arm64 の write barrier は、計測した Windows x64 のマシンでは見ていません。いずれもアルファ版での値です。最適化は次の LTS で進むと公式が書いているので、正式版で変わる可能性があります。

---

## 実用の指針

実測から言えることをまとめます。

**割り当てを減らす効果は、要素が 100 個前後で、すでに出ています。** 7000 CoreCLR で、1 回の割り当ての差が 1,024 B を超えるのは、S1、S3、S4、S5、S7 のすべてで N=100 でした(S6 のみ N=1,000)。大きなデータが必要というわけではありません。ゲームでは、1 フレームに 1 回呼ぶ処理が 100 要素を扱っていれば、もう差が出る範囲です。たとえば S3 の従来の書き方は N=100 で 13.1 KB ですから、毎フレーム 1 回呼ぶと 1 秒に 60 回呼ばれて、約 787 KB になります(60 を掛けた換算で、計測値ではありません)。

**時間の差は、割り当てほど規模に左右されません。** 時間は N=10 から出る処理が多く、1 回の呼び出しが小さくても、呼ぶ回数が多ければ効きます。その代わり、割り当てが減っても時間が縮まない処理もあります(S6 の CoreCLR、S4 の IL2CPP 6000.3)。

優先度をつけるなら、次の順です。

1. 毎フレーム呼ぶ箇所で、`string.Format` や `$""` の文字列を作っている(S3)。7000 では補間文字列の書き換えだけで約 3.0 分の 1 になります。6000.3 では `TryFormat` に直す必要があります
2. `params int[]`、インターフェース型で受ける構造体、ループ内でラムダが外の変数を捕まえる、といった形(S1、S5、S7)。1 回あたりの割り当てが 24〜88 B と小さくても、呼ぶ回数に比例して増えます
3. `Split` や一時 `List`(S4、S6)。まとまった量を扱うときに増えます。S4 は N=1 万で 400 KB、S6 は N=10 万で 659 KB でした

7000 のアルファで試せる新しい書き方(`params ReadOnlySpan`、`Span.Contains`、`Lock`、`MemoryExtensions.Split`)は、今の Unity 6000.3 では使えません。C# 9 で書ける改善だけでも、6000.3 の Mono で S2 は 6.0 倍、S5 は 40 倍、S4 は 3.3 倍(N=1 万)の時間短縮になりました。

最後に、この計測の限界です。何しろ本番の計測中に、Windows マシンが高負荷で OS ごと再起動してしまいまして(笑)、周回を重ねられませんでした。倍率に偉そうな顔をさせるには、心もとない回数です。1 回の計測であること、アルファ版の値であること、1 つのマシンでの値であることから、倍率は目安としてお読みください。外れ値が出ている点(S1 の N=10 万、S4 の N=10 万)や、構成による割り当て量の測り方の違いは、本文で触れたとおりです。

---

## まとめ

ざっくり言うと、こうなります。

- 従来の書き方のまま 7000 CoreCLR に載せると、6000.3 Mono より 1.3〜18 倍速くなります(N=1 万、1 回の計測、アルファ版)。最大の 18 倍は S5 ボックス化で、26.2 から 1.48 ns/要素でした
- 割り当ては消えません。S1、S3、S4、S5、S7 の従来の書き方は、Mono と CoreCLR で同じ桁のまま残りました(測り方が違うので、桁だけの比較です)
- 書き方を変えると割り当てが減ります。多くの処理で 0 B になり(S3 は約 3 分の 1)、効果は要素が 100 個前後から出ます。C# 9 の範囲の書き換えでも、6000.3 の Mono で S2 は 6.0 倍、S5 は 40 倍、S4 は 3.3 倍になりました
- IL2CPP では、Unity 7 でも従来の書き方は遅いままです。書き換えの倍率は、表の 9 行すべてで 7000 IL2CPP の方が 7000 CoreCLR より大きくなりました。モバイルの実機では測っていません
- 割り当てが減っても、時間が縮まない処理もあります(S6 の CoreCLR など)。GC を減らす書き換えと、速くする書き換えは分けて考えると安全です
- 波打つ Mesh のデモ(7000 IL2CPP、インクリメンタル GC なし、常駐データ 300MB)では、従来の書き方は約 3 秒に 1 回、1 フレームが 49〜65 ms に伸びましたが、改善した書き方は GC 0 回でした。既定の設定(インクリメンタル GC あり)では、従来の書き方でもカクつきは 0〜1 回でした

次回は、Unity 6000.3 と 7.0 の URP の負荷を計測します。こちらも楽しみにしていてください。

---

## 付録: Unity 7 アルファの導入と、.NET 10 で動いていることの確認

計測の前に、7000.0.0a23 が .NET 10 / C# 14 で動いていることを確かめました。この付録は、そのときの記録です。

Unity 7 では、エディタのスクリプト実行基盤が Mono から CoreCLR(.NET の標準ランタイム)に変わり、BCL(基本クラスライブラリ)も .NET 10 になります。Mono は再コンパイルのたびに子ドメインごと破棄するので static 変数が自動で初期化されましたが、CoreCLR ではコード側の AssemblyLoadContext を回収する方式になり、参照が残ると回収されません(Unite Tokyo 2026 の河合 あき子氏の講演による。この記事では検証していません)。

2026-12-02 に、最新アルファの 7000.0.0a23 を Windows マシンに入れました。エディタ上で `RuntimeInformation.FrameworkDescription` を表示すると `.NET 10.0.10-dev` と返り、C# 10 から 14 までの新しい書き方も通りました。確かめたのは Windows マシン 1 台、アルファ a23 の範囲で、Android や iOS などのビルドは確かめていません。

![Unity Hub のインストール一覧。Unity 7.0 Alpha(7000.0.0a23)と Unity 6 が並ぶ](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_alpha_hub_installs.png)

*Unity Hub のインストール一覧。7000.0.0a23 は「UNITY 7」の欄に「アルファ」の印付きで表示されます。*

検証した環境は Windows 10 Home、RTX 4060 Ti、メモリ 32GB のマシンです。

### 導入手順

Unity Hub 3.22.3 のコマンドラインから入れました。GUI を使わず、次の 1 行で終了コード 0 でした。

```bash
# Unity Hub のコマンドラインで 7000.0.0a23 を導入する(Windows)
"Unity Hub.exe" -- --headless install --version 7000.0.0a23 --changeset 44b2333ec962
```

導入後、Windows 向けの IL2CPP モジュールを追加しました。もともと入っていた 6000.3.28f1(比較に使います)にも同じモジュールを追加しています。バッチモードで新規プロジェクトを作ると 26 秒で終わりました。

![7000.0.0a23 のモジュール管理画面](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_alpha_hub_modules.png)

*7000.0.0a23 のモジュール管理画面。Windows Build Support (IL2CPP) が導入済みで、Linux 向けは CoreCLR 版の名前で並びます。*

Unity 7 の C# 開発環境(MSBuild によるコンパイル、NuGet、Roslyn Analyzer など)は、同じ時期に出た yucchiy さんの記事「[Unity 7.0 Alpha の C# 開発環境を試す](https://blog.yucchiy.com/2026/12/unity7-alpha-csharp-dev-environment)」が詳しいです。この記事では扱いません。

Windows プレイヤーの部品の名前にも違いがありました。7000.0.0a23 は `win64_player_*_coreclr` で、Mono 版が見当たりません。6000.3.28f1 は `_mono` でした。a7 のリリースノートに Mono ベースのエディタ、Android、デスクトッププレイヤーのサポート削除とあり、それと矛盾しない見え方です。

### .NET 10 で動いていることの確認

エディタ上で確認した値は次のとおりです。

| 確認項目 | 結果 |
|:---|:---|
| `Application.unityVersion` | `7000.0.0a23` |
| `RuntimeInformation.FrameworkDescription` | `.NET 10.0.10-dev` |
| `typeof(object).Assembly` | `System.Private.CoreLib, Version=10.0.0.0` |
| エディタのログ | `Initialize CoreCLR` |

ログには `Access token is unavailable`(ライセンス関連)も出ましたが、処理は最後まで完了しました。

![About Unity の画面](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_alpha_about.png)

*About Unity の画面。「Scripting powered by .NET」と表示されます(ユーザーのフォルダのパスとシリアル番号はぼかしています)。*

### C# 10〜14 の検証

次のファイルをプロジェクトに置き、エディタ上で `-executeMethod` から呼ぶ小さなメソッドで実行しました。コンパイルエラーはなく、終了コードは 0 でした。

```csharp
// Cs10.cs: file-scoped namespace と record struct(C# 10)
namespace LangTest;
public record struct Cs10Point(int X, int Y);
```

```csharp
// Cs11.cs: raw string literal(C# 11)
namespace LangTest11 { public static class Cs11 { public static string Raw() => """raw "string" literal"""; } }
```

```csharp
// Cs12.cs: primary constructor と collection expression(C# 12)
namespace LangTest12 { public class Cs12(int value) { public int[] Arr => [value, value]; } }
```

```csharp
// Cs13.cs: params ReadOnlySpan(C# 13)
namespace LangTest13 { public static class Cs13 { public static int Sum(params System.ReadOnlySpan<int> xs) { int s = 0; foreach (var x in xs) s += x; return s; } } }
```

```csharp
// Cs14.cs: field キーワード(C# 14)
namespace LangTest14 { public class Cs14 { public string Name { get; set => field = value ?? ""; } } }
```

```csharp
// Api.cs: .NET 9 以降の API(System.Threading.Lock)
namespace LangTestApi { public static class Api { public static int Hash(string s) => System.HashCode.Combine(s); public static object Lock() => new System.Threading.Lock(); } }
```

実行結果は次のとおりです。

```text
cs10 record struct=Cs10Point { X = 1, Y = 2 }
cs11 raw string=raw "string" literal
cs12 primary ctor+collection expr=2
cs13 params span=6
cs14 field keyword=[]
net9 Lock type=System.Threading.Lock
framework=.NET 10.0.10-dev
```

| C# のバージョン | 試した機能 | 結果 |
|:---|:---|:---|
| 10 | file-scoped namespace、`record struct` | 通った |
| 11 | raw string literal | 通った |
| 12 | primary constructor、collection expression | 通った |
| 13 | `params ReadOnlySpan<int>` | 通った(合計 6) |
| 14 | `field` キーワード | 通った(null を代入した場合の出力は空文字) |
| .NET 9 の API | `System.Threading.Lock` | 型として生成できた |

エディタの Console には、次のように出ました。

![Console に出た C# 10〜14 の実行結果](https://raw.githubusercontent.com/dsgarage/dsgarageBlog/main/TechBlog/images/unity7_alpha_console_results.png)

*Console に出た実行結果。先頭の警告は、`Lock` を `object` として返したことへの CS9216 です(ユーザーのフォルダのパスはぼかしています)。*

`Api.Hash` は `System.HashCode.Combine` を呼ぶだけのコードで、この記事ではコンパイルが通ることだけ確認しました。

### 公式の案内との関係と、未検証の範囲

この結果を、公式の案内と並べます。

- 【公式】7000.0.0a22 のリリースノートに、"User scripts now compile against .NET 10 with C# 14 on platforms that support it." と "Other platforms continue to use .NET Standard 2.1 and C# 9." とあります。a23 のエディタで C# 14 が通ったことは、この案内と一致します
- 【公式】同じリリースノートに、Android、iOS、tvOS(Apple TV)、QNX のビルドと、Linux、macOS、Windows、WebGL の IL2CPP ビルドが、.NET 10 の BCL(基本クラスライブラリ)を使うとあります。C# 14 でコンパイルされるプラットフォームの一覧は、リリースノートの記述からは読み取れませんでした(Discussions の「CoreCLR, Scripting, and .NET Update - October 2026」のスレッドでも、取得できた範囲では見つかりませんでした)
- 【公式】最適化は 7.0 の次の LTS(2027 年)に延期すると明記されています

つまり、a23 のエディタでは C# 14 と .NET 9 以降の API が動き、それは「対応するプラットフォームでは .NET 10 / C# 14」という公式の案内と一致しました。

次の項目は未検証です。

- Android / iOS など、Windows 以外のプラットフォームでの動作(C# の言語バージョンを含む)
- Unity 6000.3 で同じコードが失敗すること(比較は未実施)
- C# 14 のほかの機能(拡張メンバー、`?.=` など)。この記事の検証表には入れていません
- 既存のプロジェクトを 7000 で開いたときの移行

a23 の既知問題には、CoreCLR での Player 終了時のクラッシュと、Visual Scripting の VerificationException が載っています。

---

## 参考リンク

### 公式(一次情報)

- [Unity 7 アルファのリリースページ(7000.0.0a23)](https://unity.com/releases/editor/alpha/7000.0.0a23)
- [Unity 7 アルファのリリースページ(7000.0.0a22。.NET 10 / C# 14 でのコンパイルの案内)](https://unity.com/releases/editor/alpha/7000.0.0a22)
- [Unity 7.0 Alpha is now available(Discussions)](https://discussions.unity.com/t/unity-7-0-alpha-is-now-available/1738310)
- [CoreCLR, Scripting, and .NET Update - October 2026(Discussions)](https://discussions.unity.com/t/coreclr-scripting-and-net-update-october-2026/1738338)
- [What's new in .NET 10 runtime(Microsoft Learn)](https://learn.microsoft.com/dotnet/core/whats-new/dotnet-10/runtime)
- [What's new in C# 14(Microsoft Learn)](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-14)
- Unite Tokyo 2026 のスライド「Unity 7 が来る前に:CoreCLR 移行の仕組みと実践」(Docswell の Unity Japan アカウント、ID `5Q2WJW-2026-11-18-141452`)

### そのほか

- [Unity 7.0 Alpha の C# 開発環境を試す(yucchiy さんのブログ。MSBuild、NuGet、Roslyn Analyzer など開発環境の検証)](https://blog.yucchiy.com/2026/12/unity7-alpha-csharp-dev-environment)
- [dsgarage/Unity7URPBench(計測コードと結果)](https://github.com/dsgarage/Unity7URPBench)
