## 1. `glm-worker` 内部のタスク実行フロー

```mermaid
flowchart TD
    START([Task開始])

    CODEX[Codex<br/>親 / 管理者]
    AUTH[Repository Authority確認<br/>Git / Rules / Plan / ACTIVE Task / History]
    PACKET[実装要求を<br/>構造化Packet化]

    ORCH[glm-worker / Orchestrator]
    INIT[Task ID発行<br/>Baseline / Snapshot固定]
    WORKER[GLM Worker<br/>実装担当]
    VALIDATE[機械的Validation<br/>Lint / Test / Build / State invariant]
    RULES[Diffから<br/>Deterministic Rule適用]
    DIFF[Current Task Diff<br/>Review Evidence生成]

    REVIEWER[GLM Reviewer<br/>Read-only Review]
    RESULT{Review結果}

    FIX[FIX_REQUIRED]
    SOLDEC[設計判断が必要<br/>NEEDS_SOL_DECISION]
    SOLREV[高Risk確認<br/>NEEDS_SOL_REVIEW]
    PASS[PASS]

    CODEXFIX[Codex<br/>修正Scope確定]
    SOL[Codex / Sol<br/>設計・高Risk判断]
    GLMFIX[GLM Worker<br/>Explicit Fix]

    FINAL[Codex<br/>最終確認]
    COMPLETE[Task Complete<br/>Plan / History更新]

    LIMIT{Rate Limit /<br/>Provider Error / Interruption?}
    SAVE[State保存<br/>Resume可能化]
    RESUME[同じTask IDでResume]

    TELEMETRY[(Telemetry / Events<br/>Rounds / Artifacts)]

    START --> CODEX
    CODEX --> AUTH
    AUTH --> PACKET
    PACKET --> ORCH
    ORCH --> INIT
    INIT --> WORKER

    WORKER --> LIMIT
    LIMIT -- Yes --> SAVE
    SAVE --> TELEMETRY
    SAVE --> RESUME
    RESUME --> WORKER

    LIMIT -- No --> VALIDATE

    WORKER -. execution evidence .-> TELEMETRY
    VALIDATE -. evidence .-> TELEMETRY

    VALIDATE --> RULES
    RULES --> VALIDATE
    VALIDATE --> DIFF
    DIFF --> REVIEWER

    REVIEWER --> RESULT

    RESULT -- PASS --> PASS
    RESULT -- FIX_REQUIRED --> FIX
    RESULT -- NEEDS_SOL_DECISION --> SOLDEC
    RESULT -- NEEDS_SOL_REVIEW --> SOLREV

    FIX --> CODEXFIX
    CODEXFIX --> GLMFIX
    GLMFIX --> VALIDATE

    SOLDEC --> SOL
    SOLREV --> SOL
    SOL --> CODEXFIX

    PASS --> FINAL
    FINAL --> COMPLETE

    REVIEWER -. review evidence .-> TELEMETRY
    COMPLETE -. final state .-> TELEMETRY
```

### 役割をより明示した版

```mermaid
flowchart LR
    subgraph CODEX["Codex — 親 / 判断者"]
        C1[Task選定]
        C2[要求・Acceptance整理]
        C3[GLMへのPacket生成]
        C4[設計判断]
        C5[最終Review / 完了判定]
    end

    subgraph ORCH["glm-worker — 制御・ガード"]
        O1[Task / Session State]
        O2[Baseline / Snapshot]
        O3[Risk Floor]
        O4[Deterministic Guards]
        O5[Validation Evidence]
        O6[Current Diff Evidence]
        O7[Resume / Rate Limit Recovery]
        O8[Telemetry / Events / Artifacts]
    end

    subgraph GLM["GLM — 作業者"]
        G1[Worker<br/>実装・修正]
        G2[Reviewer<br/>Read-only Review]
    end

    C1 --> C2 --> C3 --> G1
    G1 --> O4
    O4 --> O5
    O5 --> O6
    O6 --> G2

    G2 -->|PASS| C5
    G2 -->|FIX_REQUIRED| C3
    G2 -->|設計判断 / HIGH Risk| C4
    C4 --> C3

    O1 --- G1
    O2 --- G1
    O3 --- G2
    O7 --- G1

    G1 -.-> O8
    G2 -.-> O8
    O4 -.-> O8
    O5 -.-> O8
```

---

# 2. このリポジトリ自体を改善していく理想的な開発サイクル

Codexがほぼ自律的に製品改善を管理し、GLMが作業者、ユーザーがPOです。

```mermaid
flowchart TD
    PO[PO / User<br/>方向性・要求・実運用Feedback]
    OBS[(実運用Evidence<br/>Telemetry / Logs / Cost / Quality)]
    
    CODEX[Codex<br/>Product / Engineering Manager]
    TRIAGE[問題分析・Triage]
    CLASSIFY{どう扱うか}

    DO[DO<br/>明確な改善対象]
    SHOULD[SHOULD<br/>調査・保留候補]
    CHURN[Model Churn<br/>仕組み化しない]
    EXISTING[既存Task / Issueで対応]

    DECIDE{今Cycleで<br/>実施するか}
    BACKLOG[Backlog / 保留]

    TASK[Task定義<br/>Requirement / Constraint / Acceptance]
    PLAN[Implementation Plan更新<br/>ACTIVE Task選定]

    PACKET[Codexが<br/>構造化Packet生成]
    GLM[GLM Worker<br/>実装]
    GUARDS[glm-worker Guards<br/>Validation / Lint / State / Risk]
    REVIEW[GLM Read-only Reviewer]
    VERDICT{Review結果}

    FIX[CodexがFix Scope確定]
    SOL[Codex / Sol<br/>設計・高Risk判断]
    FINAL[Codex<br/>Final Review]
    MERGE[Commit / Merge]
    UPDATE[Plan / History / Issue更新]

    DEPLOY[ローカル更新 / 実運用]
    EVALUATE[Codexが結果評価<br/>Codex Reduction / Quality Delta]
    NEXT{改善余地あり?}

    PO --> CODEX
    OBS --> CODEX

    CODEX --> TRIAGE
    TRIAGE --> CLASSIFY

    CLASSIFY --> DO
    CLASSIFY --> SHOULD
    CLASSIFY --> CHURN
    CLASSIFY --> EXISTING

    DO --> TASK
    EXISTING --> TASK

    SHOULD --> DECIDE
    DECIDE -- Yes --> TASK
    DECIDE -- No --> BACKLOG

    CHURN --> OBS
    BACKLOG --> OBS

    TASK --> PLAN
    PLAN --> PACKET
    PACKET --> GLM

    GLM --> GUARDS
    GUARDS --> REVIEW
    REVIEW --> VERDICT

    VERDICT -- PASS --> FINAL
    VERDICT -- FIX_REQUIRED --> FIX
    VERDICT -- Design / HIGH Risk --> SOL

    FIX --> PACKET
    SOL --> PACKET

    FINAL --> MERGE
    MERGE --> UPDATE
    UPDATE --> DEPLOY

    DEPLOY --> OBS
    OBS --> EVALUATE
    EVALUATE --> NEXT

    NEXT -- Yes --> TRIAGE
    NEXT -- No --> PLAN

    PO -. 必要な時だけ介入 .-> TRIAGE
    PO -. 優先順位・製品判断 .-> DECIDE
```

## PO / Codex / GLM の関係だけ抽象化すると

```mermaid
flowchart LR
    PO["PO / User<br/>What / Why<br/>方向性・価値・Feedback"]

    CODEX["Codex<br/>How / When / Quality<br/>計画・設計・管理・Review"]

    GLM["GLM<br/>Execution<br/>実装・修正・検証"]

    PRODUCT["glm-worker<br/>製品"]

    EVIDENCE["実運用Evidence<br/>Cost / Logs / Quality"]

    PO -->|提案・要求・優先順位| CODEX
    CODEX -->|Task / Packet| GLM
    GLM -->|Implementation| PRODUCT
    CODEX -->|Review / Merge / Plan管理| PRODUCT

    PRODUCT -->|実運用| EVIDENCE
    EVIDENCE --> CODEX

    CODEX -->|必要なProduct判断のみ| PO
    PO -->|判断| CODEX
```

この最後の図が、理想形としてはかなり重要だと思います。

つまり、

**POが毎Taskを管理するのではなく、CodexがEvidenceを見て自分で次の改善を決めて回し、製品上の価値判断や方向転換が必要なときだけPOへ戻す**

という構造です。
