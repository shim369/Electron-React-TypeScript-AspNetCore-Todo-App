# Electron × ASP.NET Core Todo App

[English](README.md) | **日本語**

Electron + React + Redux Toolkit(TypeScript)のデスクトップアプリと、PostgreSQL を使う ASP.NET Core 8 の REST API で作った Todo アプリです。

| | 技術 |
|---|---|
| デスクトップアプリ(`electron-app/`) | Electron 31 / electron-vite / React 18 / Redux Toolkit / React Router 6 / TypeScript / Bootstrap 5 / Chart.js |
| API(`AspNetCoreApi/`) | ASP.NET Core 8(Minimal API)/ Entity Framework Core / Npgsql / Swagger |
| データベース | PostgreSQL |

## 機能

- タスクの追加・編集・削除(状態(未着手・作業中・完了)、カテゴリー、詳細、URL、期限)
- 期限順の一覧と、カテゴリーでの絞り込み
- 状態ごとのタスク数の円グラフ
- 文字の大きさの設定(`localStorage` に保存)

## API

| メソッド | パス | 内容 |
|---|---|---|
| GET | `/tasks` | 一覧 |
| GET | `/tasks/{id}` | 1件取得 |
| POST | `/tasks` | 作成 |
| PUT | `/tasks/{id}` | 更新 |
| DELETE | `/tasks/{id}` | 削除 |

CORS は Electron の画面の開発サーバー(`http://localhost:5173`)を許可しています。開発時は Swagger UI を開けます。

## 起動方法

### API

PostgreSQL に `vbnetdb` データベースを作り、接続文字列を環境変数で渡します。
`appsettings.json` にはパスワードを書いておらず、環境変数の値で上書きされます。

```bash
cd AspNetCoreApi
export ConnectionStrings__DefaultConnection="Host=localhost;Database=vbnetdb;Username=postgres;Password=<パスワード>"
dotnet ef database update   # マイグレーションを適用
dotnet run                  # http://localhost:5266
```

ユーザーシークレットに置くこともできます(`dotnet user-secrets init` のあと
`dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<接続文字列>"`)。

### デスクトップアプリ

```bash
cd electron-app
npm install
npm run dev
```
