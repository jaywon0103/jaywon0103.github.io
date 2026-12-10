# 이재원의 보안 기록

버그바운티, CTF, 공부 기록을 올리는 GitHub Pages 블로그입니다. GitHub Pages의 Jekyll 빌드를 사용합니다.

## 글 올리기

1. `_drafts/post-template.md`를 복사해 `_posts/YYYY-MM-DD-english-slug.md`로 저장합니다.
2. 제목, 요약, `category`를 수정합니다. 분류는 `bug-bounty`, `ctf`, `study` 중 하나입니다.
3. 본문을 Markdown으로 작성하고 `main` 브랜치에 올립니다. GitHub Pages가 자동으로 목록과 글 페이지를 만듭니다.

공개 전 취약점, 인증 정보, 타인의 개인정보는 글에 넣지 마세요.

## 로컬 미리보기

Ruby 3.3과 Bundler가 설치된 환경에서:

```bash
export PATH="/opt/homebrew/opt/ruby@3.3/bin:/opt/homebrew/lib/ruby/gems/3.3.0/bin:$PATH"
bundle install
bundle exec ruby bin/jekyll serve
```

브라우저에서 `http://127.0.0.1:4000`을 열면 됩니다.

## 배포

계정 이름이 `jaywon0103`인 경우 저장소 이름을 `jaywon0103.github.io`로 만들고, GitHub 저장소 **Settings → Pages → Build and deployment**에서 **Deploy from a branch**, `main`, `/ (root)`를 선택합니다. 다른 저장소나 계정에 배포할 경우 `_config.yml`의 `url`과 `baseurl`, `_layouts/default.html`의 GitHub 링크를 해당 주소로 바꿉니다.
