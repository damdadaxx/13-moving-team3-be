# 13-moving-team3-be

이사 소비자와 이사 전문가 매칭 서비스의 **백엔드 API** 서버다.
에이전트는 이 파일과 아래 스킬을 따른다. 컨벤션 원본은 `eslint.config.mjs`, `.prettierrc`, `commitlint.config.js`, `.github/` 템플릿이다.

## 스킬

작업이 아래에 해당하면 해당 `SKILL.md`를 먼저 읽는다. 스킬 자동 인식이 없는 도구도 파일을 직접 읽으면 된다.

| 작업                   | 파일                                 |
| ---------------------- | ------------------------------------ |
| API 추가·변경          | `.claude/skills/add-api/SKILL.md`    |
| DB 스키마·마이그레이션 | `.claude/skills/db-change/SKILL.md`  |
| 테스트 작성·수정       | `.claude/skills/write-test/SKILL.md` |
| 코드 리뷰              | `.claude/skills/review-be/SKILL.md`  |
| 커밋·PR·이슈 초안      | `.claude/skills/pr-draft/SKILL.md`   |

## 역할

- 코드 작성·수정·디버깅은 직접 한다.
- **커밋, PR, 이슈는 직접 만든다.** 요청받으면 메시지/본문만 작성하고 실행하지 않는다.
- 비밀값(`.env*`, 토큰, 비밀번호)을 커밋하거나 출력하지 않는다.

## 스택

Express 5 + TypeScript + Prisma 7 + PostgreSQL.
인증은 JWT(`express-jwt`, `jsonwebtoken`)와 Passport(Naver/Kakao/Google).
검증은 Zod, 문서는 Swagger, 개발 실행은 `tsx watch`.

필수 환경변수: `DATABASE_URL`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`.
추가 시 `.env` / `.env.development` / `.env.production`과 `.env.example`을 함께 맞춘다.

## 명령

```bash
npm run dev              # 개발 서버 (NODE_ENV=development)
npm run build            # tsc → dist/
npm run lint             # ESLint
npm run lint:fix
npm run format           # Prettier
npm run db:migrate       # prisma migrate dev (.env.development)
npm run db:studio
npm test                 # unit + integration (테스트 DB 필요)
npm run test:unit
```

스키마를 바꾸면 `prisma migrate`로 migration 파일을 만들고 커밋에 포함한다. `db push`는 로컬 실험용이다.

## 폴더

도메인 단위 모듈이다. 레이어별 플랫 폴더(`routes/`, `controllers/`)를 만들지 않는다.

```
src/
├── config/          # env.ts, swagger.ts
├── lib/             # prisma.ts (PrismaClient 싱글톤)
├── middlewares/     # errorHandler.ts, validation.ts
├── modules/{domain}/
│   ├── {domain}Route.ts
│   ├── {domain}Controller.ts   # 라우터의 각 API 요청을 핸들링하고 req, res를 처리. 서비스 레이어 호출 및 에러 처리를 담당.
│   ├── {domain}Service.ts      # 비즈니스 로직과 외부 서비스 연계. DB 작업은 repository에 위임.
│   ├── {entity}Repository.ts   # 테이블 단위 DB 접근. Prisma 쿼리는 여기서만 작성.
│   └── {domain}Schema.ts       # 요청 검증용 Zod 스키마와 z.infer 타입.
├── types/           # express.d.ts
├── utils/           # error.ts
├── app.ts           # 미들웨어·라우터. 라우터는 반드시 errorHandler 위
└── server.ts        # listen
prisma/schema.prisma
```

도메인: `auth`, `customer`, `mover`, `estimate`, `estimate-request`, `like`, `review`, `notification`, `chat`, `payment`.
채팅 메시지는 별도 Supabase DB를 `src/lib/supabase.ts`로 접근한다.
Prisma Client는 `src/generated/prisma`에 생성되며 git에 올리지 않는다. import는 `src/lib/prisma.ts`의 `prisma`만 쓴다.

## 네이밍

| 대상                   | 규칙                            | 예                                  |
| ---------------------- | ------------------------------- | ----------------------------------- |
| 변수·함수              | camelCase                       | `userId`, `findByEmail`, `isActive` |
| 클래스·타입·인터페이스 | PascalCase                      | `AppError`, `CreateMoverDto`        |
| 상수                   | SNAKE_CASE                      | `JWT_ACCESS_SECRET`                 |
| 파일                   | camelCase + 역할 접미사         | `authRoute.ts`, `errorHandler.ts`   |
| 폴더                   | 소문자                          | `modules/auth/`                     |
| Boolean                | `is` / `has` / `can` / `should` | `isActive`                          |

미사용 인자는 `_` 접두사 (`_next`). 약어는 피한다.

레이어는 이름 붙인 객체 하나로 내보낸다. 유틸은 named import.
`auth`, `like`, `mover`, `notification`, `review`는 기존 default export를 유지한다.

```ts
// authService.ts
export const authService = {
  signUp: async (data: CreateUserInput) => {
    // ...
  },
};
```

```ts
// authController.ts
import { authService } from './authService';
import { NotFoundError } from '../../utils/error';

authService.signUp(data);
```

컨트롤러는 req/res만, 비즈니스 로직은 서비스, DB 접근은 repository로 한다.
서비스에서 `throw new NotFoundError()`처럼 던진다. Express 5가 async reject를 `next(error)`로 넘기므로 컨트롤러에 try/catch를 두지 않는다.

## TypeScript

`tsconfig.json`은 `strict: true`다. 타입 에러를 무시하거나 `// @ts-ignore`를 쓰지 않는다.

| 대상                  | 규칙                                                          |
| --------------------- | ------------------------------------------------------------- |
| 객체 확장(Express 등) | `interface`                                                   |
| 유니온·별칭           | `type`                                                        |
| 요청 DTO              | Zod 스키마 + `z.infer<typeof schema>`                         |
| DB 모델               | Prisma Client 타입. 직접 미러링하지 않는다                    |
| `any`                 | 금지에 가깝다. 불가피하면 `unknown` 후 좁힌다                 |
| `catch`               | 직접 잡아야 할 때만. `error: unknown` → `instanceof`로 좁힌다 |

```ts
const createUserSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});
type CreateUserInput = z.infer<typeof createUserSchema>;
```

- Express 타입은 `@types/express`와 `src/types/express.d.ts`로 확장한다. `validatedData`를 `any`로 두지 말고, 쓰는 쪽에서 `z.infer`로 단언하거나 제네릭을 유지한다.
- Prisma 생성 타입(`src/generated/`)을 수정하지 않는다.
- 테스트·스펙·`src/generated`는 `tsc` 컴파일에서 제외되어 있다. 앱 코드는 `src/`만 넣고 `rootDir`를 깨지 않는다.

## 요청·응답

요청 검증은 `validate(schema, 'body' | 'query' | 'params')`.
성공 시 값은 `req.validatedData`에 들어간다 (`src/types/express.d.ts`).

에러는 `src/utils/error.ts`의 `AppError` 하위 클래스만 쓴다.

| 클래스                    | status | code                  |
| ------------------------- | ------ | --------------------- |
| `BadRequestError`         | 400    | `BAD_REQUEST`         |
| `UnauthorizedError`       | 401    | `UNAUTHORIZED`        |
| `ForbiddenError`          | 403    | `FORBIDDEN`           |
| `NotFoundError`           | 404    | `NOT_FOUND`           |
| `ConflictError`           | 409    | `CONFLICT`            |
| `ServiceUnavailableError` | 503    | `SERVICE_UNAVAILABLE` |

`errorHandler` 응답 형식(이미 구현됨). `code`는 status로 정해진다:

```json
{ "success": false, "error": { "code": "NOT_FOUND", "message": "..." } }
```

Zod 실패는 `code: "VALIDATION_ERROR"`, `message: "요청 값이 올바르지 않습니다."`에 `fields: [{ field, message }]`가 붙는다.
액세스 토큰 만료는 `code: "TOKEN_EXPIRED"`, 예상치 못한 에러는 500 `INTERNAL_ERROR`.

Zod 에러 문구는 한글 이름을 주어로 쓴다 (`별명은 2자 이상 입력해 주세요.`).
사용자가 입력하는 본문 필드는 문구를 직접 적고, 그 외는 `src/config/zod.ts`의 전역 기본 문구를 따른다.

성공 응답은 `{ "success": true, "data": ... }` 형식을 따른다.

라우터는 `app.ts`에서 `errorHandler` **위에** 등록한다.

## 코딩 스타일

Prettier (`.prettierrc`): `semi`, `singleQuote`, `tabWidth: 2`, `printWidth: 80`, `trailingComma: es5`, `arrowParens: always`, `endOfLine: lf`.

ESLint (`eslint.config.mjs`):

- `var` 금지, 재할당 없으면 `const`
- `console`은 warn. 디버그 `console.log`는 남기지 않는다
- 미사용 변수 금지 (`_` 예외)
- `any`는 warn. 가능하면 구체 타입

공유가 필요한 코드만 주석을 단다.

```ts
/*=================================================
주석 제목
=================================================*/
/*
@ 가이드
- 설명
@ 주의사항
- 조건
*/
```

## Git / PR / 이슈

브랜치: `main`(프로덕션) ← `dev`(개발) ← `feat/{이슈번호}-{기능명}` 또는 `fix/{이슈번호}-{기능명}`.
예: `feat/1-auth-login`.

- `feat/*` → `dev`: Squash and Merge
- `dev` → `main`: Merge Commit
- 작업 전 `origin/dev` rebase. 이미 올린 PR을 rebase한 뒤에는 `--force-with-lease` (에이전트는 강제 푸시하지 않는다)

커밋 메시지 (`commitlint.config.js`):

```
feat|fix|style|test|docs|chore|refactor: 설명
```

예: `feat: 사용자 로그인 API 추가`

PR 제목: `[FEAT] 로그인 API 구현` / `[FIX] 리프레시 토큰 만료 오류 수정`
본문은 `.github/PULL_REQUEST_TEMPLATE.md`를 따른다. 관련 이슈는 `resolve #번호`.

이슈 제목 접두사와 라벨:

| 접두사                        | 라벨       | 용도                   |
| ----------------------------- | ---------- | ---------------------- |
| `[BE][FEAT]`                  | feature    | 새 API/기능            |
| `[BE][BUG]`                   | bug        | 오동작                 |
| `[BE][DISCUSS]` / `[DISCUSS]` | discussion | 구현 전 결정           |
| `[REFACTOR]`                  | refactor   | 동작 유지, 구조만 변경 |
| `[CHORE]`                     | chore      | 설정·문서·의존성       |

양식은 `.github/ISSUE_TEMPLATE/`을 따른다. 작업 시작 전 이슈를 먼저 둔다.

## Prisma

- 스키마: `prisma/schema.prisma`. 삭제는 hard-delete, `@updatedAt`으로 수정 여부 판단.
- 설정: `prisma7.config.ts`. Prisma 7은 `@prisma/adapter-pg`가 필요하다.
- 생성물(`src/generated/`)을 직접 수정하지 않는다.

## 하지 말 것

- `src/generated/`, `node_modules/`, `dist/`, `prisma/migrations/*.sql` 수동 편집
- 라우터를 `errorHandler` 아래에 등록
- 레이어를 건너뛰어 라우터에서 Prisma를 직접 호출 (컨트롤러/서비스가 생기면)
- 커밋·PR·이슈·push를 에이전트가 실행
- 루트 `.env`(운영 DB 가능)를 대상으로 `npx prisma` 직접 실행
- 하드코딩된 시크릿
