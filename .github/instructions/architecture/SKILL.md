# Architecture SKILL

このドキュメントは、フロントエンドアプリケーションの **アーキテクチャ・設計指針** を定義します。  
共通ルールとして利用し、アプリ固有の内容は末尾の「アプリ固有設定」に記述します。

---

## 1. 設計思想

- **Feature-based Architecture（機能単位の垂直分割）** を採用します。
- 1つのファイルは **目安200行以内** とし、肥大化してきた場合は責務ごとに分割します。
- 1コンポーネントが「表示・データ取得・状態管理」など複数責務を持ち始めたら、hooks や features 配下へ切り出します。
- UI・ロジック・データアクセスを明確に分離し、可読性と保守性を高めます。

---

## 2. ディレクトリ構成

```
src/
  assets/
  components/
    ui/
    common/   # Layoutコンポーネント（Header/Footer等）もここ
  features/   # 各機能の垂直分割
    [feature-name]/
      api/
      components/
      hooks/
      types/
      index.ts
  pages/      # React Routerの各ルートに対応するコンポーネント
  routes/     # ルーティング定義（AppRouter 等）
  hooks/
  lib/
  types/
  App.tsx     # RouterProvider や Global Provider の配置
  main.tsx
```

---

## 3. Barrel Export 方針

- `features/[feature-name]/index.ts` を **公開窓口（barrel）** として使用します。
- `features` 以外（pages, routes, components など）は、不要な barrel export を作らず **明示的 import** を優先します。

---

## 4. 技術スタック（エコシステム）

- **Framework**: Vite + React
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui（Radix UI + Lucide React）
- **Animation**: Framer Motion（必要に応じて）
- **Package Manager**: npm

---

## 5. 命名規則（アーキテクチャ観点）

- コンポーネント: PascalCase
- 関数・フック: camelCase
- フォルダ: kebab-case
- イベントハンドラ: `handleXxx`
- boolean: `isXxx`, `hasXxx`, `canXxx`

> ※詳細な命名規約は `coding-standards/SKILL.md` を参照してください。

---

## 6. アンチパターン（禁止事項）

- `any` 型の使用は原則禁止。
- マジックナンバーを避け、意味のある値は定数として定義する。
- ロジックの複雑化を避け、**Early Return（早期リターン）** を徹底する。
- `interface` より `type` を優先する。
- UI・ロジック・API 呼び出しを 1 ファイルに混在させない。

---

## 7. アプリ固有のアーキテクチャ設定

このセクションには、アプリ固有のアーキテクチャ仕様を記述します。

例:

- 使用する外部 API やバックエンド構成
- 主要な画面構成やナビゲーションパターン
- 特殊なディレクトリ構成やレイヤー構造
- アプリ特有のデータモデル
