# Open Design 로컬 실행 Runbook

## 기본 원칙

- Windows-first로 실행한다.
- 저장소 위치는 `E:\open-design-lab\open-design`를 사용한다.
- 기존 clone은 덮어쓰지 않는다.
- `.od/`, `.tmp/`, `node_modules/`, `.env`, `media-config.json`, `app.sqlite`는 git에 포함하지 않는다.

## 1. 사전 점검

```powershell
cd /d E:\open-design-lab\open-design
git --version
git branch --show-current
git remote -v
git rev-parse HEAD
node --version
corepack --version
corepack pnpm --version
where hermes
```

검증 당시 결과:
- Git: `2.44.0.windows.1`
- Node: `v24.14.1`
- Corepack: `0.34.6`
- Corepack pnpm: `10.33.2`
- `where hermes`: `C:\Users\kang9\.local\bin\hermes.cmd`

## 2. 설치

```powershell
cd /d E:\open-design-lab\open-design
corepack pnpm install
```

주의:
- `better-sqlite3`는 Windows + Node 24에서 native build가 발생할 수 있다.
- `pnpm` shim이 PATH에 없으면 `pnpm ...` 대신 `corepack pnpm ...`을 사용한다.

## 3. 상태 점검

```powershell
cd /d E:\open-design-lab\open-design
corepack pnpm exec tools-dev check
```

검증 당시 `corepack pnpm exec tools-dev check`는 정상 동작했다. 단, 직접 `pnpm tools-dev check`는 global pnpm shim 부재로 실패할 수 있다.

## 4. web + daemon 실행

백그라운드 실행:

```powershell
cd /d E:\open-design-lab\open-design
corepack pnpm exec tools-dev start web --daemon-port 50508 --web-port 50510
```

검증 당시 실행 결과:
- daemon: `http://127.0.0.1:50508`, running
- web: `http://127.0.0.1:50510`, running
- desktop: idle

상태 확인:

```powershell
corepack pnpm exec tools-dev status --json
```

HTTP 확인:

```powershell
curl.exe -sS http://127.0.0.1:50508/api/health
curl.exe -I http://127.0.0.1:50510/
```

기대 결과:
- daemon health: `{"ok":true,"version":"0.7.0"}`
- web: HTTP 200

## 5. agent 감지 확인

```powershell
curl.exe -sS http://127.0.0.1:50508/api/agents
```

검증 당시:
- `claude`: available true
- `codex`: available true
- `opencode`: available true
- `hermes`: available true

Hermes가 false였던 직접 원인:

```powershell
where hermes
```

위 명령이 Windows native shell에서 실패했다. `C:\Users\kang9\.local\bin\hermes.cmd` shim을 추가한 뒤 해결됐다.

## 6. 종료

```powershell
cd /d E:\open-design-lab\open-design
corepack pnpm exec tools-dev stop
```

## 7. Hermes ACP 재검증 절차

Windows native shell에서 아래가 먼저 성공해야 한다.

```powershell
hermes --version
hermes acp --check
```

그 다음 Open Design을 재시작한다.

```powershell
cd /d E:\open-design-lab\open-design
corepack pnpm exec tools-dev restart --daemon-port 50508 --web-port 50510
curl.exe -sS http://127.0.0.1:50508/api/agents
```

성공 기준:
- `/api/agents`의 Hermes 항목이 `available:true`.
- Open Design UI의 Execution mode에서 Hermes 선택 가능.
- 샘플 prompt 실행 후 `.od/projects/<id>/`에 작업 파일 생성.
- artifact 저장 시 `.od/artifacts/` 아래 결과 생성.

## 8. 산출물 위치

Open Design daemon 기본 runtime data:
- `.od/app.sqlite`
- `.od/projects/<id>/`
- `.od/artifacts/`
- `.od/media-config.json`

격리 실행이 필요하면 `OD_DATA_DIR=<dir>`로 runtime data root를 바꾼다.
