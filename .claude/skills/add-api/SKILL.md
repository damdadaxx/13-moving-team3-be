---
name: add-api
description: 무빙 백엔드에 API 엔드포인트를 추가하거나 요청·응답을 바꿀 때 사용한다. route → schema → controller → service → repository → Swagger → .http → 테스트까지 빠짐없이 작업한다.
---

# API 추가·변경

공통 규칙(네이밍, 에러 클래스, 응답 형식)은 `AGENTS.md`를 따른다. 여기는 작업 순서와 재사용할 것만 적는다.

## 시작 전

- 대상 모듈의 파일을 먼저 읽고 그 모듈의 스타일을 따른다. `auth`, `like`, `mover`, `notification`, `review`는 default export, 나머지는 `export const xxxService`다. 새 모듈은 named export.
- 새 모듈의 기준 예시는 `src/modules/payment/`.

## 순서

1. **Schema** `{domain}Schema.ts`: Zod 스키마 + `z.infer` 타입. 에러 문구는 한글.
2. **Repository** `{entity}Repository.ts`: Prisma 쿼리는 여기에만. 필요한 필드만 `select`.
3. **Service**: 역할·소유권 검사와 비즈니스 규칙. `AppError` 하위 클래스를 던진다.
4. **Controller**: req에서 값을 꺼내 서비스를 부르고 `{ success: true, data }`로 응답. try/catch 없음.
5. **Route**: `authenticate` → `validate` → controller 순서. 새 라우터는 `app.ts`의 `errorHandler` 위에 등록.
6. **Swagger** `src/docs/{domain}Swagger.ts`: `@openapi` 주석. 인증은 `cookieAuth`, 에러는 `ErrorResponse`. 낼 수 있는 status를 모두 적는다.
7. **`http/{domain}.http`**: 호출 예시 추가.
8. **테스트**: `write-test` 스킬.
9. `npm run lint` → `npm run build` → `npm test`.

## 새로 만들지 말고 재사용

| 필요한 것               | 위치                                                                   |
| ----------------------- | ---------------------------------------------------------------------- |
| 로그인 검사 / 고객 전용 | `authenticate`, `requireCustomer` (`middlewares/authenticate.ts`)      |
| 로그인 사용자 id        | `getUserId(req)` (`utils/authUser.ts`)                                 |
| 커서 페이지네이션       | `buildCursorArgs`, `paginateByCursor` (`utils/cursorPagination.ts`)    |
| `size`, `page` 검증     | `pageSizeSchema()`, `pageNumberSchema()` (`utils/paginationSchema.ts`) |
| 공개 GET 캐시           | `cacheResponse(ttl)` (`middlewares/cache.ts`)                          |

## 함정

- `cacheResponse`는 `authenticate`가 붙은 라우트에 쓰지 않는다. 캐시 키에 사용자 정보가 없어 남의 응답이 나간다.
- `validate()`는 결과를 `req.validatedData` 하나에 덮어쓴다. params와 body를 둘 다 검증하면 앞의 값이 사라진다. `paymentController.createPayment`처럼 body는 컨트롤러에서 `schema.parse(req.body)` 한다.
- 커서 정렬에는 `{ id: 'desc' }`를 마지막에 넣는다. 정렬값이 같으면 항목이 빠지거나 겹친다.
- 가격은 DB에서 `BigInt`다. 계산할 때는 `Number()`로 바꾼다.
- `/me` 같은 고정 경로는 `/:id`보다 위에 둔다.
