## CI에 들어가야하는 작업 리스팅

의존성 설치 및 lockfile 검증
- pnpm install --frozen-lockfile

lint
- pnpm run lint

빌드
- pnpm run build

테스트
- pnpm vitest run
- pnpm playwright test

테스트 커버리지 검사
- pnpm run test:coverage

Storybook 정적 빌드
- pnpm run build-storybook

Chromatic
- npx chromatic --project-token= 토큰
- 토큰은 따로 전달드리겠습니당