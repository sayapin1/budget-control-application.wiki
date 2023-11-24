# API 목록

|   Title   | Method  | Path                       | Authorization |
|:---------:|:-------:|:--------------------------:|:-------------:|
| 사용자 회원가입  | `POST`  | `/auth/sign-up`           |       X       |
|  사용자 로그인  | `POST`  | `/auth/sign-in`              |       X       |
| 예산 확인 |  `GET`  | `/budget/setting`                   |       O       |
| 예산 설정 |  `POST`  | `/budget/setting`              |       O       |
| 예산 수정 |  `PATCH`  | `/budget/setting/:budgetId`              |       O       |
|  예산 추천 | `GET` | `/budget/recommendation`  |       O       |
|  지출 생성   | `POST` | `/expense/record` |       O       |
|  지출 수정   | `PATCH` | `/expense/record/:expenseId` |       O       |
|  지출 읽기(상세)   | `GET` | `/expense/record/:expenseId` |       O       |
|  지출 읽기(목록)   | `GET` | `/expense/record` |       O       |
|  지출 삭제   | `DELETE` | `/expense/record/:expenseId` |       O       |
|  오늘 지출 추천   | `GET` | `/expense/recommendation` |       O       |
|  오늘 지출 안내   | `GET` | `/expense/dailyGuide` |       O       |
|  지출 통계   |  `GET`  | `/expense/statistics`              |       O       |

# 개요

- 로그인 성공 이후의 `모든 API 요청`에는 Cookie 헤더로 `JWT`을 포함해서 요청합니다.

## 응답 형식

### 성공

- 데이터가 여러 개인 경우

```json
{
  "message": "성공 메세지",
  "data": [
    {},
    {}
  ]
}
```

- 데이터가 한 개인 경우

```json
{
  "message": "성공 메세지",
  "data": {}
}
```

- 데이터가 없을 경우

```json
{
  "message": "성공 메세지"
}
```

### 실패(예시)

```json
{
  "message": "실패 메세지",
  "error": "Conflict",
  "statusCode": 409
}
```

<br>

# 사용자

## 사용자 회원가입

- 사용자 ID, 비밀번호, 비밀번호 확인을 입력 받은 후 `회원가입`을 진행합니다.

### URL

```
POST /auth/sign-up
```

### Request Body

| Name            |  Type  | Description | Required |
|:---------------:|:------:|:-----------:|:--------:|
| username        | string | 사용자 ID      |    O     |
| password        | string | 사용자 비밀번호    |    O     |
| confirmPassword | string | 사용자 비밀번호 확인 |    O     |

### Success Response

```
HTTP/1.1 201 Created
Content-Type: application/json
{
  "message": "회원가입 성공",
  "data": "testUsername"
}
```

### Fail Response

- 이미 존재하는 `username`일 경우

```
HTTP/1.1 409 Conflict
Content-Type: application/json
{
  "message": "creator10은 이미 존재하는 계정입니다.",
  "error": "Conflict",
  "statusCode": 409
}
```


- `password`가 10자 미만일 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": [
    "비밀번호는 10자 이상이여야 합니다."
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

- `password`를 숫자, 문자, 특수문자 중 2가지 미만을 사용했을 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": "비밀번호는 숫자, 문자, 특수문자 중 2가지 이상을 포함해야하 합니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- `password`에 3회 이상 연속되는 문자 사용하는 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": "비밀번호는 3회 이상 연속되는 문자 사용은 불가능합니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- `password`와 `confirmPassword`이 일치하지 않을 경우

```
HTTP/1.1 409 Conflict
Content-Type: application/json
{
  "message": "비밀번호와 비밀번호 확인이 일치하지 않습니다.",
  "error": "Conflict",
  "statusCode": 409
}
```


## 사용자 로그인

- 사용자 ID, 비밀번호를 통해 `JWT` 토큰을 발급받은 후 `로그인`한다.

### URL

```http request
POST /auth/sign-in
```

### Request Body

| Name     |  Type  | Description | Required |
|:--------:|:------:|:-----------:|:--------:|
| username | string | 사용자 ID      |    O     |
| password | string | 사용자 비밀번호    |    O     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  message: '로그인 성공',
  data: {
    "id": 1
    "username": "team_e"
  }
}
```

### Fail Response

- `password`가 일치하지 않은 경우

```
HTTP/1.1 401 Unauthorized
Content-Type: application/json
{
  "message": "비밀번호가 일치하지 않습니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

- 존재하지 않는 `username`일 경우

```
HTTP/1.1 401 Unauthorized
Content-Type: application/json
{
  "message": "존재하지 않는 계정입니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

# 예산 설정 및 설계

## 예산 확인

- 사용자가 설정한 해당 월의 `예산`을 반환합니다.
- 쿼리 파라미터를 통해 `연도`와 `월` 정보를 보냅니다.

### URL

```http request
GET /budget/setting
```

### Query Parameters

| Name      | Description | Required |
|:---------:|:-----------:|:--------:|
| year   |    연도        |    O     |
| month      | 월      |    O     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "예산 가져오기 성공",
  "data": {
    "id": 5,
    "month": "2023-11",
    "food": 200000,
    "hobby": 100000,
    "shopping": 50000,
    "saving": 200000,
    "etc": 30000,
    "total": 580000
  }
}
```

### Fail Response

- **`사용자`가 지정한 `해당 월`의 예산이 없음**

```
HTTP/1.1 404 NOT FOUND
Content-Type: application/json
{
  "message": "지정한 예산이 없습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

## 예산 설정

- 해당 기간 별 설정한 `예산`을 설정합니다. 예산은 `카테고리`를 필수로 지정합니다.
- 쿼리 파라미터를 통해 `연도`와 `월` 정보를 보냅니다.

### URL

```http request
POST /budget/setting
```

### Query Parameters

| Name      | Description | Required |
|:---------:|:-----------:|:--------:|
| year   |    연도        |    O     |
| month      | 월      |    O     |

### Request Body

| Name     |  Type  | Description | Required |
|:--------:|:------:|:-----------:|:--------:|
| 카테고리명 | number | 해당 카테고리의 예산 금액     |    O     |

### Success Response

```
HTTP/1.1 201 Created
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "예산 지정 성공"
}
```


## 예산 수정

- 해당 기간 별 설정한 `예산`을 수정합니다. 

### URL

```http request
POST /budget/setting/:budgetId
```

### Request Body

| Name     |  Type  | Description | Required |
|:--------:|:------:|:-----------:|:--------:|
| 카테고리명 | number | 해당 카테고리의 예산 금액     |    O     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "예산 수정 성공"
}
```

### Fail Response

- **`사용자`가 지정한 해당 `id`의 예산이 없음**

```
HTTP/1.1 404 NOT FOUND
Content-Type: application/json
{
  "message": "지정한 예산이 없습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

## 예산 추천

- 카테고리 별 예산 설정에 어려움이 있는 사용자를 위해 예산 비율을 추천받습니다.
- `카테고리` 지정 없이 총액 (ex. 100만원) 을 입력하면, `카테고리` 별 예산을 자동 생성합니다.
- 자동 생성된 예산은, 기존 이용중인 `유저` 들이 설정한 평균 값입니다.
- 10% 이하의 카테고리들은 모두 묶어 `기타`로 제공됩니다..(8% 문화, 7% 레져 라면 15% 기타로 표기)

### URL

```http request
GET /budget/recommendation
```

### Request Body

| Name     |  Type  | Description | Required |
|:--------:|:------:|:-----------:|:--------:|
| total | number | 총 예산   |    O     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "예산을 추천해드리겠습니다.",
  "data": {
    "food": 325800,
    "living": 224700,
    "hobby": 112400,
    "health": 112400,
    "saving": 140400,
    "etc": 84300
  }
}
```

# 지출 기록

## 지출 생성

- `지출 일시`, `지출 금액`, `카테고리`와 `메모`를 입력하여 생성합니다.

### URL

```http request
POST /expense/record
```

### Request Body

| Name     |  Type  | Description | Required |
|:--------:|:------:|:-----------:|:--------:|
| spentDate | string | 지출 생성 날짜      |    O     |
| category | string | 카테고리      |    O     |
| amount | number | 지출 금액      |    O     |

### Success Response

```
HTTP/1.1 201 Created
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "지출 생성 성공"
}
```


## 지출 수정

- `지출 일시`, `지출 금액`, `카테고리`, `메모`, `isCounted(Boolean)`를 입력하여 지출 내역을 수정합니다.
- `합계제외` 처리한 지출은 목록에 포함되지만, 모든 `지출 합계`에서 제외됩니다.

### URL

```http request
PATCH /expense/record/:expenseId
```

### Request Body

| Name     |  Type  | Description | Required |
|:--------:|:------:|:-----------:|:--------:|
| spentDate | string | 지출 생성 날짜      |    X     |
| category | enum | 카테고리      |    X     |
| amount | number | 지출 금액      |    X    |
| isCounted | boolean | 합계 제외/추가 처리      |    X    |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "지출 수정 성공"
}
```

### Fail Response

- `사용자`가 등록한 해당 `id`를 가진 지출이 존재하지 않을 경우

```
HTTP/1.1 404 Not Found
{
  "message": "지출이 존재하지 않습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

## 지출 읽기(상세)

- 등록한 지출 데이터 1 개를 상세 조회합니다.

### URL

```http request
GET /expense/record/:expenseId
```

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "지출 상세 불러오기 성공",
  "data": {
    "id": 22,
    "spentDate": "2023-11-03",
    "category": "transport",
    "amount": 5000,
    "memo": "회식",
    "isCounted": false
  }
}
```


### Fail Response

- `사용자`가 등록한 해당 `id`를 가진 지출이 존재하지 않을 경우

```
HTTP/1.1 404 Not Found
{
  "message": "지출이 존재하지 않습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

## 지출 읽기(목록): 기간으로 조회

- 필수적으로 `기간`으로 조회합니다.
- 조회된 모든 내용의 `지출 합계`, `카테고리 별 지출 합계`를 같이 반환합니다.
- 특정 `카테고리`만 조회하거나 `최소`, `최대` 금액으로 조회할 수 있습니다.

### URL

```http request
GET /expense/record
```

### Query Parameters

| Name      | Description | Required |
|:---------:|:-----------:|:--------:|
| start   |    시작 날짜       |    O     |
| end      | 종료 날짜      |    O     |
| category      | 카테고리      |    X     |
| minimum      | 최소 금액      |    X     |
| maximum      | 최대 금액      |    X     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "지출 목록 불러오기 성공",
  "data": {
    "expenses": [
      {
        "id": 20,
        "spentDate": "2023-11-03",
        "category": "transport",
        "amount": 10000,
        "isCounted": true
      },
      {
        "id": 21,
        "spentDate": "2023-11-03",
        "category": "transport",
        "amount": 5000,
        "isCounted": true
      },
      {
        "id": 22,
        "spentDate": "2023-11-03",
        "category": "transport",
        "amount": 5000,
        "isCounted": false
      }
    ],
    "totalAmount": 15000,
    "categoryTotalAmounts": {
      "transport": 15000
    }
  }
}
```
### Fail Response

- 조회 가능한 일자를 넘어설 경우

```
HTTP/1.1 422 Unprocessable Entity
{
  "message": "최대 조회 가능한 날짜는 30일입니다." 
  "error": "Unprocessable Entity",
  "statusCode": 422
}
```


## 지출 삭제

- 등록한 지출 데이터 1 개를 삭제합니다.

### URL

```http request
DELETE /expense/record/:expenseId
```

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "지출 삭제 성공"
}
```

### Fail Response

- `사용자`가 등록한 해당 `id`를 가진 지출이 존재하지 않을 경우

```
HTTP/1.1 404 Not Found
{
  "message": "지출이 존재하지 않습니다.",
  "error": "Not Found",
  "statusCode": 404
}
```

# 지출 컨설팅

## 오늘 지출 추천

- 설정한 `월별 예산`을 만족하기 위해 오늘 지출 가능한 금액을 `총액`과 `카테고리 별 금액`으로 제공합니다.
- 앞선 일자에서 과다 소비하였다 해서 오늘 예산을 극히 줄이는것이 아니라, 이후 일자에 부담을 분배합니다.
-  기간 전체 예산을 초과 하더라도 0원 또는 음수 의 예산을 추천받지 않습니다.
-  유저의 상황에 맞는 1 문장의 멘트를 노출합니다.
-  Scheduler를 사용해 매일 아침 8시에 알림이 발송됩니다.

### URL

```http request
GET /expense/recommendation
```

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "오늘의 추천 지출은?",
  "data": {
    "totalAmount": 89200,
    "categoryAmounts": {
      "food": 30800,
      "hobby": 15400,
      "shopping": 7700,
      "saving": 30800,
      "etc": 4600
    },
    "message": "적당한 금액으로 지출하고 계시네요. 잘하고 있어요!"
  }
}
```


## 오늘 지출 안내

- 오늘 지출한 `총액`과 `카테고리 별 금액`을 알려줍니다.
- 오늘 기준 사용했으면 적절했을 금액과 오늘 기준 사용한 금액을 알려줍니다.
- 카테고리 별 적정 금액과 지출 금액의 차이를 `위험도`로 나타냅니다.
- Scheduler를 사용해 매일 저녁 8시에 알림이 발송됩니다.

### URL

```http request
GET /expense/dailyGuide
```

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "오늘의 총 지출은?",
  "data": {
    "totalAppropriateAmount": 88300,
    "categoryAppropriateAmount": {
      "food": 30400,
      "hobby": 15200,
      "shopping": 7600,
      "saving": 30400,
      "etc": 4600
    },
    "todaySpentAmount": 5000,
    "todayDangerPercentage": "6%",
    "categoryStats": {
      "food": {
        "recommendedAmount": 30400,
        "spentAmount": 5000,
        "dangerPercentage": "16%"
      }
    }
  }
}
```


# 지출 통계

## 지출 통계

- `지난 달` 대비 `총액`, `카테고리 별 소비율`을 확인할 수 있습니다.
- `지난 요일` 대비 소비율을 확인할 수 있습니다. 
- `다른 유저` 대비 소비율을 확인할 수 있습니다.

### URL

```http request
GET /expense/statistics
```

### Query Parameters

| Name      | Description | Required |
|:---------:|:-----------:|:--------:|
| type   |    통계 타입(month, day, user)        |    O     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "지난달 대비 지출 통계 조회 성공",
  "data": {
    "thisMonthTotal": 55000,
    "lastMonthTotal": 10000,
    "categoryRatios": {
      "education": "600%",
      "transport": "100%",
      "food": "500000%"
    }
  }
}
```

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "지난 요일 대비 지출 통계 조회 성공",
  "data": {
    "today": 5000,
    "lastWeek": 5000,
    "ratio": "100%"
  }
}
```

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "타 유저 대비 지출 통계 조회 성공",
  "data": "90%"
}
```
