# 職務経歴書

最終更新: 2026/12/18

## プロフィール

### 基本情報

|項目|内容|
|---|---|
|名前|おくの|
|職種|中小規模Web開発（`TypeScript`）|
|実務年数|1年8ヶ月|
|担当工程|詳細仕様検討、技術選定、各種設計、実装、公開、保守など全般|
|実装領域|フロントエンドFE, バックエンドBE, クラウドインフラ, その他|
|技術スタック例|![Skill Icons](https://skills.syvixor.com/api/icons?i=html,tailwindcss,typescript,reactjs,tanstack,nextjs,shadcnui,nodejs,hono,drizzle,prisma,betterauth,java,spring,openapi,graphql,postgresql,supabase,cloudflare,amazonwebservices,docker,github,githubactions,zshell,opencode,zed,cursor&perline=9&radius=40)|
|担当プロダクト例|- 自社Webサイト用RAGチャットボット<br>- タスク管理＆通知社内システム<br>- 建設業者CRM兼案件仲介Webサービス<br>- トランクルーム検索予約サービス保守|
|職務経歴書URL|[github.com/ok200ok](https://github.com/ok200ok)|
|16タイプ|INTP論理学者|

### 資格

|取得日|資格名|
|---|---|
|2026年9月|AWS認定 SAA|
|2026年5月|IPA 基本情報技術者試験|
|2021年|証券アナリスト1次試験、証券外務員一種など金融系|

## 職務要約

社員10名ほどのWeb制作会社にて1年8ヶ月間、`TypeScript`言語での中小規模Web開発業務全般を基本単独で主担当しました。具体的な主業務は**詳細仕様の検討と提案、技術選定、各種設計、FE/BE/インフラ層の実装、ドキュメント作成運用、公開、継続保守など**です。UX向上や将来性の視点も持ちながら、機能仕様やUI改善などを自ら検討・提案してきました。その他並行業務では全社のHP制作案件ごとにホスト先PaaSインフラとDNS管理、既存開発案件の引き継ぎ保守、脆弱性対応、開発環境の整備、技術系記事の執筆なども担当しました。

<details>
  <summary><h2 id="業務スキル">業務スキル</h2></summary>

すべて中小規模Web開発におけるものです

### 要求整理、技術選定、仕様検討・提案

- 社内ディレクターからヒアリング、機能要件整理・相談
- 比較調査と技術選定（UIライブラリ、RAG機構などを新たに導入し実装工数や属人性削減）
- 詳細仕様検討（[職務経歴1-1](#詳細仕様の検討・提案・実装)）

（🙇‍♂️**↑内部リンク先の折りたたみ状態が開いていれば、有効に遷移します**🙇‍♂️）

### RDBテーブル設計、URLパス設計など

10〜15程度のテーブル規模であれば、AI不使用でも要件定義済みの平文からERDまで作成可能です

- カラム列、リレーション、ERD作成
- URLパス設計（Webアプリ、バックエンドAPI）
- ディレクトリ設計（特にFBルーティングでは凝集性を意識）

### フロントエンドFE実装

- ワイヤーフレームWF改善提案と実装（検索関連UI、トーストUIの追加など）
- デザイン要件に応じてUIライブラリを使い分けながらマークアップ（[職務経歴1-1](#課題、筆者の取り組み、結果など)など）
- Reactコンポーネント設計・実装（クラサバ境界、レンダリングをブロックしないデータフェッチなどを特に意識）
- 入力バリデーション定義とフォーム実装（`Zod`, `ReactHookForm`）
- クエリパラメータや`Zustand`などを用いたUI状態管理

### バックエンドBE実装

下記を実装するREST API構築（`Hono`, `NestJS`, `Spring`）、またはServer Functions構築（`TanStack Start`, `Next.js`）

- ORMによるCRUD操作（`Drizzle`, `Prisma`, `MyBatis`）
- ソーシャルログイン、パスワード認証（`BetterAuth`, `Supabase Auth`, `Spring Security`）
- アクセス制御認可処理
- メール配信（`Amazon SES`）、RAG応答、`GAS`実行、`Slack`, `Notion`など外部SaaSのAPI利用

### インフラ関連（基本PaaS型、自己学習にてDockerコンテナ型）

- 開発用ローカルDB（`Docker compose`で任意のRDBMS）
- 本番用リモートDBデプロイ（`Supabase`, `NeonDB`, `Cloudflare D1`、`Docker`コンテナ）
- 本番用アプリデプロイ、プレビュー環境認証保護やリダイレクトの設定（`Cloudflare Workers`, `Amplify`, `Vercel`, `Docker`コンテナ）
- 2度のPaaSインフラ移行（[職務経歴1-1](#筆者の担当業務詳細1-1)）
- 各種DNSレコード設定（[職務経歴1-ex](#HP制作案件ごとにPaaSインフラとDNSの管理)）

### DevOpsなど他

- GitとクラウドPaaSの運用方針提案、合意形成
- CI/CDパイプライン構築（`Github Actions`）
- リンター設定、コンフィグまわり（本番や開発用インフラのIaCなど）
- AIエージェント環境整備（2026年末現在`Pstack`を個人学習中）

</details>

<details>
  <summary><h2>技術スタック詳細</h2></summary>

個人学習した技術も含めています。

### フロントエンドFE

`HTML`, `TailwindCSS`, `CSSModules`, `TypeScript5`, `Vite`, `Astro`, `React19`, `TanStack Start/Router`, `Next.js14,15 AppRouter`, `Shadcn/ui`, `RadixUI`, `Zustand`, `TanStack Query/Table/Form`, `ReactHookForm`, `Zod4`

### バックエンドBE

`Node.js(TS)`, `Hono`, `NestJS`, `DrizzleORM`, `PrismaORM`, `BetterAuth`

`Java21`, `Spring Framework(Web/JPA/MyBatisORM/Security/Validation/Thymeleaf)`, `JUnit5`, `Mockito`

`SQL`, `SQLite`, `PostgreSQL`, `NeonDB`, `Supabase ORM/DB/Auth/Storage`

### その他 / DevOps

`Github Actions/Projects/Pages`, `Docker`, `Testcontainers`, `OpenAPI/SwaggerUI`, `GraphQL(Apollo/Codegen)`, `ESLint`, `Prettier`, `Biome`, `Turborepo`

### クラウドインフラ（PaaS / AWS）

`Cloudflare Workers/Pages/D1/DNS/Access`, `Vercel`, `Netlify`, `Render`

`AWS Amplify`, `IAM`, `EventBridge`, `Lambda`, `SES`, `S3`, `S3 Vectors`, `Bedrock KnowledgeBase`, `Bedrock Agents`

### ツール（MacOS）

`Zsh`, `Mise`, `Ghostty`, `OpenCode`, `Github Copilot`, `Zed`, `Cursor`, `VSCode`, `Notion`, `Slack`, `MicroCMS`, `Figma`

</details>

## 職務経歴

**時系列降順**で会社、プロジェクトごとに詳述

<details>
  <summary><h3>（ex. Java職業訓練：キャルITカレッジ大阪校【2026/05 - 2026/11】）</h3></summary>

#### 受講理由

1. 中規模以上プロダクトのバックエンド開発へキャリアを移行するため、IT基礎知識や技術スタックなど根本から習得し直す必要性を実務経験を通して感じていたため
2. 未経験独学時代に学習量が多い技術の勉強に熱中した結果、大きく回り道してしまった[教訓](#独学のリスク)があるため

#### 学習内容

カリキュラム詳細は![こちら](/public/Java訓練カリキュラム.pdf)

##### CS基礎座学

- 5大装置とデータフロー
- 2進数、文字コード
- OS、ミドルウェア、アプリケーション
- LLMとプロンプト基礎など他

##### プロジェクトマネジメント座学

- ウォーターフォール開発とアジャイル開発モデル
- 各種テスト手法やVモデル
- UML

##### Java言語実践

- `Eclipse` IDE
- `Java21`の基本文法、応用(例外処理、ファイル入出力など他)
- オブジェクト指向（継承、多態性、カプセル化）
- 単体テスト（`JUnit5`）

##### RDB(Postgres)とSQL実践

- DML, DDL
- テーブル設計とリレーション

##### Webアプリ開発実践（Spring Framework）

- Spring基本概念（依存性注入、AOP、MVCモデルなど）
- Webの仕組みとHTTP
- `Spring`各種モジュール（`Web/MyBatisORM/Thymeleaf/Security`）
- 個人プロジェクト（[tdd-openapi-spring](https://github.com/ok200ok#%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3%E5%AD%A6%E7%BF%92)）

</details>

---

### 1. 千葉のWeb制作会社【2024/07 - 2026/02】

`Next.js AppRouter`でのWebアプリ開発に即参加できる会社のみに絞った就活を経て、エンジニアキャリアを始めた最初の会社です。`TypeScript`言語での中小規模Web開発業務に従事しました。慢性的な開発リソース不足もあり、**基本単独で開発業務全般を担当**してきました（開発職の先輩が在籍中は適宜相談してご協力頂きました）。UX向上や将来性の視点も持ちながら、機能仕様やUI改善などを自ら検討・提案してきました。

|項目|内容|
|---|---|
|事業内容|企業HP受託制作、Web/SNSマーケティング、記事コンテンツ制作、Webアプリ受託開発|
|取引業態|元請け直接取引|
|社員数|11名前後（うちマークアップエンジニアME2〜3名, 筆者含む開発エンジニア1〜2名）|
|筆者の主な業務|受託および自社の開発案件において、詳細仕様の検討と提案、技術選定、各種設計、FE/BE/インフラ層の横断的な実装、ドキュメント作成・運用、公開、継続保守など開発業務全般|
|筆者のその他業務|HP制作案件ごとにホスト先PaaSインフラとDNS管理、既存開発案件の引き継ぎ保守、脆弱性対応、開発環境の調査・整備、技術系記事執筆など|

<details>
  <summary><h4>1-3. 自社Webサイト用RAGチャットボット開発【2025/07 - 2025/11】</h4></summary>

##### 概要

**既存自社Webサイトのページ右下に配置する質疑応答RAGチャットボット**。学習・実装コストの高さによる開発長期化、他サイトへの複製展開しやすさ確保、筆者への属人化リスクなどが課題でした。これらを考慮しRAG機構本体は自前実装せず、フルマネージドサービス`Amazon Bedrock`を選定し採用しました。結果FE実装とコンソール上でのRAG機構のチューニングに注力できるようになり、およそ課題を克服しました。

大まかなアーキテクチャとしては、チャットUIからのユーザー入力をAstroバックエンド経由で`Bedrock`のAPIに渡し、その返り値を1文字ずつストリーム表示するシンプルなものです。加えてRAG関連のAWS使用料金を毎日定刻にSlack通知して、コストを継続的に監視できる仕組みも`AWS Lambda`で構築しました。

筆者が単独で要件定義、調査・技術選定、実装まで全て担当したのち、応答情報源マークダウンの作成を担当するチームに引き継いで終了しました。

##### 使用技術

- **フロントエンドFE**： `TypeScript`, `Astro`, `React19`, `RadixUI(AssistantUI Primitive)`, `CSSModules`, `Slack BlockKit`
- **バックエンドBE**：`Node.js(TS)`, `Astro APIRoutes`
- **インフラ / AWS**：`Amazon Bedrock KnowledgeBase/Agents`, `S3`, `S3 Vectors`, `IAM`, `EventBridge`, `Lambda`, `CostExplorerAPI`, `SlackAPI`, `Cloudflare Pages`(Webサイト本体)

##### チーム体制

|役割|人数|担当業務|備考|
|---|---|---|---|
|開発エンジニア（筆者）|1名|要求・機能要件整理、調査と技術選定、アーキテクチャ設計、チャットUI実装、API層や`Lambda`などBE実装、`Bedrock`内部構成、RAG出力検証・チューニング、ドキュメント作成など開発関連業務全て|筆者が単独で担当。他業務の合間で進捗|

##### 筆者の担当業務詳細

<details><summary><h6>要件整理</h6></summary>

- 強制すべきRAG応答要件
  - 事前に与えたマークダウン情報のみを参照
  - 日本語のみで返答など
- チャットUIの機能仕様（**詳細は下記**）
- コスト通知機構の機能、表示内容
  1. `EventBridge`から毎日定刻に`Lambda`を起動して下記を実行
  2. `CostExplorerAPI`から各種AWSリソースの料金を取得
  3. `Slack BlockKit`で通知UI構築
  4. Slack専用チャンネルに通知
  5. `S3`にも記録を保存
</details>

<details><summary><h6>調査と技術選定、アーキテクチャ設計</h6></summary>

- RAG技術とベクトルDBの概要を学習
- 技術選定
  - 属人リスクや他サイトでの複製展開しやすさなどを考慮して、RAG機構本体は自前実装ではなくフルマネージドサービスを利用
  - ネット上の知見数や他案件でのAWS利用を考慮して、`Google Vertex`ではなく`Amazon Bedrock`を採用
  - チャットUIの迅速な構築と、各サイトデザインに完全適応できるスタイリング柔軟性を両立させるため、`AssistantUI Primitive` + 自作CSSを採用
- 各レイヤーを接続する全体アーキテクチャ設計
  - チャットUIコンポーネント
  - ↕︎`Astro`バックエンド
  - ↕︎`Bedrock Agents`（SDK API経由）
  - ↕︎`Bedrock KnowledgeBase` (`S3 Vectors`)
  - `S3`（応答源マークダウン）
- 低コストを重視した`Bedrock KnowledgeBase`内部構成
  - ストレージ（`S3`）
  - ベクトルDB（`S3 Vectors`）
  - ベクトル変換モデル（`Cohere多言語版`）
  - 応答LLMモデル（`Claude廉価モデル`）
  - テキストデータのみ入力可能（非マルチモーダル）
- `Bedrock Agent`を追加導入して応答要件の安定化
  - 上記KBをラップしてより詳細なカスタムプロンプトを付与
  - 応答テンプレのチューニングとその反復
</details>

<details><summary><h6>チャットUI実装</h6></summary>

一般的な開閉式[Popover](https://www.radix-ui.com/primitives/docs/components/popover)

- Webサイト本体のトンマナを再現したCSS
- 応答を1文字ずつストリーム表示
- 送信・応答時、チャット内自動スクロールダウン
- 会話の保持とリセットボタン（ブラウザローカルストレージ）
- FAQ3つを事前にボタン化してチャット上部に配置
- メッセージ単位の音声読み上げ、キーボード操作などのアクセシビリティ対応
- モバイルブラウザ専用のUI挙動調整
</details>

<details><summary><h6>ドキュメント作成</h6></summary>

- エンジニア向け
  - 機能やUIの要件
  - 使用技術、内部構成、その採用理由
  - アーキテクチャ、シーケンス図解
  - 上手くいかなかったアプローチと代替案
- 運用チーム向け
  - RAG技術、`Bedrock KnowledgeBase`とは
  - ナレッジベース空間、インスタンス作成方法やその他をスクショ付きで全ステップ詳細に解説
  - 情報源マークダウンの作成方法、S3配置例
</details>

##### 課題、筆者の取り組み、結果など

|課題|取り組み|成果・備考|
|---|---|---|
|RAG機構本体の学習・実装コストが高い|比較調査、フルマネ`Bedrock KnowledgeBase`の採用|工数削減、他サイトへの複製展開性向上、属人リスク低減|
|RAG応答を安定させるには（日本語のみで回答など）|`Bedrock Agent`を追加導入してより強制力のある指示やテンプレ編集、その試行錯誤|応答の大幅な改善（導入前後で同じ質問などして検証）|
|RAG関連コストが見えないと不安|関連料金を毎日Slackに通知、S3に保存するCRON処理を`Lambda`で構築|運用性向上|
|機能的なチャットUIの迅速な構築と、各サイトデザイン再現の柔軟性を両立させるには|ヘッドレスUIライブラリ + 自作CSSの実装|機能系・状態管理系のFE工数大幅削減、他サイトへの複製展開性向上|
|非エンジニアも運用に参加可能にするには|AWSコンソール上の操作を含めた、全ステップ詳細に解説したドキュメントの作成|エンジニアチームの負担軽減、継続保守性向上|

</details>

<details><summary><h4>1-2. タスク管理＆通知社内システム開発【2025/06】</h4></summary>

##### 概要

全社的に「誰が、どういうタスクを持ち、今どういう状態にあるのか」の把握を容易にする、**Notionアプリ上に構築したタスク管理＆通知社内システム**。タスクのステータス変更およびコメント付与をトリガーとして、2秒以内に関連社員のSlackへ通知します。大まかなアーキテクチャとしては、任意のエンドポイントへHTTPリクエストを送信できる`Notion WebhookActions`という公式機能がクライアント、そのリクエストを受け取り外部API各種を叩いて情報収集と通知を行う自家製WebAPIがバックエンド、という構成です。

筆者は技術選定とアーキテクチャ設計の**2点を引き継ぎ、それ以降の**仕様策定、API本体の実装、通知UI実装、Slackチャネルアプリ実装、継続保守を担当しました。

##### 使用技術

- **フロントエンドFE**：`Notion`アプリ, `Notion WebhookActions`, `Slack`, `Slack BlockKit`
- **バックエンドBE**：`Hono`, `NotionAPI`, `SlackAPI`
- **インフラ / その他**：`Cloudflare Workers`, `Ngrok`

##### チーム体制

|役割|人数|担当業務|備考|
|---|---|---|---|
|ディレクター|2名|企画、要件定義など||
|デザイナー|1名|Figmaで通知UIデザイン作成|ディレクターとしても兼任|
|開発エンジニア（筆者）|1名|詳細仕様策定、API本体の実装、通知UI実装、Slackチャネルアプリ実装、継続保守|技術選定、アーキテクチャ設計までを担当した先輩開発者のご退職を機に、**筆者がその後引き継ぎ**|

##### 筆者の担当業務詳細

- ディレクターと共に仕様策定
  - タスク自体の項目（作業者、確認者、ステータス、開始日/期限など）
  - ステータス種別（未着手、作業中、社内確認中など全10種ほど）
  - ステータス変更時に通知を受け取る人
  - 文言・UIなど
- バックエンドAPI本体の実装
  - ステータス変更時用、コメント付与時用2つのAPIエンドポイント
  - タスクに関連する社員を特定、情報取得、通知する各クラスやメソッドなど実装
  - `NotionAPI`, `SlackAPI`と接続
  - デザイナー作成の通知UIを`Slack BlockKit`（JSON）で構築
- 継続保守
  - `NotionAPI`の破壊的変更リリースへの対応
  - 不具合時のデバッグ

##### 課題、筆者の取り組み、結果など

|課題|取り組み|成果・備考|
|---|---|---|
|実装時：ーーー|仕様策定、API本体と通知UIの実装|2人日ほど自己想定より早めに実装して運用開始|
|保守時：ーーー|ログ追跡で不具合特定・解消、外部APIの破壊的変更リリースへの対応など|一般的？な保守業務を着実にこなせた|

</details>

<details>
  <summary><h4>1-1．建設業者CRM兼案件仲介Webアプリ受託開発【2024/08 - 2025/03】</h4></summary>

##### 概要

ご依頼主の建設資材商社様が保有する取引先ネットワークを活用した、**建設業者CRM兼案件仲介Webサービス**。発注業社（元請）と受注業者（下請）を、会社または案件単位でマッチングさせる2つの仲介機能を提供するものです。ユーザー画面側にて案件登録・検索・エントリーや、業者検索・マッチ申請などができます。そして管理画面側では先方商社の各ご担当者様が、発注・受注業者双方に営業活動して仲介を手動でクロージングするという仕様のサービスです。

筆者は詳細仕様の検討と提案、技術選定、RDBテーブル設計、全ての動的ページのFEとBE実装、PaaSインフラ立ち上げ・デプロイ・移行、ドキュメント作成・運用、継続保守など開発業務を一貫して主担当しました。

##### 使用技術

- **フロントエンドFE**：`TypeScript`, `React18`, `Next.js14 AppRouter`, `CSSModules`, `TailwindCSS`, `Shadcn/ui`, `TanStack Query/Table`, `ReactHookForm`, `Zod`
- **バックエンドBE**：`Node.js(TS)`, `Next.js14(ServerActions)`, `Supabase ORM/Auth`, `GoogleMap GeocodingAPI`, `AmazonSES`, `GoogleAppScript`
- **インフラ / その他**：`Cloudflare Workers(アプリ本体)`, `OpenNext`, `Supabase DB(PostgreSQL)`, `MicroCMS`, `Figma`

##### チーム体制

|役割|人数|担当業務|備考|
|---|---|---|---|
|ディレクター|1名|顧客から要求ヒアリング、管理画面ワイヤーフレームWFの作成、筆者との仕様協議|担当者の本業は動画制作とマークアップのためアプリ開発とディレクションは未経験での挑戦。加えて**他開発案件のディレクション、HP制作案件のマークアップ業務とも同時に兼任。** 本案件中盤でご退職|
|マークアップエンジニアME|2名|静的ページマークアップ、アニメーション追加、CMS経由のブログ記事ページ、サイトマップやメタタグなどSEO関連実装|他案件と兼任|
|開発エンジニア（筆者）|1名|上記MEの担当範囲**以外**の開発関連業務。下記セクションにて詳述|本案件を専任。開発職の先輩（本案件終盤でご退職）にも適宜相談|
|デザイナー|2〜3名|URLパスの策定、ユーザー画面のWFとUIデザイン作成|他案件と兼任。本案件終盤で1名ご退職|
|マーケター|1名|ページ内文言・メール文言などの検討、マニュアル資料の作成、問い合わせ一次対応など|他案件と兼任。本案件終盤でご退職|

##### 開発環境の前提

- 会社としてWebアプリ開発の実績と機会自体が乏しいため、初実務の筆者含めて社員の知識や経験値、人員、工期など根本的なリソースが慢性的に不足。そのため具体的な仕様が事前に検討・ドキュメント化されることは無いので、開発者が**自ら仕様とアプローチを検討＆提案して進める**のが基本でした。

<h5 id="筆者の担当業務詳細1-1">筆者の担当業務詳細</h5>

大まかには上記[業務スキル](#業務スキル)に記載した内容です

- 完成イメージヒアリング、機能やUI挙動の詳細仕様を検討・提案（**下記1.**）
- DB関連
  - テーブル設計（中間テーブル込みで10ほどの規模）
  - 開発用と本番用のSupabase環境立ち上げと管理
  - `Supabase ORM/Auth/DB`の学習など
- ユーザー画面のFEとBE実装（**下記2.**）
- 管理画面のFEとBE実装（**下記3.**）
- ホスト先PaaSの立ち上げ、および2度の移行
  1. 月額シートコスト削減打診を受け、`Vercel`から`Cloudflare Pages`へ移行。`Node.js`からエッジへのランタイム移行に伴うコード修正、Pagesデプロイ用ライブラリ導入など実施
  2. `CF Pages`デプロイ用ライブラリ終了に伴い、`CF Workers`へ移行。`OpenNext`アダプタの調査・導入など実施
- ドキュメント作成と運用（**下記4.**）
- リリース時にプロダクト紹介ご訪問
- リリース後の追加要望対応など継続保守

<details><summary><h6 id="詳細仕様の検討・提案・実装">1. 詳細仕様の検討・提案・実装</h6></summary>

- 主要機能の仕様策定と実装
  - 各一覧ページ検索機能の絞り込み仕様（各大項目はAND検索、中項目以下はOR検索など）
  - 各一覧ページ表示仕様（既定の絞り込みや並び順）
  - 「近い距離順」要件にて、住所→座標変換外部APIの返り値加工仕様（まばらな全国住所形態でも統一的に動作保証できる「詳細度」の落としどころ）
  - 業者および案件マッチングステータス各種の分岐表示仕様の策定（ネスト状態遷移）など他
- UIワイヤーフレーム改善提案と実装
  - 管理画面にて、ほぼデッドスペースになるサイドバー型ナビゲーションではなく、画面上部水平タブ変更
  - 管理画面の各種検索一覧ページにて、絞り込み項目セレクトボックスの複数追加（当初は文字列検索インプットのみ）、各項目に昇降順切り替え追加、など
  - 送信直後にメッセージ表示するトーストUIを追加
  - 検索フォームにて、ログイン中ユーザーに関する登録済み情報の一括自動記入・選択ボタン追加など
</details>
<details><summary><h6>2. ユーザー画面のFEとBE実装（計10画面ほど）</h6></summary>

- ユーザー（業者）登録画面2件
- 案件登録
- 案件一覧、検索、「次の20件」ページネーション
- 案件詳細、エントリー
- 業者検索
- 業者検索結果、地理的に近い順に並び替え、マッチ申請
- マイページ
  - 案件登録履歴
  - 案件エントリー履歴
  - 業者マッチング履歴
  - ユーザー情報閲覧、編集
- 問い合わせなど
</details>
<details><summary><h6>3. 管理画面のFEとBE実装（計10画面ほど）</h6></summary>

- 業者（ユーザー）一覧、検索、「次の20件」ページネーション
- 業者詳細、編集
- 業者マッチング申請一覧、検索、「次の20件」ページネーション
- 各詳細、編集
- 案件一覧、検索
- 各詳細（エントリー状況など）、編集
- ログイン、削除ずみユーザー一覧・詳細など
</details>
<details><summary><h6>4. ドキュメント作成</h6></summary>

- エンジニア向け
  - FE, BEそれぞれの使用技術
  - ディレクトリ設計
  - Next.jsでのBE実装方法（クラサバ境界、ServerAction使用法など）
  - Supabaseの基礎知識や注意点など
  - `Cloudflare Workers`, `OpenNext`アダプタ関連
- 全社員向け
  - アプリ概要
  - 開発体制、背景など
  - ユーザー権限仕様
  - 全ての機能ごとに表示仕様、検索仕様など
  - 社内ドキュメントリンク集
  - 定期保守作業の手順書
</details>

<h5 id="課題、筆者の取り組み、結果など">課題、筆者の取り組み、結果など</h5>

|課題|取り組み|成果・備考|
|---|---|---|
|仕様が不明、未定義|社内ディレクターからヒアリング、調査・検討・提案、その実装までを繰り返し行った|慢性的なリソース不足下でもプロジェクト開始からリリースまで主担当として完遂|
|デザイン要件に応じたスタイリング柔軟性を確保しつつ、迅速に機能的UIを構築するには|独自デザイン要件が強いユーザー画面にはヘッドレスUIライブラリを、一方管理画面などにはスタイリング済みUIライブラリを導入|アプリUI開発の工期大幅短縮。ただし開発者の業務時間外学習に強く依存|
|進捗に伴い重複するTS型定義が増加。リポ内でTS型エラーを無視する風潮が常態化しかけた|型定義はなるべく自作せずにDBスキーマから自動生成し特定場所に保存・更新しながら使い回す運用の導入、他エンジニアへ方針の周知|デバッグ時間削減、IDE補完による開発生産性向上。また短納期は開発モラルも大きく低下させるという気付き|
|事前に決定されたURLパス設計に起因する実装工数の微増ケースが複数あった|クエリ文字列と状態管理の追加実装などで対応。パス設計はFBルーティングに直結する最重要設計の一つのため、次回からエンジニア主導で行う提案|左記提案の承認（本案件以降、受託開発の受注なし）|
|筆者のタスク粒度が毎回大きく、進捗や作業量を周囲が把握しにくい|**反省**：双方の慢性的な時間不足からディレクターとは口頭会議が多かった。またテキスト量も常に多くなるため（周囲に配慮したつもりで）個別チャットしていた|**学び**：開発者の実際の作業が理解されにくい現場では、むしろ議論や提案、作業内容などは常にオープンにすべきだった|

</details>

<details>
  <summary><h4>1-ex. その他並行業務</h4></summary>

##### 既存開発案件の引き継ぎ保守【2025/10 - 2026/02】

リリースから既に1年弱経過したトランクルーム予約サイト案件を引き継ぎ、**バグ発見と修正、社内・先方確認フローの改善、定型保守作業など**を行いました。上記案件1-1と同時期に開始したFEのみ受託開発案件です（BE実装は外注）

###### 重大バグ発見と修正

予約時に部屋を選択できないバグを複数店舗で発見。APIドキュメント（`SwaggerUI`）上でのJSONレスポンスを検証した結果、若干特殊な部屋ID返り値とそれをカバーしきれていない実装箇所を特定。

関係者に調査を依頼した結果、**約10店舗150部屋以上が、公開以来選択不可**だったことが判明。FE側の該当コード箇所を修正しバグ全件解消

<h6 id="ブランチ運用効率化による社内・先方確認フロー改善">ブランチ運用効率化による社内・先方確認フロー改善</h6>

従来はホスト先PaaS(`AWS Amplify`)にて作業ブランチ単位ではビルドしておらず、統合ステージング環境へ一度全てマージしビルドしてから社内と先方へ確認出していた。そのため修正があれば再度ブランチ作成、修正作業、マージを行って再確認するフローであった。

そこで作業ブランチ上でコミットプッシュするごとに、即座に`Amplify`上でも作業ブランチ単位でプレビュー環境がビルドされるように設定（ブランチPrefix検知による自動ビルドとBasic認証保護の導入）。結果、作業ブランチのままで先方確認まで完結できるようにブランチ運用を効率化

<h5 id="HP制作案件ごとにPaaSインフラとDNSの管理">HP制作案件ごとにPaaSインフラとDNSの管理【2025/06 - 2026/01】</h5>

**社内のHP制作案件ごとにホスト先PaaS（`Cloudflare Pages`）とDNS管理**を担当しました（10件弱）。ドメイン名やメールサーバーは別の大手レンタルサーバー管理のため、やや複雑になりがちな要件をヒアリングし、慎重に各種DNSレコード設定を行いました。

1. Cloudflareインスタンス作成、Github接続
2. ドメイン関連要件をヒアリング
3. 各種DNSレコード設定
4. Pages側リダイレクトルール設定（`www`省略, `https`強制など）
5. 自動ビルドするプレビュー環境URLの認証設定など（`Cloudflare Access`）
6. サイト公開時の切り替え作業

##### 技術記事投稿

いずれも筆者のようなジュニアWeb開発者向けに執筆しました。

1. カスタムドメイン入門
2. `Context7 MCP`と`Cursor`エディタ紹介
3. `Cloudflare`エッジランタイム入門
4. スタイル済み`React`UIライブラリ紹介
5. `Supabase`紹介

</details>

---

## 業務外活動

### ハンズオン学習

ハンズオン学習目的で作成したリポジトリの一部を、一時的にPublicにして下記に記載しました。あくまで個人的に取り組んできた技術分野の紹介です（作成日降順）

|リポジトリ名・使用技術|概要・機能|注力・備考|
|---|---|---|
|[tdd-openapi-spring](https://github.com/ok200ok/tdd-openapi-spring) <br><br>`Mise`, `Java21`, `Gradle`, `Spring Framework(Web/DataJPA/Validation/Security etc)`, `PostgreSQL`, `Docker Compose`, `SwaggerUI`, `Javadoc`, `JUnit5`, `Mockito`, `Testcontainers`, `Github Actions/Pages`, `OpenCode`, `Github Copilot` etc.|`Java/Spring`での簡易なバックエンドAPI開発を通して、**新たな技術を丁寧に学び、実践する**ための課外プロジェクトです <br><br>主な学習成果や機能：<br>- [テスト駆動開発](https://github.com/ok200ok/tdd-openapi-spring#%E3%82%BF%E3%82%B9%E3%82%AF%E3%81%AE%E9%80%B2%E3%82%81%E6%96%B9)（仕様合意→ケース策定→RED確認→GREEN実装）<br>- 分離環境での単体・結合テスト（[全110件](https://github.com/ok200ok/tdd-openapi-spring/blob/main/docs/test-case-catalog.md)）<br>- AI駆動開発とその制御<br>- レイヤードアーキテクチャ<br>- 基本的な[REST API設計](https://github.com/ok200ok/tdd-openapi-spring/blob/main/docs/api-design.md)<br>- コードファーストOpenAPI（`SwaggerUI` APIサイトの自動生成）<br>- [テーブル設計とJPA仕様のマッピング](https://github.com/ok200ok/tdd-openapi-spring/blob/main/docs/data-modeling.md)<br>- [パスワード認証（JWT）と認可設計](https://github.com/ok200ok/tdd-openapi-spring/blob/main/docs/authentication-design.md)<br>- テスト実行CI、<br>- [`Javadoc`公開](https://ok200ok.github.io/tdd-openapi-spring/)CD、<br>- `Mise`による[開発環境セットアップ](https://github.com/ok200ok/tdd-openapi-spring#-%E8%B5%B7%E5%8B%95%E6%96%B9%E6%B3%95)など|初めての言語・FW・ライブラリ・ツールを例の如く挑戦的に採用し、かつ初めてテスト駆動開発も実践してみました。<br>特に自動テストに関する用語・ライブラリ・運用方法、またレイヤードアーキテクチャなど言語に依存しない知見を実践の中で学べました。<br>またAI駆動開発？をやってみた感想は、開発サイクル内で実装を任せつつも**認知を維持し続けるべき要素とは**、**達成条件の妥当さ**などが肝になる印象を持ちました（まだまだ曖昧です）。<br><br>全体的に学習コストが高かったですが、今後個人的に取り組むべき技術トピックへの示唆も得られました（2026年末現在、[Lauren Tan氏のPstack](https://www.youtube.com/watch?v=O_zcc6Xl12g)の学習を開始）。
|[full-tanstack-starter](https://github.com/ok200ok/full-tanstack-starter) <br><br>`TypeScript`, `React19`, `Vite`, `TanStack Start/Router/Query/Form`, `TailwindCSS`, `Shadcn/ui`, `Zod`, `DrizzleORM`, `BetterAuth`, `Docker`, `NeonDB`, `Netlify`, `GithubActions` etc.|メインのReactメタフレームワークを`Next.js`から`TanStack`へ移行する計画の集大成として作成した自分用Webアプリテンプレです。**使用技術の学習と実装、アーキテクチャや実装方針の熟考、明文化**などに半年かけて挑戦しました<br><br>主な機能：<br>- 初期RDBスキーマとORM設定<br>- ソーシャルログイン、パスワード認証<br>- アプリ本体とDBの即デプロイ設定<br>- 自動マイグレーションとホスト先PaaS自動ビルドのCD（ステージングと本番の2環境）<br>- フルレスポンシブUI<br>- ダークモード<br>- 404と例外キャッチ<br>- 各種ドキュメントなど|学習アウトプットとAIエージェント制御の練習を目的に、全てのドキュメントとコード例を手書きで作成しました<br><br>1. 常にDBスキーマを唯一の情報源（Single Source of Truth）とし、エンティティ関連の多重定義と分散を防ぐ[SSOT戦略](https://github.com/ok200ok/full-tanstack-starter/blob/main/docs/drizzle-zod-ssot.md)。具体的にはRDBスキーマからZodスキーマとTS型を自動生成して使いまわすもの<br>2. 親コンポーネントのUIレンダリングをブロックしない非同期データフェッチとキャッシュ設計、ディレクトリ設計、UI状態管理ソースとしてのクエリパラメータ活用などを定義した[`TanStack`運用戦略](https://github.com/ok200ok/full-tanstack-starter/blob/main/docs/tanstack-router.md)<br>3. `本番`, `開発統合`, `各作業`の3層ブランチ構造に連動させた各環境自動ビルド[CD戦略](https://github.com/ok200ok/full-tanstack-starter/blob/main/docs/gitflow-hosting-cd.md)<br>4. デザインシステム、アクセシビリティなどの[UI構築戦略](https://github.com/ok200ok/full-tanstack-starter/blob/main/docs/ui.md)
|[discord-clone](https://github.com/ok200ok/discord-clone)（停止中） <br><br>`TypeScript`, `React18`, `Next.js13`, `TailwindCSS`, `Shadcn/ui`, `Motion`, `Three.js`, `Zustand`, `ReactHookForm`, `Zod`, `PrismaORM`, `Clerk`, `Socket.io`, `Livekit`, `Uploadthing`, `Docker`, `Devcontainer`, `Render` etc.|未経験転職時のポートフォリオとして作成した最初のWebアプリです<br><br>主な機能：<br>- WebSocket通信によるリアルタイムチャット（グループとDM）<br>- 画像とPDFの送信<br>- ビデオ通話<br>- コミュニティと会話チャンネルの作成・編集・削除<br>- メンバー招待・追放<br>-  ソーシャルログイン、パスワード認証<br>- フルレスポンシブUI<br>- ダークモード<br>- フォーム入力検証<br>- ランディングページなど|アプリ機能の充実はもちろん、DevOpsや細やかな開発記録など**保守性やチーム開発も意識した実践的な開発に挑戦しました**。<br>1. アプリ本体、DB、開発環境をDockerコンテナ化して再現性向上<br>2. ホスト先プラットフォームの設定をIaC化して保守性向上<br>3. 自動でDBマイグレーション、本番Dockerイメージビルド、コンテナレジストリにプッシュまで一貫するCDパイプライン<br>4. `Github Projects`上でタスクごとにバックログやIssueの作成、PR作成、確認してマージなど一人チーム開発練習<br><br>余談ですが最初から全ての記述を英語にしていたことが功を奏し、海外の同じ駆け出しエンジニア数名からとても感謝されたのは非常に嬉しい出来事でした|
|[next13-nestjs-graphql](https://github.com/ok200ok/next13-nest-graphql) <br><br>`TypeScript`, `React18`, `Next.js13 AppRouters`, `NestJS`, `PrismaORM`, `GraphQL`, `Apollo`, `Turborepo`, `Docker`, etc.|左記FEとBEの主要フレームワーク、それらのモノレポ構成、`GraphQL`とその関連ライブラリなどを学習した際のプロジェクト（の成れ果て）|言わずもがな`GraphQL`やモノレポは、`TypeScript`単一言語による中小規模Webアプリ開発には過剰な技術。<br><br>**未熟なうちに「未知の技術を独学で学ぶ際は遠回りするリスクを伴う」** という<span id="独学のリスク">教訓</span>を得たため、のちに職業訓練校でJavaを学ぶという選択につながりました|

### 技術記事の執筆

個人名では特になし（1社目では5本投稿）

### OSS

特になし

### イベント登壇

特になし
