---
name: db-change
description: 무빙 백엔드의 DB 구조를 바꿀 때 사용한다. Prisma 스키마·마이그레이션(메인 DB)과 Supabase SQL(채팅 DB) 절차, 운영 DB를 건드리지 않기 위한 규칙.
---

# DB 변경

## 안전 규칙 (먼저 읽기)

- **루트 `.env`의 `DATABASE_URL`은 운영 DB를 가리킬 수 있다.** `npx prisma ...`를 직접 실행하지 않고 `npm run db:*`(`.env.development` 사용)를 쓴다.
- `db:migrate:deploy`(운영 적용), `db:reset`(데이터 삭제), `db:push`는 사용자가 명시적으로 요청하지 않으면 실행하지 않는다.
- 실행 전에 대상 DB가 어디인지 사용자에게 확인받는다. 접속 문자열은 출력하지 않는다.

## 어느 DB인가

|             | 메인 DB                | 채팅 DB (Supabase)          |
| ----------- | ---------------------- | --------------------------- |
| 원본        | `prisma/schema.prisma` | `supabase/migrations/*.sql` |
| 앱에서 접근 | `src/lib/prisma.ts`    | `src/lib/supabase.ts`       |

## 메인 DB

1. `prisma/schema.prisma` 수정. 삭제는 hard-delete, 수정 여부는 `@updatedAt`.
2. 기존 행에 영향이 있는지 확인한다. 필수 컬럼 추가는 `@default`나 nullable이 필요하고, 컬럼 이름 변경은 삭제+추가로 생성돼 데이터가 사라진다.
3. `npm run db:migrate -- --name <설명>`
4. 생성된 SQL을 읽고 `DROP`이 있으면 사용자에게 알린다. SQL은 손으로 고치지 않는다.
5. `npx prisma generate --config prisma7.config.ts` (`src/generated/`는 git에 없다)
6. 영향받는 repository, `prisma/seed.ts`, `test/fixtures.ts`, Swagger를 갱신한다.
7. `npm run build` → `npm test`
8. `schema.prisma`와 `prisma/migrations/` 새 폴더를 함께 커밋 대상으로 안내한다.

## 채팅 DB

`prisma/schema.chat.prisma`는 읽기 전용 사본이다. 손으로 고치지 않는다.

1. `supabase/migrations/000N_설명.sql`을 새로 만든다. 기존 파일은 수정하지 않는다.
2. 사용자가 Supabase SQL Editor에서 실행한다.
3. `npm run db:chat:pull`로 사본을 갱신하고, 지워진 파일 상단 주석을 되살린다.
