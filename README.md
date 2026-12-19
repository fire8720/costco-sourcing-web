# 코스트코 소싱 검증기 Web

코스트코 매장 가격표를 **사진으로 찍어** 품번·상품명·정가·할인액·행사가·마감일을 자동으로 읽고, 스마트스토어 **v2 실질 마진·8% 컷**을 바로 검증하는 정적 웹앱입니다.

- 라이브: https://fire8720.github.io/costco-sourcing-web/
- 저장소: https://github.com/fire8720/costco-sourcing-web
- 기준일: 2026-12-19

## 기능

1. **📷 가격표 스캔 (Gemini Vision OCR)**
   - 후면 카메라 라이브 미리보기(`getUserMedia`) + **촬영하기**, 또는 **사진 촬영/앨범 선택**(`<input type="file" accept="image/*" capture="environment">`)
   - 사진을 최대 1280px · JPEG 0.82로 줄여 `generativelanguage.googleapis.com`의 Gemini 모델(`gemini-2.5-flash` 기본)에 직접 전송
   - JSON 스키마로 `name`, `itemNo`, `regularPrice`, `discountAmount`, `storePrice`, `saleEndDate`, `unitNote` 추출 → 매장 할인상품 입력 폼에 자동 채움 + 사진 미리보기 → 확인·수정 후 원탭 저장
   - Android Chrome이 `BarcodeDetector`를 지원하면 바코드 번호도 보조 추출(미지원 브라우저는 버튼을 조용히 숨김)
   - API 키가 없으면 **무료 브라우저 OCR(Tesseract.js CDN)**로 글자를 읽어 같은 폼을 채움(정확도 낮음 안내)
2. **원클릭 외부 시세 검색** — 카드 · 계산기 · 스캔 결과 폼에서 바로 새 탭으로
   - 코스트코 온라인몰 `https://www.costco.co.kr/search?text={품번 또는 상품명}`
   - 네이버쇼핑 최저가 `https://search.shopping.naver.com/search/all?query={상품명}`
   - 에누리 최저가 `https://www.enuri.com/search.jsp?keyword={상품명}`
3. **설정 시트** — Gemini API 키 입력/보기/삭제(비밀번호형 input, `localStorage`에만 저장), 모델 선택(`gemini-2.5-flash` / `gemini-2.5-pro` / 직접 입력), **연결 테스트**, 무료 키 발급 링크(https://aistudio.google.com/apikey), 데이터 **JSON 내보내기/불러오기**(API 키는 백업에 포함되지 않음)
4. **v2 마진 검증 그대로** — 밝은 라이트 톤 고정(`#F8FAFC`/`#FFFFFF`, `color-scheme: light only`), v2 실질 기여마진 공식, 시급/최저임금 제외, 온라인몰 내장 차액 기본 5,000원, 기본 9종 + 검색량·추세, `+ 매장 할인상품 추가`
   - 기본 9종: 바툼 욕실온풍기 · 필립스 칫솔모 · 커클랜드 세탁세제 · 블랙앤데커 에어프라이어 · 커클랜드 원두 · 펩시콜라 24캔 · 커클랜드 멀티비타민 · 브리타 막스트라 프로 6PK · **아이더(EIDER) 키즈 롱다운자켓 120~165 (662678)**
5. **PWA 느낌** — 모바일 뷰포트, `manifest.webmanifest`, SVG/PNG 아이콘, 홈 화면에 추가용 메타 태그

## 보안 · 개인정보

- **어떤 API 키도 코드·저장소·커밋 히스토리에 포함되지 않습니다.**
- 사용자가 설정 화면에서 입력한 Gemini API 키는 **그 브라우저의 `localStorage`(키 이름 `gemini_api_key`)에만** 저장되며, 가격표 판독과 연결 테스트 때 Google Gemini API로만 전송됩니다.
- 이 페이지는 GitHub Pages 정적 페이지입니다. 후보 항목·검색 메모·모델 설정도 모두 브라우저 `localStorage`에만 저장됩니다.
- 시세는 네이버·에누리 등에서 자동으로 긁어오지 않으며, 원클릭 검색 링크로 사용자가 직접 확인합니다.

## Gemini API 키 설정 (1분)

1. https://aistudio.google.com/apikey 열기 → Google 로그인
2. **Create API key** → 키 복사
3. 앱 우측 상단 **설정** → 입력칸에 붙여넣기 → **키 저장** → **연결 테스트**
4. 탭 1의 **📷 가격표 스캔** → 카메라 촬영 또는 사진 선택 → 자동 채움 확인 → **할인상품 저장**

## 파일 구성

- `index.html` — 앱 본체 (단일 파일: HTML/CSS/JS)
- `manifest.webmanifest` — PWA 매니페스트
- `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` — 앱 아이콘
- `preview-home.png`, `preview-scan.png` — 390×844 다크 모드 환경에서 라이트 톤 고정 확인 스크린샷

## 로컬 미리보기

```bash
cd web-apps/costco-sourcing-web
python3 -m http.server 8080
# http://localhost:8080/
```

> 카메라(`getUserMedia`)는 HTTPS 또는 localhost에서만 동작합니다.
