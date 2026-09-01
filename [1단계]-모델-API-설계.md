# [1단계] 모델 API 설계

## 목차

- [1. API 엔드포인트 목록 및 기능](#1-api-엔드포인트-목록-및-기능)
- [2. API 입/출력 명세](#2-api-입출력-명세)
- [3. API 역할 및 연동 관계](#3-api-역할-및-연동-관계)
- [4. API 호출 및 응답 예시](#4-api-호출-및-응답-예시)

---

## 1. API 엔드포인트 목록 및 기능


| Method | 엔드포인트         | 기능 설명     |
| ------ | ------------- | --------- |
| POST   | `/texi_meter` | 미터기       |
| POST   | `/receipt`    | 영수증       |
|        |               | 기능3 : 혼잡도 |


---

## 2. API 입/출력 명세

### 공통입력스키마

```python
from pydantic import BaseModel


class TexiMeterRequest(BaseModel):
    image_URL: str
    ride_channel_id: str


class ReceiptRequest(BaseModel):
    ride_channel_id: str
    image_URL: str
    success : bool
```

### 공통출력스키마

```python
class TexiMeterResponse(BaseModel):
    cost: int


class ReceiptResponse(BaseModel):
    amount_cost: int
    transfer_info: str
    sender_name: str
    send_time: str
    success : bool
```

---



## 3. API 역할 및 연동 관계



### 1. 미터기 (`/texi_meter`)

- **주요 기능**: 미터기 사진에서 택시 금액을 추출한다. 
- **핵심 역할**: 미터기 사진에서 택시 금액을 추출하는 역할 
- **연동**:
  - 입력: `image_URL`, `ride_channel_id`
  - 출력: `cost`



### 2. 영수증 (`/receipt`)

- **주요 기능**: 영수증 사진에서 영수증 정보를 추출한다. 
- **핵심 역할**: 영수증 사진에서 송금 금액, 이체 완료 정보, 보낸사람 명, 보낸 날짜와 시각을 추출하는 역할 
- **연동**:
  - 입력: `ride_channel_id`, `image_URL`
  - 출력: `amount_cost`, `transfer_info`, `sender_name`, `send_time`



### 3. 기능3 : 혼잡도

---



## 4. API 호출 및 응답 예시



### `/texi_meter` — POST



#### Request

```
image_URL : str (미터기 사진 URL)
ride_channel_id : str (동승 채널 ID)
```



#### Response

```
success : bool (성공 여부)
cost : int (택시 금액)
```



### `/receipt` — POST



#### Request

```
ride_channel_id : str (동승 채널 ID)
image_URL : str (영수증 사진 URL)
```



#### Response

```
success : bool (성공 여부)
amount_cost : int (송금 금액)
transfer_info : str (이체완료)
sender_name : str (보낸사람 명)
send_time : 날짜 or str (보낸 날짜와 시각)
```



### 기능3 : 혼잡도

