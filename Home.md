以下に、各技術の説明と、それらがどのように連携しているかを示す関係図があります。

---

### 1. 各技術の概要と役割

このシステムにおける各技術の役割を解説します。

### **開発環境・基盤**

- **WSL2 (Windows Subsystem for Linux 2)**
    - **概要:** Windows上でLinux環境をネイティブに近いパフォーマンスで実行できる仕組みです。
    - **役割:** このプロジェクトでは、Windowsマシン上でDockerを効率的に動かすための基盤として機能します。これにより、WindowsユーザーでもLinuxベースの本番環境に近い状態で開発ができます。
- **Docker**
    - **概要:** アプリケーションとその実行に必要な環境（OS、ライブラリ、設定など）を「コンテナ」という単位でパッケージ化する技術です。
    - **役割:** 「私の環境では動くけど、あなたの環境では動かない」という問題を解消します。開発者のローカル環境でも、Renderの本番環境でも、全く同じ構成でアプリケーションが動作することを保証します。`docker-compose` を使い、バックエンドとデータベースの複数のコンテナをまとめて管理しています。

### **バックエンド (サーバーサイド)**

- **Python + Django**
    - **概要:** Pythonは汎用的なプログラミング言語、DjangoはPythonで書かれた高機能なWebフレームワークです。
    - **役割:** システムの「頭脳」にあたる部分です。
        - フロントエンドからのデータ要求（APIリクエスト）を受け付け、処理します。
        - データベースとやり取り（読み書き）を行います。
        - 後述するGASから提供されたJSONデータをデータベースに取り込む処理も担当します。
    - さらに詳しく知りたい人向け：[Djangoについて](https://github.com/nokosaaan/fanart_viewer/wiki/Django%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

### **フロントエンド (クライアントサイド)**

- **React + HTML + CSS**
    - **概要:** Reactはユーザーインターフェース（UI）を構築するためのJavaScriptライブラリです。HTMLはページの構造、CSSは見た目を定義します。
    - **役割:** ユーザーがブラウザで直接見て操作する「画面」の部分です。
        - DjangoのAPIに対してデータを要求し、受け取ったファンアートのデータを画面に見やすく表示します。
        - ユーザーの操作（クリックなど）に応じて画面を動的に変化させます。

### **データベース**

- **PostgreSQL**
    - **概要:** 強力で信頼性の高い、オープンソースのリレーショナルデータベース管理システム（RDBMS）です。
    - **役割:** データの永続的な保存場所です。ファンアートの情報（タイトル、画像のURL、作者、タグなど）を構造化して保存します。Djangoからの命令でデータを保存したり、検索して返したりします。

### **データソース**

- **GAS (Google Apps Script) → JSON**
    - **概要:** GASはGoogleのサービス（スプレッドシートなど）を自動化するスクリプト言語です。JSONはデータの受け渡しによく使われるテキスト形式です。
    - **役割:** データの「入力源」です。おそらく、管理者がGoogleスプレッドシートなどにファンアート情報を入力し、GASを使ってそのデータをJSON形式で出力（エクスポート）しています。このJSONデータが、システムの初期データや更新データとしてDjangoに取り込まれます。

### **デプロイ・運用**

- **Render**
    - **概要:** Webアプリケーションやデータベースを簡単にインターネット上に公開（ホスティング）できるクラウドプラットフォームです。
    - **役割:** システムの「本番環境」です。GitHubにあるコードを元に、DjangoアプリやReactアプリをビルドしてWeb上に公開し、PostgreSQLデータベースの管理も行います。ユーザーはRenderが提供するURLにアクセスしてシステムを利用します。

---

### 2. システム関係図

これらの技術がどのように連携してシステムが動いているかを示す図です。主に「データ入力の流れ」と、ユーザーがアクセスする「本番環境での動作の流れ」に分けています。

コード スニペット

# 

```mermaid
graph TD
    subgraph "データ準備フェーズ (管理者)"
        G_Sheet["Google スプレッドシート(データ入力源)"] -->|GASで処理・出力| JSON_Data["JSONデータ(ファンアート情報)"]
    end

    subgraph "Render 本番運用環境 (クラウド)"
        direction TB
        
        subgraph "マネージド データベース"
            DB[(PostgreSQL)]
        end

        subgraph "Webサービス (Docker コンテナで動作)"
            Django[Backend: Django + Python]
            React[Frontend: React build files]
        end

        %% データ取り込みの流れ
        JSON_Data -.->|インポート処理| Django
        Django -->|データ保存| DB
        
        %% ユーザーアクセスの流れ
        User((ユーザー ブラウザ)) -->|HTTPS アクセス| React
        React -->|"APIリクエスト(例: /api/artworks/)"| Django
        Django <-->|SQL クエリ| DB
        Django -->|JSONレスポンス| React
        React -->|画面表示| User
    end

    subgraph "開発環境 (ローカル PC)"
        WSL2[Windows + WSL2]
        Docker_Dev[Docker Desktop]
        WSL2 --ホスト--> Docker_Dev
        note[※開発時はDocker上でDjango, DB, Reactの各コンテナを起動して開発する]
        Docker_Dev -.- note
    end

    %% スタイル定義
    classDef cloud fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef local fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px;
    classDef data fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    
    class Render,DB,Django,React cloud;
    class WSL2,Docker_Dev,note local;
    class G_Sheet,JSON_Data data;
```

### 図の解説

1. **データ準備 (左上・オレンジ):**
    - 管理者がGoogleスプレッドシートにデータを入力します。
    - GASがそれをJSON形式で出力します。
2. **本番運用環境 (中央青色・Render):**
    - **データ取り込み:** Djangoが（定期実行や手動トリガーなどで）JSONデータを読み込み、PostgreSQLデータベースに保存します（点線矢印）。
    - **ユーザー利用:**
        1. ユーザーがブラウザでアクセスすると、まずReactの画面（HTML/CSS/JS）が表示されます。
        2. 画面が表示されると、ReactはDjangoに対して「データをください」とAPIリクエストを送ります。
        3. DjangoはPostgreSQLから必要なデータを検索して取得します。
        4. DjangoはデータをJSON形式でReactに返します。
        5. Reactがそのデータを使って、最終的な画面をユーザーに表示します。
3. **開発環境 (下部紫色・ローカル):**
    - 開発者はWindows上のWSL2でDockerを利用し、本番環境と同じ構成（Djangoコンテナ、DBコンテナなど）を自分のPC上に再現して開発を進めます。これにより、本番（Render）への移行がスムーズになります。
