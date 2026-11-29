---
title: AI가 짜 준 SQL 300줄, 운영 DB에 돌리기 전에 한 줄씩 읽어 봤다
previewText: 블로그 분류를 갈아엎느라 운영 DB에 돌릴 SQL이 생겼다. 모르는 문법이 절반이라 한 줄씩 뜯어봤고, 그러고도 운영에서 두 번 멈췄다.
type: dev
category: SQL & RDBMS
tags: [bumang.xyz, Troubleshooting]
readPermission: null
thumbnailUrl: null
imageIdea: 돋보기를 든 사람이 바닥까지 늘어진 SQL 두루마리를 한 줄씩 짚어 가는 그림. 두루마리 맨 끝에는 아직 누르지 않은 커다란 COMMIT 버튼이 있다
---

블로그 카테고리 탭의 분류가 엄밀하지도, 직관적이지도 않아서 손보기로 했다.
카테고리 29개를 16개로 줄이고, 글 82편을 새 칸으로 옮기는 작업이다.

코드는 배포하면 끝이었지만, 운영 DB에 있는 글은 직접 옮겨야 했다.
Claude Code가 그 일을 하는 SQL을 짜 줬는데, 길이가 300줄이었다.

훑어보니 모르는 문법이 절반이었다.
`DO $$`, `SELECT ... INTO`, `ON COMMIT DROP`, `string_agg`...
운영 DB에 모르는 쿼리를 돌릴 순 없으니 한 줄씩 뜯어보기로 했다.


## 검사로 시작해서 검사로 끝난다
먼저 큰 흐름부터 봤다.

| 단계 | 하는 일 |
|---|---|
| 0 | 전제 확인. 예상과 다르면 멈춘다 |
| 1~2 | 그룹·카테고리. 기존 행은 이름만 바꿔 이어 쓰고, 모자란 건 새로 만든다 |
| 3 | 글 82편을 새 카테고리로 옮긴다 |
| 4~5 | 옛 카테고리와 태그를 지우고, 글-태그 연결을 새로 깐다 |
| 6 | 개수와 빈칸을 다시 세고, 틀리면 멈춘다 |

맨 위에 `BEGIN;`이 있고, 맨 아래에 `COMMIT;`이 없다.
트랜잭션을 연 채로 끝까지 돌리고, 결과를 내 눈으로 본 뒤 직접 COMMIT하라는 뜻이다.
이상하면 `ROLLBACK;` 한 줄로 전부 없던 일이 된다.


## IF를 쓰려면 DO 블록이 필요하다
0단계부터 낯선 모양이 나왔다.

```sql
DO $$
DECLARE
  n int;
BEGIN
  SELECT count(*) INTO n
  FROM (VALUES (1, 'Life'), (2, 'Project'), /* … */ (7, 'Infra & Tooling')) AS v(id, label)
  JOIN group_entity g ON g.id = v.id AND g.label = v.label;
  IF n <> 7 THEN
    RAISE EXCEPTION '그룹이 예상과 다릅니다 (일치 %/7).', n;
  END IF;
END $$;
```

`DO $$ ... $$`는 한 번 쓰고 버리는 이름 없는 함수다.
`$$`는 긴 문자열을 감싸는 따옴표일 뿐이다.

이걸 쓰는 건 PostgreSQL의 일반 SQL 문장에 `IF` 문이 없어서다.
값을 고르는 `CASE`는 있지만, 그건 조건에 따라 값을 고를 뿐이다.
"틀리면 실행을 멈춰라"처럼 흐름을 가르는 `IF`는 이 블록 안에서만 쓸 수 있다.
(SQL Server는 스크립트에서 바로 `IF`를 쓸 수 있다고 한다.)

`RAISE EXCEPTION`은 에러를 던진다.
메시지의 `%` 자리에는 뒤에 준 값이 들어간다.

그럼 `SELECT ... INTO n`은 뭘까?
조회 결과를 변수 `n`에 담는 대입문이다.
JS로 치면 `n = await db.query(...)`쯤 된다.

재밌는 건 같은 모양이 블록 밖에서는 전혀 다른 뜻이라는 점이다.
일반 SQL에서 `SELECT * INTO backup FROM post`를 치면,
`backup`이라는 표가 새로 생긴다.
헷갈리기 딱 좋다.


## VALUES는 즉석에서 만드는 표였다
`VALUES`는 `INSERT`에서만 쓰는 줄 알았다.
그런데 여기서는 `FROM` 뒤에 표처럼 놓여 있었다.

`VALUES`는 값을 직접 적어서 그 자리에서 표를 만든다.
`AS v(id, label)`로 이름을 붙이면 진짜 표처럼 JOIN할 수 있다.
PostgreSQL 15에서는 이 별칭을 빼면 에러고, 16부터는 생략할 수 있다고 한다.

위 검사는 이 즉석 표를 실제 그룹 표와 붙인다.
번호와 이름이 둘 다 같은 행만 붙으니, 7개가 다 붙어야 통과다.

이 검사가 왜 필요할까?
이 스크립트는 기존 행의 번호를 살리고 이름만 바꿔 쓴다.
번호가 엉뚱한 행을 가리키면 엉뚱한 행의 이름이 바뀐다.
한 번 돌고 나면 이름이 이미 바뀌어 있으니, 두 번 실행해도 여기서 멈춘다.

즉석 표는 고치는 쪽에서 더 빛났다.

```sql
UPDATE category_entity AS c
SET label = v.label, slug = v.slug, "order" = v.ord, "groupId" = g.id
FROM (VALUES
  (11, 'JavaScript & TypeScript', 'javascript-typescript', 'frontend', 1),
  (12, 'React & Web',             'react-web',             'frontend', 2)
) AS v(id, label, slug, group_slug, ord)
JOIN group_entity g ON g.slug = v.group_slug
WHERE c.id = v.id;
```

`UPDATE ... FROM`은 다른 표와 맞춰 보면서 고치는 PostgreSQL 문법이다.
`WHERE c.id = v.id`로 짝을 짓고, 짝이 맞은 행을 `v`의 값으로 덮어쓴다.
`UPDATE ... WHERE id = 11`을 열 번 쓰는 대신,
데이터는 표로 두고 로직은 한 번만 쓴 셈이다.

조심할 것도 두 가지 있었다.
`SET`의 왼쪽에는 `c.`를 붙이면 안 된다. 고칠 표는 이미 정해져 있으니까.
그리고 `WHERE`를 빼면 모든 행이 아무 행과나 짝지어져 같은 값으로 덮일 수 있다.


## 번호를 모르는 행은 slug로 찾는다
위 쿼리에는 JOIN이 하나 더 있다.
그룹을 번호가 아니라 `'frontend'` 같은 slug로 적고, 그룹 표에서 번호를 찾아온다.

이유는 새로 만드는 `Database` 그룹 때문이다.
INSERT하기 전에는 몇 번이 될지 모른다.
그래서 새 카테고리도 이렇게 넣는다.

```sql
INSERT INTO category_entity (label, slug, "order", "groupId")
SELECT v.label, v.slug, v.ord, g.id
FROM (VALUES ('Payments', 'payments', 'backend', 2)) AS v(label, slug, group_slug, ord)
JOIN group_entity g ON g.slug = v.group_slug;
```

`INSERT ... SELECT`는 값을 바로 넣지 않고 조회 결과를 넣는다.
그래야 중간에 JOIN으로 번호를 구할 수 있다.

그 바로 앞에는 이런 줄이 있었다.

```sql
UPDATE category_entity SET "order" = "order" + 1000;
```

카테고리는 (그룹, 순서) 조합이 겹치면 안 된다.
그런데 PostgreSQL은 이 제약을 행 하나를 고칠 때마다 검사한다.
순서를 다시 매기다가 아직 안 비킨 행과 잠깐 겹치는 순간 에러가 난다.
그래서 전부 1000 뒤로 비켜 놓고 시작한다.

`"order"`에 따옴표가 붙은 건 `ORDER BY`의 예약어라서다.
`"deletedAt"`도 따옴표가 없으면 PostgreSQL이 소문자로 바꿔 읽어서 칸을 못 찾는다.


## string_agg라는 칸은 없었다
글을 옮기기 전에, 빠진 글이 없는지 확인하는 블록이 있다.

```sql
SELECT string_agg(p.id::text, ', ' ORDER BY p.id) INTO ids
FROM post_entity p
WHERE p."deletedAt" IS NULL
  AND NOT EXISTS (SELECT 1 FROM post_category_map m WHERE m.post_id = p.id);
IF ids IS NOT NULL THEN
  RAISE EXCEPTION '매핑에 없는 글이 있습니다: %', ids;
END IF;
```

처음엔 `string_agg`라는 칸이 어디 있나 찾았다.
그런 칸은 없다. `count(*)`처럼 PostgreSQL에 들어 있는 집계 함수다.
`SELECT` 뒤에는 칸 이름만 오는 게 아니라 계산식이 온다.

`string_agg`는 여러 행을 문자열 하나로 이어 붙인다.
`88`, `129`, `131` 세 행이 `"88, 129, 131"` 한 줄이 된다.
JS의 `ids.join(', ')`과 같다.

`NOT EXISTS`는 바깥의 글을 한 편씩 들고 매핑 표를 찾아본다.
괄호 안의 `p.id`가 바깥 글의 번호라, 18번 글이면 "post_id가 18인 행이 있나?"를 묻는다.
`SELECT 1`의 1은 아무 의미 없다. 행이 있는지만 본다.

제일 마음에 든 건 마지막 두 줄이다.
걸러진 글이 하나도 없으면 `string_agg`는 NULL을 돌려준다.
NULL이 아니면 빠진 글이 있다는 뜻이고, 그 번호들을 에러 메시지에 실어 한 번에 보여 준다.

분류를 정리한 뒤에 새 글을 하나 썼다고 해 보자.
그 글은 옮겨지지 않고 옛 카테고리에 남았다가, 카테고리가 지워지며 갈 곳을 잃는다.
이 블록이 그 사고를 미리 막는다.


## 임시 표는 커밋하면 사라진다
위에서 찾아본 `post_category_map`은 진짜 테이블이 아니다.

```sql
CREATE TEMP TABLE post_category_map (
  post_id int PRIMARY KEY,
  category_slug text NOT NULL
) ON COMMIT DROP;
```

`TEMP TABLE`은 지금 접속에서만 보이는 임시 표다.
`ON COMMIT DROP`이라 트랜잭션이 끝나면 지워지고, ROLLBACK이면 만든 일 자체가 취소된다.
`post_id`가 기본키라서, 한 글을 두 번 적는 실수도 여기서 걸린다.

그럼 그냥 `VALUES`로 쓰면 되지 않나?
`VALUES`로 만든 표는 문장 하나가 끝나면 사라진다.
매핑은 빠진 글 검사와 실제 이동에 두 번 써야 해서 임시 표로 만든 것이다.

함정도 하나 있다.
`BEGIN` 없이 자동 커밋 모드로 돌리면 문장 하나하나가 각자의 트랜잭션이 된다.
그러면 표를 만들자마자 커밋되며 지워지고, 바로 다음 INSERT가 "그런 표 없다"며 실패한다.


## 검사 쿼리에 숨은 요령 두 가지
마지막 단계는 결과를 다시 세는 검사다.
그중 한 줄이 재밌었다.

```sql
WHERE (g.slug = 'life') <> (p.type = 'life')
```

비교 결과(참/거짓) 두 개를 다시 비교한다.
"Life 그룹인가"와 "글 종류가 life인가"가 서로 다르면 잘못 옮겨진 글이다.

눈으로 확인하는 조회에도 요령이 있었다.

```sql
LEFT JOIN post_entity p ON p."categoryId" = c.id AND p."deletedAt" IS NULL
```

지운 글을 빼는 조건을 `WHERE`가 아니라 `ON`에 넣었다.
`WHERE`에 두면 글이 0편인 카테고리 줄까지 걸러진다.
그 줄은 글 쪽 칸이 전부 NULL이라서다. 그러면 LEFT JOIN을 쓴 의미가 없다.


(삽화 자리)
## 그러고도 운영에서 두 번 멈췄다
백업을 뜨고 운영 DB에 돌렸다.
그리고 에러가 났다.

```text
ERROR: duplicate key value violates unique constraint "PK_d074114199e1996b57b04ac77ba"
Detail: Key (id)=(7) already exists.
```

새 `Database` 그룹을 넣는 줄이었다.
`SERIAL` 칸은 시퀀스라는 카운터에서 다음 번호를 받는다.
그런데 그룹이 7번까지 있는데도 운영 DB의 시퀀스는 6에 멈춰 있었다.

로컬 리허설에서는 왜 안 났을까?
리허설 데이터는 번호를 직접 넣은 뒤, 시퀀스를 최대 번호로 맞춰 뒀다.
**리허설 DB가 운영 DB보다 깨끗했던 것이다.**
INSERT 앞에 `setval`로 시퀀스를 실제 최대 번호에 맞추는 블록을 넣었다.

다행히 반영된 건 없었다.
뒤이어 문장마다 `current transaction is aborted`가 찍혔다.
첫 에러로 트랜잭션이 깨졌다는 뜻이고, 이 상태에선 COMMIT을 쳐도 ROLLBACK된다.

그 사이 연결을 다시 맺고 예전 파일로 돌려 본 드라이런은 통과했다.
첫 실패가 7번을 써 버려서 이번엔 8번을 받은 것이다.
시퀀스는 ROLLBACK해도 되돌아가지 않는다.

문제는 그 드라이런을 COMMIT도 ROLLBACK도 안 하고 열어 둔 것이었다.
고친 파일로 다시 돌리자 이번엔 0단계에서 멈췄다.

```text
ERROR: 그룹이 예상과 다릅니다 (일치 4/7). 이미 실행했거나 분류가 바뀌었습니다.
```

순간 철렁했지만 운영 API를 보니 그룹은 옛날 그대로였다.
새 파일이 열려 있던 드라이런 트랜잭션 안에 이어서 실행된 것이다.
그 안에서는 앞 실행이 바꾼 이름이 보이니 4개만 일치했다.

두 번 실행을 막으려던 0단계 검사가 정확히 제 일을 했다.
열린 트랜잭션에서 `BEGIN`을 또 보내면 새로 열지 않는다는 것도 이번에 알았다.
`there is already a transaction in progress` 경고만 남기고 이어서 실행한다.

ROLLBACK으로 접속을 비우고 다시 돌린 뒤, 결과를 확인하고 COMMIT했다.


## 정리
운영 블로그는 이제 그룹 8개, 카테고리 16개, 태그 7개다.

이번 SQL에서 가져갈 건 문법보다 짜임새다.
먼저 검사하고, 데이터는 즉석 표로 로직과 떼어 놓고, 마지막에 다시 센다.
그리고 COMMIT은 사람이 한다.

300줄을 한 줄씩 읽는 데 꽤 걸렸다.
그래도 읽고 나서 돌렸기에, 에러가 났을 때 어디서 왜 멈췄는지 바로 알아볼 수 있었다.
