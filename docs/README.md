# Overlive ドキュメント目次

`docs/` にある文書の一覧と、目的別の読み方をまとめた目次。プロジェクトの概要は [リポジトリのREADME](../README.md) を参照。

> 文書を追加・改版したら、この目次も更新する（§6）。

---

## 1. 文書一覧

| 文書 | 種別 | 版 | 作成日 | 状態 | ひとことで |
|---|---|---|---|---|---|
| [overlive-open-items.md](./overlive-open-items.md) | 検討事項の一覧 | — | 2026-12-19 | 随時更新 | これから決めること・確かめること・直すことの控え。次にやることの順番 |
| [overlive-design-decisions.md](./overlive-design-decisions.md) | 設計判断の整理 | v0.4 | 2026-12-20 | 想定ユーザー、解決する課題、差別化の軸は決定。言い回しと見直しは提案（R7 は採用） | 想定ユーザー、差別化（自由に組み立てた演出を、いつでも・どこからでも）、演出の4要素、踏襲する・変える・足す、設計判断の一覧 |
| [overlive-design-draft.md](./overlive-design-draft.md) | 設計草案 | v0.1 | 2026-12-18 | 検討中。**現行の方針** | 一から実装する構成と差別化の候補 |
| [overlive-protocol-draft.md](./overlive-protocol-draft.md) | 操作プロトコル草案 | v0.3 | 2026-12-20 | 入口をHTTPにすること、Webの操作画面をPhase 2の最初に入れることは決定。他は案 | HTTPの入口と状態の扱い |
| [adr/](./adr/README.md) | ADR（決定の記録） | — | — | 決定1つにつき1ファイル | 決めたことと、そのとき検討した他の案 |
| [adr/0001-segment-passthrough-controller.md](./adr/0001-segment-passthrough-controller.md) | ADR-0001 | — | 2026-12-19 | 採用（検証前）。速さは検証予定 | 区間ごとに「素通し」と「エンコード」を切り替える配信コントローラー |
| [reference-browser-runtime.md](./reference-browser-runtime.md) | 参考 | — | 2026-12-18 | 参考（仕様ではない） | ブラウザとJavaScript・WebAssemblyの仕組み |
| [reference-video-encoding.md](./reference-video-encoding.md) | 参考（勉強用） | — | 2026-12-19 | 参考（仕様ではない） | 動画のエンコードの仕組み（圧縮、3つの工夫、書き換えにくい理由） |
| [overlive-draft.md](./overlive-draft.md) | 構想草案 | v0.3 | 2026-11-01 | 一部置き換え済み。OBS前提の部分は設計草案が優先 | 初期の構想、コマンド言語、ネットワーク化と広告 |

## 2. 文書の関係

```mermaid
flowchart LR
    ROOT["README（リポジトリ直下）<br/>全体の要約"]
    C["構想草案 v0.3<br/>overlive-draft.md"]
    D["設計草案 v0.1<br/>overlive-design-draft.md"]
    P["操作プロトコル草案 v0.3<br/>overlive-protocol-draft.md"]
    R["参考<br/>reference-browser-runtime.md"]
    V["参考（勉強用）<br/>reference-video-encoding.md"]
    A1["ADR-0001<br/>配信コントローラー"]
    DD["設計判断の整理 v0.4<br/>overlive-design-decisions.md"]
    OI["検討事項<br/>overlive-open-items.md"]
    C -->|"方針を更新<br/>（OBSをやめ、一から実装）"| D
    D -->|"操作口を詳しく"| P
    R -.->|"背景知識"| P
    V -.->|"背景知識"| A1
    D -->|"処理の決定を記録"| A1
    DD -.->|"判断をまとめ、<br/>見直しを提案"| D
    DD -.->|"判断をまとめる"| P
    ROOT -.->|"要約"| D
    ROOT -.->|"要約"| P
    OI -.->|"未決事項を見渡す"| D
    OI -.-> P
    OI -.-> A1
    OI -.-> DD
```

- 新しい方針と古い方針が食い違うときは、**設計草案・操作プロトコル草案が優先**する
- **想定ユーザー・差別化・設計判断の一覧は、設計判断の整理が最新**。設計草案 §3 は機能の候補一覧として残している
- 構想草案は経緯として残している。コマンド言語（§7）とネットワーク化（§8）の考え方は今も有効

## 3. 目的別の読み方

| 知りたいこと | 読む文書・節 |
|---|---|
| Overliveが何か | [リポジトリのREADME](../README.md) |
| 次にやること・まだ決めていないこと | 検討事項 [§2](./overlive-open-items.md#2-次にやること順番)、[§1](./overlive-open-items.md#1-全体の状況) |
| リアルタイムの入力とアバター（段階的に進める計画、動きの計画） | 検討事項 [§10](./overlive-open-items.md#10-リアルタイムの入力とアバター段階的に進める) |
| 方針の変更点（構想草案から何が変わったか） | 設計草案 [§0](./overlive-design-draft.md#0-この文書の位置づけ) |
| 既存製品（OBS・CasparCGなど）との違い | 設計草案 [§2](./overlive-design-draft.md#2-既存製品との位置関係) |
| 何の課題を解く製品か | 設計判断の整理 [§1.1](./overlive-design-decisions.md#11-解決する課題決定) |
| 誰のための製品か・差別化 | 設計判断の整理 [§1](./overlive-design-decisions.md#1-想定ユーザー決定)〜[§3](./overlive-design-decisions.md#3-差別化提案)（機能の候補一覧は設計草案 [§3](./overlive-design-draft.md#3-差別化の候補)） |
| 既存製品から踏襲するもの・変えるもの・足すもの | 設計判断の整理 [§4](./overlive-design-decisions.md#4-踏襲する変える足す層ごと) |
| 想定ユーザーから来る設計の見直し | 設計判断の整理 [§5](./overlive-design-decisions.md#5-想定ユーザーから来る設計の見直し提案) |
| 全体の構成と、CasparCGから借りる設計 | 設計草案 [§4](./overlive-design-draft.md#4-全体アーキテクチャ案)、[§4.3](./overlive-design-draft.md#43-casparcgから借りる設計) |
| 「3秒かけて移動」の仕組み | 設計草案 [§5](./overlive-design-draft.md#5-1フレームの流れ)、[§5.2](./overlive-design-draft.md#52-tween3秒かけて移動の中身) |
| コマンドの書き方 | 設計草案 [§6](./overlive-design-draft.md#6-コマンドの形案)、構想草案 [§7](./overlive-draft.md#7-演出の自由度をコマンドで表すコマンド言語の構想) |
| 外から操作する方法（API） | 操作プロトコル草案 [§0](./overlive-protocol-draft.md#0-決定事項と前提)、[§7](./overlive-protocol-draft.md#7-エンドポイント案) |
| スマホやWebからの操作（Webの最小の操作画面） | 操作プロトコル草案 [§9.1](./overlive-protocol-draft.md#91-web-の操作画面に向けてphase-2-の最初)、設計判断の整理 [§5](./overlive-design-decisions.md#5-想定ユーザーから来る設計の見直し提案) の R7 |
| 入口をHTTPにした理由 | 操作プロトコル草案 [§2](./overlive-protocol-draft.md#2-背景-既存製品のプロトコル) |
| 状態の持ち方（接続・複数端末・取り合い） | 操作プロトコル草案 [§3](./overlive-protocol-draft.md#3-amcpは接続に状態を持たせている)〜[§6](./overlive-protocol-draft.md#6-1ユーザー複数クライアント複数端末) |
| 無人運用（コンテナ、監視、VPN） | 設計草案 [§8](./overlive-design-draft.md#8-gpuなしの軽い無人運用候補4) |
| 安全 | 操作プロトコル草案 [§8](./overlive-protocol-draft.md#8-安全)、参考 [§5](./reference-browser-runtime.md#5-安全性-逐次実行だから安全ではない) |
| 最初に作るもの（MVP） | 設計草案 [§10](./overlive-design-draft.md#10-mvp最初に作るもの)、操作プロトコル草案 [§9](./overlive-protocol-draft.md#9-mvpの範囲) |
| 将来の構想（配信者ネットワーク、広告） | 設計草案 [§9](./overlive-design-draft.md#9-複数の配信への配布候補6将来)、構想草案 [§8](./overlive-draft.md#8-ネットワーク化と広告への応用) |
| 映像をどう処理して送るか（素通しとエンコードの切り替え、他の選択肢） | ADR-0001 [§2](./adr/0001-segment-passthrough-controller.md#2-決定)、[§3](./adr/0001-segment-passthrough-controller.md#3-仕様)、[§5](./adr/0001-segment-passthrough-controller.md#5-検討した代替案) |
| サーバーのCPUの費用との関係（バースト型のサーバー、CPUクレジット） | ADR-0001 [§4.3](./adr/0001-segment-passthrough-controller.md#43-サーバーのcpuの費用との関係見込み検証予定)（見込み。検証予定） |
| 動画のエンコードの基礎（圧縮の仕組み、キーフレーム、重ねるのにデコードが要る理由） | 参考（エンコード） [§1](./reference-video-encoding.md#1-エンコードとは何か)〜[§5](./reference-video-encoding.md#5-小さくする工夫が書き換えにくさの原因になる) |
| ブラウザ・JavaScript・WebAssemblyの基礎 | 参考 [§1](./reference-browser-runtime.md#1-ブラウザで使えるプロトコル)〜[§5](./reference-browser-runtime.md#5-安全性-逐次実行だから安全ではない) |

## 4. 決定事項の早見表

全判断の一覧（DD-01〜DD-23）は設計判断の整理 [§6](./overlive-design-decisions.md#6-設計判断の一覧) にある。ここには主なものだけを載せる。

| 項目 | 内容 | 状態 | 出典 |
|---|---|---|---|
| 想定ユーザー | 無人の24時間配信を運営する個人配信者 | **決定** | 設計判断の整理 [§1](./overlive-design-decisions.md#1-想定ユーザー決定) |
| 解決する課題 | 配信に演出を入れるには、配信しているPCの前にいなければならない。この場所と時間の縛りをなくす | **決定** | 設計判断の整理 [§1.1](./overlive-design-decisions.md#11-解決する課題決定) |
| 差別化の軸 | 自由に組み立てた演出を、24時間、いつでも・どこからでも出せる。ランダムは条件の1つ | **決定** | 設計判断の整理 [§3](./overlive-design-decisions.md#3-差別化提案) |
| 映像の送り方 | 背景を2秒ごとの区間に分けて事前にエンコードし、区切りごとに「素通し」と「エンコード」を切り替える | 採用（検証前）。速さは検証予定 | ADR-0001 [§2](./adr/0001-segment-passthrough-controller.md#2-決定) |
| OBS | 使わず、描画エンジンを一から実装する | 方針 | 設計草案 [§0](./overlive-design-draft.md#0-この文書の位置づけ) |
| 描画エンジンの構造 | CasparCGにならう（入力・合成・出力の分離、時計は出力側、tweenはデータ）。コードは流用しない | 方針 | 設計草案 [§4.3](./overlive-design-draft.md#43-casparcgから借りる設計) |
| 演出の送り方 | 毎フレームの位置ではなく「意図」を1回送り、補間はエンジンが行う | 方針 | 設計草案 [§5](./overlive-design-draft.md#5-1フレームの流れ) |
| 入口 | HTTP＋JSON | **決定**（D1） | 操作プロトコル草案 [§0](./overlive-protocol-draft.md#0-決定事項と前提) |
| 人の入口 | CLI。CLIも中ではHTTP APIを呼ぶ | **決定**（D2） | 同上 |
| Webの操作画面 | Phase 1 では用意しない。Phase 2 の最初に、最小の操作画面（演出を出す、状態を見る）を足す。演出を作る機能は入れない | **決定**（D3。2026-12-20 に見直し） | 操作プロトコル草案 [§9.1](./overlive-protocol-draft.md#91-web-の操作画面に向けてphase-2-の最初) |
| 公開範囲 | インターネットに公開しない。VPN経由、トークン認証 | **決定**（D4） | 同上 |
| 接続ごとの状態 | 持たない。状態はサーバー上のリソースに置く | 案（D5） | 同上 |
| 状態の通知 | SSE。WebSocketはリアルタイムの手動操作に限って追加 | 案（D6・D7） | 同上 |
| ユーザー定義の動き | データ（JSON）で表し、コードは受け取らない | 案（D9） | 同上 |
| 描画エンジンの実装言語 | 未決 | 未決 | 設計草案 [§11](./overlive-design-draft.md#11-未決事項) |

## 5. 各文書の目次

### 5.1 [設計草案 v0.1（overlive-design-draft.md）](./overlive-design-draft.md)

- [0. この文書の位置づけ](./overlive-design-draft.md#0-この文書の位置づけ)
- [1. ひとことで言うと](./overlive-design-draft.md#1-ひとことで言うと)
- [2. 既存製品との位置関係](./overlive-design-draft.md#2-既存製品との位置関係)
  - [2.1 調査した4つの型](./overlive-design-draft.md#21-調査した4つの型)
  - [2.2 Overliveが狙う位置](./overlive-design-draft.md#22-overliveが狙う位置)
- [3. 差別化の候補](./overlive-design-draft.md#3-差別化の候補)
  - [3.1 一覧](./overlive-design-draft.md#31-一覧)
  - [3.2 候補どうしの依存関係](./overlive-design-draft.md#32-候補どうしの依存関係)
  - [3.3 どの段階で入れるか（案）](./overlive-design-draft.md#33-どの段階で入れるか案)
- [4. 全体アーキテクチャ（案）](./overlive-design-draft.md#4-全体アーキテクチャ案)
  - [4.1 構成図](./overlive-design-draft.md#41-構成図)
  - [4.2 部品の役割](./overlive-design-draft.md#42-部品の役割)
  - [4.3 CasparCGから借りる設計](./overlive-design-draft.md#43-casparcgから借りる設計)
- [5. 1フレームの流れ](./overlive-design-draft.md#5-1フレームの流れ)
  - [5.1 毎フレームの処理](./overlive-design-draft.md#51-毎フレームの処理)
  - [5.2 tween（3秒かけて移動）の中身](./overlive-design-draft.md#52-tween3秒かけて移動の中身)
- [6. コマンドの形（案）](./overlive-design-draft.md#6-コマンドの形案)
  - [6.1 CLIの例](./overlive-design-draft.md#61-cliの例)
  - [6.2 JSONの例（CLIが送る中身）](./overlive-design-draft.md#62-jsonの例cliが送る中身)
  - [6.3 語彙の階層（v0.3 §7.4 を引き継ぐ）](./overlive-design-draft.md#63-語彙の階層v03-74-を引き継ぐ)
  - [6.4 時刻の書き方（候補1）](./overlive-design-draft.md#64-時刻の書き方候補1)
  - [6.5 ログによる再現と証明（候補1）](./overlive-design-draft.md#65-ログによる再現と証明候補1)
- [7. 判断する層（候補2）](./overlive-design-draft.md#7-判断する層候補2)
- [8. GPUなしの軽い無人運用（候補4）](./overlive-design-draft.md#8-gpuなしの軽い無人運用候補4)
  - [8.1 配置](./overlive-design-draft.md#81-配置)
  - [8.2 運用の部品](./overlive-design-draft.md#82-運用の部品)
  - [8.3 CPUの費用との関係（見込み。検証予定）](./overlive-design-draft.md#83-cpuの費用との関係見込み検証予定)
- [9. 複数の配信への配布（候補6・将来）](./overlive-design-draft.md#9-複数の配信への配布候補6将来)
- [10. MVP（最初に作るもの）](./overlive-design-draft.md#10-mvp最初に作るもの)
  - [10.1 範囲](./overlive-design-draft.md#101-範囲)
  - [10.2 完了条件](./overlive-design-draft.md#102-完了条件)
- [11. 未決事項](./overlive-design-draft.md#11-未決事項)
- [付録A: 調査メモ（2026-12-18）](./overlive-design-draft.md#付録a-調査メモ2026-12-18)
- [付録B: 用語](./overlive-design-draft.md#付録b-用語)

### 5.2 [設計判断の整理 v0.4（overlive-design-decisions.md）](./overlive-design-decisions.md)

- [0. この文書の位置づけ](./overlive-design-decisions.md#0-この文書の位置づけ)
- [1. 想定ユーザー（決定）](./overlive-design-decisions.md#1-想定ユーザー決定)
  - [1.1 解決する課題（決定）](./overlive-design-decisions.md#11-解決する課題決定)
- [2. 個人配信者が今使っている手段](./overlive-design-decisions.md#2-個人配信者が今使っている手段)
- [3. 差別化（提案）](./overlive-design-decisions.md#3-差別化提案)
  - [3.1 ひとことで](./overlive-design-decisions.md#31-ひとことで)
  - [3.2 演出を4つの要素の組み合わせで作る](./overlive-design-decisions.md#32-演出を4つの要素の組み合わせで作る)
  - [3.3 比較表](./overlive-design-decisions.md#33-比較表)
  - [3.4 価値・機能・技術を分ける](./overlive-design-decisions.md#34-価値機能技術を分ける)
  - [3.5 差別化にならないもの（他にもある）](./overlive-design-decisions.md#35-差別化にならないもの他にもある)
  - [3.6 確かめるべき仮説](./overlive-design-decisions.md#36-確かめるべき仮説)
  - [3.7 見込みのメリット: CPUの費用（検証予定）](./overlive-design-decisions.md#37-見込みのメリット-cpuの費用検証予定)
- [4. 踏襲する・変える・足す（層ごと）](./overlive-design-decisions.md#4-踏襲する変える足す層ごと)
  - [4.1 一覧](./overlive-design-decisions.md#41-一覧)
  - [4.2 「足す」の列を並べると](./overlive-design-decisions.md#42-足すの列を並べると)
- [5. 想定ユーザーから来る設計の見直し（提案）](./overlive-design-decisions.md#5-想定ユーザーから来る設計の見直し提案)
- [6. 設計判断の一覧](./overlive-design-decisions.md#6-設計判断の一覧)
- [7. 未決事項](./overlive-design-decisions.md#7-未決事項)
- [付録: 参照（2026-12-18 確認）](./overlive-design-decisions.md#付録-参照2026-12-18-確認)

### 5.3 [操作プロトコル草案 v0.3（overlive-protocol-draft.md）](./overlive-protocol-draft.md)

- [0. 決定事項と前提](./overlive-protocol-draft.md#0-決定事項と前提)
- [1. 入口の全体像](./overlive-protocol-draft.md#1-入口の全体像)
- [2. 背景: 既存製品のプロトコル](./overlive-protocol-draft.md#2-背景-既存製品のプロトコル)
  - [2.1 運び方と中身を分けて見る](./overlive-protocol-draft.md#21-運び方と中身を分けて見る)
  - [2.2 CasparCGが独自プロトコル（AMCP）を使う理由（推測）](./overlive-protocol-draft.md#22-casparcgが独自プロトコルamcpを使う理由推測)
  - [2.3 OBSがWebSocketを使う理由（推測）](./overlive-protocol-draft.md#23-obsがwebsocketを使う理由推測)
  - [2.4 3つのプロトコルの比較: 時代と「誰が操作するか」](./overlive-protocol-draft.md#24-3つのプロトコルの比較-時代と誰が操作するか)
  - [2.5 ブラウザから使えるか](./overlive-protocol-draft.md#25-ブラウザから使えるか)
- [3. AMCPは接続に状態を持たせている](./overlive-protocol-draft.md#3-amcpは接続に状態を持たせている)
  - [3.1 何のための状態か](./overlive-protocol-draft.md#31-何のための状態か)
  - [3.2 HTTPで同じことをするとき](./overlive-protocol-draft.md#32-httpで同じことをするとき)
- [4. 状態の分類と置き場](./overlive-protocol-draft.md#4-状態の分類と置き場)
  - [4.1 2種類の状態](./overlive-protocol-draft.md#41-2種類の状態)
  - [4.2 一番考える必要があるのは「後片づけ」](./overlive-protocol-draft.md#42-一番考える必要があるのは後片づけ)
- [5. AMCPの機能をHTTPで表す](./overlive-protocol-draft.md#5-amcpの機能をhttpで表す)
  - [5.1 HTTPだからこそ必要: 重複の防止](./overlive-protocol-draft.md#51-httpだからこそ必要-重複の防止)
  - [5.2 状態の通知はSSE](./overlive-protocol-draft.md#52-状態の通知はsse)
- [6. 1ユーザー・複数クライアント・複数端末](./overlive-protocol-draft.md#6-1ユーザー複数クライアント複数端末)
  - [6.1 1ユーザーなら接続の状態はゼロでよい](./overlive-protocol-draft.md#61-1ユーザーなら接続の状態はゼロでよい)
  - [6.2 ただし、1ユーザーでもクライアントは複数になる](./overlive-protocol-draft.md#62-ただし1ユーザーでもクライアントは複数になる)
  - [6.3 複数端末から使うとき](./overlive-protocol-draft.md#63-複数端末から使うとき)
  - [6.4 OBSの複数クライアント対応との比較](./overlive-protocol-draft.md#64-obsの複数クライアント対応との比較)
- [7. エンドポイント（案）](./overlive-protocol-draft.md#7-エンドポイント案)
  - [7.1 リクエストの例](./overlive-protocol-draft.md#71-リクエストの例)
  - [7.2 返事の例](./overlive-protocol-draft.md#72-返事の例)
  - [7.3 イベントの例（SSE）](./overlive-protocol-draft.md#73-イベントの例sse)
- [8. 安全](./overlive-protocol-draft.md#8-安全)
- [9. MVPの範囲](./overlive-protocol-draft.md#9-mvpの範囲)
  - [9.1 Web の操作画面に向けて（Phase 2 の最初）](./overlive-protocol-draft.md#91-web-の操作画面に向けてphase-2-の最初)
- [10. 未決事項](./overlive-protocol-draft.md#10-未決事項)
- [付録: 参照](./overlive-protocol-draft.md#付録-参照)

### 5.4 [参考: ブラウザとJavaScript・WebAssemblyの仕組み（reference-browser-runtime.md）](./reference-browser-runtime.md)

- [1. ブラウザで使えるプロトコル](./reference-browser-runtime.md#1-ブラウザで使えるプロトコル)
  - [1.1 一覧](./reference-browser-runtime.md#11-一覧)
  - [1.2 なぜ素のTCPは開けないのか](./reference-browser-runtime.md#12-なぜ素のtcpは開けないのか)
  - [1.3 WebSocketが許されている理由](./reference-browser-runtime.md#13-websocketが許されている理由)
- [2. ブラウザはなぜJavaScriptを読めるのか](./reference-browser-runtime.md#2-ブラウザはなぜjavascriptを読めるのか)
  - [2.1 JavaScriptエンジン](./reference-browser-runtime.md#21-javascriptエンジン)
  - [2.2 エンジンの中で起きていること（V8の例）](./reference-browser-runtime.md#22-エンジンの中で起きていることv8の例)
  - [2.3 なぜJavaScriptなのか](./reference-browser-runtime.md#23-なぜjavascriptなのか)
- [3. ブラウザは部品の組み合わせ](./reference-browser-runtime.md#3-ブラウザは部品の組み合わせ)
  - [3.1 構成](./reference-browser-runtime.md#31-構成)
  - [3.2 Node.jsとの違い](./reference-browser-runtime.md#32-nodejsとの違い)
- [4. WebAssembly: JavaScript以外の言語をブラウザで動かす](./reference-browser-runtime.md#4-webassembly-javascript以外の言語をブラウザで動かす)
  - [4.1 ソースコードを解析しているわけではない](./reference-browser-runtime.md#41-ソースコードを解析しているわけではない)
  - [4.2 なぜJavaScriptだけだったのか](./reference-browser-runtime.md#42-なぜjavascriptだけだったのか)
- [5. 安全性: 「逐次実行だから安全」ではない](./reference-browser-runtime.md#5-安全性-逐次実行だから安全ではない)
  - [5.1 結論](./reference-browser-runtime.md#51-結論)
  - [5.2 「安全」の2つの意味](./reference-browser-runtime.md#52-安全の2つの意味)
  - [5.3 言語と実行環境の組み合わせ](./reference-browser-runtime.md#53-言語と実行環境の組み合わせ)
  - [5.4 ブラウザが重ねている守り](./reference-browser-runtime.md#54-ブラウザが重ねている守り)
  - [5.5 Pythonがブラウザ言語にならなかった理由](./reference-browser-runtime.md#55-pythonがブラウザ言語にならなかった理由)
- [6. Overliveとのつながり](./reference-browser-runtime.md#6-overliveとのつながり)
- [付録A: 用語](./reference-browser-runtime.md#付録a-用語)
- [付録B: 一次情報の入口](./reference-browser-runtime.md#付録b-一次情報の入口)

### 5.5 [参考: 動画のエンコードの仕組み（reference-video-encoding.md）](./reference-video-encoding.md)

- [1. エンコードとは何か](./reference-video-encoding.md#1-エンコードとは何か)
  - [1.1 結論](./reference-video-encoding.md#11-結論)
  - [1.2 「コンピュータが理解できるようにするもの」という印象の出どころ](./reference-video-encoding.md#12-コンピュータが理解できるようにするものという印象の出どころ)
  - [1.3 対になる言葉](./reference-video-encoding.md#13-対になる言葉)
- [2. 生データとエンコード済みのデータ](./reference-video-encoding.md#2-生データとエンコード済みのデータ)
- [3. なぜ圧縮が必要か](./reference-video-encoding.md#3-なぜ圧縮が必要か)
- [4. どうやって小さくしているか](./reference-video-encoding.md#4-どうやって小さくしているか)
  - [4.1 工夫1: 前後のフレームは似ている](./reference-video-encoding.md#41-工夫1-前後のフレームは似ている)
  - [4.2 工夫2: 細かい模様は目立たない](./reference-video-encoding.md#42-工夫2-細かい模様は目立たない)
  - [4.3 工夫3: よく出る内容は短く書く](./reference-video-encoding.md#43-工夫3-よく出る内容は短く書く)
  - [4.4 3つの工夫のまとめ](./reference-video-encoding.md#44-3つの工夫のまとめ)
- [5. 小さくする工夫が、書き換えにくさの原因になる](./reference-video-encoding.md#5-小さくする工夫が書き換えにくさの原因になる)
- [6. 知っておくとよい性質](./reference-video-encoding.md#6-知っておくとよい性質)
- [7. Overliveとのつながり](./reference-video-encoding.md#7-overliveとのつながり)
- [8. 確認問題](./reference-video-encoding.md#8-確認問題)
- [付録A: 用語](./reference-video-encoding.md#付録a-用語)
- [付録B: 一次情報の入口](./reference-video-encoding.md#付録b-一次情報の入口)

### 5.6 [ADR-0001: 配信コントローラー（adr/0001-segment-passthrough-controller.md）](./adr/0001-segment-passthrough-controller.md)

ADR の一覧は [adr/README.md](./adr/README.md)。

- [1. 背景](./adr/0001-segment-passthrough-controller.md#1-背景)
  - [1.1 解きたい問題](./adr/0001-segment-passthrough-controller.md#11-解きたい問題)
  - [1.2 前提になる事実](./adr/0001-segment-passthrough-controller.md#12-前提になる事実)
  - [1.3 着眼点](./adr/0001-segment-passthrough-controller.md#13-着眼点)
- [2. 決定](./adr/0001-segment-passthrough-controller.md#2-決定)
- [3. 仕様](./adr/0001-segment-passthrough-controller.md#3-仕様)
  - [3.1 事前の処理（素材を受け取ったとき）](./adr/0001-segment-passthrough-controller.md#31-事前の処理素材を受け取ったとき)
  - [3.2 配信中の判断](./adr/0001-segment-passthrough-controller.md#32-配信中の判断)
  - [3.3 命令の種類ごとの動き](./adr/0001-segment-passthrough-controller.md#33-命令の種類ごとの動き)
  - [3.4 手動の「今すぐ」の扱い](./adr/0001-segment-passthrough-controller.md#34-手動の今すぐの扱い)
  - [3.5 例](./adr/0001-segment-passthrough-controller.md#35-例)
  - [3.6 音声](./adr/0001-segment-passthrough-controller.md#36-音声)
  - [3.7 継ぎ目の条件](./adr/0001-segment-passthrough-controller.md#37-継ぎ目の条件)
  - [3.8 設定値](./adr/0001-segment-passthrough-controller.md#38-設定値)
  - [3.9 状態の見える化](./adr/0001-segment-passthrough-controller.md#39-状態の見える化)
  - [3.10 送り忘れへの備え（案）](./adr/0001-segment-passthrough-controller.md#310-送り忘れへの備え案)
- [4. この決定で起きること](./adr/0001-segment-passthrough-controller.md#4-この決定で起きること)
  - [4.1 良いこと（見込み。速さは検証予定）](./adr/0001-segment-passthrough-controller.md#41-良いこと見込み速さは検証予定)
  - [4.2 悪いこと・注意点](./adr/0001-segment-passthrough-controller.md#42-悪いこと注意点)
  - [4.3 サーバーのCPUの費用との関係（見込み。検証予定）](./adr/0001-segment-passthrough-controller.md#43-サーバーのcpuの費用との関係見込み検証予定)
- [5. 検討した代替案](./adr/0001-segment-passthrough-controller.md#5-検討した代替案)
  - [5.1 一覧](./adr/0001-segment-passthrough-controller.md#51-一覧)
  - [5.2 A. 常にその場エンコード](./adr/0001-segment-passthrough-controller.md#52-a-常にその場エンコード)
  - [5.3 B. 入りの打ち切り](./adr/0001-segment-passthrough-controller.md#53-b-入りの打ち切り)
  - [5.4 C. 先回りエンコード](./adr/0001-segment-passthrough-controller.md#54-c-先回りエンコード)
  - [5.5 D. 区画の差し替え](./adr/0001-segment-passthrough-controller.md#55-d-区画の差し替え)
  - [5.6 E. 追跡して作り直す](./adr/0001-segment-passthrough-controller.md#56-e-追跡して作り直す)
  - [5.7 採用しなかった考え方](./adr/0001-segment-passthrough-controller.md#57-採用しなかった考え方)
- [6. 段階](./adr/0001-segment-passthrough-controller.md#6-段階)
- [7. 検証の計画](./adr/0001-segment-passthrough-controller.md#7-検証の計画)
- [8. 未決事項](./adr/0001-segment-passthrough-controller.md#8-未決事項)
- [付録: 参照](./adr/0001-segment-passthrough-controller.md#付録-参照)

### 5.7 [検討事項（overlive-open-items.md）](./overlive-open-items.md)

- [0. この文書の位置づけ](./overlive-open-items.md#0-この文書の位置づけ)
- [1. 全体の状況](./overlive-open-items.md#1-全体の状況)
- [2. 次にやること（順番）](./overlive-open-items.md#2-次にやること順番)
- [3. 演出のモデル（次に決める）](./overlive-open-items.md#3-演出のモデル次に決める)
  - [3.1 画面の状態](./overlive-open-items.md#31-画面の状態)
  - [3.2 演出の書き方](./overlive-open-items.md#32-演出の書き方)
  - [3.3 時間の扱い](./overlive-open-items.md#33-時間の扱い)
  - [3.4 条件の判断](./overlive-open-items.md#34-条件の判断)
  - [3.5 他のコアとの境目](./overlive-open-items.md#35-他のコアとの境目)
- [4. 映像の送り方（ADR-0001）](./overlive-open-items.md#4-映像の送り方adr-0001)
  - [4.1 検証](./overlive-open-items.md#41-検証)
  - [4.2 未決事項](./overlive-open-items.md#42-未決事項)
  - [4.3 確認待ち](./overlive-open-items.md#43-確認待ち)
  - [4.4 後から足す候補](./overlive-open-items.md#44-後から足す候補)
- [5. 止まらない仕組み（未着手）](./overlive-open-items.md#5-止まらない仕組み未着手)
- [6. 操作の入口（プロトコル）](./overlive-open-items.md#6-操作の入口プロトコル)
- [7. 実装の進め方](./overlive-open-items.md#7-実装の進め方)
- [8. 想定ユーザーと製品](./overlive-open-items.md#8-想定ユーザーと製品)
  - [8.1 見直しの提案（R1〜R8 の採否）](./overlive-open-items.md#81-見直しの提案r1r8-の採否)
  - [8.2 その他](./overlive-open-items.md#82-その他)
- [9. 文書の整理](./overlive-open-items.md#9-文書の整理)
- [10. リアルタイムの入力とアバター（段階的に進める）](./overlive-open-items.md#10-リアルタイムの入力とアバター段階的に進める)
  - [10.1 リアルタイムの3つの段階](./overlive-open-items.md#101-リアルタイムの3つの段階)
  - [10.2 フェーズ](./overlive-open-items.md#102-フェーズ)
  - [10.3 動きの計画（RT-2・RT-3）](./overlive-open-items.md#103-動きの計画rt-2rt-3)
  - [10.4 映像の送り方（ADR-0001）との関係](./overlive-open-items.md#104-映像の送り方adr-0001との関係)
  - [10.5 検討項目](./overlive-open-items.md#105-検討項目)
- [11. 将来](./overlive-open-items.md#11-将来)
- [付録: 参照（2026-12-19 確認）](./overlive-open-items.md#付録-参照2026-12-19-確認)
- [更新の記録](./overlive-open-items.md#更新の記録)

### 5.8 [構想草案 v0.3（overlive-draft.md）](./overlive-draft.md)

- [1. 概要](./overlive-draft.md#1-概要)
  - [1.1 やりたいこと](./overlive-draft.md#11-やりたいこと)
  - [1.2 なぜ成立するか](./overlive-draft.md#12-なぜ成立するか)
  - [1.3 採用方針: B案](./overlive-draft.md#13-採用方針-b案)
- [2. 技術説明](./overlive-draft.md#2-技術説明)
  - [2.1 ライブ配信の全体像（プラットフォーム側を含む）](./overlive-draft.md#21-ライブ配信の全体像プラットフォーム側を含む)
  - [2.2 B案のパイプライン構成](./overlive-draft.md#22-b案のパイプライン構成)
  - [2.3 コンポーネント一覧](./overlive-draft.md#23-コンポーネント一覧)
  - [2.4 レンダラーの実装方式（3段階）](./overlive-draft.md#24-レンダラーの実装方式3段階)
  - [2.5 出現コントローラーの中身](./overlive-draft.md#25-出現コントローラーの中身)
  - [2.6 主要な技術要素のメモ](./overlive-draft.md#26-主要な技術要素のメモ)
- [3. 従来の手法との違い](./overlive-draft.md#3-従来の手法との違い)
  - [3.1 構成の比較](./overlive-draft.md#31-構成の比較)
  - [3.2 OBSの機能をB案で誰が担うか](./overlive-draft.md#32-obsの機能をb案で誰が担うか)
  - [3.3 OBSのGUI問題とB案の関係](./overlive-draft.md#33-obsのgui問題とb案の関係)
  - [3.4 B案で失うもの・自分で補うもの](./overlive-draft.md#34-b案で失うもの自分で補うもの)
- [4. 用途](./overlive-draft.md#4-用途)
  - [4.1 本プロジェクトの直接の用途（エンタメ）](./overlive-draft.md#41-本プロジェクトの直接の用途エンタメ)
  - [4.2 エンタメ以外への展開](./overlive-draft.md#42-エンタメ以外への展開)
  - [4.3 出力先の選び方](./overlive-draft.md#43-出力先の選び方)
  - [4.4 個人開発者としての狙い目](./overlive-draft.md#44-個人開発者としての狙い目)
- [5. 段階的な進め方（ロードマップ案）](./overlive-draft.md#5-段階的な進め方ロードマップ案)
- [6. 未決事項・要検討](./overlive-draft.md#6-未決事項要検討)
- [7. 演出の自由度をコマンドで表す（コマンド言語の構想）](./overlive-draft.md#7-演出の自由度をコマンドで表すコマンド言語の構想)
  - [7.1 問題意識](./overlive-draft.md#71-問題意識)
  - [7.2 設計の核: 「位置を送る」のではなく「意図を送る」](./overlive-draft.md#72-設計の核-位置を送るのではなく意図を送る)
  - [7.3 レンダラー選択への影響](./overlive-draft.md#73-レンダラー選択への影響)
  - [7.4 コマンド言語の階層](./overlive-draft.md#74-コマンド言語の階層)
  - [7.5 時刻の扱い](./overlive-draft.md#75-時刻の扱い)
  - [7.6 広がり方](./overlive-draft.md#76-広がり方)
  - [7.7 方針まとめ](./overlive-draft.md#77-方針まとめ)
- [8. ネットワーク化と広告への応用](./overlive-draft.md#8-ネットワーク化と広告への応用)
  - [8.1 構想](./overlive-draft.md#81-構想)
  - [8.2 技術的評価: 成立する。既存の仕組みの延長](./overlive-draft.md#82-技術的評価-成立する既存の仕組みの延長)
  - [8.3 構造の反転](./overlive-draft.md#83-構造の反転)
  - [8.4 コマンド言語が宣言的データであることの意味](./overlive-draft.md#84-コマンド言語が宣言的データであることの意味)
  - [8.5 難所は技術の外側](./overlive-draft.md#85-難所は技術の外側)
  - [8.6 進め方の提案: 広告の前に「ネットワーク横断イベント」で検証する](./overlive-draft.md#86-進め方の提案-広告の前にネットワーク横断イベントで検証する)
  - [8.7 まとめ](./overlive-draft.md#87-まとめ)
- [付録: 用語](./overlive-draft.md#付録-用語)

## 6. この目次の更新ルール

- 文書を追加したら、§1の一覧と§5の目次に追記する
- 版を上げたら、§1の「版」と§2の図を更新する
- 決定事項が増えたら、§4の早見表に追記する
- 検討事項が出たり、決まったりしたら、[`overlive-open-items.md`](./overlive-open-items.md) を更新する
- 設計上の決定は ADR として [`adr/`](./adr/README.md) に1ファイルずつ追加し、`adr/README.md` の一覧とこの目次に追記する
- 見出しを変えたら、この目次のリンクも直す（節へのリンクは見出しの文字から作られるため、見出しが変わると切れる）
