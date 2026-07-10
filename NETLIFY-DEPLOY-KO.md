# Netlify 배포 안내 · v1.1.2

이 압축은 Netlify용입니다. 정적 사이트와 `/api/llm`, `/api/health` 두 Netlify Functions를 함께 배포합니다. 기억과 API 설정은 각 사용자 브라우저의 IndexedDB에 저장되며 서버 데이터베이스에는 저장하지 않습니다.

## 가장 확실한 배포 방법: GitHub 연결

1. 이 압축을 풉니다.
2. `public`, `netlify`, `scripts`, `tests`, `package.json`, `netlify.toml`이 같은 최상단에 보이는지 확인합니다.
3. GitHub 새 저장소를 만들고 압축을 푼 파일 전체를 올립니다.
4. Netlify에서 **Add new project → Import an existing project**를 선택하고 해당 저장소를 연결합니다.
5. `netlify.toml`이 자동으로 적용됩니다. 표시값은 Build command `npm run build`, Publish directory `public`, Functions directory `netlify/functions`입니다.
6. Deploy를 실행합니다.

## GitHub 없이 배포: Netlify CLI

프로젝트 최상단에서 아래 명령을 실행합니다.

```bash
npm run check
npx netlify-cli deploy --prod
```

처음 실행하면 기존 사이트 연결 또는 새 사이트 생성을 묻습니다. `netlify.toml`의 빌드·함수 설정을 사용하게 두면 됩니다.

단순 Drag & Drop은 정적 출력 폴더 배포에 적합하지만, 이 프로젝트는 `/api/llm` 서버 함수가 필요합니다. 화면만 올리는 방식으로 배포하면 설정 페이지는 떠도 AI 개선 요청이 실패할 수 있으므로 GitHub 연결 또는 Netlify CLI를 사용하세요.

## 배포 후 확인

1. `https://내사이트.netlify.app/`가 열림
2. `https://내사이트.netlify.app/api/health`에서 `"ok": true`, `"platform": "netlify"` 확인
3. `https://내사이트.netlify.app/vault.html`이 열림
4. 첫 화면에서 복사한 북마클릿 코드에 본인의 `*.netlify.app/run.js` 주소가 들어 있음
5. 제타에서 북마클릿을 실행했을 때 설정창이 iframe으로 열림

## 오류별 원인

- `/api/health` 404: 함수가 배포되지 않았습니다. Drag & Drop으로 `public`만 올렸거나 Functions directory가 누락된 상태입니다.
- 첫 화면 404: Publish directory가 `public`이 아닙니다.
- 설정창이 제타 안에서 안 열림: `_headers`가 배포되지 않았거나 `vault.html`의 `frame-ancestors` 헤더가 바뀐 상태입니다.
- AI 요청 502: Netlify Functions 로그에서 실제 AI 제공사 오류를 확인합니다. API 키·모델명·호환 API 주소가 흔한 원인입니다.
- 요청이 약 55초 뒤 실패: 상위 AI API가 제한 시간 안에 답하지 못한 것입니다. 문맥 크기나 최대 출력 토큰을 줄이세요.
