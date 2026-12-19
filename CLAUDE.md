# CLAUDE.md

이 파일은 Claude Code(claude.ai/code)가 이 저장소의 코드를 다룰 때 참고할 지침을 제공합니다.

## 개요

이 저장소는 GitHub Pages에서 호스팅되는 개인 Jekyll 블로그 `lkwa201.github.io`입니다. minimal-mistakes를
포크한 원격 테마(`_config.yml`의 `remote_theme: ldk-hub/minimal-mistakes`)를 사용하며, 테마는 GitHub Pages가
빌드 시점에 가져옵니다. 따라서 이 저장소에는 테마 gem, `Gemfile`, `package.json`이 포함되어 있지 않습니다.
콘텐츠는 대부분 한국어로 작성합니다.

## 빌드 / 로컬 개발

저장소에 Gemfile이나 로컬 툴체인이 없으므로, 프로젝트에 정의된 빌드/린트/테스트 명령도 없습니다.
로컬에서 미리 보려면 Ruby와 Bundler, 그리고 직접 만든 Gemfile(저장소에는 없음)이 필요합니다.

```
bundle init
bundle add jekyll github-pages
bundle exec jekyll serve
```

테마를 `remote_theme`으로 불러오므로, 기본 브랜치에 푸시하면 GitHub Pages가 자동으로 빌드하고 배포합니다.
일반적인 콘텐츠 변경이라면 로컬에서 실행할 CI/빌드 단계는 없습니다.

## 아키텍처

레이아웃/인클루드/데이터를 분리하는 표준 Jekyll 구조이며, 실제 사이트 콘텐츠는 `_posts`와 `_pages`에 있습니다.

- `_config.yml` — 사이트 설정의 단일 기준(single source of truth)입니다. 테마/스킨, 작성자/소셜 링크,
  댓글(Disqus, shortname `ldk-hub`), 검색(Lunr, 전체 본문), 분석 도구, 컬렉션/퍼머링크를 설정하며,
  모든 포스트와 페이지에 `layout: single`, `author_profile: true`, `comments: true` 등을 적용하는
  `defaults:` 블록도 포함합니다. "X 페이지가 어떻게 보이는가"에 대한 답은 대부분 이 파일과 해당 레이아웃에
  있습니다.
- `_layouts/` — 페이지의 뼈대(`single.html`, `home.html`, `archive.html`, `splash.html`, `tags.html`,
  `categories.html`, `search.html` 등)입니다. 포스트/페이지별로 front matter의 `layout:`으로 선택합니다.
- `_includes/` — 레이아웃을 구성하는 부분 템플릿(masthead, footer, author-profile, comments, toc, seo,
  소셜 공유, paginator 등)입니다. 제공자별 하위 폴더인 `comments-providers/`와 `analytics-providers/`도
  포함합니다.
- `_sass/` + `assets/css/main.scss` — 스타일입니다. `main.scss`는 테마 스킨
  (`minimal-mistakes/skins/<site.minimal_mistakes_skin>`)과 핵심 partial, 그다음 Google Font를 import하기만
  합니다. 스킨/partial을 커스텀으로 재정의할 때는 `_sass/minimal-mistakes/`에 둡니다.
- `_data/navigation.yml` — 상단 내비게이션 메뉴 항목(`title`/`url`로 이루어진 `main:` 목록)입니다.
- `_pages/about.md` — 유일한 독립 페이지(`/about/`)로, 작성자 소개입니다.
- `_posts/*.md` — 블로그 포스트입니다. 파일명 규칙은 `YYYY-MM-DD-slug.md`이며, 한국어 개발 학습 노트/기록
  (Java, JPA/ORM, Spring, MSA, Kafka, DevOps/K8s, 알고리즘, CS 기초, 서평 등)을 담고 있습니다. 새 포스트도
  같은 파일명/front matter 패턴을 따르고 `_config.yml`의 `_posts` 기본값을 상속받아야 합니다(`layout`,
  `author_profile`, `comments` 등을 front matter에 반복할 필요가 없습니다).
- `index.html` — `layout: home` front matter만 있습니다. 실제 홈 화면 내용은 테마의 `home.html` 레이아웃과
  포스트 목록에서 나옵니다.

## 콘텐츠 작성 규칙

- `_config.yml`의 기본값이 `_posts` 아래 모든 파일의 `layout`, `author_profile`, `read_time`, `comments`,
  `share`, `related`를 처리하므로 포스트의 front matter는 최소한으로 유지합니다. 포스트마다 해당 페이지에만
  필요한 필드(`title`, `excerpt`, `categories`, `tags`, `toc` 등)만 설정합니다.
- `_pages/about.md`에는 `permalink`, `title`, `excerpt`, `search`, `toc`, `last_modified_at`을 명시적으로
  설정합니다. 페이지에는 `layout: single` / `classes: wide` / `author_profile: true` 외에 포스트용 기본값이
  적용되지 않기 때문입니다.
