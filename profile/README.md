# Admin Agent

**프로필 한 번 → 받을 수 있는 정부 혜택을 찾고, 서류까지 준비하는 능동형 행정 비서**

행정 혁신 해커톤 MVP · 만 20~49세 · 취업 · 주거 · 교육 중심

> 코드 저장소(`hungry_front`, `hungry_back`)는 팀 전용 private입니다.

---

## 왜 만들었나

정부 혜택은 많은데, 정부24 · 복지로 · 고용24를 일일이 뒤져야 해서 **받을 수 있는 혜택을 놓치기 쉽습니다.**

| 기존 | Admin Agent |
|------|-------------|
| 사이트 여러 개 직접 검색 | 프로필 한 번으로 맞춤 추천 |
| 조건 직접 비교 | Rule Engine 3값 판별 (`MATCH` / `UNKNOWN` / `NO_MATCH`) |
| 서류·마감 직접 확인 | 체크리스트 · 신청서 초안 · 아침 브리핑 |
| 신청까지 막막함 | 준비 후 **공식 사이트에서 직접 신청** |

> 실제 제출 · 증명서 발급 · 본인인증은 하지 않습니다. 발견 → 준비 흐름에 집중한 시연용 MVP입니다.

---

## 시연 흐름

```text
프로필 입력
    → 맞춤 혜택 추천
    → 아침 브리핑 (신규 · 변경 · 마감)
    → 필요 서류 체크리스트
    → 신청서 초안 복사
    → 공식 신청 사이트
```

---

## 구성

| 구분 | 역할 | 스택 |
|------|------|------|
| Frontend | 대시보드 · 혜택 · 프로필 · 신청 준비 · Wiki | React 19 · Vite · Tailwind CSS 4 |
| Backend | 수집 · 자격 판별 · 추천 · 브리핑 · 초안 · 이메일 | Java 21 · Spring Boot 3.3 · PostgreSQL |

```text
[React] ── REST ──▶ [Spring Boot]
                       ├── Rule Engine (자격 3값 논리)
                       ├── Recommendation / Briefing / Draft
                       ├── Gov API Collector (gov24 + 복지)
                       └── Email (SendGrid)
                              │
                              ▼
                         PostgreSQL
```

---

## 핵심 기능

- **맞춤 추천** — 나이 · 지역 · 직업 · 소득 · 관심 카테고리 기반
- **Rule Engine** — LLM이 아닌 규칙으로 자격 판별, `NO_MATCH`는 추천에서 제외
- **아침 브리핑** — 신규 · 변경 · 마감 D-7/D-3/D-1 이벤트
- **서류 · 초안** — 체크리스트와 신청 사유 텍스트 초안 (복사 후 공식 사이트에서 사용)
- **이메일 브리핑** — 추천 상위 혜택 HTML 메일 발송
- **Wiki / AI 상담** — 공개 근거 기반 질의 (근거 부족 시 유보)

---

## 로컬 실행 (팀 멤버용)

**백엔드**

```bash
./mvnw spring-boot:run
# → http://localhost:8080
```

**프론트**

```bash
npm install
npm run dev
```

| 환경변수 | 용도 |
|----------|------|
| `VITE_API_BASE_URL` | 백엔드 주소 (기본 `http://localhost:8080`) |
| `VITE_USE_MOCK` | `true`면 프론트 mock으로 시연 |

공공 API 실패 시 백엔드는 fixture / snapshot으로 대체하고 `dataMode`를 표시합니다.

---

## 팀 · 해커톤

행정 혁신 해커톤 · 하루 시연용 MVP  
저장소 접근은 조직 멤버에게만 열려 있습니다.

| | GitHub | 역할 |
| :--- | :--- | :--- |
| <img src="https://github.com/ENERGYMACARON.png" width="36" height="36" alt="ENERGYMACARON"> | [ENERGYMACARON](https://github.com/ENERGYMACARON) | PM · Fullstack |
| <img src="https://github.com/otter1614.png" width="36" height="36" alt="otter1614"> | [otter1614](https://github.com/otter1614) | Backend · Rule Engine · LLM |
| <img src="https://github.com/heojvvoo.png" width="36" height="36" alt="heojvvoo"> | [heojvvoo](https://github.com/heojvvoo) | Frontend · 대시보드 · 프로필 |
| <img src="https://github.com/hyeon2314.png" width="36" height="36" alt="hyeon2314"> | [hyeon2314](https://github.com/hyeon2314) | Frontend · 혜택 · 신청 준비 |
| <img src="https://github.com/jungmin7844-hash.png" width="36" height="36" alt="jungmin7844-hash"> | [jungmin7844-hash](https://github.com/jungmin7844-hash) | Frontend · UI · AI 상담 |
