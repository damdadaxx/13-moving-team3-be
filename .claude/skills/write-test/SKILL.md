---
name: write-test
description: 무빙 백엔드에서 Jest 단위·통합 테스트를 작성하거나 실패하는 테스트를 고칠 때 사용한다.
---

# 테스트 작성

| 종류        | 위치                                | 검증 대상                           |
| ----------- | ----------------------------------- | ----------------------------------- |
| unit        | `test/unit/{domain}Service.test.ts` | 서비스 분기. DB 없이 `jest.mock`    |
| integration | `test/integration/{domain}.test.ts` | Supertest로 route부터 테스트 DB까지 |

## 실행

```bash
npm run test:unit
npm run test:db            # 최초 1회: 테스트용 Postgres 컨테이너 (5433). 이후에는 docker start moving-test-db
npm run test:integration
npm run test:coverage
```

통합 테스트는 `localhost`의 `*_test` DB에서만 돈다. 이 안전장치(`test/assertTestDatabase.ts`)를 완화하지 않는다.

## 단위 테스트

```ts
jest.mock('../../src/modules/like/likeRepository');
const findLike = jest.mocked(likeRepository.findLike);

beforeEach(() => jest.clearAllMocks());
```

- 에러는 `rejects.toBeInstanceOf(ForbiddenError)`로 확인하고, 이후 DB 호출이 없었는지도 확인한다.
- Redis, 외부 API(`tossClient` 등)는 mock 한다.

## 통합 테스트

```ts
beforeEach(resetDatabase);
afterAll(() => prisma.$disconnect());

const agent = await loginAs(await createCustomer());
await agent.post('/likes').send({ moverId }).expect(201);
```

데이터는 `test/fixtures.ts`의 `createCustomer`, `createMover`, `createEstimateRequest`로 만든다.

## 무엇을 검증하나

성공 1개와, 해당하는 것: 비로그인 401, 다른 역할·남의 데이터 403, 없는 id 404, 잘못된 입력 400, 중복·상태 충돌.
테스트 이름은 한글로 동작을 적는다 (`기사님 계정은 찜할 수 없다 (403)`).

실패하면 원인을 먼저 찾는다. 통과시키려고 기대값을 바꾸거나 `skip` 하지 않는다.
