# HOLIDAY SALE EVENT – 모바일 전자 카탈로그

매장 창문의 QR 코드를 스캔하면 스마트폰에서 **실제 책처럼 페이지를 넘기며** 세일 상품을 보는 전자 카탈로그입니다.
서버·데이터베이스 없이 GitHub Pages(무료 정적 호스팅)만으로 운영됩니다.

| 주소 | 용도 |
|---|---|
| `catalog/` (index.html) | 고객용 카탈로그 (QR 코드가 가리키는 주소) |
| `catalog/admin.html` | 관리자 페이지 (상품 등록·QR·전단지·게시) |

GitHub Pages가 `main` 브랜치에서 켜져 있으면 주소는 다음과 같습니다.

- 고객용: `https://<계정>.github.io/RECEIPT/catalog/`
- 관리자: `https://<계정>.github.io/RECEIPT/catalog/admin.html`

## 데이터 흐름

```
[관리자 admin.html] --편집--> 브라우저 IndexedDB (자동 저장, 이 기기에만)
        |
        | 🚀 지금 게시하기 (GitHub API, 한 번의 commit)
        v
[GitHub 저장소] catalog/catalog.json + catalog/images/*.jpg
        |
        | GitHub Pages (1~2분)
        v
[고객 스마트폰] catalog/index.html 이 catalog.json 을 읽어 책으로 표시
```

- 상품 사진은 업로드 시 자동으로 최대 1000px JPEG로 줄어듭니다.
- 사진 파일명은 내용의 해시값이라 바뀐 사진만 새로 올라가고, 쓰지 않는 사진은 게시할 때 자동 정리됩니다.
- 관리자 데이터는 **그 기기 브라우저에만** 저장됩니다. 다른 사람이 admin.html 을 열어도 빈 화면이며,
  Access Token 없이는 게시할 수 없습니다. 기기를 바꿀 때는 `💾 전체 백업` → 새 기기에서 `📂 백업 불러오기`
  (또는 `🌐 게시된 카탈로그 불러오기`) 를 사용하세요.

## 처음 설정 (1회)

1. 이 브랜치를 `main` 에 merge 합니다.
2. GitHub 저장소 → **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
3. 관리자 페이지 → **게시 · 백업** 탭에서 Fine-grained Access Token 입력
   (이 저장소만, *Contents: Read and write* 권한).
4. **QR · 전단지** 탭 → `현재 사이트 주소 사용` → 휴대폰으로 QR 스캔 테스트 → `🖨️ 전단지 인쇄`.

## 관리자 기능

- 상품: 사진 업로드/촬영, 상품명, 설명, REGULAR PRICE, DISCOUNT PRICE, 단위, 특별 할인 문구(BOGO 등 프리셋),
  할인율·절약액 자동 계산, 추가/수정/복제/삭제, 숨기기, ↑↓ 순서 변경, 페이지 위치 지정
- 한 페이지 = 한 상품. 상품 수만큼 페이지가 자동으로 늘어납니다 (표지 + 상품 + 뒷표지).
- 행사 설정: 매장명, 제목, 부제, 시작일, **종료일·시각** (종료 후 자동으로 "세일 종료" 화면), 연락처, 색상
- QR 코드 생성 + PNG 다운로드, Letter Size (8.5×11in) 전단지 미리보기·인쇄 (대표 상품 0~6개)
- 데이터: GitHub 자동 게시, 수동 게시용 catalog.json, 전체 백업/복원(JSON, 사진 포함), CSV 내보내기/일괄 추가

## 파일 구조

```
catalog/
├── index.html          고객용 카탈로그 뷰어
├── admin.html          관리자
├── catalog.json        게시된 카탈로그 데이터 (처음엔 샘플)
├── images/             게시된 상품 사진
├── js/common.js        데이터 구조·저장·포맷 공통 코드
└── vendor/
    ├── page-flip.browser.js   StPageFlip 2.0.7 (MIT) – 책 넘김 효과 (세로 화면 드래그 임계값만 수정)
    └── qrcode.js              qrcode-generator 2.0.4 (MIT) – QR 코드
```
