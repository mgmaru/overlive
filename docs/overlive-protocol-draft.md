# Overlive 操作プロトコル草案 — HTTPの入口と状態の扱い

- 文書種別: 操作プロトコル草案 v0.3（検討用）
- 作成日: 2026-12-18（v0.2: 同日、OBSとの比較・ブラウザから使えるか・安全の項を追記。v0.3: 2026-12-20、D3 を見直し、Web の最小の操作画面を Phase 2 の最初に入れることにした）
- 関連文書: [`overlive-design-draft.md`](./overlive-design-draft.md)（設計草案 v0.1）、[`overlive-draft.md`](./overlive-draft.md)（構想草案 v0.3）、[`reference-browser-runtime.md`](./reference-browser-runtime.md)（参考: ブラウザとJavaScript・WebAssemblyの仕組み）
- ステータス: 入口をHTTPにすること、Web の最小の操作画面を Phase 2 の最初に入れること（D3）は**決定**。それ以外の項目は案

> この文書は、Overliveを「外からどう操作するか」の土台を決める。描画エンジンの実装が変わっても、この約束は変えずに済むようにすることを目指す。

---

## 0. 決定事項と前提

| # | 項目 | 内容 | 状態 |
|---|---|---|---|
| D1 | 入口 | **HTTP ＋ JSON** | 決定 |
| D2 | HTTPの位置づけ | **プログラムのための入口**。人はCLIから使う。CLIも中ではHTTP APIを呼ぶだけ。Phase 2 からは、Web の操作画面（D3）も同じ HTTP API を呼ぶ | 決定 |
| D3 | ブラウザ（操作画面） | **Phase 1 では用意しない。Phase 2 の最初に、Web の最小の操作画面を足す**。範囲は「名前つきの演出を出す」「今の画面の状態を見る」まで。演出を作る機能は入れない（§9.1） | 決定（2026-12-20 に見直し。以前は「操作画面は想定しない」） |
| D4 | 公開範囲 | インターネットには公開しない。待ち受けは localhost か VPNのインターフェースのみ。トークン認証を付ける | 決定 |
| D5 | 接続ごとの状態 | **持たない**。状態は「名前のついたリソース」としてサーバーに置く | 案 |
| D6 | 状態の通知 | WebSocketではなく **SSE** を第一候補にする | 案（設計草案 v0.1 の「WebSocket」を置き換える） |
| D7 | WebSocket | 基本の入口にはしない。スマホでキャラを指でドラッグするような、1秒間に何十回も命令を送るリアルタイムの手動操作を入れるときに、**その用途に限って追加**する | 案 |
| D8 | ブラウザから | HTTPとSSEなので、ブラウザのJavaScriptからそのまま使える。操作画面を別のドメインから配信する場合はCORSを設定する | 案 |
| D9 | ユーザー定義の動き | 命令は**データ（JSON）**で表し、コードは受け取らない。スクリプトを許す場合はWebAssemblyのサンドボックスの中で動かす | 案 |

---

## 1. 入口の全体像

```mermaid
flowchart LR
    subgraph people["人"]
        ME["自分<br/>（PC・スマホ・タブレット）"]
    end
    subgraph programs["プログラム"]
        CTRL["出現コントローラー"]
        MCP["MCPサーバー<br/>（LLM）"]
        SCRIPT["自作スクリプト"]
    end
    ME --> CLI["overlive CLI"]
    CLI --> API["HTTP API<br/>/v1/..."]
    CTRL --> API
    MCP --> API
    SCRIPT --> API
    API --> ENG["描画エンジン"]
    API --> LOG[("コマンドログ")]
```

全員が同じHTTP APIを通る。そのため、どこから来た命令も同じ形でログに残る。

---

## 2. 背景: 既存製品のプロトコル

### 2.1 運び方と中身を分けて見る

| 製品 | 運び方（土台） | 中身（命令の語彙と書式） | 状態の通知 |
|---|---|---|---|
| CasparCG | 素のTCP（5250番） | **AMCP**: `PLAY 1-10 MY_FILE` のようなテキスト。返事は `202 PLAY OK` のような3桁の番号つき | OSC（UDP、一方通行） |
| OBS | WebSocket | **obs-websocket のJSON**: `SetSceneItemTransform` など | 同じWebSocketでイベント |
| Overlive（本案） | **HTTP** | **OverliveのJSON**: `tween`、`show` など | **SSE**（HTTPのまま送り続ける） |

- **命令の語彙はどの製品でも独自**。Overliveの語彙も独自になる。これは避けられない
- 差が出るのは**土台**。AMCPのように素のTCPに独自テキストを流すと、行の区切り、返事の番号、複数行の返事の扱いまで、言語ごとにクライアントを書く必要がある。HTTP＋JSONなら、その部分はどの言語にも標準の道具がある
- 語彙はOpenAPI（API）と JSON Schema（命令）で**機械が読める形で公開**する。クライアントの自動生成や、LLMが命令の形を理解するのに使える

### 2.2 CasparCGが独自プロトコル（AMCP）を使う理由（推測）

公式の説明は見つからなかった。以下は、生まれた時代とソースコードから推測した理由。

| 理由 | 内容 |
|---|---|
| 時代 | 2006年にスウェーデンの公共放送SVTの社内ツールとして誕生。WebSocket（2011年に標準化）もなく、HTTP＋JSONのAPIも今ほど一般的でなかった |
| 使い方 | 放送局の閉じた社内ネットワークで、操作卓がサーバーにつなぎっぱなしにする |
| 手軽さ | telnetでつないで命令を手で打てる。現場でその場で試せる |
| 接続に頼る機能 | BEGIN/COMMIT、LOCK、OSCの送り先が「つなぎっぱなしの接続」を前提にしている（§3） |
| 変えにくさ | AMCPを話す操作卓・ライブラリが多く育ち、変えると全部が動かなくなる。ブラウザから使いたい人は、AMCPとHTTPを変換するプロセスを間に挟んでいる |

なお、CasparCG自身も新しく作った部分（素材一覧やサムネイル）は別サービスに分け、HTTPで呼ぶ形にしている。

### 2.3 OBSがWebSocketを使う理由（推測）

WebSocketも、2011年に標準化（RFC 6455）された汎用のプロトコル。最初は普通のHTTPリクエストとして始まり、そこから「つなぎっぱなしで双方向にメッセージをやり取りする接続」に切り替わる。obs-websocketは、この標準の運び方の上に独自のメッセージ（`Hello`、`Identify`、`Identified`、`Reidentify`、`Event`、`Request`、`RequestResponse`、`RequestBatch`、`RequestBatchResponse` の9種類）を載せている。

公式の説明は見つからなかった。以下は、生まれた経緯から推測した理由。

| 理由 | 内容 |
|---|---|
| ブラウザやスマホから操作するため | 2016年11月に外部プラグインとして公開。当初から「同じLAN内の別の人・スマホ・アプリからの遠隔操作」が目的で、WebSocketに対応したブラウザならどの端末からでも使える、と説明されていた。Webページは素のTCPを開けないので、当時つなぎっぱなしの双方向通信を持つ方法は実質WebSocketだけだった |
| 通知が主役 | OBSはPCの前の人がGUIで同時に操作する。シーン切り替えや配信開始を、リモートの操作画面へすぐ反映する必要がある。命令と通知を1本の接続で両方向に流せる |
| 前身からの引き継ぎ | 旧OBS（OBS Classic）向けのOBSRemoteのプロトコルを土台にしていた |
| すぐ効く操作 | Stream Deckのボタンのような操作は、押すたびに接続をやり直すより、つなぎっぱなしのほうが速く反応する |

### 2.4 3つのプロトコルの比較: 時代と「誰が操作するか」

| | CasparCG（AMCP） | OBS（obs-websocket） | Overlive（本案） |
|---|---|---|---|
| 生まれた年 | 2006年 | 2016年 | 2026年 |
| 主な相手 | 放送局の操作卓ソフト | ブラウザ、スマホ、Stream Deck | プログラム（CLI、コントローラー、LLM） |
| 運び方 | 素のTCP | WebSocket | HTTP（通知はSSE） |
| 状態を変えるのは | オペレーター | **GUIの前の人**と、リモートの操作 | 主に命令を送るプログラム |
| 通知の重み | 中 | **高**（人の操作をすぐ反映する） | 中（命令の結果が分かればよい） |
| ブラウザから直接使えるか | ×（変換役が要る） | ○（JavaScriptから） | ○（JavaScriptから。GETはアドレスバーからも） |

どのプロトコルも、その時代に「誰が操作するか」に合わせて選ばれている。

- **HTTPの選択の裏づけ**: OBSの世界にもHTTPで使いたいという需要がある。obs-websocketのメンテナーの1人が、HTTPリクエストでobs-websocket 5.xを操作するための「obs-websocket-http」を公開している。スクリプトや `curl` から1回だけ命令を送る用途には、つなぎっぱなしの接続は手間になる
- **WebSocketが向く場面**: 1秒間に何十回も命令を送るリアルタイムの手動操作。Overliveでは、その用途に限って後から追加する（D7）

### 2.5 ブラウザから使えるか

「ブラウザで使える」とは、**Webページ上のJavaScriptから使えるか**ということ。

| プロトコル | ブラウザから | 方法 |
|---|---|---|
| HTTP | ◎ | アドレスバー（GETのみ）、JavaScriptの `fetch` |
| SSE | ◎ | JavaScriptの `EventSource` |
| WebSocket | ○ | JavaScriptの `WebSocket` API。アドレスバーからは開けない |
| AMCP（素のTCP） | × | Webページからは素のTCP接続を開けない |
| OSC（UDP） | × | 同上 |

- ブラウザは安全のため、Webページに素のTCP接続を開かせない。開けたら、悪意のあるページを見ただけで、そのPCから社内の機器に勝手に命令を送られてしまう
- WebSocketは、HTTPとして始まりサーバーが応じたときだけ切り替わるので、WebSocketに対応していない機器には話しかけられない。サーバーは接続元のページ（Origin）を確かめて断ることもできる
- CasparCGをブラウザから使いたい人が、AMCP/OSCとHTTPを変換するプロセスを間に挟んでいるのはこのため
- Overliveは HTTP＋SSE なので、ブラウザからそのまま使える。操作画面を**別のドメイン**から配信する場合は、APIの側でCORS（どのドメインのページからの呼び出しを許すか）を設定する。操作画面をAPIと同じサーバーから配信すれば不要

仕組みの詳しい説明は [`reference-browser-runtime.md`](./reference-browser-runtime.md) にまとめた。

---

## 3. AMCPは接続に状態を持たせている

### 3.1 何のための状態か

AMCPは、**接続そのものをクライアントの身元として使い**、クライアントごとの小さな状態をそこにぶら下げている。

| 機能 | 何をするか | 接続との関係 | 複数卓との関係 |
|---|---|---|---|
| LOCK | チャンネルを他の卓から触れなくする | ロックの持ち主 ＝ 接続 | **まさに複数卓のため** |
| BEGIN / COMMIT | 複数の命令をまとめて一度に実行する | 「まとめ中」の状態を接続ごとに持つ | 半分。他の卓の命令が割り込まないよう接続ごとに分ける。ただし卓が1つでも「まとめ中」の状態は要る |
| OSCの送り先 | 状態をUDPで送り返す | AMCPでつなぐと、そのIPアドレスが送り先として自動登録され、切断で消える | 「誰に送り返すか」を決めるため |

**画面の状態の大部分**（どのレイヤーで何が再生中か、各レイヤーの位置や不透明度）は、接続とは関係なくサーバー側にある。接続に持たせているのは、クライアントごとの小さな状態だけ。

### 3.2 HTTPで同じことをするとき

HTTPには「接続」に状態を持たせる前提がない（ステートレス）。ただしそれは「サーバーが状態を持たない」という意味ではない。**どの接続から来たかに頼らず、毎回のリクエストに必要な情報（トークンやID）を全部載せる**という意味。状態は、IDのついたリソースとしてサーバーに置いてよい。

```mermaid
flowchart TB
    subgraph amcp["AMCP: 状態を接続に持たせる"]
        direction LR
        A1["卓A"] === CA["接続A<br/>ロック・まとめ中・OSC送り先"]
        A2["卓B"] === CB["接続B<br/>ロック・まとめ中・OSC送り先"]
        CA --> SA["サーバー<br/>画面の状態"]
        CB --> SA
    end
    subgraph http["Overlive: 状態をリソースに持たせる"]
        direction LR
        H1["PC"] --> R["HTTP API<br/>毎回トークンとIDを提示"]
        H2["スマホ"] --> R
        R --> SH["サーバー<br/>画面の状態＋リース表＋命令ID"]
    end
    amcp ~~~ http
```

---

## 4. 状態の分類と置き場

### 4.1 2種類の状態

| 種類 | 例 | AMCPでの置き場 | Overlive（HTTP）での置き場 |
|---|---|---|---|
| **画面・配信の状態** | オブジェクト、進行中のtween、予約された命令、コマンドログ | サーバー | サーバー（どのみち必要。プロトコルとは無関係） |
| **クライアントごとの状態** | 誰の命令か、ロックの持ち主、通知をどこまで受け取ったか、処理済みの命令ID | 接続 | **サーバー上のリソース**（トークンやIDで引く）。一部はクライアントが持ち、毎回提示する |

新しく仕組みを考える必要があるのは、下の段。

| クライアントごとの状態 | 置き場 | 引くための鍵 |
|---|---|---|
| 誰の命令か | サーバー（トークンと発行者の対応表） | `Authorization` ヘッダーのトークン |
| ロックの持ち主 | サーバー（リース表） | `lease_id` |
| 処理済みの命令 | サーバー（コマンドログが兼ねる） | `Idempotency-Key` |
| 通知をどこまで受け取ったか | **クライアント** | 再接続時に `Last-Event-ID` として提示 |

### 4.2 一番考える必要があるのは「後片づけ」

接続にぶら下げた状態は、**切断すれば自動で消える**。サーバーに置いた状態は、**誰かが消さないと残り続ける**。HTTPには「切断」の合図がないので、状態ごとに寿命を決める。

| 状態 | 寿命の決め方 | 値（例・仮） |
|---|---|---|
| リース | 期限（TTL）が来たら自動で外れる。使い続けるなら期限内に更新 | 30秒、更新は10秒ごと |
| 冪等キーの記録 | 一定時間で破棄（コマンドログ本体は残す） | 24時間 |
| 通知の履歴 | 再接続で「続きから」を返せる範囲だけ残す | 直近1時間 または 直近1万件 |
| トークン | 明示的に無効化するまで有効。端末をなくしたらその端末の分だけ無効化 | — |

```mermaid
stateDiagram-v2
    [*] --> 有効: リースを発行
    有効 --> 有効: 期限内に更新
    有効 --> 解放済み: 持ち主が解放
    有効 --> 期限切れ: 更新が途絶えた
    解放済み --> [*]
    期限切れ --> [*]
```

AMCPのLOCKは、卓のPCがスリープしてもTCPの接続が残っていれば握られたままになる。期限つきのリースなら、更新が止まった時点で自然に外れる。

---

## 5. AMCPの機能をHTTPで表す

| AMCPの機能 | HTTPでの形 | 状態 |
|---|---|---|
| BEGIN / COMMIT | 命令の**配列を1回のリクエスト**で送る。全部を検証してから受け付け、1つでも不正なら全部を拒否する | **不要**になる |
| 同じフレームで開始（MIXER COMMIT） | 同じ `at` を指定すれば同じフレームで始まる | 不要 |
| LOCK | **期限つきのリース**をリソースとして発行 | リース表（寿命あり） |
| OSCの状態通知 | **SSE**で購読。各イベントに通し番号を付ける | 通知の履歴（寿命あり）＋クライアント側の `Last-Event-ID` |
| （AMCPにはない）重複の防止 | **冪等キー**。同じキーの2回目は実行せず、1回目の結果を返す | コマンドログが兼ねる |

### 5.1 HTTPだからこそ必要: 重複の防止

HTTPでは「送ったが返事が来ない」ときにクライアントが再送する。最初のリクエストが実は届いていたら、キャラが2回出てしまう。

```mermaid
sequenceDiagram
    participant C as クライアント（CLI）
    participant A as HTTP API
    participant L as コマンドログ
    C->>A: POST /v1/commands（Idempotency-Key: K1）
    A->>L: K1 を記録して命令を予約
    A--xC: 返事が途中で失われる
    Note over C: タイムアウト。同じキーで再送
    C->>A: POST /v1/commands（Idempotency-Key: K1）
    A->>L: K1 は記録済み
    A-->>C: 1回目と同じ結果を返す（再実行しない）
```

- 同じキーで**中身が違う**リクエストが来たら、エラー（422）にする
- 冪等キーはクライアントが決める一意のID。命令IDとしてコマンドログの主キーにもなり、「ログによる再現と証明」（設計草案 §6.5）につながる

### 5.2 状態の通知はSSE

命令はPOSTで送るので、通知はサーバーからの一方通行で足りる。

| 観点 | SSE | WebSocket |
|---|---|---|
| 方向 | サーバー → クライアントの一方通行 | 双方向 |
| 中身の確認 | `curl -N` でそのまま見られる | 専用のクライアントが要る |
| 再接続と続きから | `Last-Event-ID` が仕組みとして標準で入っている | 自分で作る |
| VPN・プロキシ | 普通のHTTPなので素直に通る | 通ることが多いが、HTTPから切り替える手順が挟まる |

```mermaid
sequenceDiagram
    participant C as クライアント
    participant A as HTTP API（SSE）
    C->>A: GET /v1/events
    A-->>C: id: 1041 tween.started
    A-->>C: id: 1042 tween.finished
    Note over C,A: 回線が切れる
    C->>A: GET /v1/events（Last-Event-ID: 1042）
    A-->>C: id: 1043 から続きを送る
```

---

## 6. 1ユーザー・複数クライアント・複数端末

### 6.1 1ユーザーなら接続の状態はゼロでよい

| 状態 | 1ユーザーで必要か | 理由 |
|---|---|---|
| ロックの持ち主 | 不要 | 取り合う相手がいない |
| まとめ中のフラグ | 不要 | 配列を1回で送れば済む |
| 通知の送り先 | 不要 | 購読するならクライアントが自分で接続しに行く |
| 冪等キーの記録 | **必要** | 再送はネットワークの都合で起きる。人数とは無関係 |
| トークン | **必要** | 「誰か」ではなく「操作してよいか」を確かめるため |

### 6.2 ただし、1ユーザーでもクライアントは複数になる

```mermaid
flowchart LR
    ME["自分（1人）"] --> CLI["CLIで手動操作"]
    AUTO["出現コントローラー<br/>（自動で抽選）"]
    LLM["MCP経由のLLM<br/>（将来）"]
    CLI --> API["HTTP API"]
    AUTO --> API
    LLM --> API
    API --> CAT["オブジェクト cat"]
```

コントローラーが `cat` を右へ動かしている最中に、手動で `cat` を左へ動かしたらどうなるか。1ユーザーならロックは要らず、**ルールを決めれば済む**。

| ルール | 内容 |
|---|---|
| **後勝ち**（案・既定） | 同じオブジェクトの**同じ項目**に新しいtweenが来たら、進行中のtweenを打ち切り、**今の値を始点にして**新しい目標へ向かい直す。打ち切ったことは `tween.cancelled`（理由: `superseded`）として通知する |
| 項目が違えば並行 | `pos` の移動と `opacity` のフェードは同時に進む |
| 削除は全部止める | オブジェクトを消したら、そのオブジェクトのtweenはすべて止める |
| 持ち場を分ける（運用） | コントローラーが出すキャラと手動で出すオブジェクトを、名前で分けておく |

CasparCGも、変形の命令が来るとその時点の値を始点にして新しいtweenを作り直している（ソースの `apply_transforms`）。

```mermaid
sequenceDiagram
    participant AUTO as 出現コントローラー
    participant CLI as CLI（手動）
    participant ENG as エンジン
    AUTO->>ENG: cat.pos を (0.1, 0.8) から (0.9, 0.8) へ 3秒（linear）
    Note over ENG: 1秒経過。cat は (0.37, 0.8) 付近
    CLI->>ENG: cat.pos を (0.1, 0.8) へ 2秒
    ENG-->>AUTO: tween.cancelled（superseded）
    Note over ENG: (0.37, 0.8) から (0.1, 0.8) へ向かい直す
```

### 6.3 複数端末から使うとき

保つべきなのは**端末ごとの状態ではなく、全端末で共有する「画面の状態」**。

```mermaid
flowchart LR
    PC["PC"] --> API["HTTP API"]
    PH["スマホ"] --> API
    TB["タブレット"] --> API
    API --> ST["画面の状態<br/>（1つだけの正）"]
```

- どの端末から `GET /v1/state` を呼んでも同じ状態が返り、どの端末から命令を送っても同じ画面に効く
- 接続に状態がぶら下がっていないので、**PCで始めた操作をスマホでそのまま続けられる**。引き継ぎという作業がそもそも要らない
- 端末ごとに分けて持つとよいのは**トークン**だけ（なくした端末の分だけ無効化できる、ログに「どの端末から」が残る）。MVPではトークン1つで始める

### 6.4 OBSの複数クライアント対応との比較

OBS（obs-websocket）は、複数の端末から**つなぐことはできる**が、複数の端末から**使うことを前提にした設計ではない**。前提は「PCの前に操作する人が1人いて、リモート操作はおまけ」。obs-websocketのソースで確認した。

| 観点 | OBS（obs-websocket） | Overlive（本案） |
|---|---|---|
| 同時接続 | できる。接続ごとのセッションを一覧で持つ | できる。接続には状態を持たない |
| 状態の置き場 | 接続ごとのセッション（認証済みか、購読するイベント、プロトコルの版）。AMCPと同じく接続に持たせている | 画面の状態はサーバー、クライアントごとの状態はリソース（§4） |
| 通知 | 認証済みで、そのイベントを購読している全セッションに配る | SSEで購読（§5.2） |
| 誰の操作か | 区別しない。サーバーのパスワード1つを全クライアントで共有 | トークン（後で端末ごと） |
| 端末をなくしたら | パスワードを変えるしかなく、全端末が影響を受ける | その端末のトークンだけ無効にする |
| 取り合い | ロックも持ち主の概念もない。届いた順に実行するだけ | 後勝ちのルールを明文化（§6.2）。将来はリース |
| 再送 | `requestId` は返事との対応づけ用で、重複は防がない | 冪等キーで二重実行を防ぐ（§5.1） |
| まとめて実行 | `RequestBatch`: 1メッセージに複数のリクエストを入れる。順に・並列に・フレームに合わせて1つずつ、を選べる | 命令の配列を1回で送る（§5）。**同じ発想で、方向性の裏づけになる** |
| 本体の前提 | PCの前で人がGUIを操作する | 無人で動き続ける |

これはOBSの欠点というより、人がPCの前にいる道具としての自然な割り切り。Overliveは「無人で、命令するのはプログラムと複数の端末」という前提なので、誰が操作したか・取り合い・再送を最初から設計に入れる。差別化の候補5（今どきの操作口、設計草案 §3）を補強する材料になる。

---

## 7. エンドポイント（案）

| メソッド | パス | 用途 | 段階 |
|---|---|---|---|
| `POST` | `/v1/commands` | 命令を送る（1つでも配列でも）。命令IDと実行フレームを返す | MVP |
| `GET` | `/v1/commands/{id}` | 命令の状態（予約中・実行済み・打ち切り・失敗） | MVP |
| `GET` | `/v1/state` | 今の画面の状態（オブジェクト一覧、進行中のtween） | MVP |
| `GET` | `/healthz` | 動いているか（設計草案 §8） | MVP |
| `GET` | `/v1/events` | SSEで状態の変化を購読。`Last-Event-ID` で続きから | Phase 2 |
| `GET` | `/metrics` | fps、描画時間と持ち時間の比など | Phase 2 |
| `POST` | `/v1/leases` | オブジェクトの専有を申請。`lease_id` と有効期限を返す | 複数人・複数プログラムで使うようになってから |
| `POST` | `/v1/leases/{id}/renew` | リースの延長 | 同上 |
| `DELETE` | `/v1/leases/{id}` | リースの解放 | 同上 |

### 7.1 リクエストの例

```http
POST /v1/commands HTTP/1.1
Authorization: Bearer <token>
Idempotency-Key: 01JFZ8K3Q7V2M4N6P8R0S2T4W6
Content-Type: application/json

{
  "commands": [
    { "op": "object.add", "name": "cat", "asset": "cat.png", "pos": [0.1, 0.8], "visible": false },
    { "op": "show", "target": "cat", "enter": "fade", "duration": "8s", "at": { "type": "now" } },
    { "op": "tween", "target": "cat", "prop": "pos", "to": [0.7, 0.8],
      "over": "3s", "easing": "ease-out", "at": { "type": "now" } }
  ]
}
```

### 7.2 返事の例

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{
  "commands": [
    { "id": "01JFZ8K3Q7V2M4N6P8R0S2T4W6.0", "status": "scheduled", "frame": 108000 },
    { "id": "01JFZ8K3Q7V2M4N6P8R0S2T4W6.1", "status": "scheduled", "frame": 108000 },
    { "id": "01JFZ8K3Q7V2M4N6P8R0S2T4W6.2", "status": "scheduled", "frame": 108000 }
  ]
}
```

| 返事 | 意味 |
|---|---|
| `202 Accepted` | 受け付けて予約した（実行は指定のフレームで） |
| `400 Bad Request` | 命令の形が不正。配列のうち1つでも不正なら全部を拒否 |
| `401 Unauthorized` | トークンがない・無効 |
| `409 Conflict` | 他者のリースがかかったオブジェクトを操作しようとした（リース導入後） |
| `422 Unprocessable Content` | 同じ冪等キーで中身の違うリクエストが来た |

### 7.3 イベントの例（SSE）

```
id: 1042
event: tween.finished
data: {"target":"cat","prop":"pos","frame":108090,"command_id":"01JFZ8K3Q7V2M4N6P8R0S2T4W6.2"}
```

| イベント | 意味 |
|---|---|
| `command.scheduled` / `command.executed` | 命令が予約された / 実行された |
| `tween.started` / `tween.finished` / `tween.cancelled` | tweenの開始 / 完了 / 打ち切り |
| `object.shown` / `object.hidden` | オブジェクトの表示 / 非表示 |
| `stream.live` / `stream.down` | 配信が流れている / 止まった |

---

## 8. 安全

| 項目 | 方針 |
|---|---|
| 公開範囲 | 待ち受けは localhost か VPNのインターフェースのみ。ポートはインターネットに開けない |
| 認証 | `Authorization: Bearer` のトークン。MVPは1つ、後で端末ごとに発行 |
| 通信の暗号化 | VPN（WireGuard など）の中を通す前提。VPNを使わない構成にするならHTTPSにする |
| 版の管理 | パスに `/v1` を付け、互換性を壊す変更は `/v2` で出す |
| ブラウザからの呼び出し | 操作画面を別ドメインから配信する場合のみCORSを設定し、許すドメインを絞る（D8） |
| ユーザー定義の動き | 命令は**データ（JSON）**だけを受け取り、コードは受け取らない。安全かどうかは言語の性質ではなく「実行環境が何に触らせるか」で決まるため、データだけなら配信者側で第三者のコードが動くことはない（構想草案 v0.3 §8.4）。スクリプトを許す場合は、ファイル・ネットワークに触れないWebAssemblyのサンドボックスの中で動かす（D9） |

> 「安全は言語ではなく実行環境で決まる」ことの詳しい説明は [`reference-browser-runtime.md`](./reference-browser-runtime.md) §5 を参照。

---

## 9. MVPの範囲

| 入れる | 後回し |
|---|---|
| `POST /v1/commands`（配列でまとめて送れる） | SSEでの購読（`/v1/events`） |
| 冪等キー（コマンドログが兼ねる） | リース |
| `GET /v1/state`、`GET /v1/commands/{id}` | 端末ごとのトークン |
| トークン1つ | `/metrics` |
| 後勝ちのルール | OpenAPI・JSON Schemaの公開 |
| `/healthz` | MCPサーバー |
| | Web の最小の操作画面（Phase 2 の最初。§9.1） |

MVPでサーバーが持つ状態は、**画面の状態**と**コマンドログ（冪等キーを兼ねる）**の2つだけ。接続ごとの状態は持たない。

### 9.1 Web の操作画面に向けて（Phase 2 の最初）

Web の最小の操作画面は Phase 2 の最初に足す（D3）。Phase 1 では画面を作らないが、後から足しやすいように、API を次の形にしておく。

| Phase 1 で用意しておくこと | 理由 |
|---|---|
| 名前つきの演出を、1回のリクエストで出せる | 画面のボタン1つが、リクエスト1つに対応する |
| 今の画面の状態を取得できる（`GET /v1/state`） | 画面に「今、何が出ているか」を表示する |
| ブラウザから呼ぶときの認証の方法を決めておく | トークンの渡し方が CLI と変わるため（§10） |

操作画面の範囲:

| 入れる | 入れない |
|---|---|
| 名前つきの演出を出すボタン | 演出を作る・編集する機能（設定ファイルで行う） |
| 今の画面の状態の表示 | 素材の配置を画面上で動かす編集画面 |

Phase 1 の間の代用:

- 外出先のノートPCから、VPN 経由で CLI を使う
- スマホのショートカット機能から、HTTP の API を直接呼ぶ

---

## 10. 未決事項

- [ ] 配列の命令の「まとめて」の範囲: 受け付け（検証）だけを全部か無しにするか、実行まで含めるか
- [ ] すでに過ぎた時刻（`at`）の命令の扱い: すぐ実行か拒否か
- [ ] 冪等キー・通知の履歴を残す期間
- [ ] 命令IDの形式（ULIDなど、時刻順に並ぶもの）
- [ ] 実行中のtweenの「今の値」を `GET /v1/state` でどこまで返すか（目標値だけか、現在値もか）
- [ ] 後勝ち以外のルール（先勝ち、優先度）を選べるようにするか
- [ ] OpenAPI と JSON Schema をどこで管理し、CLIのコードをそこから生成するか
- [ ] ブラウザから呼ぶときの認証の方法（トークンの渡し方、CORS の設定）
- [ ] 操作画面をどこから配信するか（Overlive のサーバー自身か、別の場所か）

---

## 付録: 参照

- CasparCG: [AMCP Protocol](https://casparcg.com/docs/wiki/protocols/amcp-protocol)、[OSC Protocol](https://casparcg.com/docs/wiki/protocols/osc-protocol)、[List of clients](https://casparcg.com/docs/wiki/related-projects/list-of-clients-for-controlling-casparcg)
- CasparCG ソース: [CasparCG/server](https://github.com/CasparCG/server)（`src/protocol/amcp/AMCPProtocolStrategy.cpp` の BEGIN/COMMIT、`src/protocol/amcp/AMCPCommandsImpl.cpp` の LOCK、`src/core/producer/stage.cpp` の `apply_transforms`）
- CasparCG の HTTP 化の例: caspar-AV（AMCP/OSC を REST＋WebSocket に変換する Rust のプロセス）
- OBS: [obsproject/obs-websocket](https://github.com/obsproject/obs-websocket)（`src/websocketserver/WebSocketServer.h` のセッション一覧、`src/websocketserver/rpc/WebSocketSession.h`、`src/websocketserver/WebSocketServer_Protocol.cpp` のイベント配信と `requestId`、`src/websocketserver/types/WebSocketOpCode.h`、`src/requesthandler/RequestBatchHandler.cpp`、`src/Config.h`）
- OBS の経緯: [obs-websocket のフォーラムのスレッド](https://obsproject.com/forum/threads/obs-websocket-remote-control-of-obs-studio-made-easy.58018/)（2016年の公開時の説明、OBSRemote のプロトコルが土台）、[OBS Remote Control Guide](https://obsproject.com/kb/remote-control-guide)（OBS 28 から同梱）
- 参考ドキュメント: [`reference-browser-runtime.md`](./reference-browser-runtime.md)（ブラウザで使えるプロトコル、JavaScriptエンジン、WebAssembly、安全性）
