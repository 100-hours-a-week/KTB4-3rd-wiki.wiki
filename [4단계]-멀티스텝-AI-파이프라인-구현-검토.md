# [4단계] 멀티스텝 AI/파이프라인 구현 검토


## 1. 기능 목록과 파이프라인
### 기능 1 : 택시 미터 측정
- 이미지 → 판정 → return 
- CPU에서 돌리는것이라 최대한 적은 단계로 우선순위에 따른 구현 필요, 따라서 후보 일치 검사와 개선 로직은 MVP 이후 실제 문제점들 수집후 성능평가와 문제점 분석후 구현 예정

### 기능 2 : 영수증 판정 
- 이미지 → 판정 → return
- CPU에서 돌리는것이라 최대한 적은 단계로 우선순위에 따른 구현 필요, 따라서 후보 일치 검사와 개선 로직은 MVP 이후 실제 문제점들 수집후 성능평가와 문제점 분석후 구현 예정

### 기능 3 : 혼잡도 


## 2. 파이프라인
### 기능 1,2 파이프라인 

```mermaid
flowchart LR
  SP[Spring]

  subgraph VIS[비전 · 기능별 main]
    TM["/taxi_meter · 이미지→판정→return"]
    RC["/receipt · 이미지→판정→return"]
  end

  SP --> TM
  SP --> RC
```

## 3. 모델·도구·프레임워크
### 기능 1,2 모델·도구·프레임워크
- PP-OCRv6 medium -> LFM2.5-VL-1.6B 흐름으로 모델 파이프라인 구성 
- 별도의 도구나 프레임워크 없이 FastAPI 내부에서 .py파일로 구현 예정 
    - 이유 : 
        1. 분기가 마지막 폴백로직을 제외하면 없는 단순한 직선 파이프라인이고, 모델 호출 1회마다 CPU의 부담이 커지기 때문에 최대한 단계를 줄여 단순하게 구현
        2. 프레임워크를 사용해 단계를 늘리는것보다 CPU환경이기 때문에, 스케줄링이 중요하다고 판단하였음 



## 4. 구현 의사코드
### 기능 1,2 구현 의사코드
- 기능 1,2 구현 의사코드는 다음과 같다.

- main 
```python
def load_image(image_url: str) -> ImageBytes:
    return ImageBytes(
        content=b"",
        width=1,
        height=1,
        media_type="image/jpeg",
        source=image_url,
    )

def run(image_url: str) -> dict:
    image = load_image(image_url)
    result = judge(image)
    return result

run("https://example.com/meter.jpg")
```

- judge
#### 기능1 judge
```python
PROMPT = """
택시미터의 현재 요금만 고르세요.
JSON만 출력하세요. 키: cost
""".strip()


def judge(image: ImageBytes) -> dict:
    raw = slm.complete(image, PROMPT)
    payload = json.loads(raw)
    return {"cost": int(payload["cost"])}
```

#### 기능2 judge
```python
PROMPT = """
이체 영수증에서 송금 금액, 이체 완료 여부, 보낸 사람, 보낸 시각을 고르세요.
JSON만 출력하세요. 키: amount_cost, transfer_info, sender_name, send_time
""".strip()


def judge(image: ImageBytes) -> dict:
    raw = slm.complete(image, PROMPT)
    payload = json.loads(raw)
    return {
        "amount_cost": int(payload["amount_cost"]),
        "transfer_info": str(payload["transfer_info"]),
        "sender_name": str(payload["sender_name"]),
        "send_time": str(payload["send_time"]),
    }
```
