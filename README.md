# swpark0413.github.io

Sewon Park 개인 홈페이지. 빌드 과정 없는 정적 사이트로, `main`에 push하면 1분 안에 https://swpark0413.github.io 에 반영됩니다.

## 내용 수정하기

디자인(`index.html`)은 건드리지 않고 `data/` 폴더의 파일만 고치면 됩니다. GitHub 웹에서 파일을 열고 연필 아이콘(Edit)을 눌러 수정한 뒤 Commit하면 됩니다.

| 파일 | 내용 |
|---|---|
| `data/news.json` | 첫 페이지 News (최신 4개 표시) |
| `data/research.json` | Research 탭 분야별 소개 (제목, 요약, 대표 수식 `equation`, 본문 문단, 관련 논문 id) |
| `data/publications.json` | 논문 목록 |
| `data/teaching.json` | 강의 목록 |
| `data/syllabus/*.md` | 강의계획서 (Markdown) |
| `data/students.json` | 현재 구성원 / 졸업생 |
| `data/profile.json` | 이메일, CV 링크, Scholar·ORCID·GitHub 링크 |
| `data/bib/*.bib` | 논문별 BibTeX |

첫 페이지의 석사·인턴 모집 문구는 `index.html`의 `class="recruit"` 부분에 있습니다.

JSON에서 항목 사이에는 쉼표가 필요하고, 마지막 항목 뒤에는 쉼표가 없어야 합니다.

### 공지 추가 (`data/news.json`)

```json
{"date": "2027-03", "title": "Welcome new interns", "body": "짧은 설명", "link": "https://..."}
```

`date`는 `2027-03` 또는 `2027-03-15`. `"pinned": true`를 넣으면 맨 위에 고정됩니다. `link`는 생략 가능.

### 논문 추가 (`data/publications.json`)

```json
{
 "id": "jasa2027",
 "title": "Paper title",
 "authors": "Sewon Park, Coauthor Name",
 "venue": "Journal of the American Statistical Association",
 "year": 2027,
 "type": "journal",
 "area": "bayes",
 "featured": true,
 "links": {"PDF": "https://...", "Code": "https://github.com/..."},
 "abstract": "...",
 "bib": "data/bib/jasa2027.bib"
}
```

- `type`: `journal`, `conference`, `preprint` 중 하나 (섹션이 나뉨)
- `area`: `bayes` 또는 `dl` (필터 버튼)
- `featured: true`인 논문 중 최신 3편이 첫 페이지 Selected publications에 나옵니다.
- 저자 이름 `Sewon Park`, `Sewon Park*`, `Sewon Park†`은 자동으로 굵게 표시됩니다.
- `bib`를 쓰려면 `data/bib/`에 같은 이름의 `.bib` 파일을 올리세요.

### 강의 추가 (`data/teaching.json`)

```json
{"title": "Course", "korean": "강의명", "level": "Undergraduate", "terms": ["Spring 2027"], "tags": ["R"], "description": "한두 문장", "syllabus": "data/syllabus/course.md", "links": {"Slides": "https://..."}}
```

`syllabus`에 Markdown 파일을 지정하면 "View syllabus" 버튼이 생깁니다. 없으면 `""`.

### 학생 추가 (`data/students.json`)

```json
{
  "current": [
    {"name": "Jiwoo Kim", "korean": "김지우", "program": "M.S.", "since": "2026", "topic": "Bayesian envelope models", "photo": "assets/students/jiwoo.jpg"}
  ],
  "alumni": [
    {"name": "Name", "program": "M.S.", "years": "2025–2027", "thesis": "Thesis title", "now": "Company or school"}
  ]
}
```

`photo`는 선택. 없으면 이니셜 원이 표시됩니다.

### Research 수식 (`data/research.json`)

본문 안에서는 `$...$`로 LaTeX 수식을 쓰고, `equation` 필드에는 `$` 없이 디스플레이 수식을 씁니다. JSON 안에서는 백슬래시를 두 번 써야 합니다 (예: `"$\\mathcal{S}_{Y\\mid X}$"`). KaTeX로 렌더링됩니다.

## CV 자동 반영 (Overleaf)

1. Overleaf CV 프로젝트를 GitHub 저장소(예: `swpark0413/cv`)와 연결 (Overleaf Menu → GitHub).
2. `cv-template/.github/workflows/build-cv.yml`을 그 CV 저장소의 같은 경로에 넣고, `MAIN_TEX`를 실제 메인 파일 이름으로 바꿉니다. `res.cls`도 저장소에 있어야 합니다.
3. `data/profile.json`의 `cv_url`을 `https://github.com/swpark0413/cv/releases/download/latest/cv.pdf`로 바꿉니다.

이후 Overleaf에서 "Push to GitHub"를 누르면 1~2분 뒤 홈페이지의 CV 버튼이 최신 PDF를 가리킵니다. (`cv-template/` 폴더는 이 홈페이지 저장소에는 필요 없으니 옮긴 뒤 지워도 됩니다.)

## 처음 한 번만: GitHub Pages 설정

저장소 Settings → Pages → Source를 **GitHub Actions**로 둡니다 (기존 Hugo 배포와 같은 설정). 배포는 `.github/workflows/pages.yml`이 합니다.
