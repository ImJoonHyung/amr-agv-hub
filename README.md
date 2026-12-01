# AMR·AGV Research Hub

AMR·AGV 산업 뉴스, 논문, 기업, 표준, 행사를 정리하는 정적 사이트. GitHub Pages로 배포함.

## 구조

```
index.html            사이트 전체 (data/*.json을 읽어 그림)
data/
  news.json           뉴스 (기업소식·산업 동향)
  papers.json         논문
  companies.json      기업
  standards.json      표준·규격
  tools.json          오픈소스·벤치마크
  events.json         학회·전시
  reports.json        산업동향 리포트 목록
  meta.json           갱신일(updated), 갱신 기록(log)
files/reports/        리포트 PDF와 표지 이미지
files/covers/         뉴스 분류별 기본 썸네일 (표준·투자·도입·제품·국내·시장·전시·인수·제휴·조직·실적)
.nojekyll             Jekyll 처리 끄기
```

각 JSON은 객체 배열이고, 모든 항목에 고유한 `id`가 있음. 커밋하면 GitHub Pages가 자동으로 다시 배포함(보통 1~2분).

## 항목 추가 예시

**뉴스** (`data/news.json`에 객체 추가)

```json
{
  "id": "n-20261120-company-topic",
  "date": "2026-11-20",
  "section": "company",
  "title": "제목",
  "summary": "1~2문장 요약",
  "source": "매체명",
  "url": "https://원문",
  "tags": ["투자", "기업명"]
}
```

- `section`: `company`(기업소식) 또는 `industry`(산업 동향)
- `tags` 첫 원소가 머리말: 인수·투자·제품·도입·제휴·표준·시장·국내·전시
- 직접 쓴 기사는 `id`를 `u-`로 시작하고 `body`(본문)를 넣으면 사이트 안에서 읽힘
- 대표 이미지: `files/news/파일명.jpg`에 올리고 `"image": "files/news/파일명.jpg"`, `"imageCredit": "출처"` 추가
- `"lead": true`면 홈 헤드라인에 우선 노출

**리포트** (`files/reports/`에 PDF·표지 올리고 `data/reports.json`에 추가)

```json
{
  "id": "r-2026-q4",
  "title": "AMR 및 AGV 산업 동향 분석 보고서",
  "period": "2026년 4분기",
  "date": "2027-01-10",
  "summary": "요약",
  "file": "files/reports/AMR_AGV_2026_Q4.pdf",
  "cover": "files/reports/r-2026-q4-cover.jpg"
}
```

## 배포

1. 이 폴더 내용을 새 저장소(예: `amr-agv-hub`) 루트에 올림
2. Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `/ (root)`
3. 커스텀 도메인: DNS에 `CNAME  amr  →  <계정명>.github.io` 추가 후 Pages의 Custom domain에 `amr.<도메인>` 입력, `Enforce HTTPS` 체크

## 로컬 확인

```
python3 -m http.server 8000
# http://localhost:8000
```

`index.html`을 파일로 직접 열면 브라우저가 JSON 읽기를 막으므로 반드시 서버로 열 것.
