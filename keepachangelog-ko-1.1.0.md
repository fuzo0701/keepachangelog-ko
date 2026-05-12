# Keep a Changelog (한글, 1.1.0 번역)

> 영문 원문: https://keepachangelog.com/en/1.1.0/
> 본 문서는 1.1.0 시점의 한글 번역. 본 repo 외 사용자 본인 github 에 게시 의도의 임시 위치 (mydocs/_inbox/).
> License: 영문 원문은 MIT (저자 Olivier Lacan). 본 한글 번역도 동일 라이선스 답습 권장.

친구들이 git log 를 changelog 에 그냥 덤프하게 두지 마세요.

**Version 1.1.0**

---

## changelog 가 무엇인가?

changelog 는 프로젝트의 각 버전에서 주목할 만한 변경 사항을 큐레이트된, 시간 순서로 정리한 목록을 담은 파일이다.

## 왜 changelog 를 유지해야 하는가?

사용자와 기여자가 프로젝트의 각 릴리스 (또는 버전) 사이에 주목할 만한 변경 사항이 정확히 무엇이었는지 더 쉽게 확인할 수 있도록 하기 위함이다.

## 누구에게 changelog 가 필요한가?

사람이다. 소비자든 개발자든, 소프트웨어의 최종 사용자는 그 소프트웨어에 무엇이 들어있는지 신경 쓰는 인간이다. 소프트웨어가 변경될 때 사람들은 그 이유와 방식을 알고 싶어한다.

---

## 좋은 changelog 를 만드는 방법

### 지도 원칙 (Guiding Principles)

- changelog 는 **사람**을 위한 것이지, 기계를 위한 것이 아니다.
- 모든 단일 버전에 대해 항목이 있어야 한다.
- 같은 종류의 변경 사항은 그룹화되어야 한다.
- 버전과 섹션은 링크 가능해야 한다.
- 최신 버전이 먼저 온다.
- 각 버전의 출시일이 표시된다.
- Semantic Versioning 을 따르는지 여부를 명시한다.

### 변경 사항 종류 (Types of Changes)

- `Added` — 새 기능.
- `Changed` — 기존 기능의 변경.
- `Deprecated` — 곧 제거될 기능.
- `Removed` — 이제 제거된 기능.
- `Fixed` — 버그 수정.
- `Security` — 취약점 관련.

### 유지보수 부담 줄이기

상단에 `Unreleased` 섹션을 유지해서 예정된 변경 사항을 추적하라.

이는 두 가지 목적을 가진다:

- 사람들이 다가오는 릴리스에서 어떤 변경 사항을 기대할 수 있는지 확인 가능.
- 릴리스 시점에 `Unreleased` 섹션의 변경 사항을 새 릴리스 버전 섹션으로 옮길 수 있음.

---

## 나쁜 관행 (Bad Practices)

### Commit Log Diff 사용

commit log diff 를 changelog 로 사용하는 것은 나쁜 생각이다 — noise 가 가득하다.

차이의 의식: commit 의 목적은 소스 코드의 진화 단계를 문서화하는 것 이지만, changelog 항목의 목적은 종종 여러 commit 에 걸친 주목할 만한 차이를 문서화하여 최종 사용자에게 명확하게 전달하는 것 이다.

### Deprecation 무시

사용자는 버전 간 업그레이드 전에 breaking change 를 명확히 이해할 수 있어야 한다. deprecation, 제거, breaking change 의 문서화는 필수다.

### 혼란스러운 날짜 형식

지역별 날짜 형식은 전 세계적으로 다양하며, 모두에게 직관적으로 느껴지는 사람 친화적 날짜 형식을 찾기는 종종 어렵다.

권장 형식은 **ISO 8601 (YYYY-MM-DD)** 이다 — 가장 큰 단위부터 가장 작은 단위로 진행되며 모호성이 없기 때문이다.

### 일관성 없는 변경 사항

일부 변경 사항만 언급하는 changelog 는 changelog 가 없는 것만큼 위험할 수 있다. 일관성은 신뢰성을 보여주고 changelog 를 권위 있는 출처로 자리매김하게 한다.

---

## 자주 묻는 질문 (FAQ)

### 표준 changelog 형식이 있는가?

보편적인 표준은 없다. 단 GNU 가 일부 스타일 가이드를 제공한다. 본 프로젝트는 커뮤니티 모범 사례에 기반한 더 나은 changelog 컨벤션을 목표로 한다.

### changelog 파일 이름은 무엇으로 해야 하는가?

`CHANGELOG.md` 로 명명하라. 일부 프로젝트는 `HISTORY`, `NEWS`, `RELEASES` 를 사용한다.

대문자 파일명의 가시성이 사용자가 changelog 정보를 일관되게 찾는 데 도움이 된다.

### GitHub Releases 는 어떤가?

GitHub Releases 는 장점도 있지만 제한도 있다. GitHub Releases 는 GitHub 의 맥락 안에서만 사용자에게 표시될 수 있는 비-이식성 (non-portable) changelog 를 만든다.

추가로, 표준 대문자 파일 (README, CONTRIBUTING) 과 비교한 발견 가능성 (discoverability) 이슈가 남아 있고, 인터페이스가 릴리스 간의 commit log 링크를 제공하지 않는다.

### changelog 를 자동으로 파싱할 수 있는가?

어렵다 — 사람들이 매우 다른 형식과 파일 이름을 따르기 때문이다.

[Vandamme](https://github.com/tech-angels/vandamme) 은 Gemnasium 팀이 만든 Ruby gem 으로, 많은 (전부는 아닌) 오픈소스 changelog 를 파싱한다.

### Yanked (회수된) 릴리스는 어떻게 하는가?

Yanked 릴리스는 심각한 버그나 보안 이슈 때문에 철회된 버전이다. 다음과 같이 형식화하라:

`## [0.0.5] - 2014-12-13 [YANKED]`

`[YANKED]` 태그는 의도적으로 큰 표기다. 사람들이 알아채는 것이 중요하기 때문이다.

### changelog 를 다시 쓸 일이 있는가?

있다. 개선은 항상 가능하며, 잊혀진 breaking change 가 발견되면 갱신이 필요하다. 정기적 유지보수는 문서의 신뢰성을 강화한다.

### 어떻게 기여할 수 있는가?

본 문서는 **진리**가 아니다 — 저자의 신중하게 고려된 의견이며, 수집한 정보와 예시이다.

커뮤니티의 논의를 통한 합의를 가치 있게 여긴다. GitHub 을 통한 기여를 환영한다.

---

## 프로젝트 정보

저자는 The Changelog 팟캐스트 (Episode 127) 에서 changelog 의 중요성에 대해 논의했다.

**License:** MIT
**Created & Maintained by:** Olivier Lacan
**Designed by:** Tyler Fortune

---

## changelog 의 변경 사항 기록

### [Unreleased]

**Added:**
- v1.1 브라질 포르투갈어 번역
- v1.1 독일어 번역
- v1.1 스페인어 번역
- v1.1 이탈리아어 번역
- v1.1 폴란드어 번역
- v1.1 우크라이나어 번역

**Changed:**
- 각 언어 버전 템플릿에서 frontmatter title & description 사용
- 깨진 OpenGraph 이미지를 적절한 크기의 Keep a Changelog 이미지로 교체
- 언어에 적절한 공유를 위한 OpenGraph title & description 수정

**Removed:**
- 0.3.0 에서 프로젝트 설명 뒤에 표시되던 trademark 기호

### [1.1.1] - 2023-03-05

**Added:**
- 아랍어 번역
- v1.1 프랑스어 번역
- v1.1 네덜란드어 번역
- v1.1 러시아어 번역
- v1.1 일본어 번역
- v1.1 노르웨이어 (Bokmål) 번역
- v1.1 터키어 번역
- 각 언어에 대해 사용 가능한 가장 최신 버전을 기본값으로
- 사용 가능한 번역 개수 표시 (출시 시점 26개)
- 모든 링크를 `/data/links.json` 으로 중앙화

**Fixed:**
- 프랑스어, 인도네시아어, 페르시아어, 러시아어, 스웨덴어, 중국어 번역 개선
- 네덜란드어 번역의 foldout 메뉴
- 변경 사항 끝의 누락된 마침표
- 1.1 페이지의 누락된 로고
- 비-최신 버전 번역에 대한 안내 표시
- 다양한 깨진 링크, 페이지 버전, 들여쓰기

**Changed:**
- 의존성 업그레이드: Ruby 3.2.1, Middleman 등

**Removed:**
- 사용되지 않는 normalize.css 파일
- 각 번역 파일의 동일한 링크
- 영어 버전의 중복 index 파일

### [1.1.0] - 2019-02-15

**Added:**
- 덴마크어 번역
- 조지아어 번역
- Bad Practices 의 changelog inconsistency 섹션

**Fixed:**
- 이탈리아어 번역
- 인도네시아어 번역

### [1.0.0] - 2017-06-20

**Added:**
- 새 시각적 정체성
- 버전 내비게이션
- 이전 버전에서 최신 릴리스 버전으로의 링크
- "왜 changelog 를 유지해야 하는가?" 섹션
- "누구에게 changelog 가 필요한가?" 섹션
- "changelog 를 어떻게 만들어야 하는가?" 섹션
- "자주 묻는 질문" 섹션
- "지도 원칙" 하위 섹션
- 간체 및 정체 중국어 번역
- 독일어, 이탈리아어, 스웨덴어, 터키어, 프랑스어, 브라질 포르투갈어, 폴란드어, 러시아어, 체코어, 슬로바키아어, 한국어, 크로아티아어, 페르시아어 번역

**Changed:**
- "change log" 보다 "changelog" 사용
- 현재 영어 버전 0.3.0 기준의 버전 관리 시작
- "What makes unicorns cry?" 섹션 다시 쓰기
- "Ignoring Deprecations" 하위 섹션 다시 쓰기
- "Commit log diffs" 하위 섹션 개선
- 관련 섹션 병합
- 여러 언어 번역의 오타 수정
- 다양한 번역의 문구 개선

**Removed:**
- "changelog" vs "CHANGELOG" 에 대한 섹션

### [0.3.0] - 2015-12-03

**Added:**
- 러시아어 번역
- 브라질 포르투갈어 번역
- 스페인어 번역

### [0.2.0] - 2015-10-06

**Changed:**
- "open source" 의 배타적 언급 제거

### [0.1.0] - 2015-10-06

**Added:**
- "changelog 를 다시 쓸 일이 있는가?" 답변

**Changed:**
- commit log 에 대한 반대 논거 개선
- Semantic Versioning 의 올바른 준수 시작

### [0.0.8] - 2015-02-17

**Changed:**
- README 예시의 연도 일치 갱신
- 날짜 형식 관련 영국인 (Brits) 만 놀리는 부분 중단

**Fixed:**
- 최근 README 변경의 오타 수정
- 오래된 unreleased diff 링크 갱신

### [0.0.7] - 2015-02-16

**Added:**
- 날짜 형식이 ISO 8601 임을 링크 + 명확화

**Changed:**
- "표준 change log 형식이 있는가?" 섹션 명확화

**Fixed:**
- 태그 비교 URL 의 Markdown 링크 수정

### [0.0.6] - 2014-12-12

**Added:**
- "yanked" 릴리스에 대한 README 섹션

### [0.0.5] - 2014-08-09

**Added:**
- 릴리스 헤더에 버전 태그의 Markdown 링크
- 미출시 변경 사항을 모으는 Unreleased 섹션

### [0.0.4] - 2014-08-09

**Added:**
- 파일과 함수의 차이에 대한 더 나은 설명

**Changed:**
- "CHANGELOG" 대신 "change log" 로 지칭

**Removed:**
- CHANGELOG 의 빈 섹션

### [0.0.3] - 2014-08-09

**Added:**
- The Changelog 팟캐스트 언급하는 "왜 신경 써야 하는가?" 섹션

### [0.0.2] - 2014-07-10

**Added:**
- 권장되는 역시간순 릴리스 순서에 대한 설명

### [0.0.1] - 2014-05-31

**Added:**
- 진화하는 예시로서의 CHANGELOG 파일
- GitHub Pages 커스텀 도메인을 위한 CNAME 파일
- 일반적인 changelog 질문에 대한 답변을 담은 README
- 좋은 예시와 기본 가이드라인
- 반례 (Counter-examples) 섹션

---

## 번역 노트

본 한글 번역의 의식:
- 영문 원문 (https://keepachangelog.com/en/1.1.0/) 기준 1.1.0 시점.
- 기술 용어 (changelog, commit, Semantic Versioning 등) 는 원문 보존.
- 번역자 의식적 결정 시 의역.
- 본 한글 번역은 영문 원문의 MIT 라이선스 답습 권장 — 본인 github 게시 시 영문 원문 + 라이선스 출처 명시.

## 사용자 본인 github 게시 가이드 (참고)

본 한글 번역을 본인 github 에 올려 사용할 때 권장 단계:
1. 영문 원문 출처 명시 (README / front matter).
2. MIT 라이선스 텍스트 포함 (원문 답습).
3. 본 한글 번역 markdown 의 hosting URL (예: `https://<user>.github.io/keepachangelog-ko/1.1.0/`) 결정.
4. 본 openclosing repo 의 CHANGELOG.md 의 한글 링크 (`https://keepachangelog.com/ko/1.1.0/`) 를 본인 github URL 로 갱신 (별 stage carry).
