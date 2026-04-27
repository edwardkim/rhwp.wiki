# Cloudflared 로 rhwp-studio 외부 HTTPS 접근 가이드

> **출처**: 본 가이드는 [@NoteBlockMR](https://github.com/NoteBlockMR) 의 [이슈 #375 제안](https://github.com/edwardkim/rhwp/issues/375) 기반.

## 핵심 요약

`rhwp-studio` 의 dev server (vite, 기본 7700 포트) 를 외부 도메인으로 HTTPS 접근하고 싶을 때, **Cloudflare Tunnel (`cloudflared`)** 을 사용한 흐름.

```
[외부 사용자] ─https://your-domain.com─→ [Cloudflare] ─tunnel─→ [내 PC: localhost:7700]
```

## ⚠️ 보안 주의사항 — 반드시 읽어 주세요

본 가이드는 **개인 용도 / 임시 데모 / 본인 환경 테스트** 를 전제로 합니다.

**dev server 는 production 노출용이 아닙니다**:
- vite dev server 는 source map / HMR 웹소켓 / 미빌드 코드 노출
- `fs.allow: ['..']` 설정으로 상위 디렉토리 접근 가능
- 외부 도메인으로 expose 시 의도치 않은 파일 / 코드 노출 위험

**production 배포가 필요하면** `npm run build` 결과물 (`dist/`) 을 별도 정적 호스팅으로 배포하세요. 본 가이드는 production 대안이 아닙니다.

## 사전 준비

| 항목 | 설명 |
|------|------|
| Node.js + npm | rhwp-studio 빌드 / 실행 |
| Rust + wasm-pack | WASM 빌드 (`cargo install wasm-pack`) |
| cloudflared | Cloudflare 공식 CLI ([설치 가이드](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/)) |
| (옵션) 본인 도메인 | Cloudflare 에 등록된 도메인. 고정 URL 필요 시 |

## 기본 흐름

### 1. rhwp-studio dev server 기동

```bash
# WASM 빌드
docker compose --env-file .env.docker run --rm wasm
# 또는: wasm-pack build --target web

# rhwp-studio 의존성 설치
cd rhwp-studio
npm install

# dev server 기동 (기본 7700)
npx vite --host 0.0.0.0 --port 7700
```

### 2. cloudflared Quick Tunnel (도메인 없이)

본인 도메인이 없을 때 — 임시 `*.trycloudflare.com` URL 자동 발급:

```bash
cloudflared tunnel --url http://localhost:7700
```

출력에 `https://random-words.trycloudflare.com` 같은 URL 이 표시됩니다. 즉시 외부에서 HTTPS 로 접근 가능.

이때 **vite 의 `allowedHosts` 설정에 발급된 호스트를 허용** 해야 합니다. 임시 URL 은 매번 바뀌므로 `*.trycloudflare.com` wildcard 또는 `allowedHosts: true` (모든 호스트 허용 — 개인 환경에서만 권장) 사용:

`rhwp-studio/vite.config.ts`:

```typescript
export default defineConfig({
  // ... 기존 설정 ...
  server: {
    host: '0.0.0.0',
    port: 7700,
    allowedHosts: true,  // 또는 ['your-domain.com', '.trycloudflare.com', 'localhost']
    fs: { allow: ['..'] },
  },
});
```

### 3. cloudflared Named Tunnel (본인 도메인 사용)

고정 URL 이 필요할 때 — 본인 도메인 `your-domain.com` 사용:

```bash
# Cloudflare 로그인 (브라우저 인증)
cloudflared tunnel login

# 터널 생성
cloudflared tunnel create rhwp-studio

# DNS 레코드 등록
cloudflared tunnel route dns rhwp-studio your-domain.com
```

`~/.cloudflared/config.yml`:

```yaml
tunnel: rhwp-studio
credentials-file: /home/USER/.cloudflared/<UUID>.json

ingress:
  - hostname: your-domain.com
    service: http://localhost:7700
  - service: http_status:404
```

```bash
cloudflared tunnel run rhwp-studio
```

`vite.config.ts` 의 `allowedHosts` 에 본인 도메인 추가:

```typescript
allowedHosts: ['your-domain.com', 'localhost'],
```

## Windows 사용자를 위한 launcher 스크립트 (옵션)

@NoteBlockMR 가 [이슈 #375](https://github.com/edwardkim/rhwp/issues/375) 에서 제안한 PowerShell 스크립트 패턴. Windows 환경에서 wasm-pack → npm install → vite 실행을 자동화하고 싶을 때 참고.

**주의** — 본 스크립트는 저장소에 포함되지 않습니다. 본인 환경에서 작성 후 사용하세요. 또한 vite.config.ts 와 분기되지 않도록 **`vite.config.ts` 를 직접 수정**하는 형태를 권장합니다 (자동 생성 `.js` override 패턴 비권장).

`start-rhwp.bat` 예시:

```bat
@echo off
setlocal
set "ROOT=%~dp0"
if "%ROOT:~-1%"=="\" set "ROOT=%ROOT:~0,-1%"
powershell -NoProfile -ExecutionPolicy Bypass -File "%ROOT%\start-rhwp.ps1" -Root "%ROOT%"
pause
```

`start-rhwp.ps1` 예시 (단순화):

```powershell
param([string]$Root)

$studio = Join-Path $Root "rhwp-studio"
$pkg    = Join-Path $Root "pkg"

# wasm-pack 검사
if (-not (Get-Command "wasm-pack" -ErrorAction SilentlyContinue)) {
    Write-Host "[ERROR] wasm-pack 미설치 — cargo install wasm-pack" -ForegroundColor Red
    exit 1
}

# WASM 빌드 (없으면)
if (-not (Test-Path (Join-Path $pkg "rhwp.js"))) {
    Push-Location $Root
    wasm-pack build --target web
    Pop-Location
}

# npm install (없으면)
if (-not (Test-Path (Join-Path $studio "node_modules"))) {
    Push-Location $studio
    npm install
    Pop-Location
}

# vite 기동 (rhwp-studio/vite.config.ts 가 직접 적용됨)
Set-Location $studio
& "node_modules\.bin\vite.cmd" --host 0.0.0.0 --port 7700
```

별도 터미널에서 cloudflared 실행:

```cmd
cloudflared tunnel --url http://localhost:7700
```

## 트러블슈팅

### `Blocked request. This host is not allowed.`

vite 의 `allowedHosts` 에 cloudflared 발급 호스트가 등록 안 됨.

→ `vite.config.ts` 의 `allowedHosts` 에 호스트 추가 또는 `true` 로 설정 후 재시작.

### Cloudflare 가 502 / 타임아웃

`cloudflared` 가 가리키는 로컬 서비스 (localhost:7700) 가 떠 있는지 확인. vite dev server 가 먼저 기동되어야 함.

### HMR 웹소켓 연결 실패

vite 의 HMR 은 별도 ws 포트 사용. cloudflared 는 ws upgrade 지원 — 일반적으로 자동 처리. 그래도 실패하면 `vite.config.ts` 의 `server.hmr.host` / `server.hmr.protocol: 'wss'` 명시.

### 포트 7700 이 사용 중

다른 프로세스가 점유 중. 다른 포트 사용 시 cloudflared 의 `--url` 도 같이 변경.

## 자주 묻는 질문

### Q. 이 방법이 production 배포 대안인가요?

**아닙니다**. dev server 외부 expose 는 임시 / 데모 용도. production 은 `npm run build` 의 정적 결과물을 별도 호스팅 (Cloudflare Pages, Vercel, Netlify, nginx 등) 으로 배포하세요.

### Q. cloudflared 외에 ngrok / localtunnel 도 가능한가요?

가능합니다. 흐름은 동일 — `vite.config.ts` 의 `allowedHosts` 에 해당 도구가 발급한 호스트만 추가하면 됩니다.

### Q. 모든 사용자에게 dev server 를 공개하는 건 위험하지 않나요?

위험합니다. **본 가이드는 본인 / 신뢰 사용자 범위 내 임시 사용** 을 전제로 합니다. 익명 다수에게 공개해야 하면 production 빌드를 사용하세요.

### Q. allowedHosts: true 와 명시 도메인 중 어느 게 안전한가요?

명시 도메인이 안전합니다. `true` 는 vite 의 [DNS rebinding 보호 기능](https://vitejs.dev/config/server-options.html#server-allowedhosts) 을 끄므로 가능하면 피하세요.

## 관련 자료

- [Cloudflare Tunnel 공식 문서](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [Vite server.allowedHosts 옵션](https://vitejs.dev/config/server-options.html#server-allowedhosts)
- 원 제안: [이슈 #375](https://github.com/edwardkim/rhwp/issues/375) (@NoteBlockMR)
- 관련 파일: `rhwp-studio/vite.config.ts`
