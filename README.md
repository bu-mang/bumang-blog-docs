# bumang-blog-docs

[bumang.xyz](https://bumang.xyz) 개인 블로그의 **글 원고와 기획 노트**를 두는 레포.

실제 애플리케이션 코드는 별도의 두 레포에 있고, 이 레포에는 글 초안 · 글쓰기 가이드 · 두 레포에 걸친 결정 기록만 있다. 스킬 · 훅 같은 작업 도구는 [bumang-workspace](https://github.com/bu-mang/bumang-workspace)에 있다.

## 구성

```
bumang-blog/
├── bumang-blog-front/     # (별도 레포) 웹 프론트엔드 — .gitignore 처리
├── bumang-blog-backend/   # (별도 레포) REST API — .gitignore 처리
├── CLAUDE.md              # 에이전트/기여 가이드 (루트 컨텍스트)
├── PLANNING.md            # 기획과 결정 기록 (프론트 · 백엔드에 걸친 것)
├── BLOG_GUIDE.md          # 블로그 글 작성 톤앤매너 가이드
├── blog-references/       # 실제 발행 글 샘플 (톤앤매너 레퍼런스)
└── drafts/                # 글 초안 작업 공간
```

> ⚠️ `bumang-blog-front/`, `bumang-blog-backend/`는 **각각 독립된 git 레포**다. 이 레포는 두 디렉토리를 `.gitignore`로 제외하며, 코드 변경은 해당 레포 안에서 따로 커밋·push한다.

## 애플리케이션 레포

| 레포 | 역할 | 스택 | 개발 포트 |
|---|---|---|---|
| [bumang-blog-front](https://github.com/bu-mang/bumang-blog-front) | 웹 프론트 | Next.js 14 · React 18 | 4000 |
| [bumang-blog-backend](https://github.com/bu-mang/bumang-blog-backend) | REST API | NestJS 10 · PostgreSQL · TypeORM | 4001 |

각 레포의 상세 가이드는 해당 디렉토리의 `CLAUDE.md`를 참고한다.

## 배포

- **front / backend**: 각 레포 `main` push → GitHub Actions(`docker-publish.yml`)가 EC2(`ap-northeast-2`)에 Docker로 자동 배포. 프로덕션 도메인 `bumang.xyz` / API `api.bumang.xyz`.
- **이 레포**: CI 없음. push해도 배포가 돌지 않는다.

## 블로그 글 작성

코드가 아니라 글 콘텐츠 작업은 [BLOG_GUIDE.md](BLOG_GUIDE.md)를 먼저 읽고, [blog-references/](blog-references/)의 실제 글로 톤앤매너(평어체 '-다', 원인·결과의 풍부한 서술)를 맞춘다. 초안은 워크스페이스의 `/write-blog-post` 스킬로 만든다.

## 컨벤션

- 코드/문서/커밋 메시지는 **한국어** 기본.
- 커밋은 [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`).
