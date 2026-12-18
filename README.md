# TEMBRICKS 웹사이트

Google Play Console의 데이터 보안 양식에 필요한 개인정보처리방침과 데이터 삭제 안내를 담은 정적 사이트입니다.

## 페이지 구성

| 주소 | 내용 |
|---|---|
| `/` | 홈 (한국어) |
| `/privacy/` | 개인정보처리방침 (한국어) |
| `/delete-account/` | 계정·데이터 삭제 요청 안내 (한국어) |
| `/en/`, `/en/privacy/`, `/en/delete-account/` | 영어판 |

Play Console에 넣을 주소 예시:
- 개인정보처리방침: `https://tembricks.com/privacy/`
- 계정 삭제 URL: `https://tembricks.com/delete-account/`

## 공개 전에 할 일

1. 노란색으로 표시된 부분(`class="todo"`)을 모두 채우거나 지운 뒤 `todo` 표시를 없앱니다.
   - 검색: `grep -rn 'class="todo"' .`
2. `CNAME` 파일과 이메일 주소(`contact@`, `privacy@`)의 도메인이 실제 도메인과 같은지 확인합니다.
3. Google Workspace 관리 콘솔에서 `contact@`, `privacy@`를 내 계정의 별칭(alias)으로 추가합니다.

## GitHub Pages로 공개하기

1. GitHub에서 새 저장소를 만듭니다. 예: `tembricks-site` (Public. 무료 플랜에서 Pages는 공개 저장소만 됩니다)
2. 이 폴더의 파일을 모두 저장소 최상위에 올립니다 (`index.html`이 최상위에 있어야 합니다).
3. 저장소 → Settings → Pages
   - Source: **Deploy from a branch**
   - Branch: `main`, 폴더 `/ (root)` → Save
4. 같은 화면의 **Custom domain**에 `tembricks.com` 입력 → Save
5. DNS 설정(아래)이 반영되면 **Enforce HTTPS**를 켭니다. 인증서 발급에 최대 몇 시간 걸릴 수 있습니다.

(권장) GitHub 프로필 → Settings → Pages에서 도메인을 **Verify** 해 두면 다른 사람이 내 도메인을 가로채는 것을 막을 수 있습니다. 이때 TXT 레코드 하나가 추가됩니다.

## DNS 연결 (Squarespace Domains)

Squarespace Domains → 도메인 선택 → DNS → Custom records 에서 추가합니다.

| 호스트 | 유형 | 값 |
|---|---|---|
| `@` | A | `185.199.108.153` |
| `@` | A | `185.199.109.153` |
| `@` | A | `185.199.110.153` |
| `@` | A | `185.199.111.153` |
| `www` | CNAME | `<GitHub 사용자명>.github.io` |

주의:
- **MX 레코드(Google Workspace 메일)와 `google-site-verification` TXT 레코드는 절대 지우지 마세요.** 지우면 메일이 끊깁니다.
- 기존에 `@`나 `www`에 Squarespace 기본 레코드(Squarespace Defaults)나 Google Sites용 레코드가 있으면 그것만 지웁니다.
- 반영까지 몇 분에서 최대 48시간 걸릴 수 있습니다.

IP 주소는 GitHub 공식 문서에서 다시 확인하세요:
https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

## 로컬에서 미리 보기

```
python3 -m http.server 8000
```
브라우저에서 `http://localhost:8000` 을 엽니다.
