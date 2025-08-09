# フロー図（アンテナ選択 → 前後ノート取得）

このドキュメントは、アンテナからノートを選択して、前後のノートを取得・表示するまでの処理フローを可視化します。Mermaid図とASCII図の両方を掲載します。

## シーケンス図（Mermaid）

```mermaid
sequenceDiagram
  autonumber
  actor User as User
  participant Page as page.tsx
  participant API1 as /api/mentionContext
  participant Lib as lib/misskey.ts
  participant Misskey as Misskey API
  participant API2 as /api/contextTL

  Note over User,Page: 初回表示
  User->>Page: アプリを開く
  Page->>API1: GET /api/mentionContext
  API1->>Lib: fetchAntennaNotes(host, token, antennaId)
  Lib->>Misskey: POST /api/antennas/notes
  Misskey-->>Lib: notes[]
  API1->>Lib: fetchConversation(host, token, note.id)（各ノート）
  par 各ノートで並列取得
    Lib->>Misskey: POST /api/notes/conversation
    Lib->>Misskey: POST /api/notes/show
  end
  Misskey-->>Lib: conversation[] + rootNote
  Lib-->>API1: Thread{root, ancestors, descendants}
  API1-->>Page: { threads[], instanceHost }
  Page-->>User: ルートノート一覧を表示

  Note over User,Page: ノート選択
  User->>Page: ルートノートをクリック（selectedNoteId 設定）
  Page->>API2: GET /api/contextTL?noteId=...&scope=global
  API2->>Lib: getTimelineAround(host, token, noteId, scope)
  Lib->>Misskey: POST /api/notes/show（基点）
  par 前後を並列取得
    Lib->>Misskey: POST /api/notes/timeline { untilId }
    Lib->>Misskey: POST /api/notes/timeline { sinceId }
  end
  Misskey-->>Lib: older[], newer[]
  Lib-->>API2: マージ・ソートした配列（createdAt降順）
  API2-->>Page: MisskeyNote[]
  Page-->>User: NoteCardでレンダリング（基点をハイライト）
```

補足:
- `scope=local` の場合は `notes/local-timeline` を使用。
- 絵文字は `instanceHost` を用いてキャッシュ後に描画（ちらつき防止）。

## 構成図（Mermaid）

```mermaid
graph TD
  UI[page.tsx / NoteCard] -->|SWR| API1[/api/mentionContext/]
  UI -->|SWR| API2[/api/contextTL/]
  API1 --> Lib[lib/misskey.ts]
  API2 --> Lib
  Lib -->|antennas/notes| MSK[(Misskey API)]
  Lib -->|notes/conversation| MSK
  Lib -->|notes/show| MSK
  Lib -->|notes/timeline / local-timeline| MSK
```

## ASCII（テキスト）版

- 起動
  - page.tsx → GET `/api/mentionContext`
  - API → lib/misskey.ts → Misskey `antennas/notes`
  - 各ノート → `notes/conversation` + `notes/show`
  - 受領: `{ threads[], instanceHost }` → ルート一覧表示
- ノート選択
  - page.tsx（selectedNoteId 設定）→ GET `/api/contextTL?noteId=...&scope=global`
  - API → lib/misskey.ts → `notes/show`（基点）
  - 並列で `notes/timeline {untilId}` / `{sinceId}`（scope=local なら local-timeline）
  - マージ + 降順ソート → `MisskeyNote[]` を描画（基点をハイライト）

## 主要ファイル
- `src/app/page.tsx`: 一覧・選択・SWRトリガー/描画
- `src/app/api/mentionContext/route.ts`: アンテナ+会話取得API
- `src/app/api/contextTL/route.ts`: 前後TL取得API
- `src/lib/misskey.ts`: `fetchAntennaNotes` / `fetchConversation` / `getTimelineAround`
