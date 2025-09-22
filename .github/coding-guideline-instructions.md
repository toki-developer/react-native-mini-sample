# coding-guideline-instructions.md

## react-native-mini-sample コーディングガイドライン

このファイルはreact-native-mini-sampleプロジェクト固有のコーディング規約とベストプラクティスを定義します。

## アーキテクチャ原則

### UIとロジックの完全分離
- **components/**: UI表示のみ責任を持つ（ビジネスロジックを含まない）
- **features/**: ビジネスロジックのみ責任を持つ（UIコンポーネントを含まない）
- **app/**: ルーティングとレイアウトのみ責任を持つ

### 階層化原則
- **汎用 → 特化**: `components/shared/` → `components/pages/`
- **共通 → ドメイン**: `types/` → `features/[domain]/types/`
- **Pure → Impure**: `utils/` → `features/[domain]/services/`

### コンポーネント配置基準
```typescript
// ✅ 複数ページで使用する場合
components/shared/domain/habit-card/component.tsx

// ✅ 特定ページでのみ使用する場合  
components/pages/home/today-section/component.tsx

// ✅ 基本UI（ドメインに依存しない）
components/shared/ui/button/component.tsx
```

### コロケーション戦略
```typescript
// コンポーネントディレクトリ内にすべてのファイルをコロケーション
habit-card/
├── component.tsx        # メインコンポーネント
├── component.test.tsx   # ユニットテスト
├── component.stories.tsx # Storybook
└── index.ts            # エクスポート用

// エクスポート例 (index.ts)
export { HabitCard } from './component';
export type { HabitCardProps } from './component';
```

## TypeScript規約

### 型定義
```typescript
// インターフェースは大文字始まりのPascalCase
interface HabitData {
  id: string;
  name: string;
  completed: boolean;
}

// 型エイリアスは同様にPascalCase
type HabitStatus = 'active' | 'paused' | 'archived';

// Enumは大文字のSNAKE_CASE
enum HABIT_CATEGORY {
  HEALTH = 'health',
  LEARNING = 'learning',
  PRODUCTIVITY = 'productivity',
}
```

### 必須TypeScript設定
- `strict: true` - 厳密な型チェックを有効化
- `any`型の使用禁止（`unknown`を使用）
- propsはinterfaceで定義し、適切なデフォルト値を設定

## コンポーネント設計パターン

### 1. 基本コンポーネントパターン
再利用可能なUIコンポーネントの標準的な構造：

```typescript
// ✅ 基本的なボタンコンポーネント
export type ButtonProps = TouchableOpacityProps & {
  variant?: 'primary' | 'secondary' | 'danger';
  children: React.ReactNode;
};

export function Button({ 
  variant = 'primary',
  style,
  children,
  ...rest 
}: ButtonProps) {
  return (
    <TouchableOpacity 
      style={[styles[variant], style]} 
      {...rest}
    >
      <Text style={styles.text}>{children}</Text>
    </TouchableOpacity>
  );
}

const styles = StyleSheet.create({
  primary: {
    backgroundColor: '#007AFF',
    paddingHorizontal: 16,
    paddingVertical: 12,
    borderRadius: 8,
  },
  secondary: {
    backgroundColor: '#F2F2F7',
    paddingHorizontal: 16,
    paddingVertical: 12,
    borderRadius: 8,
  },
  text: {
    textAlign: 'center',
    fontSize: 16,
    fontWeight: '600',
  },
});
```

### 2. Hooksの命名と構造
```typescript
// カスタムフックは必ず"use"で始める
export function useHabitData(habitId: string) {
  const [habit, setHabit] = useState<Habit | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const loadHabit = async () => {
      try {
        setLoading(true);
        const data = await habitService.getById(habitId);
        setHabit(data);
      } catch (err) {
        setError(err instanceof Error ? err.message : '不明なエラー');
      } finally {
        setLoading(false);
      }
    };
    
    loadHabit();
  }, [habitId]);

  // 常にobjectでreturnする（配列分割代入を避ける）
  return {
    habit,
    loading,
    error,
    refetch: () => loadHabit(),
  };
}
```

## ファイル・フォルダ構成規約

### ディレクトリ構造
```
src/
├── app/                        # Expo Router (ルーティング特化)
│   ├── (tabs)/
│   │   ├── _layout.tsx
│   │   ├── index.tsx           # → pages/home/home-template を呼び出し
│   │   ├── habits.tsx          # → pages/habits/habits-template を呼び出し
│   │   └── progress.tsx
│   └── habit/
│       ├── [id].tsx            # → pages/habit-detail/habit-detail-template を呼び出し
│       └── create.tsx

├── components/
│   ├── shared/                 # 汎用コンポーネント
│   │   ├── ui/                # 基本UI
│   │   │   ├── button/
│   │   │   │   ├── component.tsx
│   │   │   │   ├── component.test.tsx
│   │   │   │   ├── component.stories.tsx
│   │   │   │   └── index.ts
│   │   │   ├── text-input/
│   │   │   │   ├── component.tsx
│   │   │   │   ├── component.test.tsx
│   │   │   │   └── component.stories.tsx
│   │   │   └── card/
│   │   │       ├── component.tsx
│   │   │       └── component.test.tsx
│   │   └── domain/            # ドメイン固有だが複数ページで使用
│   │       ├── habit-card/
│   │       │   ├── component.tsx
│   │       │   ├── component.test.tsx
│   │       │   └── component.stories.tsx
│   │       └── complete-button/
│   │           ├── component.tsx
│   │           └── component.test.tsx
│   └── pages/                  # ページ固有コンポーネント
│       ├── home/
│       │   ├── home-template/
│       │   │   ├── component.tsx
│       │   │   └── component.test.tsx
│       │   ├── today-section/
│       │   │   └── component.tsx
│       │   └── quick-actions/
│       │       └── component.tsx
│       ├── habits/
│       │   ├── habits-template/
│       │   │   └── component.tsx
│       │   └── habits-list/
│       │       ├── component.tsx
│       │       └── component.test.tsx
│       └── habit-detail/
│           ├── habit-detail-template/
│           │   └── component.tsx
│           └── completion-history/
│               ├── component.tsx
│               └── component.test.tsx

├── features/                   # 機能別ロジック (UIを含まない)
│   ├── habit-management/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types/
│   ├── habit-tracking/
│   │   ├── hooks/
│   │   └── services/
│   └── statistics/
│       ├── hooks/
│       └── services/

├── utils/
│   ├── libs/                   # ライブラリラッパー
│   ├── format/                 # 汎用フォーマット
│   └── validation/             # 汎用バリデーション

├── constants/                  # 定数
└── types/                      # 共通型定義
```

### ファイル命名規則
- **コンポーネント**: `component.tsx` (ディレクトリ名がkebab-case)
- **テンプレート**: `[page-name]-template/component.tsx` (例: `home-template/component.tsx`)
- **テストファイル**: `component.test.tsx` (同一ディレクトリ内)
- **Storybookファイル**: `component.stories.tsx` (同一ディレクトリ内)
- **エクスポートファイル**: `index.ts` (再エクスポート用)
- **フック**: `use-kebab-case.ts` (例: `use-habit-data.ts`)
- **ユーティリティ**: `kebab-case.ts` (例: `date-utils.ts`)
- **型定義**: `kebab-case.types.ts` (例: `habit.types.ts`)
- **サービス**: `kebab-case.ts` (例: `habit-service.ts`)

## Import/Export規約

### Import順序
```typescript
// 1. React関連
import React from 'react';
import { useState, useEffect } from 'react';

// 2. React Native / Expo
import { View, Text } from 'react-native';
import { useFonts } from 'expo-font';

// 3. サードパーティライブラリ
import { format } from 'date-fns';

// 4. 内部import（@/エイリアス使用）
import { ThemedView } from '@/components/themed/ThemedView';
import { useHabitData } from '@/hooks/use-habit-data';
import type { Habit } from '@/types/habit.types';
```

### Export規約
```typescript
// Named exportを優先（tree-shakingのため）
export { HabitCard } from './HabitCard';
export { HabitList } from './HabitList';

// Default exportは画面コンポーネントのみ
export default function HabitScreen() {
  // ...
}
```

## スタイリング規約

### StyleSheet使用パターン
```typescript
// ✅ 正しいパターン
const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
  },
  // ステート別スタイルは明確に命名
  buttonEnabled: {
    backgroundColor: '#007AFF',
    opacity: 1,
  },
  buttonDisabled: {
    backgroundColor: '#999',
    opacity: 0.6,
  },
});

// ❌ 避けるパターン - インラインスタイル
<View style={{ flex: 1, padding: 16 }}>
```

### レスポンシブデザイン
```typescript
// Dimensionsを使用してプラットフォーム対応
import { Dimensions } from 'react-native';

const { width, height } = Dimensions.get('window');
const isTablet = width > 768;

const styles = StyleSheet.create({
  container: {
    padding: isTablet ? 24 : 16,
    maxWidth: isTablet ? 600 : '100%',
  },
});
```

## エラーハンドリング規約

### 統一されたエラーハンドリング
```typescript
// カスタムエラークラス
export class HabitError extends Error {
  constructor(
    message: string,
    public code: 'NOT_FOUND' | 'VALIDATION_ERROR' | 'STORAGE_ERROR'
  ) {
    super(message);
    this.name = 'HabitError';
  }
}

// Try-catch with specific error handling
try {
  await createHabit(habitData);
} catch (error) {
  if (error instanceof HabitError) {
    // アプリ固有のエラー処理
    showErrorToast(error.message);
  } else {
    // 予期しないエラー
    console.error('Unexpected error:', error);
    showErrorToast('予期しないエラーが発生しました');
  }
}
```

## テスト規約

### テストファイル命名
- ユニットテスト: `ComponentName.test.tsx`
- 統合テスト: `ComponentName.integration.test.tsx`
- E2Eテスト: `feature-name.e2e.test.ts`

### テストの基本パターン
```typescript
// Testing Library推奨パターン
import { render, screen, fireEvent } from '@testing-library/react-native';
import { HabitCard } from '../HabitCard';

describe('HabitCard', () => {
  const mockHabit = {
    id: '1',
    name: 'Test Habit',
    completed: false,
  };

  it('should render habit name correctly', () => {
    render(<HabitCard habit={mockHabit} />);
    expect(screen.getByText('Test Habit')).toBeTruthy();
  });

  it('should handle completion toggle', () => {
    const onToggle = jest.fn();
    render(<HabitCard habit={mockHabit} onToggle={onToggle} />);
    
    fireEvent.press(screen.getByTestId('habit-toggle-button'));
    expect(onToggle).toHaveBeenCalledWith('1');
  });
});
```

## 性能最適化ガイドライン

### Re-render最適化
```typescript
// React.memoでプロップ変更による不要な再レンダリングを防ぐ
export const HabitCard = React.memo(({ habit, onToggle }: Props) => {
  return (
    <ThemedView>
      <Text>{habit.name}</Text>
      <TouchableOpacity onPress={() => onToggle(habit.id)}>
        <Text>Toggle</Text>
      </TouchableOpacity>
    </ThemedView>
  );
});

// useCallbackで関数の再生成を防ぐ
const handleToggle = useCallback((habitId: string) => {
  setHabits(prev => prev.map(h => 
    h.id === habitId ? { ...h, completed: !h.completed } : h
  ));
}, []);
```

## アクセシビリティ要件

### 必須対応項目
```typescript
// accessibilityLabelとaccessibilityHintを必ず設定
<TouchableOpacity
  accessibilityLabel={`${item.name}の完了状態を切り替え`}
  accessibilityHint="タップしてアイテムを完了または未完了にします"
  accessibilityRole="switch"
  accessibilityState={{ checked: item.completed }}
  onPress={() => onToggle(item.id)}
>
  <Text>{habit.completed ? '✅' : '⭕'}</Text>
</TouchableOpacity>
```

## Git commit規約

### コミットメッセージフォーマット
```
type: subject
```

### Type一覧
- `feat`: 新機能追加
- `fix`: バグ修正  
- `docs`: ドキュメント更新
- `refactor`: リファクタリング
- `test`: テスト追加・修正
- `chore`: ビルド・設定ファイル更新

### 例
```
feat: add habit creation functionality
```

## 更新履歴

- **2025/09/22**: 初版作成 - 基本コーディング規約定義