## 0. URI란?

### URI(Uniform Resource Identifier)

```
// bad
회원 등록:     GET /create-member
회원 전체 조회: GET /read-member-list
회원 조회:     GET /read-member-by-id
회원 수정:     GET /update-member
회원 삭제:     GET /delete-member

// good
회원 등록:     POST /members
회원 전체 조회: GET /members
회원 조회:     GET /members/{id}
회원 수정:     PATCH /members/{id}
회원 삭제:     DELETE /members/{id}
```

**좋은 URI 설계**
- 리소스와 행위를 분리
- **리소스**: 회원
- **행위**: 조회, 등록, 삭제, 변경 등 (HTTP 메서드)
- 참고: 계층 구조상 상위를 컬렉션으로 보고 복수단어 사용 권장(member → members)


### API URI에서 리소스란?

**리소스의 의미는 뭘까?**
- 회원을 등록하고 수정하고 조회하는게 리소스가 아니다!
- 예) 미네랄을 캐라 → 미네랄이 리소스
- **회원이라는 개념 자체가 바로 리소스다.**

**리소스를 어떻게 식별하는게 좋을까?**
- 회원을 등록하고 수정하고 조회하는 것을 모두 배제
- **회원이라는 리소스만 식별하면 된다. → 회원 리소스를 URI에 매핑**


> **참고**  
Resource를 가져오는 `GET` 메소드는 `PathVariable`을 사용하고, **정렬(sort)이나 필터링**을 하는 경우 `QueryParam`을 사용하는 것이 옳은 방법이다.  
[[번역] Path Variable과 Query Parameter는 언제 사용해야 할까? | Integerous DevLog](https://www.notion.so/Path-Variable-Query-Parameter-Integerous-DevLog-5ff1322fac1b4200a998554ad0314800?pvs=21)
>

<hr>

## 1. URI에 API 을 표기한다

```
// good
api.example.com/v1/orders
www.example.com/api/v1/orders
order-api.example.com/v1/orders
order.example.com/api/v1/orders

// bad
www.example.com/v1/orders
order.example.com/v1/orders
```

API 임을 URI에서 표현되어야 한다.


## 2. URI에 버전을 표기한다

```
// good
api.example.com/v1/orders/{orderId}
www.example.com/api/v1/orders/{orderId}
```

운영 단계에서 `v1`을 사용하다 API 스펙이 바뀐 경우 `v2`로 바꿔준다.


## 3. Path에 리소스 ID는 가능한 1개만 사용한다

```
// good
/v1/orders/{orderId} - 특정 주문 조회
/v1/orders/{orderId}/courses - 특정 주문의 모든 강의 조회
/v1/courses/{courseId} - 특정 강의 조회

// bad
/v1/orders/{orderId}/courses/{courseId} - 특정 주문의 특정 강의 조회
```
찾고자 하는 리소스의 ID를 URI에 포함시킬때는 가능한 1개만 Path Variable 에 포함시킨다

## 4. URI는 kebab-case를 사용한다.
```
// good
api.example.com/this-is/a-nice/URI-name
www.example.com/api/v1/this-is/a-nice/URI-name

// bad
www.example.com/this_is/a_bad/URI_name 
www.example.com/ThisIs/aBad/URIName 
www.example.com/DO_NOT/EVER_DO/THIS 
www.example.com/this is/going 
```
단어와 단어를 구분할 때 `-` 사용

## 5. 테이블이 아닌 리소스가 중심이 되어야 한다

- API의 리소스가 테이블과 1:1로 매핑될 필요가 없다.
- 단순히 데이터베이스의 내부 구조를 반영하는 API를 만들면 안된다.
- 예를 들어 `구성원`을 조회할 때 테이블에서 `분류`테이블과 `팀` 테이블을 같이 조회하게 되지만, API는 `/members/{id}`로 표현된다.
- HTTP API를 데이터베이스의 추상화라고 생각하자.

## 6. 리소스는 복수형으로
```
// good
www.example.com/reviews
www.example.com/reviews/${reviewId}

// bad
www.example.com/review
www.example.com/review/${reviewId}
```

## 7. 복잡한 행위에는 동사를 URI에 포함시킨다
```
// good
POST /orders/{orderId}/cancel

// bad
POST /orders-cancel/{orderId}
```
CRUD 외 다양한 도메인 행위를 표현하기 위해 URI에 동사를 포함시키는 것을 용인한다.
단, 규칙없는 URI을 피하기 위해 `/리소스/{리소스ID}/행위` 의 템플릿을 따른다.

## 8. 일관성 유지하기

```
// good
POST /courses/:courseId/history
POST /mentorings/:mentoringId/history

// bad
POST /courses/:courseId/history
POST /mentorings/:mentoringId/record
```

예를 들어 '내역'을 `history` 로 하기로 했다면 내역에 대해서는 `history` 를 유지해야 한다.
어디는 `history`, 어디는 `record` 등으로 진행해서는 일관성이 떨어지고, 처음 API를 보는 사람마다 서로 다르게 해석할 수 있게 된다.