2本目(URP 計測記事)用の素材。1 本目から 2026-12-03 に移した。

資料の内容は、公式情報と報道を分けて書きます。手元で動かして確認した内容と、資料に書かれている予定も分けます。

## Unity 7 の時期と位置づけ

予定は「アルファは公開済み、プレビューは 12 月、正式版は 2027 年第 1 四半期」です。公式は計画の変更がありうるとしています。

![Unity 7 のタイムライン](images/unity7_alpha_timeline.png)

*目盛りは等間隔で、実際の日数の比ではありません。橙の白抜きは予定です。*

- 【公式】最新アルファは 7000.0.0a23 です。公開日の 2026-12-01 は Unity 公式 API の値で、リリースページからは日付が読めませんでした。a23 の既知問題に「Fixed in 7000.0.0b1」とあり、次はベータです
- 【報道】@IT は「2026 年 12 月にクローズドベータ」と伝えています。「クローズド」という語は公式では確認できていません
- 【公式】Unity 6.7 は 2026 年末に LTS(長期サポート版)になる予定で、サポートは 2028 年まで、xLTS で 2029 年までと公式スライドにあります。正式な公開日は未確認です

本番のプロジェクトを Unity 7 のアルファに移す段階ではありません。いまの目的は、変化の大きさを測って準備の順番を決めることです。

## CoreCLR への切り替え

Unity 7 の最大の技術変更は、エディタのスクリプト実行基盤が Mono から CoreCLR(.NET の標準ランタイム)に変わることです。BCL(基本クラスライブラリ)も .NET 10 になります。

### ドメインリロードからコードリロードへ

Mono では、スクリプトを再コンパイルするたびに子ドメイン(Child Domain)ごと破棄されていました。static 変数も一緒に消えるので、再読み込みのたびに自動で初期化されます。

CoreCLR では、AssemblyLoadContext(ALC、アセンブリを読み込む単位)のうちユーザーのコード側(User ALC)を回収する方式になります。参照が残っていると回収されません。Unite Tokyo の講演(河合 あき子氏「Unity 7 が来る前に:CoreCLR 移行の仕組みと実践」)では、static の Timer がデリゲートを掴み続ける例が挙げられていました。

![Mono と CoreCLR のコード再読込の違い](images/unity7_alpha_mono_vs_coreclr.png)

*Mono は子ドメインごと破棄するので static が自動で初期化されます。CoreCLR は User ALC を回収する方式で、参照が残ると回収されません。*

static 変数の扱いが「自動で初期化」から「自分で管理」に変わる、というのが移行での一番大きな注意点です。7000.0 のマニュアルには、コードリロードは既定でオフとあります。動的コード生成、互換性のないターゲットフレームワークの DLL、特殊なネイティブ相互運用は問題になりうる、とも書かれています。

### Unity 社内の計測値

講演資料に、社内検証の数値が載っています。比較の前後が何と何かは、スライドの条件表記を原典で確認していません。数値の傾向をつかむ目安として読んでください。

| 項目 | 値 | 備考 |
|:---|:---|:---|
| Unity 7.0α16 の花火デモ、CPU フレーム時間(中央値) | 22.2 ms から 11.3 ms | `new` を多用するデモ |
| 同デモの C# スクリプト時間 | 15.08 ms から 5.07 ms | 同上 |
| Play モード移行(FEPM) | OFF 約 16 秒、ON 約 6 秒 | 社内検証 |
| 6.7β7 の Play モード移行 | Domain Reload あり約 16 秒、Scene のみ約 3 秒 | 社内検証 |
| Play モード移行の倍率 | 2.7〜4.7 倍 | 【公式】Unite Seoul のブログ |

## その他の変更

講演と公式のリリースノートから、移行に関わるものを表にまとめます。出典の【公式】は Unity 公式(unity.com、Unity Japan のスライド、docs、Discussions)、【報道】はメディア記事、【要約】は検索結果の要約です。【報道】と【要約】は二次情報なので、数値は原典での確認が必要です。

### 描画

| 項目 | 状態 | 内容 | 時期 | 出典 |
|:---|:---|:---|:---|:---|
| Built-in RP | 削除 | 6.5 で非推奨、7.0 で削除。a7 の時点で描画パスが無効化され、黒画面になる | 6.5 から 7.0 | 【公式】【報道】 |
| HDRP | 非推奨 | 7.0 で非推奨。最初の 7 LTS までサポートし、その後廃止 | 7.0 | 【報道】 |
| URP の Lit | 変更 | BRDF が Lambertian の 1/π 正規化になり、点光源が暗くなる(Off-by-Pi コンバーターあり) | a23 | 【公式】 |
| Surface Cache GI | 追加 | ベイク待ちのない動的 GI。6.7 LTS で広く利用可 | 6.7 | 【公式】 |

新規プロジェクト画面のテンプレート一覧も比べました。6000.3.28f1 では 2 段目に High Definition 3D(HDRP)が出ます。7000.0.0a23 では、画面に見えている範囲に HDRP のテンプレートがありませんでした(一覧を最後までスクロールしての確認はしていません)。

![7000.0.0a23 を選んだ新規プロジェクト画面](images/unity7_alpha_hub_newproject_7000.png)

*7000.0.0a23 を選んだ新規プロジェクト画面(保存場所のパスはぼかしています)。*

### ECS 統合とアニメーション

| 項目 | 内容 | 出典 |
|:---|:---|:---|
| ECS コア | 7.0 で標準搭載。GameObject で `IComponentData` と `DynamicBuffer` を使える(Inspector / Prefab / Undo は開発中で仕様変更あり) | 【公式】 |
| Entities パッケージに残るもの | Bake、SubScene、IJobEntity など | 【公式】 |
| 7.X 以降の予定 | 混在階層、純粋な Entity オーサリングなど | 【公式】 |
| EntityId | 6.7 で GameObject と Entity が同じ EntityId(8 バイト)を使う | 【公式】 |
| AnimationStream と AnimationStreamMask | ref struct になり、ジョブやフィールドに保存できない(a23) | 【公式】 |
| Unity Animation Foundation | Burst / ECS 向けの低レベル C# API。重い負荷で Mecanim の 2 倍以上。Mecanim 廃止の記述は見つからない | 【公式】【報道】 |

Mecanim の廃止や Humanoid への影響は、確認できた資料に記述がありません。AnimationStream を使うコードは、ref struct 化の影響を受ける可能性があります。AnimationClip を生成する経路は、この記事では検証していません。

## 今からできる移行準備

河合氏の講演が示す移行の順序は、次のとおりです。各段で、次の段の前提を片づけます。

![2022.3 から 7.0 への移行順](images/unity7_alpha_migration_steps.png)

*6.7 では static のリセット漏れに警告もエラーも出ないため、Project Auditor で拾います。*

具体的には次の 4 つです。

1. **Unity 6.7 LTS まで上げる**。6.0 で BIRP から URP へ移り(Compatibility Mode を OFF)、6.3 で BIRP が設定から消え、6.5 に進みます。BIRP から URP への移行には、Render Pipeline Converter、6.7 の Project Auditor「Migrate to URP」、公式 AI スキルの `migrate-birp-to-urp` が使えます
2. **`GetInstanceID` を `GetEntityId` に置き換える**。6.4 で警告、6.5 でエラーになります
3. **static 変数の後始末をそろえる**。6.5 以降の Lifecycle API(`[OnCodeUnloading]`、`[OnCodeLoaded]`、`[AutoStaticsCleanup]` など)で、リセット処理を書けます。次のような static の Timer は、参照が残って回収されない典型例です

   ```csharp
   // 講演が挙げた例のイメージ(この記事では実行していません)
   // static の Timer がデリゲートを掴んだままだと、コードリロードのとき User ALC が回収されない
   public static class Ticker
   {
       static System.Threading.Timer _timer;
       public static void Start(System.Action onTick)
           => _timer = new System.Threading.Timer(_ => onTick(), null, 0, 1000);
   }
   ```

4. **Input Manager から Input System に移行する**。6.7 の段で行います

講演の内容について補足します。IL2CPP の詳細、モバイル、ネイティブプラグインへの影響は、講演では触れられていませんでした。モバイルで CoreCLR が使えるかどうかは、7000.0 のマニュアルにも記載が見つかっていません。a23 のリリースノートでは、iOS と Android がどちらも .NET 10 BCL になるとあり、Android には、起動中にバックグラウンドへ移ると ANR(アプリが応答しなくなる状態)が起きる既知問題があります。

---

## 参考リンク(1 本目から移したもの)

### 公式(一次情報)

- [CoreCLR, Scripting, and Serialization Update - June 2026(Discussions)](https://discussions.unity.com/t/coreclr-scripting-and-serialization-update-june-2026/1723299)
- [CoreCLR(Unity 7000.0 マニュアル)](https://docs.unity.com/ja-jp/engine/7000.0/manual/programming-environment/scripting-backends/coreclr)
- [Unite Seoul 2026 基調講演のまとめ(Unity 公式ブログ)](https://unity.com/ja/blog/unite-seoul-keynote-2026-recap)
- Unite Tokyo 2026 のスライド(Docswell の Unity Japan アカウント): 「Unity 7 が来る前に:CoreCLR 移行の仕組みと実践」は ID `5Q2WJW-2026-11-18-141452`、「Unity ロードマップ」は `54NPRN-2026-11-17-153743`、「ECS For All」は `57NP6J-2026-11-16-235408`、「BIRP から URP へ」は `KJWMRQ-2026-11-16-235814`

### 報道(二次情報)

- [@IT の記事(Unity 7 のスケジュール)](https://atmarkit.itmedia.co.jp/ait/articles/2608/27/news040.html)
- [ゲームメーカーズ: 基調講演](https://gamemakers.jp/article/2026_11_17_150917/)
- [ゲームメーカーズ: ロードマップ](https://gamemakers.jp/article/2026_11_18_151057/)
- [ゲームメーカーズ: スライド一覧](https://gamemakers.jp/article/2026_11_19_151169/)
