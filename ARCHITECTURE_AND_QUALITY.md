# むすびえ物資支援選定ツール - アーキテクチャ & 品質保証ガイド

**作成日**: 2025-11-23
**バージョン**: 1.0.0
**対象**: Go/TypeScript実装全体

---

## 目次

1. [アーキテクチャ設計原則](#1-アーキテクチャ設計原則)
2. [ディレクトリ構成と責務](#2-ディレクトリ構成と責務)
3. [コーディング規約](#3-コーディング規約)
4. [テスト戦略](#4-テスト戦略)
5. [ドメインロジック正確性担保](#5-ドメインロジック正確性担保)
6. [保守性・拡張性の確保](#6-保守性拡張性の確保)
7. [品質ゲート](#7-品質ゲート)
8. [運用監視](#8-運用監視)

---

## 1. アーキテクチャ設計原則

### 1.1 基本方針

本システムは**クリーンアーキテクチャ**と**レイヤードアーキテクチャ**を採用し、以下の原則に従う：

#### 依存性の方向（Dependency Rule）

```
外側 ──────────────────────────> 内側
[Presentation] → [Application] → [Domain] → [Infrastructure]
   (Handler)       (UseCase)      (Entity)     (Repository)
```

**絶対ルール**:
- **内側の層は外側の層に依存してはならない**
- **Domain層は他のどの層にも依存しない**（純粋なビジネスロジック）
- InfrastructureはDomainのインターフェースに依存（依存性逆転の原則）

#### 単一責任の原則（SRP）

- 1つのモジュール/関数は1つの変更理由のみを持つ
- 例: CSV変換ロジックとビジネスロジックを混在させない

#### 開放閉鎖の原則（OCP）

- 拡張には開いており、修正には閉じている
- 例: 新しい判定条件追加時、既存コードを変更せずインターフェース実装で対応

---

### 1.2 レイヤー定義

#### Domain層（最内層、依存ゼロ）

**役割**: ビジネスルール・エンティティ・ドメインロジック

**含むもの**:
- エンティティ（`Organization`, `Application`, `Campaign`等）
- 値オブジェクト（`Email`, `Prefecture`, `DuplicateCheckResult`）
- ドメインサービス（`DuplicationDetector`, `LotteryEngine`, `BlacklistChecker`）
- リポジトリインターフェース（実装は持たない）

**禁止事項**:
- DBライブラリ（`sqlx`, `gorm`等）のインポート
- HTTPライブラリ（`gin`, `fiber`等）のインポート
- 外部API呼び出し

**例**:
```go
// domain/entity/organization.go
package entity

type Organization struct {
    ID                UUID
    Name              string
    RepresentativeName string
    Email             Email // 値オブジェクト
    // ... DBタグなし
}

// domain/service/duplication_detector.go
package service

type DuplicationDetector interface {
    Detect(ctx context.Context, app Application) (DuplicateCheckResult, error)
}
```

---

#### Application層（UseCase層）

**役割**: アプリケーション固有のビジネスフロー・ユースケース

**含むもの**:
- UseCase実装（`ImportApplicationsUseCase`, `ExecuteLotteryUseCase`）
- DTOs（Data Transfer Objects）
- トランザクション境界の定義

**依存先**: Domainのみ

**例**:
```go
// application/usecase/execute_lottery.go
package usecase

type ExecuteLotteryUseCase struct {
    lotteryEngine    domain.LotteryEngine
    appRepo          domain.ApplicationRepository
    winningHistRepo  domain.WinningHistoryRepository
    txManager        domain.TransactionManager
}

func (uc *ExecuteLotteryUseCase) Execute(ctx context.Context, campaignID UUID, params LotteryParams) (*LotteryResult, error) {
    // 1. トランザクション開始
    // 2. 応募者取得（除外済み確認）
    // 3. 抽選実行
    // 4. 当選履歴保存
    // 5. コミット
}
```

---

#### Presentation層（Handler層）

**役割**: HTTP/UI層、入力検証、レスポンス整形

**含むもの**:
- HTTPハンドラ（`CampaignHandler`, `ApplicationHandler`）
- リクエスト/レスポンス構造体
- バリデーション（`validator`タグ）

**依存先**: Application, Domain

**禁止事項**:
- ビジネスロジックの実装（UseCaseに委譲）
- 直接DBアクセス（Repositoryを経由）

**例**:
```go
// presentation/handler/lottery_handler.go
package handler

type LotteryHandler struct {
    executeLotteryUC *usecase.ExecuteLotteryUseCase
    logger           *slog.Logger
}

func (h *LotteryHandler) ExecuteLottery(c *gin.Context) {
    var req ExecuteLotteryRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(400, ErrorResponse{Error: "Invalid request"})
        return
    }

    result, err := h.executeLotteryUC.Execute(c.Request.Context(), req.CampaignID, req.Params)
    // ...
}
```

---

#### Infrastructure層（最外層）

**役割**: 外部システム・DB・ファイルシステムとの連携

**含むもの**:
- Repository実装（`PostgreSQLApplicationRepository`）
- CSV I/O実装（`GrantwillCSVImporter`）
- Supabase Storageクライアント
- メール送信クライアント

**依存先**: Domain（インターフェース）

**例**:
```go
// infrastructure/repository/application_repository_impl.go
package repository

type PostgreSQLApplicationRepository struct {
    db *sqlx.DB
}

// domain.ApplicationRepositoryインターフェースを実装
func (r *PostgreSQLApplicationRepository) Save(ctx context.Context, app *entity.Application) error {
    // SQL実行
}
```

---

### 1.3 データフロー

#### 正常系フロー（CSV取込 → 抽選実行）

```
[管理画面]
    ↓ POST /api/campaigns/{id}/import (multipart/form-data)
[Handler層: CSVImportHandler]
    ↓ バリデーション・ファイル読み込み
[UseCase層: ImportApplicationsUseCase]
    ↓ トランザクション開始
[Domain層: CSVParser（インターフェース）]
    ↓ エンティティ生成
[Infrastructure層: GrantwillCSVImporter（実装）]
    ↓ パース・DB挿入
[Repository層: ApplicationRepository]
    ↓ DB永続化
[Domain層: DuplicationDetector]
    ↓ 重複判定実行
[UseCase層: トランザクションコミット]
    ↓ 結果返却
[Handler層: レスポンス整形]
    ↓ JSON返却
[管理画面]
```

---

## 2. ディレクトリ構成と責務

### 2.1 バックエンド（Go）

```
backend/
├── cmd/
│   └── api/
│       └── main.go                   # エントリポイント（DI設定）
├── internal/
│   ├── domain/                       # Domain層（依存ゼロ）
│   │   ├── entity/                   # エンティティ
│   │   │   ├── organization.go       # 団体
│   │   │   ├── application.go        # 応募
│   │   │   ├── campaign.go           # 案件
│   │   │   ├── winning_history.go    # 当選履歴
│   │   │   └── blacklist_entry.go    # ブラックリスト
│   │   ├── valueobject/              # 値オブジェクト
│   │   │   ├── email.go              # メールアドレス（検証ロジック付き）
│   │   │   ├── prefecture.go         # 都道府県（Enum）
│   │   │   └── application_status.go # ステータス（Enum）
│   │   ├── service/                  # ドメインサービス
│   │   │   ├── duplication_detector.go       # 重複判定インターフェース
│   │   │   ├── past_winner_excluder.go       # 過去当選者除外
│   │   │   ├── blacklist_checker.go          # ブラックリスト照合
│   │   │   └── lottery_engine.go             # 抽選エンジン
│   │   └── repository/               # リポジトリインターフェース（実装なし）
│   │       ├── organization_repository.go
│   │       ├── application_repository.go
│   │       ├── campaign_repository.go
│   │       ├── winning_history_repository.go
│   │       └── blacklist_repository.go
│   ├── application/                  # Application層
│   │   ├── usecase/                  # ユースケース
│   │   │   ├── import_applications.go        # CSV取込
│   │   │   ├── execute_lottery.go            # 抽選実行
│   │   │   ├── review_duplicates.go          # 重複レビュー
│   │   │   ├── export_results.go             # 結果出力
│   │   │   └── manage_blacklist.go           # ブラックリスト管理
│   │   └── dto/                      # DTOs
│   │       ├── lottery_params.go
│   │       ├── import_result.go
│   │       └── export_format.go
│   ├── presentation/                 # Presentation層
│   │   ├── handler/                  # HTTPハンドラ
│   │   │   ├── campaign_handler.go
│   │   │   ├── application_handler.go
│   │   │   ├── lottery_handler.go
│   │   │   └── blacklist_handler.go
│   │   ├── middleware/               # ミドルウェア
│   │   │   ├── auth.go               # 認証
│   │   │   ├── cors.go               # CORS
│   │   │   └── logging.go            # ロギング
│   │   └── response/                 # レスポンス構造体
│   │       ├── error.go
│   │       └── success.go
│   ├── infrastructure/               # Infrastructure層
│   │   ├── repository/               # Repository実装
│   │   │   ├── postgresql/
│   │   │   │   ├── organization_repository_impl.go
│   │   │   │   ├── application_repository_impl.go
│   │   │   │   └── ...
│   │   │   └── transaction_manager.go
│   │   ├── csv/                      # CSV I/O
│   │   │   ├── grantwill_importer.go # CSV取込実装
│   │   │   └── grantwill_exporter.go # CSV出力実装
│   │   ├── storage/                  # ファイルストレージ
│   │   │   └── supabase_storage.go
│   │   └── mail/                     # メール送信
│   │       └── smtp_client.go
│   └── shared/                       # 共通ユーティリティ
│       ├── logger/                   # ロガー
│       │   └── slog.go
│       ├── validator/                # バリデータ
│       │   └── custom_validators.go
│       └── errors/                   # カスタムエラー
│           └── domain_errors.go
├── migrations/                       # DBマイグレーション
│   ├── 001_create_tables.sql
│   ├── 002_add_indexes.sql
│   └── ...
├── tests/                            # テスト
│   ├── unit/                         # 単体テスト
│   │   ├── domain/
│   │   ├── application/
│   │   └── infrastructure/
│   ├── integration/                  # 結合テスト
│   │   ├── api/
│   │   └── repository/
│   ├── e2e/                          # E2Eテスト
│   └── testdata/                     # テストデータ
│       ├── csv/
│       │   ├── valid_applications.csv
│       │   └── invalid_applications.csv
│       └── fixtures/
├── go.mod
├── go.sum
└── Makefile
```

---

### 2.2 フロントエンド（Next.js/TypeScript）

```
frontend/
├── app/                              # App Router
│   ├── (admin)/                      # 管理者画面グループ
│   │   ├── layout.tsx                # 共通レイアウト
│   │   ├── dashboard/
│   │   │   └── page.tsx              # ダッシュボード
│   │   ├── campaigns/
│   │   │   ├── page.tsx              # 案件一覧
│   │   │   ├── [id]/
│   │   │   │   ├── page.tsx          # 案件詳細
│   │   │   │   ├── import/
│   │   │   │   │   └── page.tsx      # CSV取込
│   │   │   │   ├── applications/
│   │   │   │   │   └── page.tsx      # 応募一覧
│   │   │   │   ├── review/
│   │   │   │   │   └── page.tsx      # 重複レビュー
│   │   │   │   └── lottery/
│   │   │   │       └── page.tsx      # 抽選実行
│   │   └── blacklist/
│   │       └── page.tsx              # ブラックリスト管理
│   ├── api/                          # API Routes（薄いプロキシ層）
│   │   └── auth/
│   │       └── [...supabase]/route.ts
│   ├── layout.tsx                    # ルートレイアウト
│   └── page.tsx                      # トップページ
├── components/                       # UIコンポーネント
│   ├── ui/                           # 汎用UIコンポーネント（shadcn/ui）
│   │   ├── button.tsx
│   │   ├── table.tsx
│   │   ├── dialog.tsx
│   │   └── ...
│   ├── domain/                       # ドメイン固有コンポーネント
│   │   ├── ApplicationTable.tsx     # 応募者テーブル
│   │   ├── DuplicateReviewCard.tsx  # 重複レビューカード
│   │   ├── LotteryExecutor.tsx      # 抽選実行フォーム
│   │   └── StatisticsChart.tsx      # 統計グラフ
│   └── layout/                       # レイアウトコンポーネント
│       ├── Header.tsx
│       ├── Sidebar.tsx
│       └── Footer.tsx
├── lib/                              # ライブラリ・ユーティリティ
│   ├── api/                          # API クライアント
│   │   ├── client.ts                 # Fetch ラッパー
│   │   ├── campaigns.ts              # Campaign API
│   │   ├── applications.ts           # Application API
│   │   └── lottery.ts                # Lottery API
│   ├── supabase/                     # Supabase設定
│   │   ├── client.ts                 # クライアント初期化
│   │   └── middleware.ts             # 認証ミドルウェア
│   ├── hooks/                        # カスタムフック
│   │   ├── useCampaigns.ts
│   │   ├── useApplications.ts
│   │   └── useLottery.ts
│   ├── schemas/                      # Zodスキーマ
│   │   ├── campaign.ts
│   │   ├── application.ts
│   │   └── lottery.ts
│   └── utils/                        # ユーティリティ関数
│       ├── format.ts                 # 日付・数値フォーマット
│       ├── validation.ts             # バリデーション
│       └── csv.ts                    # CSV処理
├── types/                            # 型定義
│   ├── api.ts                        # API レスポンス型
│   ├── domain.ts                     # ドメインモデル型
│   └── ui.ts                         # UI 状態型
├── public/                           # 静的ファイル
│   ├── icons/
│   └── images/
├── .env.local                        # 環境変数
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 3. コーディング規約

### 3.1 Go言語規約

#### 命名規則

| 対象 | 規則 | 例 |
|------|------|-----|
| パッケージ | 小文字のみ、単数形 | `entity`, `usecase`, `repository` |
| 構造体 | PascalCase | `Organization`, `DuplicateCheckResult` |
| インターフェース | PascalCase、動詞+er | `DuplicationDetector`, `ApplicationRepository` |
| メソッド | PascalCase | `Detect()`, `Save()` |
| 関数 | PascalCase（公開）、camelCase（非公開） | `NewOrganization()`, `validateEmail()` |
| 変数 | camelCase | `campaignID`, `duplicateCount` |
| 定数 | PascalCase または UPPER_SNAKE_CASE | `MaxRetries`, `DEFAULT_PORT` |

#### エラーハンドリング

**必須パターン**:
```go
// ✅ Good: カスタムエラー + ラップ
func (uc *ImportApplicationsUseCase) Execute(ctx context.Context, csvData []byte) error {
    apps, err := uc.csvParser.Parse(csvData)
    if err != nil {
        return fmt.Errorf("failed to parse CSV: %w", err) // %w でラップ
    }

    if err := uc.validateApplications(apps); err != nil {
        return errors.NewValidationError("invalid application data", err)
    }
    // ...
}

// ❌ Bad: エラー無視
func bad() {
    _ = doSomething() // 絶対禁止
}
```

**カスタムエラー定義**:
```go
// shared/errors/domain_errors.go
package errors

type DomainError struct {
    Code    string
    Message string
    Cause   error
}

func (e *DomainError) Error() string {
    if e.Cause != nil {
        return fmt.Sprintf("[%s] %s: %v", e.Code, e.Message, e.Cause)
    }
    return fmt.Sprintf("[%s] %s", e.Code, e.Message)
}

func NewValidationError(msg string, cause error) *DomainError {
    return &DomainError{Code: "VALIDATION_ERROR", Message: msg, Cause: cause}
}
```

#### ロギング

**構造化ログ（`slog`）必須**:
```go
import "log/slog"

// ✅ Good: 構造化ログ
logger.Info("lottery executed",
    slog.String("campaign_id", campaignID.String()),
    slog.Int("winners", len(winners)),
    slog.Duration("elapsed", elapsed),
)

logger.Error("failed to save application",
    slog.String("org_id", orgID.String()),
    slog.Any("error", err),
)

// ❌ Bad: フォーマット文字列
log.Printf("lottery executed: %s, winners: %d", campaignID, len(winners))
```

**ログレベル基準**:
- `DEBUG`: 詳細なフロー（ループ内部、判定条件）
- `INFO`: 主要イベント（抽選開始/完了、CSV取込開始/完了）
- `WARN`: 回復可能な異常（重複検出、過去当選者除外）
- `ERROR`: 処理失敗（DB接続エラー、CSV解析失敗）

#### テスタビリティ

**依存性注入（DI）必須**:
```go
// ✅ Good: インターフェース依存
type ExecuteLotteryUseCase struct {
    lotteryEngine   domain.LotteryEngine   // インターフェース
    appRepo         domain.ApplicationRepository
    logger          *slog.Logger
}

func NewExecuteLotteryUseCase(
    engine domain.LotteryEngine,
    repo domain.ApplicationRepository,
    logger *slog.Logger,
) *ExecuteLotteryUseCase {
    return &ExecuteLotteryUseCase{
        lotteryEngine: engine,
        appRepo:       repo,
        logger:        logger,
    }
}

// テスト時はモック注入
mockEngine := &MockLotteryEngine{}
uc := NewExecuteLotteryUseCase(mockEngine, mockRepo, slog.Default())
```

#### パフォーマンス

**N+1クエリ禁止**:
```go
// ✅ Good: バルク取得
func (r *PostgreSQLApplicationRepository) FindByCampaignIDWithOrganizations(
    ctx context.Context, campaignID uuid.UUID,
) ([]*entity.Application, error) {
    query := `
        SELECT
            a.id, a.campaign_id, a.organization_id, a.is_duplicate, a.status,
            o.id, o.name, o.representative_name, o.email
        FROM applications a
        INNER JOIN organizations o ON a.organization_id = o.id
        WHERE a.campaign_id = $1
    `
    // 1回のクエリで取得
}

// ❌ Bad: ループ内クエリ
for _, app := range applications {
    org, _ := orgRepo.FindByID(app.OrganizationID) // N回実行
}
```

---

### 3.2 TypeScript/React/Next.js規約

#### 命名規則

| 対象 | 規則 | 例 |
|------|------|-----|
| コンポーネント | PascalCase | `ApplicationTable`, `DuplicateReviewCard` |
| フック | camelCase、`use`プレフィックス | `useCampaigns`, `useApplications` |
| 関数 | camelCase | `fetchApplications`, `validateEmail` |
| 定数 | UPPER_SNAKE_CASE | `API_BASE_URL`, `MAX_FILE_SIZE` |
| 型 | PascalCase | `Campaign`, `Application`, `LotteryResult` |
| インターフェース | PascalCase、`I`プレフィックス不要 | `CampaignFormProps` |

#### 型安全性

**Zodスキーマ必須（API境界）**:
```typescript
// lib/schemas/application.ts
import { z } from 'zod';

export const ApplicationSchema = z.object({
  id: z.string().uuid(),
  campaignId: z.string().uuid(),
  organizationId: z.string().uuid(),
  isDuplicate: z.boolean(),
  status: z.enum(['pending', 'approved', 'rejected', 'lottery_pending']),
  appliedAt: z.string().datetime(),
});

export type Application = z.infer<typeof ApplicationSchema>;

// API呼び出し時にバリデーション
const response = await fetch(`/api/applications/${id}`);
const data = await response.json();
const application = ApplicationSchema.parse(data); // 型安全
```

**厳密なtsconfig**:
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

#### コンポーネント設計

**Server Components優先**:
```typescript
// ✅ Good: Server Component（デフォルト）
// app/(admin)/campaigns/[id]/applications/page.tsx
import { getApplications } from '@/lib/api/applications';

export default async function ApplicationsPage({ params }: { params: { id: string } }) {
  const applications = await getApplications(params.id); // サーバーサイドフェッチ

  return <ApplicationTable data={applications} />;
}

// Client Componentは必要な場合のみ
'use client';
import { useState } from 'react';

export function ApplicationTable({ data }: { data: Application[] }) {
  const [filter, setFilter] = useState('');
  // インタラクション必要な部分のみクライアント
}
```

**Propsの型定義必須**:
```typescript
// ✅ Good: 明示的な型
interface DuplicateReviewCardProps {
  application: Application;
  onApprove: (id: string) => Promise<void>;
  onReject: (id: string, reason: string) => Promise<void>;
}

export function DuplicateReviewCard({ application, onApprove, onReject }: DuplicateReviewCardProps) {
  // ...
}

// ❌ Bad: any型
function Bad({ data }: any) { }
```

#### エラーハンドリング

**統一エラー処理**:
```typescript
// lib/api/client.ts
export class APIError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    message: string,
  ) {
    super(message);
    this.name = 'APIError';
  }
}

export async function apiClient<T>(url: string, options?: RequestInit): Promise<T> {
  try {
    const response = await fetch(`${API_BASE_URL}${url}`, {
      ...options,
      headers: {
        'Content-Type': 'application/json',
        ...options?.headers,
      },
    });

    if (!response.ok) {
      const error = await response.json();
      throw new APIError(response.status, error.code, error.message);
    }

    return await response.json();
  } catch (error) {
    if (error instanceof APIError) throw error;
    throw new APIError(500, 'NETWORK_ERROR', 'ネットワークエラーが発生しました');
  }
}
```

---

## 4. テスト戦略

### 4.1 テストピラミッド

```
       /\
      /  \  E2E (10ケース, 10%)
     /────\
    /      \  Integration (30ケース, 30%)
   /────────\
  /          \  Unit (60ケース, 60%)
 /────────────\
```

**カバレッジ目標**:
- 全体: 80%以上
- Domain層: **100%**（ビジネスロジッククリティカル）
- Application層: 90%以上
- Presentation層: 70%以上
- Infrastructure層: 60%以上（モックテスト中心）

---

### 4.2 単体テスト（Unit Test）

#### Go - テーブルドリブンテスト必須

```go
// tests/unit/domain/service/duplication_detector_test.go
package service_test

func TestDuplicationDetector_Detect(t *testing.T) {
    tests := []struct {
        name        string
        existing    []*entity.Organization
        newApp      *entity.Application
        want        bool
        wantMatches []string // 一致した条件
    }{
        {
            name: "メールアドレスと代表者名が一致",
            existing: []*entity.Organization{
                {Email: "test@example.com", RepresentativeName: "山田太郎"},
            },
            newApp: &entity.Application{
                Email: "test@example.com",
                RepresentativeName: "山田太郎",
            },
            want:        true,
            wantMatches: []string{"email_and_representative"},
        },
        {
            name: "団体名とメールが一致、代表者名は異なる",
            existing: []*entity.Organization{
                {Name: "NPO法人こども食堂", Email: "test@example.com", RepresentativeName: "鈴木花子"},
            },
            newApp: &entity.Application{
                Name: "NPO法人こども食堂",
                Email: "test@example.com",
                RepresentativeName: "山田太郎", // 異なる
            },
            want:        true,
            wantMatches: []string{"name_and_email"},
        },
        {
            name: "すべて異なる（重複なし）",
            existing: []*entity.Organization{
                {Name: "A団体", Email: "a@example.com", RepresentativeName: "Aさん"},
            },
            newApp: &entity.Application{
                Name: "B団体",
                Email: "b@example.com",
                RepresentativeName: "Bさん",
            },
            want:        false,
            wantMatches: nil,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            detector := service.NewDuplicationDetector()
            got, matches, err := detector.Detect(context.Background(), tt.existing, tt.newApp)

            assert.NoError(t, err)
            assert.Equal(t, tt.want, got)
            assert.ElementsMatch(t, tt.wantMatches, matches)
        })
    }
}
```

#### TypeScript - Vitest + Testing Library

```typescript
// components/domain/ApplicationTable.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ApplicationTable } from './ApplicationTable';

describe('ApplicationTable', () => {
  const mockApplications = [
    { id: '1', organizationName: 'A団体', isDuplicate: true, status: 'pending' },
    { id: '2', organizationName: 'B団体', isDuplicate: false, status: 'approved' },
  ];

  it('重複フラグが赤背景で表示される', () => {
    render(<ApplicationTable data={mockApplications} />);

    const row1 = screen.getByRole('row', { name: /A団体/ });
    expect(row1).toHaveClass('bg-red-50'); // Tailwind class
  });

  it('フィルタ機能が動作する', async () => {
    const user = userEvent.setup();
    render(<ApplicationTable data={mockApplications} />);

    const filterInput = screen.getByPlaceholderText('団体名で絞り込み');
    await user.type(filterInput, 'A団体');

    expect(screen.getByText('A団体')).toBeInTheDocument();
    expect(screen.queryByText('B団体')).not.toBeInTheDocument();
  });
});
```

---

### 4.3 結合テスト（Integration Test）

#### Go - Testcontainers使用

```go
// tests/integration/repository/application_repository_test.go
package repository_test

import (
    "context"
    "testing"
    "github.com/testcontainers/testcontainers-go"
    "github.com/testcontainers/testcontainers-go/wait"
)

func TestApplicationRepository_Integration(t *testing.T) {
    // PostgreSQLコンテナ起動
    ctx := context.Background()
    req := testcontainers.ContainerRequest{
        Image:        "postgres:15",
        ExposedPorts: []string{"5432/tcp"},
        Env: map[string]string{
            "POSTGRES_PASSWORD": "test",
            "POSTGRES_DB":       "testdb",
        },
        WaitingFor: wait.ForListeningPort("5432/tcp"),
    }
    postgres, _ := testcontainers.GenericContainer(ctx, testcontainers.GenericContainerRequest{
        ContainerRequest: req,
        Started:          true,
    })
    defer postgres.Terminate(ctx)

    // マイグレーション実行
    db := setupDB(postgres)
    repo := repository.NewPostgreSQLApplicationRepository(db)

    // テスト実行
    t.Run("保存と取得", func(t *testing.T) {
        app := &entity.Application{
            ID:             uuid.New(),
            CampaignID:     uuid.New(),
            OrganizationID: uuid.New(),
            Status:         valueobject.ApplicationStatusPending,
        }

        err := repo.Save(ctx, app)
        assert.NoError(t, err)

        retrieved, err := repo.FindByID(ctx, app.ID)
        assert.NoError(t, err)
        assert.Equal(t, app.ID, retrieved.ID)
    })
}
```

#### CSV I/O統合テスト

```go
// tests/integration/csv/grantwill_importer_test.go
func TestGrantwillImporter_Import(t *testing.T) {
    tests := []struct {
        name        string
        csvFile     string
        wantCount   int
        wantErr     bool
    }{
        {
            name:      "正常なCSV",
            csvFile:   "testdata/csv/valid_applications.csv",
            wantCount: 100,
            wantErr:   false,
        },
        {
            name:      "不正な形式（列数不一致）",
            csvFile:   "testdata/csv/invalid_columns.csv",
            wantCount: 0,
            wantErr:   true,
        },
        {
            name:      "重複データ含む",
            csvFile:   "testdata/csv/with_duplicates.csv",
            wantCount: 50, // 重複除外後
            wantErr:   false,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            csvData, _ := os.ReadFile(tt.csvFile)
            importer := csv.NewGrantwillImporter(mockRepo)

            apps, err := importer.Import(context.Background(), csvData)

            if tt.wantErr {
                assert.Error(t, err)
            } else {
                assert.NoError(t, err)
                assert.Len(t, apps, tt.wantCount)
            }
        })
    }
}
```

---

### 4.4 E2Eテスト（End-to-End Test）

#### Playwright使用

```typescript
// tests/e2e/lottery-flow.spec.ts
import { test, expect } from '@playwright/test';

test.describe('抽選実行フロー', () => {
  test('CSV取込 → 重複レビュー → 抽選実行 → 結果確認', async ({ page }) => {
    // 1. ログイン
    await page.goto('/login');
    await page.fill('input[name="email"]', 'admin@example.com');
    await page.fill('input[name="password"]', 'password');
    await page.click('button[type="submit"]');
    await expect(page).toHaveURL('/dashboard');

    // 2. 案件詳細ページへ
    await page.click('text=2024年度物資支援');
    await expect(page).toHaveURL(/\/campaigns\/[a-f0-9-]+/);

    // 3. CSV取込
    await page.click('text=CSV取込');
    const fileInput = page.locator('input[type="file"]');
    await fileInput.setInputFiles('tests/e2e/fixtures/applications.csv');
    await page.click('button:has-text("インポート実行")');
    await expect(page.locator('text=100件のデータを取り込みました')).toBeVisible();

    // 4. 重複レビュー
    await page.click('text=重複確認');
    const duplicateRows = page.locator('[data-testid="duplicate-row"]');
    await expect(duplicateRows).toHaveCount(5);

    // 1件目を承認、2件目を除外
    await duplicateRows.nth(0).locator('button:has-text("承認")').click();
    await duplicateRows.nth(1).locator('button:has-text("除外")').click();

    // 5. 抽選実行
    await page.click('text=抽選実行');
    await page.fill('input[name="maxWinners"]', '50');
    await page.click('button:has-text("抽選開始")');
    await page.click('button:has-text("確認")'); // 確認ダイアログ
    await expect(page.locator('text=抽選が完了しました')).toBeVisible({ timeout: 10000 });

    // 6. 結果確認
    await expect(page.locator('text=当選: 50件')).toBeVisible();
    await page.click('text=結果をエクスポート');
    const download = await page.waitForEvent('download');
    expect(download.suggestedFilename()).toMatch(/lottery_result_\d+\.csv/);
  });
});
```

---

## 5. ドメインロジック正確性担保

### 5.1 重複判定ロジックの検証

#### 判定条件の明文化

```go
// domain/service/duplication_detector.go
package service

// DuplicationRule は重複判定条件を定義
type DuplicationRule int

const (
    // RuleEmailAndRepresentative: メールアドレス AND 代表者名が一致
    RuleEmailAndRepresentative DuplicationRule = iota
    // RuleEmailAndName: メールアドレス AND 団体名が一致
    RuleEmailAndName
    // RuleNameAndRepresentative: 団体名 AND 代表者名が一致
    RuleNameAndRepresentative
)

// Detect は以下の条件のいずれかに該当する場合に重複と判定：
// 1. (email = email) AND (representative_name = representative_name)
// 2. (email = email) AND (name = name)
// 3. (name = name) AND (representative_name = representative_name)
func (d *DuplicationDetector) Detect(
    ctx context.Context,
    existing []*entity.Organization,
    newApp *entity.Application,
) (isDuplicate bool, matchedRules []DuplicationRule, err error) {
    // 実装...
}
```

#### プロパティベーステスト

```go
// tests/unit/domain/service/duplication_detector_property_test.go
func TestDuplicationDetector_PropertyBased(t *testing.T) {
    rapid.Check(t, func(t *rapid.T) {
        // ランダムな組織データ生成
        org := &entity.Organization{
            Email:              rapid.String().Draw(t, "email"),
            RepresentativeName: rapid.String().Draw(t, "rep_name"),
            Name:               rapid.String().Draw(t, "org_name"),
        }

        // 重複条件を満たす新規応募生成
        newApp := &entity.Application{
            Email:              org.Email, // 一致
            RepresentativeName: org.RepresentativeName, // 一致
            Name:               rapid.String().Draw(t, "different_name"), // 異なる
        }

        detector := service.NewDuplicationDetector()
        isDuplicate, rules, _ := detector.Detect(context.Background(), []*entity.Organization{org}, newApp)

        // プロパティ: Email AND Representative が一致する場合、必ず重複検出
        if org.Email == newApp.Email && org.RepresentativeName == newApp.RepresentativeName {
            assert.True(t, isDuplicate, "Email AND Representative一致時は重複検出必須")
            assert.Contains(t, rules, service.RuleEmailAndRepresentative)
        }
    })
}
```

---

### 5.2 抽選アルゴリズムの統計的検証

#### Fisher-Yates法実装

```go
// domain/service/lottery_engine.go
package service

type FisherYatesLotteryEngine struct {
    rand *rand.Rand
}

func (e *FisherYatesLotteryEngine) Execute(
    ctx context.Context,
    candidates []*entity.Application,
    maxWinners int,
) ([]*entity.Application, error) {
    if len(candidates) <= maxWinners {
        return candidates, nil // 全員当選
    }

    // Fisher-Yatesシャッフル
    shuffled := make([]*entity.Application, len(candidates))
    copy(shuffled, candidates)

    for i := len(shuffled) - 1; i > 0; i-- {
        j := e.rand.Intn(i + 1)
        shuffled[i], shuffled[j] = shuffled[j], shuffled[i]
    }

    return shuffled[:maxWinners], nil
}
```

#### 統計検証テスト

```go
// tests/unit/domain/service/lottery_engine_stats_test.go
func TestLotteryEngine_UniformDistribution(t *testing.T) {
    const (
        numCandidates = 100
        maxWinners    = 10
        numTrials     = 5000
        significance  = 0.05 // 有意水準5%
    )

    // 候補者生成
    candidates := make([]*entity.Application, numCandidates)
    for i := 0; i < numCandidates; i++ {
        candidates[i] = &entity.Application{ID: uuid.New()}
    }

    // 当選回数カウント
    winCounts := make(map[uuid.UUID]int)
    engine := service.NewFisherYatesLotteryEngine(rand.New(rand.NewSource(42)))

    for trial := 0; trial < numTrials; trial++ {
        winners, _ := engine.Execute(context.Background(), candidates, maxWinners)
        for _, winner := range winners {
            winCounts[winner.ID]++
        }
    }

    // カイ二乗検定
    expectedFreq := float64(numTrials * maxWinners) / float64(numCandidates)
    chiSquare := 0.0

    for _, count := range winCounts {
        observed := float64(count)
        chiSquare += math.Pow(observed-expectedFreq, 2) / expectedFreq
    }

    // 自由度: numCandidates - 1
    // カイ二乗分布表（df=99, α=0.05）: 約123.2
    criticalValue := 123.2
    t.Logf("カイ二乗統計量: %.2f（臨界値: %.2f）", chiSquare, criticalValue)

    assert.Less(t, chiSquare, criticalValue, "抽選に偏りがあります（有意水準5%）")
}
```

#### 地域制約の検証

```go
func TestLotteryEngine_RegionalConstraint(t *testing.T) {
    // 都道府県別候補者数
    candidates := []*entity.Application{
        // 東京: 50人
        ...
        // 大阪: 30人
        ...
        // その他: 20人
        ...
    }

    constraint := &RegionalConstraint{
        MaxPerPrefecture: 5, // 各都道府県最大5人
    }
    engine := service.NewConstrainedLotteryEngine(constraint)

    winners, _ := engine.Execute(context.Background(), candidates, 20)

    // 都道府県別カウント
    prefCounts := make(map[valueobject.Prefecture]int)
    for _, winner := range winners {
        prefCounts[winner.Organization.Prefecture]++
    }

    // 制約違反チェック
    for pref, count := range prefCounts {
        assert.LessOrEqual(t, count, 5, "都道府県 %s が上限超過", pref)
    }
}
```

---

### 5.3 CSV入出力の整合性検証

#### ラウンドトリップテスト

```go
// tests/integration/csv/roundtrip_test.go
func TestCSV_RoundTrip(t *testing.T) {
    // 元データ
    originalApps := []*entity.Application{
        {
            ID:             uuid.New(),
            CampaignID:     uuid.New(),
            OrganizationID: uuid.New(),
            Status:         valueobject.ApplicationStatusApproved,
            // ...
        },
        // 100件
    }

    // エクスポート
    exporter := csv.NewGrantwillExporter()
    csvData, err := exporter.Export(context.Background(), originalApps)
    assert.NoError(t, err)

    // インポート
    importer := csv.NewGrantwillImporter(mockRepo)
    importedApps, err := importer.Import(context.Background(), csvData)
    assert.NoError(t, err)

    // 整合性確認
    assert.Len(t, importedApps, len(originalApps))
    for i, original := range originalApps {
        imported := importedApps[i]
        assert.Equal(t, original.ID, imported.ID)
        assert.Equal(t, original.Status, imported.Status)
        assert.Equal(t, original.OrganizationID, imported.OrganizationID)
    }
}
```

#### スキーマバリデーション

```go
// infrastructure/csv/schema_validator.go
package csv

type GrantwillCSVSchema struct {
    RequiredColumns []string
    ColumnTypes     map[string]ColumnType
}

var ApplicationCSVSchema = GrantwillCSVSchema{
    RequiredColumns: []string{
        "団体ID", "団体名", "代表者名", "メールアドレス", "電話番号",
        "住所", "都道府県", "応募日時", "ステータス",
    },
    ColumnTypes: map[string]ColumnType{
        "団体ID":       TypeUUID,
        "メールアドレス": TypeEmail,
        "都道府県":      TypePrefecture,
        "応募日時":      TypeDateTime,
    },
}

func (s *GrantwillCSVSchema) Validate(headers []string, row []string) error {
    // 必須列チェック
    // 型チェック
    // ...
}
```

---

## 6. 保守性・拡張性の確保

### 6.1 変更容易性の設計

#### 新しい判定条件の追加（例）

**要件変更**: 「電話番号 AND 住所が一致する場合も重複とする」

**対応手順**:

1. **Domainに新ルール追加**（既存コード変更なし）
```go
// domain/service/duplication_detector.go
const (
    RuleEmailAndRepresentative DuplicationRule = iota
    RuleEmailAndName
    RuleNameAndRepresentative
    RulePhoneAndAddress // 新規追加
)
```

2. **判定ロジック拡張**
```go
func (d *DuplicationDetector) Detect(...) (...) {
    // 既存ロジック（変更なし）
    if existingOrg.Email == newApp.Email && existingOrg.RepresentativeName == newApp.RepresentativeName {
        matchedRules = append(matchedRules, RuleEmailAndRepresentative)
    }

    // 新規ロジック追加
    if existingOrg.Phone == newApp.Phone && existingOrg.Address == newApp.Address {
        matchedRules = append(matchedRules, RulePhoneAndAddress)
    }
    // ...
}
```

3. **テスト追加**
```go
{
    name: "電話番号と住所が一致",
    existing: []*entity.Organization{
        {Phone: "03-1234-5678", Address: "東京都渋谷区..."},
    },
    newApp: &entity.Application{
        Phone: "03-1234-5678",
        Address: "東京都渋谷区...",
    },
    want:        true,
    wantMatches: []string{"phone_and_address"},
},
```

**影響範囲**: Domain層のみ、Presentation/Infrastructure層は無変更

---

### 6.2 新機能追加時の指針

#### ケーススタディ: 「地域ネットワーク団体への自動照会機能」追加

**ステップ1: Domainにインターフェース定義**
```go
// domain/service/network_verifier.go
package service

type NetworkVerifier interface {
    VerifyOrganization(ctx context.Context, org *entity.Organization) (*VerificationResult, error)
}

type VerificationResult struct {
    IsActive      bool
    LastActivity  time.Time
    NetworkName   string
}
```

**ステップ2: Infrastructureに実装**
```go
// infrastructure/network/api_verifier.go
package network

type APINetworkVerifier struct {
    httpClient *http.Client
    apiBaseURL string
}

func (v *APINetworkVerifier) VerifyOrganization(ctx context.Context, org *entity.Organization) (*service.VerificationResult, error) {
    // 外部API呼び出し
}
```

**ステップ3: UseCaseに統合**
```go
// application/usecase/import_applications.go
type ImportApplicationsUseCase struct {
    // 既存フィールド
    networkVerifier domain.NetworkVerifier // 新規追加
}

func (uc *ImportApplicationsUseCase) Execute(...) {
    // ...
    if uc.networkVerifier != nil { // オプショナル
        result, _ := uc.networkVerifier.VerifyOrganization(ctx, org)
        if !result.IsActive {
            app.Status = valueobject.ApplicationStatusInactive
        }
    }
    // ...
}
```

**ステップ4: DI設定**
```go
// cmd/api/main.go
func main() {
    // ...
    var networkVerifier domain.NetworkVerifier
    if config.NetworkVerificationEnabled {
        networkVerifier = network.NewAPINetworkVerifier(httpClient, config.NetworkAPIURL)
    }

    importUC := usecase.NewImportApplicationsUseCase(
        csvParser,
        appRepo,
        networkVerifier, // 注入
        logger,
    )
}
```

**利点**:
- 既存コードの修正最小限
- 機能のON/OFF切り替え容易
- テスト時はモック注入可能

---

### 6.3 リファクタリング指針

#### 定期的なコード健全性チェック

**月次確認項目**:
- [ ] 重複コード（DRY違反）の検出 → 共通化
- [ ] 肥大化関数（100行超）の分割
- [ ] 循環依存の検出 → 依存性整理
- [ ] 未使用コードの削除
- [ ] テストカバレッジ低下の改善

**ツール活用**:
```bash
# 重複コード検出
go install github.com/mibk/dupl@latest
dupl -threshold 15 ./internal/...

# 複雑度測定
go install github.com/fzipp/gocyclo/cmd/gocyclo@latest
gocyclo -over 15 ./internal/...

# 依存関係可視化
go install github.com/kisielk/godepgraph@latest
godepgraph -s -o domain ./internal/domain | dot -Tpng -o domain_deps.png
```

#### リファクタリング優先順位

1. **高**: Domain層の複雑度削減（ビジネスロジッククリティカル）
2. **中**: UseCase層のトランザクション境界見直し
3. **低**: Presentation層のレスポンス構造体統一

---

## 7. 品質ゲート

### 7.1 コミット前チェック（Pre-commit Hook）

```bash
# .git/hooks/pre-commit
#!/bin/bash

echo "Running quality checks..."

# 1. フォーマットチェック
echo "Checking Go formatting..."
if [ -n "$(gofmt -l .)" ]; then
    echo "Error: Go files are not formatted. Run 'gofmt -w .'"
    exit 1
fi

# 2. Lintチェック
echo "Running golangci-lint..."
golangci-lint run ./...
if [ $? -ne 0 ]; then
    echo "Error: Linting failed"
    exit 1
fi

# 3. 単体テスト実行
echo "Running unit tests..."
go test ./tests/unit/... -v -race -coverprofile=coverage.out
if [ $? -ne 0 ]; then
    echo "Error: Tests failed"
    exit 1
fi

# 4. カバレッジチェック
coverage=$(go tool cover -func=coverage.out | grep total | awk '{print $3}' | sed 's/%//')
if (( $(echo "$coverage < 80" | bc -l) )); then
    echo "Error: Coverage is $coverage%, required 80%"
    exit 1
fi

echo "All checks passed!"
```

---

### 7.2 CI/CDパイプライン

#### GitHub Actions設定

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  backend-test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
          POSTGRES_DB: testdb
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v3

      - name: Setup Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.21'

      - name: Cache Go modules
        uses: actions/cache@v3
        with:
          path: ~/go/pkg/mod
          key: ${{ runner.os }}-go-${{ hashFiles('**/go.sum') }}

      - name: Run golangci-lint
        uses: golangci/golangci-lint-action@v3
        with:
          version: latest

      - name: Run tests
        run: |
          go test ./... -v -race -coverprofile=coverage.out -covermode=atomic
          go tool cover -func=coverage.out

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage.out

      - name: Check coverage threshold
        run: |
          coverage=$(go tool cover -func=coverage.out | grep total | awk '{print $3}' | sed 's/%//')
          if (( $(echo "$coverage < 80" | bc -l) )); then
            echo "Coverage $coverage% is below 80%"
            exit 1
          fi

  frontend-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Run TypeScript check
        run: npm run typecheck

      - name: Run tests
        run: npm test -- --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json
```

---

### 7.3 コードレビュー基準

#### レビューチェックリスト

**必須確認事項**:
- [ ] レイヤー境界は守られているか（Domain → Infrastructure依存なし）
- [ ] エラーハンドリングは適切か（`%w`でラップ、カスタムエラー使用）
- [ ] ロギングは構造化されているか（`slog`使用）
- [ ] テストは追加されているか（新規コード80%以上）
- [ ] パフォーマンス懸念はないか（N+1クエリ、メモリリーク）
- [ ] セキュリティ問題はないか（SQLインジェクション、XSS）
- [ ] ドキュメントは更新されているか

**重点レビュー箇所**:
1. **Domain層変更**: ビジネスロジックの正確性（最優先）
2. **UseCase層**: トランザクション境界、エラーハンドリング
3. **Repository層**: SQL性能、インデックス使用
4. **Handler層**: 入力検証、認可チェック

#### レビューコメント例

```go
// ❌ 悪い例
func (h *Handler) CreateCampaign(c *gin.Context) {
    var req CreateCampaignRequest
    c.BindJSON(&req) // エラーチェックなし

    campaign := &entity.Campaign{Name: req.Name}
    h.repo.Save(campaign) // エラーチェックなし

    c.JSON(200, campaign)
}

// レビューコメント:
// - エラーハンドリングが不足しています
// - ビジネスロジックがHandlerに漏れています（UseCaseに移動してください）
// - 入力バリデーションがありません

// ✅ 良い例
func (h *Handler) CreateCampaign(c *gin.Context) {
    var req CreateCampaignRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        h.logger.Warn("invalid request", slog.Any("error", err))
        c.JSON(400, ErrorResponse{Error: "Invalid request"})
        return
    }

    campaign, err := h.createCampaignUC.Execute(c.Request.Context(), req.ToDTO())
    if err != nil {
        h.logger.Error("failed to create campaign", slog.Any("error", err))
        c.JSON(500, ErrorResponse{Error: "Internal server error"})
        return
    }

    c.JSON(201, campaign)
}
```

---

## 8. 運用監視

### 8.1 ロギング戦略

#### ログ出力箇所

| レベル | 出力箇所 | 例 |
|--------|---------|-----|
| **DEBUG** | 詳細フロー | ループ内部、判定条件の詳細 |
| **INFO** | 主要イベント | CSV取込開始/完了、抽選開始/完了 |
| **WARN** | 回復可能異常 | 重複検出、過去当選者除外、リトライ実行 |
| **ERROR** | 処理失敗 | DB接続失敗、CSV解析エラー、認証失敗 |

#### 構造化ログ例

```go
logger.Info("CSV import started",
    slog.String("campaign_id", campaignID.String()),
    slog.Int("row_count", len(csvData)),
    slog.String("user_id", userID.String()),
)

logger.Warn("duplicate application detected",
    slog.String("application_id", appID.String()),
    slog.String("organization_name", orgName),
    slog.Any("matched_rules", matchedRules),
)

logger.Error("failed to execute lottery",
    slog.String("campaign_id", campaignID.String()),
    slog.Any("error", err),
    slog.String("stack_trace", string(debug.Stack())),
)
```

---

### 8.2 メトリクス収集

#### 監視対象メトリクス

| メトリクス | 閾値 | アラート条件 |
|-----------|------|-------------|
| **API レスポンスタイム** | p95 < 1秒 | p95 > 3秒が5分継続 |
| **抽選処理時間** | < 5分（1,000件） | > 10分 |
| **DB接続数** | < 80% | > 90%が1分継続 |
| **エラーレート** | < 1% | > 5%が3分継続 |
| **CSV取込成功率** | > 95% | < 90%が10分継続 |

#### Prometheus + Grafana設定例

```go
// shared/metrics/prometheus.go
package metrics

import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

var (
    LotteryDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "lottery_duration_seconds",
            Help:    "Duration of lottery execution",
            Buckets: prometheus.ExponentialBuckets(1, 2, 10), // 1s, 2s, 4s, ...
        },
        []string{"campaign_id"},
    )

    CSVImportTotal = promauto.NewCounterVec(
        prometheus.CounterOpts{
            Name: "csv_import_total",
            Help: "Total number of CSV imports",
        },
        []string{"status"}, // success, failure
    )
)

// 使用例
start := time.Now()
result, err := uc.Execute(ctx, campaignID, params)
LotteryDuration.WithLabelValues(campaignID.String()).Observe(time.Since(start).Seconds())
if err != nil {
    CSVImportTotal.WithLabelValues("failure").Inc()
} else {
    CSVImportTotal.WithLabelValues("success").Inc()
}
```

---

### 8.3 アラート設定

#### 重要度別アラートルール

**P1（即座対応）**:
- DBダウン
- 抽選処理30分タイムアウト
- エラーレート30%超

**P2（1時間以内対応）**:
- API レスポンスタイム p95 > 5秒
- CSV取込失敗率20%超
- メモリ使用率90%超

**P3（翌営業日対応）**:
- ディスク使用率80%超
- ログ出力遅延

---

## 9. 付録

### 9.1 よくある問題と解決策

#### 問題1: N+1クエリによる性能劣化

**症状**:
```go
// ❌ Bad: 1,000件の応募に対して1,000回クエリ実行
for _, app := range applications {
    org, _ := orgRepo.FindByID(app.OrganizationID) // N回
    // ...
}
```

**解決策**:
```go
// ✅ Good: JOIN使用
func (r *Repository) FindByCampaignIDWithOrganizations(...) {
    query := `
        SELECT a.*, o.*
        FROM applications a
        INNER JOIN organizations o ON a.organization_id = o.id
        WHERE a.campaign_id = $1
    `
    // 1回のクエリで取得
}
```

---

#### 問題2: トランザクション境界の誤り

**症状**:
```go
// ❌ Bad: 抽選後にエラーでもロールバックされない
winners, _ := lotteryEngine.Execute(...)
for _, winner := range winners {
    winningRepo.Save(winner) // 途中で失敗すると部分的にDBに残る
}
```

**解決策**:
```go
// ✅ Good: トランザクション内で一括保存
err := txManager.WithTransaction(ctx, func(ctx context.Context) error {
    winners, err := lotteryEngine.Execute(ctx, ...)
    if err != nil {
        return err // 自動ロールバック
    }

    for _, winner := range winners {
        if err := winningRepo.Save(ctx, winner); err != nil {
            return err // 自動ロールバック
        }
    }
    return nil // コミット
})
```

---

### 9.2 チートシート

#### Goコマンド集

```bash
# テスト実行
go test ./... -v -race -cover

# カバレッジHTML出力
go test ./... -coverprofile=coverage.out && go tool cover -html=coverage.out

# ベンチマーク
go test -bench=. -benchmem ./...

# 依存関係更新
go get -u ./... && go mod tidy

# ビルド
go build -o bin/api cmd/api/main.go

# Lintツール実行
golangci-lint run --fix
```

#### 型変換パターン

```go
// UUID文字列 → uuid.UUID
id, err := uuid.Parse("123e4567-e89b-12d3-a456-426614174000")

// 時刻文字列 → time.Time
t, err := time.Parse(time.RFC3339, "2024-01-01T00:00:00Z")

// Enum文字列 → 値オブジェクト
status, err := valueobject.NewApplicationStatus("pending")

// エンティティ → DTO
dto := application.ToDTO(entity)
```

---

### 9.3 参考資料

#### 書籍・ドキュメント

- **Clean Architecture**: Robert C. Martin（ドメイン駆動設計の基礎）
- **Effective Go**: https://go.dev/doc/effective_go（Go公式ガイド）
- **Next.js Documentation**: https://nextjs.org/docs
- **PostgreSQL Performance**: https://wiki.postgresql.org/wiki/Performance_Optimization

#### ツール

- **golangci-lint**: https://golangci-lint.run/
- **Testcontainers**: https://golang.testcontainers.org/
- **Playwright**: https://playwright.dev/
- **Prometheus**: https://prometheus.io/docs/

---

**ドキュメント管理**:
- 更新頻度: 月次レビュー（Phase 3開始後）
- 責任者: 中島
- バージョン管理: Git管理、変更履歴は git log で確認

---

**最終更新**: 2025-11-23
**次回レビュー予定**: 2025-12-23
