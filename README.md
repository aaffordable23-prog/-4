# Streamlit AI 이동약자 경로 추천

## 실행
```bash
pip install -r requirements.txt
streamlit run app.py
```

## 배포
Streamlit Cloud의 Secrets에 아래처럼 넣어주세요.

```toml
OPENAI_API_KEY="YOUR_KEY"
ORS_API_KEY="YOUR_KEY"
```

## 특징
- 입력 후 결과가 사라지지 않도록 마지막 결과를 세션에 저장
- 출발지/도착지 마커 표시
- 경로가 실패해도 대체 경로 표시
- 휠체어, 계단 최소화, 경사로 우선, 엘리베이터 우선 조건 지원
