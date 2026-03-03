# 🚀 Developer Portfolio

Next.js (App Router)와 TypeScript를 사용해 제작 중인 개인 포트폴리오 사이트입니다.

## 🛠 Tech Stack

- **Framework:** [Next.js 15+](https://nextjs.org/) (App Router)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Deployment:** GitHub Actions (CI)

## 📁 Project Structure

```text
src/
├── app/          # Routing & Pages
├── components/   # Reusable UI Components (예정)
├── hooks/        # Custom React Hooks (예정)
└── lib/          # Utilities & Configs (예정)
```

## 🚀 Getting Started

### 1. 전제 조건
- Node.js 18.x 이상
- npm 또는 yarn

### 2. 설치 및 실행
```bash
# 의존성 설치
npm install

# 개발 서버 실행
npm run dev
```

## 📝 Workflow & Rules

- **Branching:** `feature/` 브랜치에서 작업 후 `main`으로 PR
- **Commit Message:** [Conventional Commits](https://www.conventionalcommits.org/) 준수
- **CI:** 모든 Push/PR은 GitHub Actions를 통해 빌드 성공 여부를 체크합니다.

## commit Message
- `feat:` 새로운 기능 추가
- `fix:` 버그 수정
- `docs:` 문서 수정
- `style:` 코드 스타일 수정
- `refactor:` 코드 리팩토링
- `test:` 테스트 코드 수정
- `chore:` 빌드 시스템 수정
