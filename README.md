# Claude Context Engineering Template

> 최적의 작업 효율을 달성하기 위한 완전한 Claude Code 컨텍스트 엔지니어링 템플릿

## 🎯 특징

- **Explore-Planning-Execute (EPE) 워크플로우**: 체계적인 3단계 개발 프로세스
- **PRP (Product Requirements Prompt)**: AI를 위한 구조화된 요구사항 문서
- **서브 에이전트 시스템**: 특화된 AI 에이전트로 효율적인 작업 분담
- **GitHub Actions 자동화**: @claude 멘션만으로 자동 구현
- **컨텍스트 최적화**: 토큰 사용 최소화 및 성능 극대화

## 📦 빠른 시작

### 1. 저장소 생성 및 클론

```bash
# 이 템플릿을 사용해 새 저장소 생성
# 또는 기존 프로젝트에 통합

git clone <your-repo>
cd <your-repo>
```

### 2. Claude Code 설치

```bash
# Claude Code 설치
npm install -g @anthropic-ai/claude-code

# 인증
claude
# 브라우저에서 로그인 후 코드 입력
```

### 3. GitHub Actions 설정

```bash
# Claude Code에서 실행
claude
> /install-github-app

# 또는 수동 설정:
# 1. https://github.com/apps/claude 설치
# 2. Repository Settings → Secrets → ANTHROPIC_API_KEY 추가
```

### 4. 프로젝트 커스터마이징

```bash
# CLAUDE.md 수정 - 프로젝트 규칙 정의
vim CLAUDE.md

# 기술 스택, 코딩 표준, 아키텍처 등 설정
```

## 🏗️ 프로젝트 구조

```
.
├── README.md                          # 이 파일
├── CLAUDE.md                          # 프로젝트 전역 규칙
├── .github/
│   ├── workflows/
│   │   ├── claude-pr-review.yml      # PR 자동 리뷰
│   │   ├── claude-implement.yml       # Issue → PR 자동 생성
│   │   ├── claude-test-gen.yml       # 테스트 자동 생성
│   │   └── claude-docs-sync.yml      # 문서 자동 동기화
│   └── ISSUE_TEMPLATE/
│       └── feature-request.md        # AI 구현용 Issue 템플릿
├── .claude/
│   ├── commands/
│   │   ├── generate-prp.md           # PRP 생성 명령어
│   │   ├── execute-prp.md            # PRP 실행 명령어
│   │   └── context-check.md          # 컨텍스트 분석 명령어
│   ├── agents/
│   │   ├── researcher.md             # 연구 전문 에이전트
│   │   ├── planner.md                # 계획 전문 에이전트
│   │   ├── tester.md                 # 테스트 작성 에이전트
│   │   ├── reviewer.md               # 코드 리뷰 에이전트
│   │   └── api-planner.md            # API 통합 전문 에이전트
│   └── settings.json                 # Claude Code 설정
├── PRPs/
│   ├── templates/
│   │   └── prp_base.md               # 기본 PRP 템플릿
│   └── README.md                     # PRP 가이드
├── examples/
│   └── README.md                     # 코드 예제 모음
├── docs/
│   ├── knowledge/                    # 기술 지식 베이스
│   │   └── README.md
│   └── workflows/                    # 워크플로우 가이드
│       └── epe-workflow.md
└── INITIAL.md                        # 기능 요청 템플릿
```

## 🚀 사용법

### Explore-Planning-Execute 워크플로우

#### 1️⃣ EXPLORE (탐색)

```bash
# INITIAL.md 작성
vim INITIAL.md

# 내용:
# - 구현할 기능 설명
# - 참고할 예제 파일
# - 관련 문서 링크
# - 주의사항 (gotchas)
```

**INITIAL.md 예시:**
```markdown
## FEATURE: JWT 인증 시스템
사용자 로그인/로그아웃, 토큰 갱신 기능

## EXAMPLES:
- examples/auth/jwt_basic.py
- examples/auth/refresh_token.py

## DOCUMENTATION:
- https://jwt.io/introduction/

## GOTCHAS:
⚠️ RS256 알고리즘 필수
⚠️ Refresh token은 httpOnly 쿠키에 저장
```

#### 2️⃣ PLANNING (계획)

```bash
claude

# PRP 생성
> /generate-prp INITIAL.md

# 생성된 PRP 검토 및 수정
> vim PRPs/jwt-auth.md

# 계획 모드로 계획 검증
> --mode plan
> "PRPs/jwt-auth.md를 기반으로 구현 계획을 세워줘"
```

#### 3️⃣ EXECUTE (실행)

```bash
# PRP 실행
> /execute-prp PRPs/jwt-auth.md

# 또는 GitHub Issue로 자동화
# 1. Issue 생성 (label: claude-implement)
# 2. GitHub Actions 자동 실행
# 3. PR 자동 생성
```

### GitHub Actions 자동화

#### PR 리뷰
```bash
# PR에 코멘트
@claude 이 PR을 리뷰해줘
@claude 보안 취약점을 체크해줘
@claude src/auth/ 폴더만 리뷰해줘
```

#### Issue 자동 구현
```bash
# GitHub Issue 생성
Title: JWT 인증 구현
Label: claude-implement
Description: [INITIAL.md 형식으로 작성]

# GitHub Actions가 자동으로:
# 1. 코드 구현
# 2. 테스트 작성
# 3. PR 생성
```

#### 테스트 자동 생성
```bash
# PR 생성시 자동으로 누락된 테스트 생성
# src/ 폴더의 변경사항 감지
# tests/ 폴더에 테스트 자동 추가
```

#### 문서 자동 동기화
```bash
# 매일 자정 자동 실행
# 지난 24시간의 코드 변경사항을 문서에 반영
# "docs: automated updates" PR 생성 또는 업데이트
```

## 📚 컴포넌트 가이드

### CLAUDE.md
프로젝트의 모든 규칙과 컨텍스트를 정의합니다.
- 기술 스택
- 코딩 표준
- 아키텍처 패턴
- 금지 사항

### PRP (Product Requirements Prompt)
AI를 위한 상세한 구현 가이드입니다.
- System Context Layer
- 목표 및 성공 기준
- 필요한 모든 컨텍스트
- 단계별 구현 계획
- 검증 루프

### 서브 에이전트
특화된 작업을 수행하는 AI 에이전트입니다.
- **Researcher**: 문서 조사 및 정보 수집
- **Planner**: 구현 계획 수립
- **Tester**: 테스트 코드 작성
- **Reviewer**: 코드 리뷰 및 보안 검사
- **API Planner**: API 통합 전문

## 💡 베스트 프랙티스

### ✅ DO

1. **작은 단위로 커밋**
   - Phase별로 커밋
   - 명확한 커밋 메시지

2. **컨텍스트 관리**
   - 정기적으로 `/compact` 실행
   - 불필요한 MCP 서버 비활성화
   - `/context`로 토큰 사용량 모니터링

3. **예제 제공**
   - examples/ 폴더에 참고 코드 추가
   - 실제 동작하는 예제 유지

4. **문서화**
   - CLAUDE.md 최신 상태 유지
   - PRP에 충분한 컨텍스트 제공

### ❌ DON'T

1. **한 번에 너무 많이 변경하지 않기**
   - 단일 단계는 5개 파일 미만

2. **자동 compact에 의존하지 않기**
   - 수동으로 전략적 시점에 compact

3. **계획 없이 구현하지 않기**
   - 항상 Plan Mode로 검증

4. **테스트 건너뛰지 않기**
   - TDD 방식으로 개발

## 🔧 고급 기능

### 커스텀 명령어
```bash
# .claude/commands/에 명령어 추가
# 예: /my-command

claude
> /my-command argument
```

### 지식 베이스 구축
```bash
# docs/knowledge/에 기술 문서 추가
# Deep Research로 전문 지식 문서화
# Claude가 참조하여 정확도 향상
```

### 병렬 리뷰
```bash
# 여러 관점에서 동시 리뷰
# - 보안 리뷰
# - 성능 리뷰
# - 아키텍처 리뷰
```

## 📊 성과 측정

### 추적할 지표
- 주간 PR 수
- 첫 패스 성공률
- 테스트 커버리지
- 리뷰 사이클 시간
- 토큰 사용량
- 개발 시간 절감

## 🤝 기여

이 템플릿을 개선하고 싶으시다면:
1. Fork
2. Feature branch 생성
3. 변경사항 커밋
4. PR 생성

## 📄 라이선스

MIT License

## 🔗 참고 자료

- [Claude Code 공식 문서](https://docs.claude.com/en/docs/claude-code)
- [Anthropic Context Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [GitHub Actions 문서](https://docs.github.com/actions)

---

**시작할 준비 되셨나요?**

```bash
# 1. CLAUDE.md 수정
# 2. INITIAL.md 작성
# 3. /generate-prp INITIAL.md
# 4. /execute-prp PRPs/your-feature.md
```

Happy Coding! 🚀
