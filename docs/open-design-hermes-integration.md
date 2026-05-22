# Open Design × Hermes 검증 결과

## 결론

Open Design은 Windows 네이티브 환경에서 설치와 web/daemon 실행까지 검증됐다. Hermes 연동은 Open Design 코드상 `hermes acp --accept-hooks` 기반 ACP adapter가 존재하며, Windows PATH에 `C:\Users\kang9\.local\bin\hermes.cmd` shim을 추가한 뒤 `/api/agents`에서 Hermes agent가 `available:true`로 확인됐다.

## 검증 환경

| 항목 | 결과 |
|---|---|
| OS/shell | Windows_NT, Microsoft Windows 10.0.26200.8457, `cmd.exe` |
| 저장소 | `E:\open-design-lab\open-design` |
| remote | `https://github.com/nexu-io/open-design.git` |
| branch/commit | `main`, `7f03030f3f43dac62e260ae52624884122c94f9e` |
| Node | `v24.14.1` |
| Corepack | `0.34.6` |
| pnpm | `corepack pnpm --version` → `10.33.2`; global `pnpm` shim은 PATH에 없음 |
| Hermes | WSL `Hermes Agent v0.14.0`; Windows PATH `C:\Users\kang9\.local\bin\hermes.cmd` 감지됨 |
| 감지된 Windows agent | Claude Code, Codex CLI, OpenCode, Hermes 감지됨 |

## 근거 파일

- `README.md:3` — Open Design이 Hermes를 포함한 16개 CLI/BYOK를 감지한다고 명시.
- `README.md:65` — Hermes는 `Hermes (ACP)`로 agent 목록에 포함.
- `README.md:72` — local daemon이 CLI를 project artifact folder에서 spawn한다고 설명.
- `README.md:74` — SQLite persistence 위치가 `.od/app.sqlite`라고 설명.
- `README.md:235` — daemon이 PATH에서 `hermes` 등 CLI를 scan한다고 설명.
- `README.md:253` — agent CWD가 `.od/projects/<id>/` 아래 project artifact folder라고 설명.
- `QUICKSTART.md:9` — Node `~24` 요구.
- `QUICKSTART.md:10` — pnpm `10.33.x` 및 Corepack 사용 권장.
- `QUICKSTART.md:160` — one-shot dev mode 명령은 `pnpm install`, `pnpm tools-dev run web`.
- `QUICKSTART.md:186` — local lifecycle 명령 목록.
- `QUICKSTART.md:260` — Local CLI/API mode의 두 execution mode.
- `QUICKSTART.md:269` — `DESIGN.md` + `SKILL.md` prompt composition.
- `AGENTS.md:43` — Windows native는 best-effort.
- `AGENTS.md:47` — Windows Node 24 설치 요구.
- `AGENTS.md:48` — Windows에서 `corepack enable` EPERM 가능, `npm install -g pnpm@10.33.2` 대안.
- `AGENTS.md:49` — Windows/Node 24에서 `better-sqlite3`는 source build 가능.
- `AGENTS.md:54` — `pnpm tools-dev`가 유일한 local lifecycle entry point.
- `AGENTS.md:92` — external agents는 `od` CLI를 통해 Open Design을 drive해야 함.
- `AGENTS.md:263` — `.od/app.sqlite`, `.od/projects/<id>/`, `.od/artifacts/`, `.od/media-config.json` 위치.
- `apps/daemon/src/runtimes/defs/hermes.ts:4` — Hermes runtime adapter 정의.
- `apps/daemon/src/runtimes/defs/hermes.ts:9` — model fetch가 ACP model detection을 사용.
- `apps/daemon/src/runtimes/defs/hermes.ts:12` — `hermes acp --accept-hooks`로 model detection.
- `apps/daemon/src/runtimes/defs/hermes.ts:48` — runtime spawn args도 `['acp', '--accept-hooks']`.
- `apps/daemon/src/runtimes/defs/hermes.ts:49` — stream format은 `acp-json-rpc`.
- `apps/daemon/src/runtimes/defs/hermes.ts:50` — `mcpDiscovery: mature-acp`.
- `apps/daemon/src/runtimes/defs/hermes.ts:51` — external MCP injection은 `acp-merge`.

## 실행 결과

| 명령 | 결과 |
|---|---|
| `corepack pnpm --version` | PASS, `10.33.2` |
| `corepack pnpm install` | PASS |
| `corepack pnpm exec tools-dev check` | PASS. `pnpm tools-dev check`는 global `pnpm` shim 부재로 직접 호출 시 실패할 수 있음 |
| `corepack pnpm exec tools-dev start web --daemon-port 50508 --web-port 50510` | PASS. daemon `http://127.0.0.1:50508`, web `http://127.0.0.1:50510` 실행 확인. 단, 이번 WSL→Windows `cmd.exe` 호출에서는 부모 shell 종료 뒤 sidecar status가 idle로 돌아오는 현상이 있었다 |
| `corepack pnpm exec tools-dev run web --daemon-port 50508 --web-port 50510` | PASS. foreground 실행 중 health/web HTTP 검증 성공 |
| `curl http://127.0.0.1:50508/api/health` | PASS, `{"ok":true,"version":"0.7.0"}` |
| `curl -I http://127.0.0.1:50510/` | PASS, HTTP 200 |
| `curl http://127.0.0.1:50508/api/agents` | PASS. Hermes 항목 `available:true`, path `C:\Users\kang9\.local\bin\hermes.CMD` |
| `where hermes` | PASS, `C:\Users\kang9\.local\bin\hermes.cmd` |
| `hermes acp --check` | PASS, `Hermes ACP check OK` |
| WSL `hermes --version` | PASS, Hermes Agent v0.14.0 |

## Hermes ACP 판단

확인된 사실:
- Open Design에는 Hermes adapter가 있다.
- adapter는 `hermes acp --accept-hooks`를 실행하고 ACP JSON-RPC stream을 기대한다.
- Open Design daemon의 `/api/agents` 응답에 `id:"hermes"`가 나타난다.
- Windows native Open Design 실행 환경에서 `hermes`가 PATH에 잡히며 Hermes adapter가 available이다.

판단:
- Hermes를 Windows PATH에서 실행 가능하게 만든 뒤 Open Design UI의 Execution mode에서 Hermes ACP를 agent 후보로 사용할 수 있는 상태가 됐다.
- Open Design 자체 설치/실행 검증과 Hermes agent detection 검증은 성공이다. 실제 artifact 생성 smoke test는 UI에서 Hermes를 선택해 별도 수행하면 된다.

## 추천 방식

1. Windows-first 기준 유지: Open Design은 `cmd.exe` 또는 PowerShell에서 `corepack pnpm exec tools-dev start web`로 실행한다.
2. pnpm은 global shim이 없으므로 당장은 `corepack pnpm ...` 형태를 표준 명령으로 쓴다. 매번 `pnpm ...`를 쓰고 싶으면 Open Design 문서의 Windows 안내처럼 `npm install -g pnpm@10.33.2`를 별도 수행한다.
3. Hermes ACP 검증은 Windows native에서 `hermes --version`, `hermes acp --check`, `/api/agents` `available:true`까지 확인된 상태다.
4. API key 없이도 UI/daemon/agent detection은 가능하다. 실제 디자인 artifact 생성을 agent로 수행하려면 감지된 agent 중 하나가 인증되어 있어야 한다.

## 다음 액션

- Open Design UI에서 Hermes 선택 후 샘플 prompt를 실행하고 `.od/projects/<id>/`와 `.od/artifacts/` 생성 여부 확인.
- Windows shim(`hermes.cmd`)이 WSL Hermes를 호출하므로, 장시간 ACP stdio 안정성은 실제 artifact 생성 smoke test로 추가 관찰한다.
