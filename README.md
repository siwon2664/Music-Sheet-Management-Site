# Band Setlist

찬양팀·밴드가 악보를 모아 두고, 예배·공연 콘티를 함께 짜고, 무대에서 태블릿으로 보며 연주하는 웹 앱입니다.

서비스 주소: https://bdsetlist.com

## 주요 기능

- **팀:** 팀을 만들고 초대 링크로 팀원을 부릅니다. 리더와 팀원 권한이 나뉘고, 한 계정이 여러 팀에 속할 수 있습니다.
- **악보 라이브러리:** PDF, PNG, JPG, WEBP를 올립니다(파일당 최대 50MB). 업로드할 때 첫 페이지에서 제목과 Key를 읽어 제안합니다(OCR).
- **콘티 편집:** 달력에서 날짜별 콘티를 만들고, 날짜와 상관없는 고정 콘티도 둘 수 있습니다. 곡을 끌어 순서를 바꾸고 Key, BPM, 메모, 곡 구성(Intro → A → B …)을 적습니다. 변경 사항은 자동으로 저장되고, 콘티를 PDF 한 파일로 내보낼 수 있습니다.
- **연주모드:** 콘티의 악보를 전체 화면으로 넘겨 봅니다. 스와이프, 화면 양쪽 탭, 방향키, 블루투스 페달(PageUp/PageDown)로 넘기고, 악보 위에 필기할 수 있습니다(필기는 본인에게만 보임). 시작할 때 악보를 미리 받아 두어 연결이 끊겨도 볼 수 있고, 연주 중에는 화면이 꺼지지 않게 합니다.

## 만든 과정

- **문제 정의:** 찬양팀이 실제로 겪던 불편에서 시작했습니다. 악보가 여러 사람의 폰과 단톡방에 흩어져 있고, 콘티가 바뀔 때마다 다시 공유해야 하고, 무대에서 종이 악보를 넘기기 어려웠습니다. 이 세 가지를 악보 라이브러리, 콘티 공유, 연주모드라는 기능으로 정리했습니다.
- **AI에게 일 맡기기:** 구현은 Claude Code에 맡겼습니다. 대신 무엇을 왜 만드는지, 언제 끝난 것으로 볼지를 작업 지시서로 쓰고, 작업이 길어지면 인수인계 문서로 이어 갔습니다.
  - 작업 지시서 예시: [docs/offline-performance-mode-spec.md](docs/offline-performance-mode-spec.md)
  - 인수인계 예시: [docs/r2-migration-handoff.md](docs/r2-migration-handoff.md)
- **검수와 운영:** 직접 써 보며 문제를 찾아 고쳐 달라고 요청했습니다. 연주모드에서 PDF가 열리지 않는 문제, 메모에 띄어쓰기가 안 되는 문제, 자동저장, 느린 화면, 모바일에서 누르기 어려운 버튼 등이 이렇게 고쳐졌습니다. 자체 도메인 [bdsetlist.com](https://bdsetlist.com)으로 배포해 실제 팀이 쓰고 있습니다.
  - 개선 전후 수치: [docs/overnight-report.md](docs/overnight-report.md)
- **운영 중 문제 대응:** 악보가 쌓이면서 Supabase Storage 무료 한도(1GB)를 넘었고, 업로드가 막혔습니다. 비용과 트래픽을 비교해 Cloudflare R2로 옮기기로 결정했고, 기존 파일 이전과 검증까지 마쳤습니다. 자세한 이유는 아래 "왜 이렇게 골랐나"에 있습니다.

## 기술 스택

| 영역 | 사용 |
|---|---|
| 웹 | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| 로그인, DB | Supabase (Auth, Postgres, RLS) |
| 악보 파일 | Cloudflare R2 (presigned URL로 브라우저가 직접 업로드·다운로드) |
| 악보 처리 | pdf.js(보기), pdf-lib(내보내기), tesseract.js(제목·Key 인식) |
| 드래그 | dnd-kit |
| 배포 | Vercel |

### 왜 이렇게 골랐나

- **Supabase:** 로그인, DB, 권한을 한 서비스에서 해결합니다. "자기 팀 데이터만 볼 수 있다"는 규칙을 DB의 RLS로 걸어 두어, 앱 코드에서 빠뜨려도 다른 팀 데이터가 새지 않습니다.
- **Cloudflare R2:** 처음에는 악보를 Supabase Storage에 두었지만, 무료 한도(1GB)를 넘어 업로드가 막혔습니다. R2는 무료로 10GB를 쓸 수 있고 다운로드 트래픽 요금이 없어서, 연주 때마다 악보를 내려받는 앱에 맞습니다.
- **presigned URL 직접 업로드:** 큰 PDF가 서버를 거치지 않고 브라우저에서 R2로 바로 갑니다. 대신 R2에는 RLS가 없으므로, URL을 발급하는 API에서 팀 멤버인지와 파일 형식·크기를 확인합니다.
- **Next.js + Vercel:** 화면과 API를 한 프로젝트에서 만들고, 푸시하면 바로 배포되며 브랜치마다 프리뷰가 생깁니다. 서버는 서울 리전에 둡니다.
- **브라우저에서 악보 처리:** PDF 보기, 내보내기, 제목·Key 인식을 모두 브라우저에서 합니다. 서버 비용이 들지 않고, 연주모드는 인터넷이 끊겨도 동작합니다.
- **dnd-kit:** 콘티 순서를 마우스뿐 아니라 태블릿 터치와 키보드로도 바꿀 수 있습니다.

## 로컬에서 실행

Node.js 18.17 이상이 필요합니다.

```bash
npm install
```

프로젝트 루트에 `.env.local`을 만들고 아래 값을 채웁니다. 이 파일은 git에 올라가지 않습니다.

| 변수 | 용도 | 필요한 곳 |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase 프로젝트 주소 | 앱 |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase publishable(anon) 키 | 앱 |
| `R2_ACCOUNT_ID` | Cloudflare 계정 ID | 앱 |
| `R2_ACCESS_KEY_ID` | R2 API 토큰 키 ID | 앱 |
| `R2_SECRET_ACCESS_KEY` | R2 API 토큰 비밀 키 | 앱 |
| `R2_BUCKET_NAME` | R2 버킷 이름 | 앱 |
| `SUPABASE_SERVICE_ROLE_KEY` | 관리용 키 | `scripts/`의 관리 스크립트만 |

```bash
npm run dev
```

http://localhost:3000 에서 열립니다. 로컬도 `.env.local`에 적은 실제 DB와 R2를 쓰므로, 시험할 때는 실제 팀 데이터를 건드리지 않도록 주의하세요.

## 처음 설정할 때

### Supabase

`supabase/migrations/`의 SQL을 파일 이름 순서대로 적용합니다. Supabase CLI를 쓴다면 프로젝트를 연결한 뒤 아래 명령으로 적용합니다.

```bash
npx supabase db push
```

회원가입은 이메일 인증 코드로 합니다. 실제 메일 발송은 Supabase에 Resend SMTP를 연결해야 하며, 방법은 [docs/resend-email-setup.md](docs/resend-email-setup.md)에 있습니다.

### Cloudflare R2

버킷을 만들고, 버킷 설정의 CORS 정책에 앱 주소를 넣습니다. `AllowedOrigins`는 `https://`까지 포함해 정확히 일치해야 합니다.

```json
[
  {
    "AllowedOrigins": ["http://localhost:3000", "https://bdsetlist.com"],
    "AllowedMethods": ["GET", "PUT"],
    "AllowedHeaders": ["Content-Type", "Range"],
    "ExposeHeaders": ["Accept-Ranges", "Content-Length", "Content-Range"],
    "MaxAgeSeconds": 3600
  }
]
```

Vercel 프리뷰 주소처럼 다른 주소에서 열면 CORS에 그 주소도 추가해야 악보가 열립니다.

## 배포

`main`에 푸시하면 Vercel이 자동으로 배포합니다. 다른 브랜치를 푸시하면 프리뷰 배포가 만들어집니다.

Vercel 환경변수에는 위 표에서 "앱"에 해당하는 6개만 넣습니다. `SUPABASE_SERVICE_ROLE_KEY`는 넣지 않습니다.

## 관리 스크립트

`.env.local`에 `SUPABASE_SERVICE_ROLE_KEY`와 `R2_*` 값이 있어야 합니다. 쓰기 작업은 옵션을 줘야만 실행됩니다.

| 명령 | 하는 일 |
|---|---|
| `node scripts/findOrphanedStorage.mjs` | DB에서 참조하지 않는 저장소 파일을 찾습니다. `--delete`를 주면 지웁니다. |
| `node scripts/migrateSheetsToR2.mjs` | 남아 있는 Supabase Storage 악보를 R2로 옮깁니다. `--run`을 주면 실행합니다. |
| `node scripts/checkUploadValidation.mjs` | 업로드 검증 규칙을 자체 검사합니다. Node 24 이상이 필요합니다. |

## 디렉토리 구조

```text
band-setlist/
├── app/                              페이지와 API 라우트 (Next.js App Router)
│   ├── page.tsx                      로그인 여부에 따라 대시보드나 로그인으로 이동
│   ├── login/, signup/               로그인, 회원가입 (이메일 인증 코드)
│   ├── join/[token]/                 초대 링크로 팀 가입
│   ├── auth/callback/                Supabase 인증 콜백
│   ├── dashboard/
│   │   ├── page.tsx                  달력과 고정 콘티
│   │   ├── setlist/[id]/             콘티 편집, 연주모드
│   │   ├── sheets/                   악보 라이브러리
│   │   ├── members/                  팀원 관리
│   │   ├── teams/manage/, teams/[id]/ 팀 관리, 팀 정보와 멤버
│   │   └── profile/, settings/       내 정보, 설정
│   └── api/
│       ├── storage/                  R2 업로드 URL 발급, 읽기 URL 발급, 파일 삭제
│       └── teams/                    팀 만들기, 활성 팀 전환, 팀 삭제
├── components/
│   ├── auth/                         로그인·회원가입 폼, 약관 동의
│   ├── dashboard/                    상단·하단 메뉴, 달력, 팀 전환, 콘티 만들기
│   │   ├── setlist-editor/           콘티 편집기, 곡 목록, 곡 구성, 연주모드
│   │   └── members/, profile/        팀원 관리, 내 정보
│   ├── sheets/                       악보 목록, 업로드·수정, 미리보기, PDF 보기, 필기
│   └── team/                         팀 만들기, 초대 링크, 팀 관리
├── lib/
│   ├── supabase/                     브라우저용·서버용 Supabase 클라이언트
│   ├── r2.ts, storage.ts             R2 연결, 저장 경로 규칙 ('r2/{팀ID}/...')
│   ├── sheetStorage.ts               파일 읽기·쓰기·삭제를 서버 라우트로 보내는 함수
│   ├── serverTeamAuth.ts             API 라우트의 팀 멤버 확인
│   ├── fileTypes.ts, limits.ts       업로드 검증, 사용 제한
│   ├── sheetUpload.ts, image.ts      업로드 전 이미지 축소, 썸네일 생성
│   ├── pageCompose.ts                PDF·이미지를 낱장으로 펼치기
│   ├── sheetRecognition.ts           제목·Key 인식 (OCR)
│   ├── staffBandDetection.ts         오선 위치 찾기 (OCR 영역 자르기용)
│   ├── chordKey.ts                   코드 기호로 Key 추정
│   ├── contentBox.ts, pdfContentBox.ts 악보 여백 감지
│   ├── exportSetlistPdf.ts, exportSheets.ts 콘티 PDF 내보내기, 악보 다운로드
│   ├── offlineSheetCache.ts          연주모드 오프라인 캐시
│   ├── signedUrlCache.ts             파일 주소 캐시
│   ├── activeTeam.ts                 현재 선택한 팀
│   ├── hangul.ts                     한글 초성·공백 무시 검색
│   └── setlist.ts, koreaTime.ts, password.ts …
├── types/supabase.ts                 DB 타입 (Supabase에서 생성)
├── middleware.ts                     요청마다 로그인 세션 갱신
├── supabase/migrations/              DB 스키마, RLS, 트리거
├── scripts/                          관리 스크립트
└── docs/                             설정 안내, 개인정보처리방침, 이용약관, 작업 기록
```

## 사용 제한

베타 기간에는 팀당 악보 수와 저장 용량(5GB)에 상한이 있습니다. 값은 `lib/limits.ts`에 있습니다.
