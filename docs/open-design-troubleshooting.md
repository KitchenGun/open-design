# Open Design Troubleshooting

## `pnpm` is not recognized

증상:

```text
'pnpm' is not recognized as an internal or external command
```

원인:
- Windows PATH에 global `pnpm` shim이 없다.
- 검증 환경에서는 `corepack pnpm --version`은 성공했지만 `pnpm --version`은 실패했다.

해결:

```powershell
corepack pnpm --version
corepack pnpm install
corepack pnpm exec tools-dev check
corepack pnpm exec tools-dev start web
```

항상 `pnpm` 대신 `corepack pnpm`을 쓰면 된다. 짧은 명령을 원하면 별도로:

```powershell
npm install -g pnpm@10.33.2
```

## Hermes가 Open Design에서 unavailable

증상:
- `/api/agents`에 Hermes 항목은 있지만 `available:false`.
- `modelsSource`가 fallback이고 실제 Hermes model detection이 되지 않는다.

검증 명령:

```powershell
where hermes
hermes --version
```

검증 당시 원인:
- WSL에는 Hermes가 있지만 Windows PATH에는 `hermes`가 없었다.
- Open Design을 Windows native로 실행했기 때문에 Windows PATH에서 Hermes를 찾아야 한다.

해결:
1. `C:\Users\kang9\.local\bin\hermes.cmd` shim으로 Windows PATH에서 WSL Hermes를 호출하게 했다.
2. Windows shell에서 `where hermes`, `hermes --version`, `hermes acp --check` 성공을 확인했다.
3. `corepack pnpm exec tools-dev start web --daemon-port 50508 --web-port 50510` 후 `/api/agents`에서 Hermes `available:true`를 확인했다.

주의:
- 이 shim은 WSL Hermes를 호출한다. 장시간 ACP stdio 안정성은 Open Design UI에서 Hermes를 선택해 실제 artifact 생성 smoke test로 추가 관찰한다.

## tools-dev status가 idle인데 health URL이 살아있거나, start 후 곧 idle로 돌아오는 경우

가능 원인:
- 이전 foreground run 또는 stale process/log와 현재 sidecar stamp가 불일치.
- `tools-dev status`는 namespace sidecar stamp 기준으로 판단한다.
- WSL에서 Windows `cmd.exe`를 통해 `tools-dev start`를 호출하면 부모 shell/stdio 수명과 sidecar 지속성이 기대와 다를 수 있다.

대응:

```powershell
corepack pnpm exec tools-dev check
corepack pnpm exec tools-dev start web --daemon-port 50508 --web-port 50510
corepack pnpm exec tools-dev status --json
curl.exe -sS http://127.0.0.1:50508/api/health
```

그래도 바로 idle이면 foreground 검증을 사용한다.

```powershell
corepack pnpm exec tools-dev run web --daemon-port 50508 --web-port 50510
```

별도 terminal에서:

```powershell
curl.exe -sS http://127.0.0.1:50508/api/health
curl.exe -I http://127.0.0.1:50510/
```

## Windows native 설치 시 better-sqlite3 build

증상:
- `pnpm install` 중 native build가 오래 걸리거나 node-gyp 관련 로그가 출력된다.

판단:
- Open Design 문서상 Windows + Node 24에서는 expected path다.
- Visual Studio Build Tools 2022 이상이 필요할 수 있다.

## API key 없이 실행 가능한 범위

가능:
- install
- daemon/web 실행
- `/api/health`
- `/api/agents`
- skills/design systems catalog 확인
- UI 접속

제한:
- 실제 artifact 생성은 선택한 local agent 또는 BYOK provider 인증 상태가 필요하다.
- Hermes ACP artifact 생성은 Windows PATH에서 Hermes가 감지된 뒤 Open Design UI에서 Hermes를 선택해 검증한다.

## runtime data 정리 주의

Open Design runtime data는 기본적으로 `.od/`에 있다.

절대 git에 포함하지 말 것:
- `.od/`
- `.od/app.sqlite`
- `.od/media-config.json`
- `node_modules/`
- `.tmp/`

파괴적 삭제 명령은 실행 전에 별도 확인이 필요하다.
