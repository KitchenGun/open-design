# Open Design Sample Prompts

이 prompt들은 Open Design UI에서 Hermes ACP 또는 다른 local CLI agent를 선택한 뒤 사용할 수 있는 최소 검증용이다.

## 1. Technical portfolio landing page

```text
Create a technical portfolio landing page for a local AI automation engineer.
Use a dark editorial style, strong typography, three project cards, a compact timeline, and one clear CTA.
Return a single polished HTML artifact.
```

검증 포인트:
- `<artifact>`가 생성되는지 확인.
- preview iframe이 렌더링되는지 확인.
- `.od/projects/<id>/` 아래 작업 파일이 생기는지 확인.
- Save to disk 후 `.od/artifacts/` 아래 `index.html`이 생기는지 확인.

## 2. Hermes integration diagram

```text
Create a one-page architecture diagram explaining how Hermes Agent connects to Open Design through ACP.
Show: user, Open Design web UI, local daemon, Hermes CLI, ACP JSON-RPC stream, project workspace, rendered artifact.
Use a clean technical documentation style.
Return one self-contained HTML artifact.
```

검증 포인트:
- Hermes 선택 시 `hermes acp --accept-hooks` adapter가 사용되는지 daemon log에서 확인.
- Hermes가 unavailable이면 이 prompt는 Claude/Codex/OpenCode로만 smoke 가능하다.

## 3. Deck smoke test

```text
Create a 5-slide web deck titled "Local-first Design Automation".
Slides: problem, architecture, Hermes ACP workflow, operational risks, next actions.
Use a magazine-style deck layout with slide navigation.
Return a single HTML deck artifact.
```

검증 포인트:
- deck skill 또는 guizang-ppt 계열 skill 선택 시 horizontal navigation이 동작하는지 확인.
- PDF/print export 가능 여부를 UI에서 확인.

## 4. Troubleshooting runbook card

```text
Create a compact troubleshooting runbook page for Open Design on Windows.
Include sections for Node 24, pnpm via Corepack, tools-dev start/check, Hermes PATH detection, and .od runtime data.
Use a neutral modern design system and make it printable.
Return a single HTML artifact.
```

검증 포인트:
- 문서형 skill 또는 web-prototype skill 양쪽에서 렌더링 품질 확인.
- artifact가 self-contained인지 확인.

## Hermes ACP acceptance checklist

실제 Hermes ACP 검증은 아래가 모두 true일 때 완료로 본다.

```powershell
where hermes
hermes --version
hermes acp --accept-hooks
curl.exe -sS http://127.0.0.1:50508/api/agents
```

- `/api/agents`에서 Hermes `available:true`.
- Open Design UI에서 Hermes 선택 가능.
- 위 sample prompt 중 하나가 실제 artifact를 생성.
- `.od/projects/<id>/`와 `.od/artifacts/`에서 결과 확인.
