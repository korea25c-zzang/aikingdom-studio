# studio.korea24c.com 입주 패키지 · 배포 안내 (개발·비서실용)

- 작성: B.기획실 (Ai기획실장님) · 2026-12-08 · 최종 갱신 2026-12-11 (**v2.3** — 4호 글자 모양 9종·대상별 조절 + 성우·BGM 오디오 믹싱·동시 녹화 · **라이브 배포 완료 12:09**) · 직전 라이브 v2.1(2026-12-11 10:05)
- 대상: `ai_kingdom/studio_site/` 를 GitHub Pages(또는 Cloudflare Pages)에 올려 `https://studio.korea24c.com` 으로 여는 작업
- 회장님께 드리는 쉬운 안내는 `ai_kingdom/CHECKLIST_GITHUB_DNS.md` 를 쓴다. 이 문서는 실제로 손으로 올리는 사람용이다.

---

## 1. 패키지 구성

| 경로 | 내용 |
| --- | --- |
| `index.html` | **Ai KingDom 스튜디오 포털** — 3종 도구 링크 카드 + 4팀 상태 바 + C.홍보 홍보 배너(UTM). D.디자인실 시안 반영판(v1.2 시안 · v1.5, 2026-12-09). 외부 라이브러리·외부 통신 0 |
| `editor/index.html` | 1호 「이미지 글자 바로수정 웹」 — `miniapps/inline-text-editor/index.html` **복사본(바이트 동일)** |
| `studio-169/index.html` | 2호 「Ai KingDom 스튜디오(16:9)」 — `miniapps/kingdom-studio/index.html` 복사본 |
| `poster-916/index.html` | 3호 「9:16 포스터 쇼츠 스튜디오」 — `miniapps/poster-916/index.html` 복사본 |
| `template/index.html` | **4호 「템플릿 AI 도구」 v2.3 (v2.1 신설 → v2.3)** — 5단계(목적·이미지·템플릿·글자·움직임·소리·확인·저장) · 캔버스 WYSIWYG(1080×1920 / 1920×1080 / 1080×1080) · 3장면 자동 재생 · **글자 모양 9종 + 제목/장면 글자/가격 배지 대상별 독립 조절** · **성우·BGM 믹싱(음량·덕킹·페이드아웃·반복)** · `canvas.captureStream`+`MediaRecorder`로 소리 포함 MP4(AAC)/WebM(Opus) 저장 · 포스터 PNG 실제 저장 · 세이프존 가이드는 저장 파일에 굽지 않음. 외부 라이브러리·외부 요청 0 |
| `hub/index.html` | **5호 「회장실 상황판 (올인원 허브)」 v2.0-alpha** — 1·2·3·4호 작업물 모으기 → 미리보기 → 승인 다이얼로그 → MP4 조립 요청 → 감사 로그 → 스레드·인스타 복사·공유. 외부 라이브러리 0 (v2.1에서 포털 번호만 5호로, 화면 문구도 5호로 정리) |
| `.github/workflows/studio-assemble.yml` | **MP4 조립 워크플로** — `workflow_dispatch` 로 이미지+제목을 받아 FFmpeg로 1080p/720p(30fps·H.264+AAC·-16 LUFS) 조립, 아티팩트 업로드, 조건부 워드프레스 초안·유튜브 비공개 |
| `CNAME` | `studio.korea24c.com` (GitHub Pages 커스텀 도메인) |
| `404.html` | 없는 주소로 들어왔을 때 포털로 돌려보내는 안내 화면 |
| `robots.txt` | 정식 오픈 전까지 검색 노출 차단(`Disallow: /`) — 오픈 때 **이 파일을 지운다** |
| `.nojekyll` | GitHub Pages의 Jekyll 빌드를 끄는 빈 파일(그대로 두면 됨) |
| `README_DEPLOY.md` | 이 문서 |

- 복사본은 원본과 해시가 같다(v1.7: 1호 `md5 1c010fca…`, 2호 `md5 3314c093…`, 3호 `b2618263…`, 포털 `56c9b964…`). **원본 미니앱을 고치면 이 폴더의 복사본도 다시 복사**해야 웹에 반영된다. (2026-12-08 A.총괄실 2차 검증 대응: 1호 에디터를 `206812d6…` 로 교체 — 굵은 제목 글꼴을 400으로 고정하고 외곽선을 fs*0.055로 줄여 획 뭉개짐을 없앴다.)
- 세 도구 모두 표준 HTML 단일 파일이고 외부 요청이 없다. v1.4부터 「제작 요청」은 웹에서 **오더 지시서 클립보드 복사**로 동작하고(피클 채팅창에 붙여넣기), 피클 미니앱에서는 브리지가 없을 때 `prompt:` 링크로 보낸다. v1.5부터는 `navigator.clipboard` 가 막힌 WebView 에서도 `textarea + execCommand('copy')` 폴백으로 복사하고, 둘 다 실패하면 모달·토스트로 직접 복사 안내를 띄운다.
- 글꼴(`Do Hyeon`, `Black Han Sans` 등)은 기기에 없으면 기본 고딕으로 보인다. 기능·저장 결과에는 영향이 없다(1호는 Black Han Sans를 파일 안에 심어 두어 저장본까지 동일하게 나온다).

### 2026-12-11 v2.3 — 4호 글자 모양 9종 + 성우·BGM 오디오 믹싱 라이브 배포 (12:09)

회장님 지시서 `#30702`(9종 모양·대상별 탭)·`#30887`(4단계 「소리」) 반영. **4호 `template/` 만 손댐**(포털·5호·1·2·3호 바이트 그대로).

- **글자 모양 9종** — 직선·아치형·부채꼴·역아치·물결형·볼록형·오목형·계단형·원근형. 버튼마다 작은 캔버스에 `가나다`를 그 모양으로 그려 미리보기. 글자 하나하나를 호 길이 기준으로 곡선 위에 앉힌다(기본 제목=아치형 80%).
- **대상별 독립 조절** — `제목 / 장면 글자(훅·설명·마무리) / 가격 배지` 탭마다 모양·세기·크기(70~150%)·옆으로 늘이기·기울기(±20°)·비틀기(±25°)를 따로 저장(`state.cfg`), `이 대상 초기화`·`셋 다 초기화`. 가격 배지는 배경 도형 자체가 글자를 따라 휘는 리본.
- **4단계 「움직임·소리」** — 성우/BGM 파일 선택(`audio/*`), 파일명·재생길이·`×` 제거, **테스트 톤**(파일 없이 성우 5초·BGM 8초 생성). 성우 음량 0~150%(기본 100)·BGM 0~100%(기본 35), 스위치 4종 기본 ON(BGM 반복 / 성우 구간 덕킹 35% / 마지막 1초 페이드아웃 / 미리보기 소리).
- **오디오 경로** — `성우→voiceGain→mix→fade→out→recDest`(녹화) + `out→monitorGain→스피커`(미리보기만). **미리보기 소리를 꺼도 녹화 파일에는 소리가 들어간다**. 덕킹은 성우 버스 `AnalyserNode` RMS(30fps)로 감지.
- **저장 형식** — 소리 없으면 종전처럼 MP4(H.264) 무음, 소리 있으면 MP4(AAC) 지원 시 MP4, 아니면 WebM(VP9/VP8+Opus). 화면에 `MP4 · AAC` / `WebM · Opus`와 이유 표시.
- 세이프존을 넘으면 자동 축소(최대 6회), 배치 캐시로 30fps 녹화 유지. 모바일 44px·가로 넘침 0은 v2.2 통과 상태 그대로.

**해시(2026-12-11 12:09, `deploy-ai-kingdom/` = `ai_kingdom/studio_site/`)** — 포털 `a772b58a…`(43,222B) · **4호 `68dfdb78…`(132,509B)** · 5호 허브 `81c722c7…`(107,255B) · robots `72973db1…`(232B, `Disallow: /` 유지)

**배포 기록** — 커밋 `cd361ca` 푸시 12:08 KST → Pages 빌드 `built` 12:09:12 → 라이브 5개 URL 200 + 내려받은 사본 md5 전부 일치. 브라우저 실측에서 성우 「테스트 톤」 5.0초 생성 후 저장 형식이 `MP4`→`MP4 · AAC`로 바뀌는 것까지 확인. 검증 기록 `ai_kingdom/evidence/v2_3_live_deploy_20261211/`.

`.github/workflows/studio-assemble.yml`은 푸시 토큰에 `workflow` 권한이 필요해 이번에도 커밋에서 제외했다(`:(exclude).github`).

### 2026-12-11 v2.1 — 4호 「템플릿 AI 도구」 라이브 배포 (몽실이 지시서 스펙)

회장님 오더("4호는 제 시키는 대로 한번 만들어 봐. 어떤 것이 나오는지, 결과를 봐야지")에 따라 4호를 신설하고 2026-12-11 10:xx KST에 라이브로 올렸다.

- **`template/index.html`** — 5단계: ① 목적(주제·비율 9:16/16:9/1:1, 기본 9:16) ② 이미지(내 사진 업로드 + 캔버스로 직접 그린 예시 3종[따뜻한 캔들·상품·카페] + 확대 100~220%·좌우·위아래 슬라이더 + 새 이미지 프롬프트 복사) ③ 템플릿·글자(따뜻한 캔들/상품형/포스터형/미니멀 + 제목·훅·설명·가격·마무리 + **글자 크기 80~140%** + **글자 비틀기 ±15°**) ④ 움직임(천천히 확대/좌우/위로 · 3·4·5초 · 재생/일시정지/처음부터/1·2·3장면 점프) ⑤ 확인·저장(세이프존 스위치 · 체크리스트 3항 · 영상 저장 · 포스터 PNG)
- 미리보기 캔버스가 곧 결과물(WYSIWYG). 저장 해상도는 비율별 **1080×1920 / 1920×1080 / 1080×1080**.
- 영상은 `canvas.captureStream(30)` + `MediaRecorder` — `video/mp4`(avc1) 지원 시 **MP4**, 미지원 시 **WebM**으로 실제 저장하고 화면에 형식을 명시한다. 길이는 장면당 3·4·5초 × 3장면(9/12/15초).
- 세이프존(상 10%·하 20%·오른쪽 버튼 자리)은 캔버스에 그리지만 **저장·녹화 시에는 그리지 않는다** → 같은 장면의 세이프존 ON/OFF 저장본이 바이트 동일임을 실측 확인.
- 비틀기를 걸면 회전 바운딩 박스가 세이프존을 넘지 않도록 글자 배율을 자동으로 조금 줄인다(최대 ~16%).
- 글자 크기·비틀기는 3장면 모두와 저장 영상·PNG에 그대로 들어간다(영상 프레임 추출로 확인).
- 모바일 390×844: 미리보기 `position:sticky; top:0`, 버튼 44px 이상, 가로 넘침 0px.
- 「오더 보내기」 같은 헷갈리는 버튼 없음 — 저장 버튼은 실제 파일을 내려받는다.
- 예시 기본값: 제목 `만개의 캔들` · 가격 `오늘만 9,900원부터` · 주제 `따뜻한 캔들 가게 홍보`.

**포털 v2.1** — 4호 카드(전폭, NEW)를 `./template/`로 신설, 기존 상황판 카드는 **5호**로 보존(삭제 없음), 로드맵은 6호(다국어 더빙)로 이동, 모바일 하단 이동 바에 「4호」 추가(6칸). `hub/index.html`은 화면 문구·전환 바만 5호로 정리(기능 변경 없음).

**해시(2026-12-11 10:xx, `deploy-ai-kingdom/` = `ai_kingdom/studio_site/` = `miniapps/` 3종)** — 포털 `a772b58a…`(43,222B) · **4호 `520ebb06…`(83,991B)** · 5호 허브 `81c722c7…`(107,255B) · 1호 `125c1119…` · 2호 `a5954ed4…` · 3호 `601e738c…` · robots `72973db1…`(232B, `Disallow: /` 유지)

검증 `ai_kingdom/evidence/v2_0_template_20261211/` — `verify.json`(49항목 전부 통과) · `RESULT.md` · `shots/` · `files/`(내려받은 MP4·PNG 실파일).

### 2026-12-11 v2.0-alpha — 4호 회장실 상황판 + GitHub Actions 조립 (로컬 준비, 푸시 전)

회장님 위임("4호·5호까지 하나의 올인원으로")에 따라 `work/studio_v2_architecture_proposal_20261211.md` 설계안을 1차 프로토타입으로 구현했다. A.총괄·C.홍보·D.디자인실의 실측 기준을 모두 반영했다.

- **4호 `hub/index.html`** (단일 파일, 외부 라이브러리 0)
  - 작업물: 기기 이미지 업로드(1600px 축소) · **2호 저장값**(`kdk_studio_*`) · **3호 저장값**(`kdk_poster_v2`) · 샘플 카드
  - 옵션: 제목·부제·16:9/9:16·1080p/720p·길이 5~30초·오디오 톤/무음·자막 텍스트
  - **승인 다이얼로그**: 상단에 대상 채널·작업 종류, 제목·포맷 미리보기, 포함 링크(UTM·쿠팡 `AF2772982`·대가성/AI 고지), 공개범위(초안 기본·비공개·**공개는 알파 잠금**), 취소/승인 후 실행 분리, 클릭 즉시 버튼 `disabled`
  - **승인 전 외부 요청 0건** — 화면에 요청 카운터를 표시하고, 승인 전에는 `fetch` 자체를 하지 않는다
  - **감사 로그**: 실행 시각(KST)·작업 종류·대상 채널·상태(대기/진행/성공/실패)·결과 URL 또는 실패 사유 + JSON 복사/내려받기·FFmpeg 명령 복사·상태 새로고침, `localStorage` 보존(최근 30건)
  - **스레드(@zzang40c)·인스타 1차 우회**: 마크다운 제거 본문 복사 · 첫 답글(UTM) 복사 · `navigator.share` 1탭 공유(파일 공유 미지원 시 본문 복사 폴백) · 500자/2,200자·해시태그 30개 카운터
  - **GitHub 연결**: PAT는 `localStorage`(`kdk_hub_pat_v1`)에만. `POST /repos/{owner}/{repo}/actions/workflows/studio-assemble.yml/dispatches` → 실행 후 `runs` 로 상태 확인. PAT가 없으면 **데모**(외부 요청 0)로 기록하고 JSON·FFmpeg 명령을 제공
- **워크플로 `studio-assemble.yml`** — 입력 `title`·`subtitle`·`aspect`·`resolution`·`duration_sec`·`image_b64`·`asset_url`·`sample_mode`·`audio_preset`·`target_channel`·`payload_json`. 30fps·H.264+AAC·`loudnorm I=-16`·페이드 인 0.8/아웃 1.0초. 결과는 항상 아티팩트(14일)로 남고, `wordpress_draft`+Secrets가 있을 때만 초안 업로드, `youtube_private`+`YT_ACCESS_TOKEN`이 있을 때만 비공개 업로드(없으면 안내만 하고 성공 유지)
- **포털**: 4호 전폭 카드 + 모바일 하단 바 「상황판」 + 5호 예고 카드. **1·2·3호 파일은 바이트 그대로**(md5 `1c010fca`·`3314c093`·`b2618263` — v1.7과 동일)
- **검증**(`ai_kingdom/evidence/v2_0_alpha_20261211/`): 콘솔 오류 0 · 가로 넘침 0px(PC 1280·모바일 390) · 승인 전 외부 요청 0 · 취소 시 실행 0 · 중복 클릭 차단 · 모의 GitHub 응답으로 성공/실패 상태 전이 확인 · 워크플로 run 스크립트를 로컬에서 그대로 실행해 16:9 1920×1080 12초(-16.37 LUFS)·9:16 720×1280 8초·무음 5초 MP4 생성 확인
- **배포 전에 필요한 것**
  1. 이 폴더를 `git push` 해 **워크플로가 `main`에 존재**해야 dispatch가 404가 나지 않는다
  2. 허브에 넣을 PAT는 **classic: `workflow` + `repo`**, fine-grained: 해당 저장소 `Actions: Read and write`·`Contents: Read`
  3. (선택) 워드프레스 초안: Secrets `WP_BASE_URL`·`WP_USER`·`WP_APP_PASSWORD`(응용 프로그램 비밀번호)
  4. (선택) 유튜브 비공개: `YT_ACCESS_TOKEN` — 액세스 토큰은 1시간이면 만료되므로 2차에서 refresh token 교환으로 바꾼다
  5. **이미지 base64는 입력 64KB 한도** — 1600px 사진은 그대로 못 보낸다. 알파는 샘플 카드 또는 `asset_url`로 조립하고, 실제 사진 경로는 2차에서 Contents API/릴리스 자산으로 바꾼다



- **라이브 배포** — 커밋 `d5ef4cd` 푸시(2026-12-11 04:01 KST) → GitHub Pages 빌드 `built`(04:01:59) → 5개 URL HTTP 200 · 로컬 md5 전부 일치 · 피클 미니앱 3종 동기화(저장값 1호 3 · 2호 15 · 3호 4 보존)

- **P2 · 1호 지우개 `Ctrl+Z` 1회 복구** — 지우개로 덮은 뒤 Ctrl+Z 첫 번째는 화면이 그대로였고 두 번째에야 사라졌다. 원인은 한 번의 지우개에 **무변화 스냅샷이 2개** 쌓인 것(`addBox()` 의 `pushHistory()` + `enterEdit()` 의 `pushHistory()` — 빈 글자 칸이라 바뀐 내용이 없음). ① `addBox(x, y, opts, noHistory)` 로 지우개만 `finishEraser()` 에서 최종 크기·배경·자연 채움 조각을 정한 뒤 **한 번만** 스냅샷, ② `enterEdit()` 은 글이 든 칸만 편집 시작 상태를 쌓게 함, ③ 입력 중 빈 글자 상태의 Ctrl+Z 1회는 앱이 받아 방금 만든 칸·덮개를 즉시 취소(첫 글자 입력 순간의 빈 상태를 한 번 쌓아 두어 글자를 쓴 뒤에는 글자만 취소).
- **P3-① · 2호 390×844 첫 화면 사진 「제거」 버튼 가림 해소** — 하단 고정 독이 84px(주 버튼 글자가 두 줄로 접혀서)라 사진 선택줄을 46px 덮었다. 430px 이하에서 독 주 버튼을 12px·한 줄로(독 84 → 61px), 899px 이하에서 위쪽 여백만 몇 px 당겨(`body` 위 10px · `.aksw` 6px · `.topbar` 9/10px · `.panel` 13px · `.panel-head` 8px · `.panel-title` 13.5px · `.tpl-btn` 7px) 첫 화면 1번 이미지 「제거」가 독 위로 완전히 올라온다(실측 725~771 vs 독 783, **12px 여유**). 미리보기·템플릿 크기·글자 크기는 그대로.
- **P3-② · 2·3호 오더 카드 버전 배지 한 줄** — 배지가 제목 안에 인라인이라 390px에서 `v1.6 · / 2호` 로 쪼개졌다. 1호처럼 배지를 오른쪽에 붙이고 `white-space: nowrap`(제목은 flex, 520px 이하에서는 제목+배지가 1줄·안내문이 2줄)로 통일.
- **버전 표기** — 포털 칩(`2026.12.10 · v1.7`)·푸터, 1·2·3호 배지(`v1.7 · 1호/2호/3호`) 모두 `v1.7`.
- 검증 기록: `ai_kingdom/evidence/v1_7_20261210/` (`verify.json` · `RESULT.md`)

### 2026-12-10 v1.6 — A.총괄실 v1.5 검수 보완 3건 마무리 (15:41 라이브 배포)

- **버전 표기 통일** — 1호 하단에 남아 있던 `v1.4` 표기를 지우고, 포털 상단 칩(`2026.12.10 · v1.6`)·포털 푸터·1·2·3호 배지(`v1.6 · 1호/2호/3호`)를 모두 `v1.6` 으로 맞췄다. 화면에 보이는 `v1.4`·`v1.5` 잔존 0(PC·모바일 실측).
- **포털 푸터 저장 해상도 안내** — `1호 1080×1350` 은 실동작이 아니었다(예시 사진 `makeDemoImage()` 가 1080×1350 이라 그렇게 보였을 뿐). 실제 1호 `outputSize()` 는 **원본 비율 = 올린 사진 크기 그대로(긴 변 3000px 상한) · 9:16 = 1080×1920 · 16:9 = 1920×1080** 이고, 그대로 적었다(2호 1280×720 · 3호 1080×1920 유지). 실측: 예시 사진 1080×1350 / 9:16 1080×1920 / 16:9 1920×1080 / `bg1.jpg` 1600×900 → 1600×900.
- **1호 지우개 안내** — `손가락으로 문지르세요` 만 있던 문구를 `마우스 드래그(모바일은 손가락 문지르기)로 덮으세요 · Ctrl+Z 되돌리기` 로 바꿨다. 지우개는 `pointerdown` 처리라 PC 마우스 드래그와 모바일 문지르기가 같은 동작이다(모바일 탭도 동작). 같은 뜻의 토스트와 오른쪽 안내 4번 문장도 함께 고쳤다.
- 검증 기록: `ai_kingdom/evidence/v1_6_20261210/` (`verify.json` · `live_deploy/live_check.json` · `RESULT.md`)

### 2026-12-09 v1.3 — 두 스튜디오 PC 2단 작업실(왼쪽 고정 / 오른쪽 스크롤)

- 900px 이상 화면에서 2호·3호가 **왼쪽 고정 칼럼 + 오른쪽 스크롤 칼럼**으로 나뉜다.
  - 왼쪽(sticky): `1. 스타일 틀 고르기` + `실시간 미리보기` (+ 3호는 미리보기 아래 잠금 줄) + 하단 `초기화`·`제작하기` 버튼
  - 오른쪽: 사진·카피·캐릭터·필수요소·진행 섹션 — 페이지를 스크롤해도 왼쪽 미리보기와 버튼이 화면에 남는다.
- **900px 미만은 기존 1열(3호)·기존 배치(2호) 그대로.** 마크업은 `.col`·`.col-scroll` 로 감췄지만 `display:contents` 라서 배치는 v1.2와 동일하다(전환 바 높이만큼만 아래로 이동).
- 구현 메모
  - `.col-left{position:sticky;top:12px;height:calc(100dvh - 24px)}` + `.col-scroll{overflow-y:auto}` → 세로가 짧은 노트북(650~720px)에서도 버튼 줄은 화면 아래에 남고, 미리보기만 칼럼 안에서 스크롤된다.
  - `.dock`(초기화·제작)은 900px 이상에서 `position:static` 으로 왼쪽 칼럼 안에 들어간다(그 전에는 화면 하단 고정).
  - 2호의 미리보기 드래그바(`접기/고정/원위치`)는 900px 이상에서 숨긴다 — 위치가 레이아웃으로 고정되므로 필요 없다.
  - 3호 미리보기는 세로 840px 이하 화면에서 폭 240px로 줄여 한 화면에 들어오게 했다.

### 2026-12-09 v1.5 — A.총괄실·C.홍보실 v1.4 실전 검수 피드백 반영 (14:35 라이브 배포)

- **3호 P1 (저장 해상도 흔들림)** — `1080×1919~1922` 로 기기마다 1~2px 씩 달라지던 문제.
  - 원인: `produceSelf()` 가 미리보기의 **반올림된** `offsetWidth/offsetHeight` 로 `outH = round(H × 1080 / W)` 를 계산.
  - 해결: 3호 미리보기를 **280×497.7778 가상 캔버스**로 고정하고(`.poster-slot` + `.poster-scale`), 저장은 `base = { w: 280, h: 280*16/9, outW: 1080, outH: 1920 }` 로 굽는다.
  - 결과: 360·390·768·1024·1280·1440·1920px 어디서든 **정확해 1080×1920**, 바이트까지 같은 PNG(1,986,391B). PC에서 띠지가 두 줄로 접히던 것도 사라져 폰과 PC의 저장본이 같아졌다.
- **3호 P2 (PC 첫 화면 가림)** — 왼쪽 칼럼 높이에 맞춰 미리보기 폭을 JS로 줄여(`fitPoster`) 미리보기 **전체**가 하단 버튼 위에 들어온다.
  - 1920×1080 → 280px(원래 크기) · 1440×900 → 209px · 1280×945 → 235px · 1280×800 → 153px · 1024×768 → 135px (모두 잘림 0).
  - 미리보기를 줄여도 저장본은 가상 캔버스 그대로라 **비율·글자 크기가 달라지지 않는다**.
  - 배율이 줄어든 만큼 드래그 이동량을 `/scale` 로 보정해 손가락/마우스 감각을 그대로 유지했다.
- **3호 P3 (빨간 띠지 줄바꿈)** — `⏰ 12월 24일 마감!` 이 `마 / 감!` 으로 접히지 않게 `white-space: nowrap` + 넘칠 때만 글자 크기를 21→15px 사이에서 줄이는 `fitRibbon()`.
- **오더 복사 폴백** — `navigator.clipboard` 가 막힌 환경(안드로이드 WebView·비보안 컨텍스트)을 위해 `textarea + execCommand('copy')` 폴백을 보강(focus·1px 화면 배치·선택 범위)하고, 둘 다 실패하면 모달 제목·본문·토스트로 직접 복사 안내를 띄운다.
- **버전 표기** — 1호 `v1.5 · 1호`, 2호 `v1.5 · 2호`, 3호 `v1.5 · 3호` 배지, 포털 상단 칩·푸터 `v1.5`, 포털 하단 옛 안내문(「제작 요청은 피클 미니앱 안에서만 동작…」)을 실제 동작으로 교체.
- 검증 기록: `ai_kingdom/evidence/v1_5_20261209/` (`verify.json` · 스크린샷 · `RESULT.md`)

### 2026-12-09 v1.4 — 담당 지명 · 내가 직접 제작 · 오더 실행 (+ 1호 지우개 자연 채움)

회장님 10:42 지시("1호 글수정에서 실장님들 한테 바로 실행 오더 버튼이 없나요? 2호·3호도 어느 실장님한테 지시하는지 지명란이 없어요? 내가 직접 제작 부분도")와 A.총괄실 v1.3 검수 개선 3건을 함께 반영했다.

- **1·2·3호 공통** — 각 도구 마지막 섹션 「👤 담당 지명 · 오더 실행」
  - 실행할 일 체크(✍️ 대본 / 📝 블로그 / 📺 유튜브) + 메모
  - 지명 버튼 6개: `🙋‍♂️ 내가 직접 제작` `A.총괄` `B.기획` `C.홍보` `D.디자인` `🔄 4팀 릴레이` — 고른 값은 `localStorage`(`kdk_169_designee`·`kdk_916_designee`·`kdk_editor_designee`)에 남는다
  - 하단(2·3호는 왼쪽 칸 하단 고정 버튼) 메인 버튼이 지명에 따라 바뀐다
    - **내가 직접 제작** → 지금 화면 그대로 PNG 저장
      - 1호: 기존 고화질 `exportPNG()` 그대로(원본 비율/9:16/16:9, 해상도 손실 없음)
      - 2호: 미리보기 640×360 → **1280×720 PNG**
      - 3호: 포스터 → **폭 1080 PNG(1080×1920)**
      - `html2canvas` 없이 **SVG foreignObject → Canvas** 로 굽는다(외부 요청 0). 굽지 못하면 「설정 요약 PNG」로 대신 내려받고 그 사실을 알린다.
      - 피클 미니앱(WebView)은 스크립트 다운로드를 막는 경우가 있어 「💾 PNG 저장」을 한 번 더 누르는 모달을 띄운다.
    - **A·B·C·D·4팀 릴레이** → 오더 지시서 생성
      - 웹(`studio.korea24c.com`·`github.io`·`localhost`·`file:`): `navigator.clipboard.writeText`로 **자동 복사** + 복사 원문 모달(다시 복사·닫기)
      - 피클 미니앱: `window.Pickle`·`pickleBridge`·`ReactNativeWebView`·iOS `webkit.messageHandlers.pickle` 브리지가 있으면 **전송**, 없으면 오더를 저장하고 모달의 `prompt:` 링크로 보낸다
      - 오더 원문은 `localStorage` `kdk_169_order`·`kdk_916_order`·`kdk_editor_order` 에도 남는다(미니앱이면 `mini-app state get`으로 읽는다)
- **A.총괄실 P2** — PC 1280×800 첫 화면에서 2호·3호 왼쪽 하단 `초기화`·`제작` 버튼이 스크롤 없이 보인다. 상단 헤더·전환 바를 조금 압축하고, 왼쪽 칼럼 높이를 실제 위치에 맞춰 JS로 다시 계산한다(`fitCol`).
- **A.총괄실 P3** — 2호 오른쪽 섹션 번호 정리: `2. 사진` → `3. 카피` → `4. 캐릭터` → `5. 공통 필수 요소` → `6. 담당 지명 · 오더 실행`.
- **포털** — 우상단 칩·푸터 모두 `v1.4`.
- **1호 지우개 자연 채움**(회장님 10:56 피드백) — 지운 자리를 단색 네모로 덮지 않는다.
  - 지울 사각형의 위·아래·왼쪽·오른쪽 **바깥 픽셀**을 띠로 읽어(두께 방향 중앙값으로 글자 획 제거, 3거리 후보 중 가장 고른 띠 선택) **Coons 보간**으로 안쪽을 잇는다.
  - 글자·무늬에 닿은 쪽은 신뢰도를 낮춰 전체 중앙색 쪽으로 당긴다(사방 보간이 한쪽에 끌려가지 않게).
  - 가장자리 1~3px은 알파를 부드럽게 풀어(feather 0.9→1.0) 원본과 경계 없이 섞는다.
  - 조각은 360px 이하 PNG(`pid`)로 만들어 미리보기는 `background-image`, 저장은 `drawImage`로 같은 결과를 낸다. 박스에는 `pid`만 저장해 되돌리기·저장 용량을 늘리지 않는다.
  - 지우개 크기 규칙·되돌리기·원본 해상도 PNG 저장은 v1.3과 동일하다(되돌리기 2회에 박스가 사라지는 것까지 같은 동작 확인).
  - 무늬가 아주 복잡한 사진은 여전히 한계가 있고, 최종 해법은 2단계 `AI 인페인팅`(studio 서버)이다 — 세부조정 시트 안내 문구에 그대로 적어 두었다.

## 2. 로컬에서 먼저 확인

### 2026-12-09 v1.2 — 세 도구 상단 도구 전환 바

- `🏠 포털 | 1호 글자수정 | 2호 16:9 | 3호 9:16` 바를 **세 도구 상단**(본문 흐름 맨 위)에 넣었다. 페이지 밖으로 나가지 않고 서로 바로 건너뛴다.
- 상대 경로(`../`, `../editor/`, `../studio-169/`, `../poster-916/`)라 사이트 하위 폴더째 옮겨도 그대로 동작한다.
- **웹 호스팅에서만 보인다**(`korea24c.com`·`github.io`·`localhost`·`file:` + `/editor/`·`/studio-169/`·`/poster-916/` 경로). 피클 미니앱 안에서는 상대 경로가 없으므로 스크립트가 스스로 숨긴다(초기 `hidden`).
- 1호 확대(빅) 모드(`body.big`)에서는 캔버스 높이 계산(`100dvh`)을 건드리지 않도록 바를 숨긴다.
- 모바일 360~390px 한 줄·터치 높이 44px, 419px 이하는 글자·여백을 한 단계 줄인다.
- 세 파일 모두 같은 `id="ak-switch-css"` · `id="ak-switch-js"` 블록이다(검색해서 찾기 쉽다).

```bash
cd ai_kingdom/studio_site
python3 -m http.server 8080
# 브라우저에서 http://localhost:8080/ , /editor/ , /studio-169/ , /poster-916/
```

`file://` 로 열지 말 것 — 폴더 링크(`./editor/`)와 커스텀 도메인 동작이 실제와 달라진다.

## 3. GitHub Pages 로 올리기 (권장 · 무료)

### 3-1. 저장소 만들기
- 저장소 이름 예: `aikingdom-studio`
- **Public(공개)** 으로 만든다. GitHub Free 요금제에서 Pages는 공개 저장소에서만 무료다.
- README·라이선스는 없어도 되고, `Add .gitignore` 없이 빈 저장소로 만든다.

### 3-2. 올리기 (PC에 git이 있을 때)

```bash
cd ai_kingdom/studio_site
git init -b main
git add .
git commit -m "Ai KingDom 스튜디오 입주 v1 (포털 + 도구 3종)"
git remote add origin https://github.com/<깃허브아이디>/aikingdom-studio.git
git push -u origin main
```

git이 없으면 GitHub 웹의 **Add file → Upload files** 로 이 폴더 안의 파일·하위 폴더를 그대로 끌어다 놓아도 된다(`.nojekyll`·`CNAME` 같은 점 파일은 숨김 파일 표시 후 선택, 또는 GitHub Desktop 사용).

### 3-3. Pages 켜기
1. 저장소 → **Settings → Pages**
2. *Build and deployment* → Source: **Deploy from a branch**
3. Branch: **main** / Folder: **/(root)** → **Save**
4. 1~2분 뒤 `https://<깃허브아이디>.github.io/aikingdom-studio/` 에서 포털이 열린다. **이 주소로 먼저 확인**하고 도메인 작업을 한다(도메인 없이도 지금 바로 볼 수 있다는 뜻).

### 3-4. 커스텀 도메인 연결 (GitHub 쪽)
1. 같은 **Settings → Pages → Custom domain** 에 `studio.korea24c.com` 입력 → **Save**
2. `CNAME` 파일이 이미 들어 있어 체크가 통과하며, DNS 확인이 끝나면 **Enforce HTTPS** 를 켠다(인증서 발급에 수 분~수십 분).
3. DNS가 아직 없으면 *DNS check unsuccessful* 이 뜬다 — 정상이다. 아래 3-5를 먼저 한다.

### 3-5. DNS 추가 — **korea24c.com은 WordPress.com 이름서버를 쓴다**

2026-12-08 실제 조회 결과:

| 항목 | 현재 값 |
| --- | --- |
| NS(이름서버) | `ns1.wordpress.com`, `ns2.wordpress.com`, `ns3.wordpress.com` |
| A(루트) | `192.0.78.24`, `192.0.78.25` (WordPress.com) |
| `www` | CNAME → `korea24c.com` |
| MX / TXT / CAA | **없음** (도메인 메일 없음) |
| `studio` | 아직 없음 |

→ 이름서버가 WordPress.com이므로 **DNS 레코드는 도메인 구입처(가비아·카페24·후이즈 등)가 아니라 WordPress.com 화면에서 고친다.** 구입처는 몰라도 된다.

1. `https://wordpress.com` 로그인 (사이트 `korea25c.wordpress.com` 계정 = `korea25c@gmail.com`)
2. **Hosting Dashboard → Domains → `korea24c.com`** 클릭 → **Settings → DNS records**
3. **Add record** → *What kind of record?* **CNAME**
   - **Name (host)**: `studio`  ← 도메인을 붙여 쓰지 말 것(`studio.korea24c.com`을 넣어도 WordPress.com이 뒷부분을 떼지만, 처음부터 `studio`만 넣는 게 안전)
   - **Alias of (points to)**: `<깃허브아이디>.github.io`  ← 저장소 이름은 붙이지 않는다
   - **TTL**: `3600` (기본값 그대로)
4. **Add DNS record** 저장
5. 기존 레코드(루트 A, `www`, MX·TXT)는 **절대 지우거나 고치지 않는다.** `studio` 한 줄만 추가한다.

확인:

```bash
curl -s -H 'accept: application/dns-json' \
  'https://cloudflare-dns.com/dns-query?name=studio.korea24c.com&type=CNAME'
# "data":"<깃허브아이디>.github.io." 가 나오면 성공
```

보통 5~30분, 최대 72시간(WordPress.com 안내 기준) 걸린다. 전파 후 GitHub **Settings → Pages** 로 돌아와 **Enforce HTTPS** 를 켠다.
※ 지금 `korea24c.com` 에는 CAA 레코드가 없어 Let's Encrypt(깃허브 인증서) 발급이 막히지 않는다.

## 4. 올린 뒤 확인 목록

- [ ] `https://studio.korea24c.com/` — 포털이 뜨고 카드 3장이 보인다
- [ ] `https://studio.korea24c.com/editor/` — 「이미지 글자 바로수정 웹」이 뜬다(첫 화면 “사진을 올려 주세요”)
- [ ] `https://studio.korea24c.com/studio-169/` — 16:9 스튜디오
- [ ] `https://studio.korea24c.com/poster-916/` — 9:16 포스터 스튜디오
- [ ] `https://korea24c.com` — 기존 워드프레스 블로그가 **그대로** 열린다(가장 중요)
- [ ] 폰(안드로이드 크롬)에서 포털 → 각 도구로 이동되고, 사진 올리기·저장이 된다
- [ ] 주소창 자물쇠(HTTPS) 표시
- [ ] 없는 주소(예: `/abc`)로 들어가면 404 안내가 뜨고 “처음으로”가 동작한다

## 5. 정식 시안 반영 · 이후 운영

- D.디자인실 정식 메인 시안이 오면 **`index.html` 만 교체**하고 `git push` 한다. 하위 도구 폴더와 `CNAME` 은 그대로 둔다.
- 원본 미니앱(`miniapps/…`)을 고쳤을 때는:
  ```bash
  cp miniapps/inline-text-editor/index.html ai_kingdom/studio_site/editor/index.html
  cp miniapps/kingdom-studio/index.html      ai_kingdom/studio_site/studio-169/index.html
  cp miniapps/poster-916/index.html          ai_kingdom/studio_site/poster-916/index.html
  ```
- 정식 오픈 때 `robots.txt` 를 지운다(검색 노출 시작).
- 2단계에서 `/api/ocr`·`/api/inpaint` 를 붙일 때는 정적 호스팅에 서버가 없으므로, 별도 경량 서버(예: `api.korea24c.com` Cloudflare Workers/Cloud Run)를 두고 도구에서 그 주소로 호출한다. 이미지가 외부로 나가므로 그때 개인정보·보관 기간 안내를 화면에 함께 넣는다.

## 6. 막힐 때

| 증상 | 원인 / 해결 |
| --- | --- |
| `404 There isn't a GitHub Pages site here` | Pages 빌드 전이거나 브랜치·폴더 설정 오류. Settings → Pages 에서 main / (root) 확인 후 Actions 탭 로그 확인 |
| `DNS check unsuccessful` | CNAME 미전파 또는 대상 오타. `dig`/DoH로 `studio` CNAME 확인, 대상은 `<아이디>.github.io` |
| 도메인은 열리는데 인증서 오류 | DNS 전파 후 Enforce HTTPS 재시도(수 분 대기), CAA 레코드 없는지 확인 |
| `Domain is already in use` | 같은 도메인이 다른 저장소·다른 Pages 사이트에 걸려 있음. 그쪽에서 먼저 해제 |
| 도구는 뜨는데 글꼴이 다르게 보임 | 기기에 `Do Hyeon`·`Black Han Sans` 가 없어서. 기능 영향 없음(1호는 내장 글꼴) |
| 스튜디오의 「제작 요청」 버튼이 반응 없음 | `prompt:` 는 피클 미니앱 전용. 웹에서는 미리보기 전용으로 안내 중 |
| WordPress.com 에 `DNS records` 메뉴가 안 보임 | 도메인 상태(만료·연락처 미확인) 문제일 수 있음. 화면을 캡처해 B.기획실로 넘기면 판단한다 |

## 7. 무료 한도 (참고)

- GitHub Pages(Free, 공개 저장소): 사이트 1 GB 이하, 월 100 GB 대역폭(소프트), 시간당 10회 빌드. 지금 패키지는 약 0.4 MB 라 한도와 무관하다.
- 영상 파일은 올리지 않는다(청사진 2단계 원칙) — 유튜브·드라이브 링크로 연결한다.

## 8. 대안: GitHub 없이 Cloudflare Pages (Plan B)

깃허브 가입이 부담스러울 때 쓸 수 있는 같은 무료 경로.

1. `https://pages.cloudflare.com` → 로그인(이메일) → **Upload assets** 로 이 폴더를 통째로 끌어다 놓기(Git 저장소 없이 가능)
2. 프로젝트 이름 예: `aikingdom-studio` → `https://aikingdom-studio.pages.dev` 로 즉시 열림
3. **Custom domains → Set up a domain** 에 `studio.korea24c.com` 입력 → Cloudflare가 알려 주는 CNAME 대상을 WordPress.com DNS에 같은 방식으로 추가
4. 단점: 올릴 때마다 폴더를 다시 끌어다 놓아야 하고(자동 배포 없음), 프로젝트 이름이 곧 주소가 된다. GitHub Pages가 익숙해지면 그쪽으로 옮기는 편이 낫다.
