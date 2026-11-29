<p align="center">
  <a href="usage-scenarios.md">🇺🇸 English</a> · <strong>🇰🇷 한국어</strong>
</p>

---

# Meta-Lattice 사용 시나리오 쿡북

> 실제로 마주치는 상황별 복사-붙여넣기 레시피: 낯선 레거시 저장소 온보딩, 처음 보는 심볼
> 디버깅, 공용 유틸리티 리팩터링, CI 아키텍처 게이트, 그리고 AI 에이전트의 컨텍스트
> 크기 유지.

이 문서는 "어떻게 쓰는가"를 다루며, *왜* 이런 구조가 동작하고 어떻게 측정했는지는
[실용성·성능 백서](utility-and-performance.ko.md)에서 설명합니다.

---

## 0. 시작하기 전에 (2분)

### 0.1 바이너리 준비

```bash
# 방법 A — 소스에서 빌드 (호스트 Go 불필요, Docker 사용)
./scripts/docker-build.sh build-native   # 이 호스트용 네이티브 LatticeDB 엔진
./scripts/docker-build.sh build          # 이식성 있는 순수 Go 폴백 (CGO 없음)

# 방법 B — 릴리스 아티팩트 사용
#   meta-lattice-<os>-<arch> (+ 옆에 liblattice.so/.dylib/lattice.dll)
```

### 0.2 저장소 최초 인덱싱

```bash
cd /path/to/your/repo
/path/to/meta-lattice sync
```

```
=== LatticeDB Incremental Sync Complete ===
• Elapsed Time:          1325 ms
• Total Files Scanned:   69
• Added Files:           69
• Modified Files:        0
• Deleted Files:         0
• Cache Hits (Unchanged):0
• L0 Domains:            10
• L1 Modules:            69
• L2 Classes/Interfaces: 78
• L3 Functions/Symbols:  485
• Total Graph Edges:     2174
• Git Commit:            a7cb01d2
```

모든 산출물은 `.lattice/`(`knowledge.lattice` + `cache_state.json`)에 저장됩니다.
소스가 아니라 로컬 빌드 산출물이므로 `.gitignore`에 추가하세요.

### 0.3 인덱스 확인

```bash
/path/to/meta-lattice status
```

### 0.4 어디에나 붙는 두 가지 플래그

| 플래그 | 효과 | 사용 시점 |
| :--- | :--- | :--- |
| `--no-sync` | 명령 실행 전 자동 증분 동기화 생략 | 연속 조회, 이미 동기화한 CI |
| `--json` | 기계 판독 가능한 출력 | 스크립트, CI 게이트, 에이전트 도구 호출 |

> **팁:** 모든 읽기 전용 명령(`zoom`, `audit`, `blast`, `trace`, `query`, `routes`,
> `communities`, `detect-changes`)은 기본적으로 먼저 동기화합니다. 결과가 항상 최신이
> 되지만 웜 캐시에서도 30~100 ms가 들며, `--no-sync`로 제거할 수 있습니다.

---

## 1. 시나리오 지도 (여기서 시작)

| 하고 싶은 것 | 사용할 것 | 절 |
| :--- | :--- | :--- |
| 낯선 저장소 파악 | `zoom overview` → `zoom module` → `zoom symbol` | [2](#2-낯선-저장소-온보딩) |
| 구현 위치 찾기 | `zoom search` → `zoom symbol` | [3](#3-구현-위치-찾기) |
| 호출 관계 추적 | `trace` | [4](#4-호출-체인-추적) |
| 공용 함수 안전하게 변경 | `blast` → 수정 → `detect-changes` | [5](#5-공용-함수를-안전하게-리팩터링) |
| CI에서 레이어 규칙 강제 | `audit --json` + 커스텀 규칙 | [6](#6-ci에서-아키텍처-규칙-강제) |
| 변경 후 실행할 테스트 선별 | `detect-changes --scope tests` | [7](#7-변경-후-테스트-범위-선별) |
| 죽은 코드·핫스팟·복잡도 탐색 | `query` | [8](#8-죽은-코드핫스팟복잡도-스윕) |
| HTTP API 목록화 | `routes` | [9](#9-api-표면-목록화) |
| 모듈 경계 리뷰 | `communities` | [10](#10-커뮤니티-탐지로-모듈성-리뷰) |
| 새 파일 생성·일괄 편집 | `scaffold`, `apply-plan` | [11](#11-코드-생성-scaffold--apply-plan) |
| 아키텍처 결정 기록 | `adr` | [12](#12-아키텍처-결정-기록-adr) |
| 에이전트 훅·MCP 연결 | `install`, `hook`, `mcp` | [13](#13-에이전트-연동-훅--mcp) |
| 모노레포 튜닝·잠금 오류 해결 | `.latticeignore`, `--force` | [14](#14-모노레포-튜닝--문제-해결) |

---

## 2. 낯선 저장소 온보딩

**목표:** 파일을 하나도 통째로 읽지 않고 전체 구조를 파악합니다.

### 1단계 — 도메인 수준 지도 (L0/L1)

```bash
meta-lattice zoom overview
```

```
=== L0/L1 Architectural Overview (10 domains) ===

[Domain: features] (19 modules)
  - src/features/codegen/replace_text_test.go (28 LOC)
  - src/features/adr/adr.go (319 LOC)
  ...
  ... showing 5 of 19 modules (name a domain for the full list)
```

전체 모듈 목록이 필요할 때만 특정 도메인을 지정합니다.

```bash
meta-lattice zoom overview features
```

### 2단계 — 모듈 계약 확인 (L1→L2)

```bash
meta-lattice zoom module src/features/auditor/auditor.go
```

타입 정의와 **시그니처만** 반환합니다. 본문이 없으므로 500줄 파일이 약 6천 토큰이
아니라 수백 토큰으로 끝납니다.

### 3단계 — 정말 필요한 함수 하나 (L2→L3)

```bash
meta-lattice zoom symbol CheckLayerViolation
# 파일로 모호성 해소:
meta-lattice zoom symbol CheckLayerViolation src/features/auditor/auditor.go
```

구현 본문을 반환하는 유일한 단계이며, 들어오고 나가는 호출도 함께 보여주므로 다음에
무엇을 읽어야 할지 즉시 알 수 있습니다.

**에이전트 대응:** `zoom_overview` → `zoom_module` → `zoom_symbol`.

---

## 3. 구현 위치 찾기

**목표:** "`blast radius`가 어디 있지?"를 밀리초 단위로 해결합니다.

```bash
meta-lattice zoom search "blast radius"
```

```
=== BM25 Search Results for 'blast radius' (13 matches) ===
[L3] BlastRadiusEstimator.EstimateBlastRadius  src/features/blast/blast.go  func (*BlastRadiusEstimator) EstimateBlastRadius(symbolOrPath string, changeType string, maxHops int)
[L2] BlastRadiusEstimator                       src/features/blast/blast.go
[L1] blast.go                                   src/features/blast/blast.go
```

CLI는 BM25 상위 15건을 출력합니다. 레벨·개수 필터는 MCP `zoom_search` 도구의
`level`, `limit` 매개변수로 제공되며, 셸에서는 `--json`을 붙여 `jq`로 좁히면 됩니다.

바로 본문으로 이동:

```bash
meta-lattice zoom symbol EstimateBlastRadius
```

**`grep` 대신 쓰는 이유:** `grep`은 문자열만 찾지만, BM25 검색은 심볼 종류·시그니처·
라인 범위·그래프 위치를 함께 주고, 주석 속 우연한 언급보다 정확한 심볼명 일치를
상위로 올립니다. 질의가 "개념"일 때 특히 유용합니다.

**에이전트 대응:** `zoom_search`.

---

## 4. 호출 체인 추적

**목표:** 모든 본문을 펼치지 않고 실행 흐름을 파악합니다.

### 하향 (이 함수가 호출하는 것)

```bash
meta-lattice trace CheckLayerViolation --depth 2
```

```
=== Call Chain Trace: CheckLayerViolation (Direction: outbound, Max Depth: 2) ===
Total Traversal Hops: 15 | Unique Symbols Reached: 16

  └─ [Hop 1] ArchitectureBoundaryAuditor.getModuleGraph (src/features/auditor/auditor.go:38-136)
  └─ [Hop 1] tarjanSCC (src/features/auditor/auditor.go:401-455)
    └─ [Hop 2] GraphStorage.GetEdgesByType (src/storage/engine.go:1481-1506)
    └─ [Hop 2] GraphStorage.GetNode (src/storage/engine.go:871-909)
```

### 상향 (이 함수를 호출하는 것)

```bash
meta-lattice trace EstimateBlastRadius --direction inbound --depth 3
```

### 지점 간 경로 (A에서 B로 가는 호출 경로가 있는가?)

```bash
meta-lattice trace runHook --target CheckLayerViolation --depth 6
```

헬퍼를 삭제하기 전에 유용합니다. 상향 트리가 비어 있으면 인덱싱된 코드베이스 어디에서도
호출하지 않는다는 뜻입니다(`query --dead-code`와 교차 확인).

**에이전트 대응:** `trace_call_path` (`direction`: `outbound` | `inbound` | `both`).

---

## 5. 공용 함수를 안전하게 리팩터링

**목표:** 시그니처를 바꾸기 전에 비용을 파악합니다.

### 1단계 — 시뮬레이션

```bash
meta-lattice blast EstimateBlastRadius --type signature --hops 4
```

```
=== Blast Radius Estimation Report ===
Target:         EstimateBlastRadius
Change Type:    signature
Blast Score:    100/100 [CRITICAL RISK]
Recommendation: Severe blast radius. High risk of breaking core cross-domain services...

Top 9 Breaking Change Points:
  [Hop 1] MCPServer.callTool (src/mcp/server.go:460) - Score: 54
  [Hop 1] runBlast          (src/main.go:430)         - Score: 54
  ...
```

`--type`은 `signature`, `body`, `removal`, `rename`을 받습니다. `body` 변경은 호출자가
바뀌지 않으므로 점수가 훨씬 낮습니다.

### 2단계 — 수정

직접 수정하거나 에이전트에 맡깁니다([§11](#11-코드-생성-scaffold--apply-plan) 참고).

### 3단계 — 실제 diff로 영향 검증

```bash
meta-lattice detect-changes --hops 3
```

```
=== Git Change Impact Analysis ===
Base Ref:   (uncommitted/HEAD)
Risk Level: HIGH (Blast Score: 72/100)
...
[Directly Touched Symbols: 2]
[Top Downstream Impacted Symbols: 10]
```

### 4단계 — 영향받는 테스트만 실행

```bash
meta-lattice detect-changes --scope tests
```

CI 버전은 [§7](#7-변경-후-테스트-범위-선별)을 참고하세요.

**에이전트 대응:** `estimate_blast_radius` → 수정 → `detect_changes`.

---

## 6. CI에서 아키텍처 규칙 강제

**목표:** 누군가 `repository`에서 `service`를 import하거나 순환 의존성을 만들면 빌드를
실패시킵니다.

### 기본 규칙

기본 제공 레이어드 프리셋은 `controller → service → repository → model`이며, 추가로
`domain`을 `infrastructure`, `presentation`, `application`으로부터 격리하는
클린 아키텍처 규칙이 포함됩니다.

### 감사 실행

```bash
meta-lattice audit
meta-lattice audit --file src/storage/engine.go     # 범위 한정, 훨씬 빠름
meta-lattice audit --json
```

### 커스텀 규칙 — 저장소 루트의 `.lattice-arch.json`

```json
{
  "preset": "layered",
  "layers": ["controller", "service", "repository", "model"],
  "rules": [
    {
      "from_layer": "repository",
      "forbidden_to": ["service", "controller"],
      "reason": "Persistence must not depend on business or transport layers"
    },
    {
      "from_layer": "model",
      "forbidden_to": ["service", "repository", "controller"],
      "reason": "Domain models stay pure"
    }
  ],
  "allow_cycles": false,
  "max_instability": 0.8
}
```

### CI 게이트

`audit`은 보고 명령입니다. `PASSED` 또는 `VIOLATIONS_DETECTED`를 출력하지만 종료
코드는 항상 `0`입니다. 따라서 JSON 상태로 게이트를 겁니다.

```bash
# .github/workflows/arch.yml (발췌)
- name: Architecture audit
  run: |
    ./meta-lattice sync --quiet
    status=$(./meta-lattice audit --no-sync --json | jq -r .status)
    echo "audit status: $status"
    test "$status" = "PASSED"
```

### 참고

- 레이어 이름은 파일 경로에서 추론합니다(예: `.../repository/...`, `.../services/...`).
  디렉터리 이름을 의미 있게 유지하거나 `layers`를 명시하세요.
- 순환 의존성은 **전역** import 엣지 그래프에서 탐지하므로, 세 파일을 거쳐야 보이는
  순환도 보고됩니다.
- `--file`은 해당 파일 주변으로 hydration 범위를 좁힙니다. 에디터 훅에 적합하며, CI에는
  전체 감사를 사용하세요.

**에이전트 대응:** `check_layer_violation`.

---

## 7. 변경 후 테스트 범위 선별

**목표:** 두 줄 변경 때문에 전체 스위트를 돌리지 않습니다.

```bash
meta-lattice detect-changes --scope tests
```

```
[Affected Test Targets to Run: 3]
  • [Hop 1] TestBlastRadiusEstimation (in tests/blast_test.go) [triggered by EstimateBlastRadius]
  • [Hop 2] TestMCPPicksUpExternalPartialSync (in tests/mcp_refresh_test.go) [triggered by ...]
```

### 작업 트리 대신 브랜치 기준

```bash
meta-lattice detect-changes --base main --scope tests --hops 4
```

### `go test`에 연결

```bash
pkgs=$(meta-lattice detect-changes --base main --scope tests --json \
  | jq -r '.affected_tests[].test_file' | xargs -n1 dirname | sort -u | sed 's|^|./|')
go test $pkgs
```

JSON 경로는 실제 출력 형태에 맞게 조정하세요. 테스트 러너를 추측하지 않고 조합
가능하게 설계되어 있습니다.

**에이전트 대응:** `detect_changes` + `scope: "tests"`.

---

## 8. 죽은 코드·핫스팟·복잡도 스윕

**목표:** 린터 없이 구조적 문제를 찾습니다.

### 죽은/미참조 함수

```bash
meta-lattice query --dead-code
```

`--dead-code`는 in-degree **와** out-degree가 모두 0인 심볼입니다. 아무도 호출하지 않고
자신도 아무것도 호출하지 않는, 안전한 "아마 미사용 리프" 집합입니다. 삭제 전에
`trace <symbol> --direction inbound`로 확인하세요.

### 핫스팟 (가장 많이 호출되는 함수)

```bash
meta-lattice query --hotspots            # in-degree >= 5, 핫스팟 점수 정렬
meta-lattice query --hotspots --limit 50
```

시그니처 변경 비용이 가장 큰 심볼들이며, `blast`와 함께 쓰면 좋습니다.

### 복잡한 함수

```bash
meta-lattice query --min-complexity 15 --sort complexity --limit 20
```

### 특정 레벨/종류 전체

```bash
meta-lattice query --level L2 --kind interface
meta-lattice query --name Parse --file src/indexer
```

### MCP에서만 가능한 구조 필터

MCP `query_graph` 도구는 전체 필터 집합(`max_complexity`, `min_out_degree`,
`max_out_degree`, `is_public` 등)을 받습니다. CLI는 위의 부분 집합만 노출합니다.
셸에서 나머지가 필요하면 MCP 서버를 호출하거나, 넓은 출력에 `--json` + `jq`를
사용하세요.

---

## 9. API 표면 목록화

**목표:** "어떤 엔드포인트가 있고, 각각 어떤 핸들러가 처리하는가?"

```bash
meta-lattice routes
meta-lattice routes --path /api/v1/users
meta-lattice routes --method POST
```

```
=== Discovered HTTP / API Endpoints (2 matched) ===
  • POST    /api/v1/users                      -> CreateUser (internal/api/users.go:42) [gin]
  • GET     /api/v1/users/:id                  -> GetUser    (internal/api/users.go:71) [gin]
```

Gin/Echo/Fiber/Chi 계열 Go 라우터, `net/http` mux, Express/Fastify/NestJS, Next.js,
FastAPI/Flask, Spring을 감지합니다. 핸들러는
파일 간에 해석되므로 `router.go`에 등록되고 `handlers/user.go`에 구현된 라우트도
정확히 연결됩니다.

호환성 깨는 API 변경 전에 유용합니다. `blast <HandlerName>`으로 내부 호출자를 보고,
`detect-changes`로 diff가 건드리는 라우트를 확인하세요.

**에이전트 대응:** `list_routes`.

---

## 10. 커뮤니티 탐지로 모듈성 리뷰

**목표:** 폴더 구조가 실제 의존 구조와 일치하는지 확인합니다.

```bash
meta-lattice communities
meta-lattice communities --min-size 3
```

```
=== Louvain Topological Community Detection ===
Modularity Q:        0.412 [MODERATE]
Discovered Clusters: 6 communities across 69 modules
Summary:             ...

[Cluster C1: PARSERS] (9 modules, Cohesion: 0.78)
  └─ src/indexer/go_parser.go
  └─ src/indexer/python_parser.go
```

읽는 법:

- **높은 Q (> 0.4)** — 실제로 모듈화되어 있고 폴더 이름을 신뢰할 수 있습니다.
- **낮은 Q (< 0.2)** — 의존성이 폴더를 가로지릅니다. "커다란 진흙 덩어리"일 가능성이
  높으니 리팩터링에 각별히 주의하세요.
- **서로 무관한 폴더의 모듈이 한 클러스터에** — 경계 드리프트입니다. 폴더 구조가
  낡았거나 의존성이 우연히 생긴 것입니다.

**에이전트 대응:** `detect_communities`.

---

## 11. 코드 생성: scaffold & apply-plan

### 11.1 언어 템플릿으로 새 파일 생성

```bash
meta-lattice scaffold --path svc/user_service.py --kind class --name UserService
meta-lattice scaffold --path internal/api/handler.go --kind struct --name Handler \
  --namespace api --import "net/http,encoding/json"
```

지원 언어: Go, Python, TypeScript/JavaScript, Java, Kotlin, C#, Swift, PHP, Rust, C/C++,
Vue, Svelte (및 일반 폴백). 종류: `class`, `interface`, `struct`, `enum`, `module`.

안전 장치:

- 경로는 워크스페이스로 제한됩니다(`../` 탈출 불가).
- 기존 파일은 `--overwrite` 없이는 **덮어쓰지 않습니다**.
- 새 파일은 즉시 인덱싱되어 `zoom module <path>`가 바로 동작합니다.

### 11.2 일괄 편집 계획 적용

`apply-plan`은 모두 성공하거나 모두 실패해야 하는 다중 파일 편집용입니다.

```json
{
  "operations": [
    {
      "op": "replace_text",
      "path": "src/features/blast/blast.go",
      "old_text": "func (b *BlastRadiusEstimator) EstimateBlastRadius(",
      "new_text": "func (b *BlastRadiusEstimator) EstimateBlastRadius(",
      "replace_all": false
    },
    {
      "op": "insert_after",
      "path": "src/features/blast/blast.go",
      "anchor": "// EstimateBlastRadius simulates",
      "content": "// NOTE: callers must handle the new risk tier.\n"
    },
    { "op": "create_file", "path": "docs/blast-notes.md", "content": "# Notes\n" }
  ]
}
```

```bash
# 1. 항상 먼저 검증 (아무것도 쓰지 않음)
meta-lattice apply-plan --file plan.json

# 2. 실제 적용
meta-lattice apply-plan --file plan.json --execute

# 3. 생성기에서 파이프로 전달
some-generator | meta-lattice apply-plan --file - --execute
```

연산 종류: `create_file`, `replace_text`, `insert_after`, `delete_file`.

실패 시 동작: 모든 연산을 사전 검증하고(경로 제한, `old_text` 유일성, 크기 제한),
계획 중간에 쓰기가 실패하면 이미 적용된 연산을 역순으로 롤백합니다. 따라서 반쯤
리팩터링된 상태가 남지 않습니다.

**에이전트 대응:** `scaffold_module`, `apply_plan` (`dry_run` 기본값 `true`).

---

## 12. 아키텍처 결정 기록 (ADR)

**목표:** 아키텍처 선택의 *근거*를 다음 에이전트 세션(그리고 다음 사람)이 쓸 수 있게
남깁니다.

ADR은 `.lattice/adr/`에 저장되고 `.lattice/adrs.json`에도 미러링됩니다.

```bash
# 목록 / 필터
meta-lattice adr list
meta-lattice adr list --status accepted --tag persistence

# 하나 읽기
meta-lattice adr get 1            # 또는 ADR-0001

# 생성
meta-lattice adr create \
  --title "Use a single LatticeDB file for the index" \
  --status accepted \
  --context "Multi-process agents need a shared, crash-safe index." \
  --decision "One property-graph file per workspace, journaled writes." \
  --consequences "Lock contention is possible; readers must open read-only." \
  --tags persistence,storage

# 수정 / 대체
meta-lattice adr update 1 --superseded-by ADR-0004   # accepted -> superseded 자동 전환
meta-lattice adr update 4 --consequences "Adds ~40 ms to cold start."
```

전형적인 에이전트 루프:

1. 세션 시작 시 `manage_adr(action="list")`로 제약 로드.
2. 작업 수행.
3. 자명하지 않은 결정을 내렸다면 `manage_adr(action="create", ...)`.

ADR을 남기는 것이 다음 세션이 이미 정리된 트레이드오프를 다시 논쟁하지 않게 하는
방법입니다.

---

## 13. 에이전트 연동: 훅 & MCP

### 13.1 한 번에 설치

```bash
meta-lattice install --claude        # MCP 등록 + 슬래시 커맨드
meta-lattice install --codex         # ~/.codex/config.toml에 [mcp_servers.meta-lattice]
meta-lattice install --antigravity   # MCP + 5개 스킬
meta-lattice install --all

meta-lattice install --status
meta-lattice install --uninstall --claude
```

### 13.2 편집 후 훅

```bash
# Claude Code 플러그인 형태 (hooks/hooks.json)
meta-lattice hook session-start
meta-lattice hook post-tool
```

`post-tool`은 stdin으로 들어온 Claude Code JSON 페이로드에서 `tool_input.file_path`를
자동 추출합니다. `--file`은 수동 지정용입니다.

편집 1건당 수행 작업:

1. 편집된 파일 **만** 증분 재인덱싱.
2. 해당 파일 주변의 레이어 위반·순환 의존성 감사.
3. 성공 시 한 줄 확인 메시지를 출력하고(`--quiet`로 억제), 문제가 있을 때만 경고
   블록을 출력.

```
[!] Meta-Lattice Architectural Alert (41 ms):
  • Forbidden Import: src/repo/user_repo.go -> src/service/user_service.go (repository -> service)
    Reason: Repository layer cannot depend on Service or Controller layer
```

`session-start`는 의도적으로 인덱싱을 **하지 않습니다**. 준비 완료만 알리므로 거대한
모노레포에서도 세션 시작이 즉시 끝납니다. 첫 조회가 동기화를 트리거합니다.

### 13.3 시나리오별 MCP 도구

| 시나리오 | 도구 |
| :--- | :--- |
| 새 저장소 파악 | `zoom_overview` |
| 모듈 계약 읽기 | `zoom_module` |
| 구현 하나 읽기 | `zoom_symbol` |
| "X가 어디 있지?" | `zoom_search` |
| 리팩터링 전 | `estimate_blast_radius` |
| 누가 호출하지? | `trace_call_path` |
| 리팩터링 마무리 전 | `check_layer_violation` |
| 어떤 테스트? | `detect_changes` |
| 죽은 코드 / 핫스팟 | `query_graph` |
| 새 파일 | `scaffold_module` |
| 다중 파일 편집 | `apply_plan` (먼저 dry-run) |
| 결정 기록 | `manage_adr` |
| API 목록 | `list_routes` |
| 모듈성 | `detect_communities` |
| 강제 새로고침 | `sync_index` |
| 인덱스 상태 | `get_index_status` |

---

## 14. 모노레포 튜닝 & 문제 해결

### 생성/벤더 코드 제외

저장소 루트에 `.latticeignore`를 만듭니다. 한 줄에 glob 하나, `#` 주석 허용:

```bash
# 디렉터리 이름만 쓰면 저장소 어디서든 해당 하위 트리를 제외
generated
testdata/large

# glob은 파일 이름(및 상대 경로)에 매칭
*.generated.go
skip_me.py
```

패턴은 디렉터리 이름이거나 파일 glob(`*`, `?`, `[...]`)입니다. `**`는 특별 취급되지
않으므로, 하위 트리 전체를 제외하려면 디렉터리 이름을 쓰세요. 기본 무시 목록에는
`.git`, `node_modules`, `dist`, `build`, `target`, `bin`, `obj`, `.venv`, 락파일,
압축 번들이 이미 포함됩니다.

### "database is locked"

LatticeDB는 단일 writer만 허용합니다. 장수명 `meta-lattice mcp` 프로세스는 호출 사이에
쓰기 잠금을 **유지하지 않지만**, 두 개의 `sync`가 동시에 실행되면 충돌합니다.

- 다른 프로세스가 끝난 뒤 재시도하세요. 일시적 오류이며 손상이 아닙니다.
- `--force`로 "해결"하지 마세요. 잠금 충돌은 재빌드를 필요로 하지 않습니다.
- CI에서는 설정 단계에서 `sync`를 한 번 실행하고, 이후 모든 명령에 `--no-sync`를
  붙이세요.

### 전체 재빌드가 실제로 필요한 경우

```bash
meta-lattice sync --force
```

다음 경우에만 정당합니다.

- `.lattice/`가 없거나 삭제됨;
- 업그레이드 후 캐시 버전이 바뀜(자동 처리됨);
- 그래프 드리프트 가드가 발동(DB 카운트가 캐시에 기록된 카운트와 불일치);
- 저널이 넘침(단일 배치가 매우 큼).

그 외에는 증분 동기화가 정확하고 10~100배 빠릅니다.

### 매우 큰 저장소

- 훅에서는 `audit --file`, CI에서만 전체 `audit`을 사용하세요.
- 이미 영역을 안다면 전역 개요 대신 `zoom overview <domain>`을 쓰세요.
- `query`와 `zoom search`의 `--limit`으로 출력(및 토큰 비용)을 제한하세요.
- 네이티브 엔진이 필요 없다면(예: DLL 없는 Windows CI) `CGO_ENABLED=0 -tags
  nolattice`로 빌드하세요. API는 동일하고 저장소 백엔드만 다릅니다.

### 업그레이드 후 상태 점검

```bash
meta-lattice version      # 커밋 + 빌드 날짜
meta-lattice sync         # 캐시 버전이 바뀌었으면 재인덱싱
meta-lattice status
meta-lattice audit
```

---

## 부록 A — CLI ↔ MCP 치트시트

| CLI | MCP 도구 |
| :--- | :--- |
| `zoom overview` | `zoom_overview` |
| `zoom module <file>` | `zoom_module` |
| `zoom symbol <name>` | `zoom_symbol` |
| `zoom search <q>` | `zoom_search` |
| `audit` | `check_layer_violation` |
| `blast <target>` | `estimate_blast_radius` |
| `trace <sym>` | `trace_call_path` |
| `detect-changes` | `detect_changes` |
| `query` | `query_graph` |
| `routes` | `list_routes` |
| `communities` | `detect_communities` |
| `adr …` | `manage_adr` |
| `scaffold` | `scaffold_module` |
| `apply-plan` | `apply_plan` |
| `sync` | `sync_index` |
| `status` | `get_index_status` |

## 부록 B — 자동화 레시피

**순환 의존성을 추가한 PR 실패시키기**

```bash
meta-lattice sync --quiet
test "$(meta-lattice audit --no-sync --json | jq -r .status)" = "PASSED"
```

**PR에 블라스트 반경 요약 남기기**

```bash
meta-lattice blast "$(git diff --name-only origin/main... | head -1)" --json \
  | jq '{score: .blast_score, tier: .risk_tier, top: .top_10_breaking_points[:5]}'
```

**머지 후 백그라운드로 인덱스 갱신**

```bash
git pull --ff-only && meta-lattice sync --quiet &
```

## 부록 C — FAQ

**명령마다 `sync`를 다시 실행해야 하나요?**
아니요. `--no-sync`를 주지 않으면 자동 동기화됩니다. 훅이 실행 중이면 에이전트가
편집하는 동안 인덱스가 최신으로 유지됩니다.

**`zoom`이 파일 전체를 반환하나요?**
`zoom symbol`만 본문을 반환하며, 지정한 심볼 하나에 한정됩니다. `zoom overview`와
`zoom module`은 메타데이터와 시그니처만 반환합니다.

**두 에이전트가 같은 워크스페이스를 써도 되나요?**
읽기는 가능합니다. 쓰기(sync)는 DB 잠금으로 직렬화되며, 충돌은 재시도 가능하고
재빌드를 유발하지 않습니다.

**인덱스를 git에 커밋하나요?**
커밋하지 마세요. `.lattice/`는 로컬 산출물이며 기본 `.gitignore`에 포함됩니다.

**ADR은 어디에 저장되나요?**
`.lattice/adr/*.md`와 `.lattice/adrs.json`입니다. 워크스페이스 로컬이므로, 코드 리뷰에
포함하려면 `docs/adr/` 같은 곳으로 복사하세요.

**네이티브 라이브러리 없이도 동작하나요?**
예. `CGO_ENABLED=0 -tags nolattice`는 내장 순수 Go 그래프 엔진을 사용합니다. 명령과
JSON은 동일하며, 매우 큰 그래프에서만 느립니다.
