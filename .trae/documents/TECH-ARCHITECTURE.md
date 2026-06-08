## 1. 架构设计

```mermaid
graph TD
    subgraph "Frontend (React + TypeScript + Vite)"
        A["文件上传组件"] --> B["合并工作台"]
        B --> C["Monaco Editor 四栏"]
        B --> D["冲突解决交互"]
        B --> E["滚动联动控制器"]
        B --> F["导出功能"]
    end

    subgraph "Backend (Node.js + Express + TypeScript)"
        G["POST /api/merge"] --> H["Myers Diff 算法"]
        H --> I["3-way Merge 引擎"]
        I --> J["冲突检测与标记"]
    end

    C <-->|WebSocket/HTTP| G
```

## 2. 技术描述

- **前端**：React@18 + TypeScript + Vite@5 + TailwindCSS@3
- **UI 组件**：@monaco-editor/react + lucide-react
- **状态管理**：React Context + useReducer
- **后端**：Node.js + Express@4 + TypeScript
- **核心算法**：自实现 Myers Diff (LCS) + 3-way Merge
- **构建工具**：Vite (前端) + tsc (后端)
- **开发工具**：concurrently 前后端联调

## 3. 目录结构

```
/
├── client/                    # 前端项目
│   ├── src/
│   │   ├── components/        # React 组件
│   │   │   ├── FileUpload.tsx
│   │   │   ├── MergeWorkspace.tsx
│   │   │   ├── EditorPanel.tsx
│   │   │   ├── ConflictBlock.tsx
│   │   │   └── Toolbar.tsx
│   │   ├── hooks/             # 自定义 hooks
│   │   │   ├── useScrollSync.ts
│   │   │   └── useMergeState.ts
│   │   ├── services/          # API 调用
│   │   │   └── mergeApi.ts
│   │   ├── types/             # TypeScript 类型
│   │   │   └── index.ts
│   │   ├── utils/             # 工具函数
│   │   │   └── decorations.ts
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── package.json
│   ├── vite.config.ts
│   └── tsconfig.json
│
├── server/                    # 后端项目
│   ├── src/
│   │   ├── algorithms/        # 核心算法
│   │   │   ├── myersDiff.ts   # Myers diff 实现
│   │   │   └── threeWayMerge.ts # 3-way merge 实现
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── utils/
│   │   │   └── lineUtils.ts   # 换行符处理
│   │   ├── routes/
│   │   │   └── merge.ts
│   │   └── server.ts          # Express 入口
│   ├── package.json
│   └── tsconfig.json
│
└── package.json               # 根 package，concurrently 脚本
```

## 4. 路由定义

| 路由 | 方法 | 用途 |
|------|------|------|
| / | GET | 首页（文件上传） |
| /merge | GET | 合并工作台页面 |
| /api/merge | POST | 执行 3-way merge，返回冲突数据 |

## 5. API 定义

### POST /api/merge

**Request Body:**
```typescript
interface MergeRequest {
  base: string;      // base 文件内容
  local: string;     // local 文件内容
  remote: string;    // remote 文件内容
}
```

**Response:**
```typescript
interface MergeResponse {
  success: boolean;
  mergedContent: string;           // 初始合并结果（含冲突标记）
  hasConflicts: boolean;
  conflictCount: number;
  conflicts: Conflict[];           // 冲突块列表
  diffs: {
    baseToLocal: LineDiff[];       // base -> local 的行 diff
    baseToRemote: LineDiff[];      // base -> remote 的行 diff
  };
}

interface Conflict {
  id: string;
  startLine: number;   // merged 中的起始行（0-based）
  endLine: number;     // merged 中的结束行
  localContent: string[];
  remoteContent: string[];
  baseContent: string[];
  resolved: boolean;
  resolution: 'local' | 'remote' | 'manual' | null;
}

interface LineDiff {
  type: 'equal' | 'insert' | 'delete' | 'modify';
  content: string;
  oldLineNum: number | null;  // base 中的行号
  newLineNum: number | null;  // local/remote 中的行号
}
```

## 6. 核心数据结构

### 6.1 Myers Diff 输出

```mermaid
classDiagram
    class DiffNode {
        +int x
        +int y
        +DiffNode prev
    }
    class DiffResult {
        +DiffOperation[] operations
    }
    class DiffOperation {
        <<enum>>
        EQUAL
        INSERT
        DELETE
    }
    DiffResult --> DiffOperation
```

### 6.2 Merge 状态

```typescript
interface MergeState {
  baseContent: string;
  localContent: string;
  remoteContent: string;
  mergedContent: string;
  conflicts: Conflict[];
  currentConflictId: string | null;
  isLoading: boolean;
  error: string | null;
}
```

## 7. 关键算法实现

### 7.1 Myers Diff 算法
- 基于 Eugene W. Myers 1986 年论文
- 求解最短编辑脚本（SES）
- 时间复杂度 O(ND)，N 为文件长度，D 为差异数
- 空间优化：只记录蛇形路径

### 7.2 3-way Merge 逻辑
1. 计算 base → local 的 diff（diff1）
2. 计算 base → remote 的 diff（diff2）
3. 合并两个 diff 到 base：
   - 仅一方修改：自动应用
   - 双方修改同一区域且内容相同：自动应用
   - 双方修改同一区域且内容不同：标记冲突

### 7.3 冲突判定标准（与 Git 一致）
- 两个 diff 有重叠的修改区域
- 修改后的内容不相同（去除首尾空白后比较）
- 非重叠的相邻修改可能合并为一个冲突块

## 8. 前端 Monaco Editor 配置

### 8.1 四栏实例
- `baseEditor` - readonly，显示 base 版本
- `localEditor` - readonly，显示 local 版本 + diff 装饰
- `mergedEditor` - editable，显示合并结果 + 冲突装饰
- `remoteEditor` - readonly，显示 remote 版本 + diff 装饰

### 8.2 滚动联动
- 监听每个 editor 的 `onDidChangeCursorPosition` 和 `onDidScrollChange`
- 使用 `revealLineInCenter` 和 `setScrollTop` 同步
- 防循环触发：设置 `isScrolling` 标志位

### 8.3 装饰器（Decorations）
- 新增行：背景色 `rgba(81, 207, 102, 0.2)` + 左侧绿色边框
- 删除行：背景色 `rgba(255, 107, 107, 0.2)` + 左侧红色边框
- 修改行：背景色 `rgba(255, 212, 59, 0.2)` + 左侧黄色边框
- 冲突块：背景色 `rgba(255, 243, 191, 0.3)` + 顶部冲突操作栏

## 9. 换行符处理

1. **输入归一化**：所有文件内容先转换为 LF（`\n`）处理
2. **CRLF 检测**：自动检测原始换行符
3. **输出统一**：导出时统一转换为 LF，不保留原始 CRLF

## 10. 安全考量
- 文件大小限制：单文件 ≤ 10MB
- 仅处理文本文件，拒绝二进制
- 无文件持久化，所有处理在内存中
- CORS 配置限制跨域
