# Wi-Fi 신호 세기 기반 실내 위치 분류

공개 Wi-Fi RSSI 데이터를 이용하여 4개 실내 공간을 분류하고 머신러닝 모델의 성능 및 입력 변수 축소 효과를 비교하는 데이터분석 기말 프로젝트입니다.

## 데이터
- [UCI Wireless Indoor Localization](https://archive.ics.uci.edu/dataset/422/wireless+indoor+localization), Rajen Bhatt (2017), [DOI: 10.24432/C51880](https://doi.org/10.24432/C51880)
- 2,000개 관측값, Wi-Fi 신호 7개, 공간 레이블 4개 (각 500개)
- 원본 데이터 라이선스: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 원본 파일을 변경하지 않고 포함했습니다.

## 분석 방법
1. 결측치·중복·이상치 확인 및 탐색적 데이터 분석(EDA)
2. 층화 표본 분할(학습 80%, 테스트 20%, random_state=42)
3. KNN(k=5, 표준화), Decision Tree, Random Forest(100개 트리) 비교
4. 학습 데이터 내부 5-fold 교차검증 및 Random Forest 변수 중요도 기반 신호 개수 비교
5. 테스트 데이터 평가(정확도, macro 정밀도·재현율·F1)

## 주요 결과
| 모델 | 교차검증 정확도 | 테스트 정확도 |
| --- | ---: | ---: |
| KNN | 98.31% | 98.50% |
| Decision Tree | 97.69% | 97.25% |
| Random Forest | 98.62% | 98.25% |

교차검증 기준으로 Random Forest를 선택했습니다. 신호 5개(WiFi_1, WiFi_3, WiFi_4, WiFi_5, WiFi_6)를 사용한 모델은 테스트 정확도 98.00%를 기록했습니다. 전체 7개 대비 입력 변수는 28.57% 감소했고 정확도는 0.25%p 감소했습니다.

## 실행 방법
Python 환경에서 저장소 루트로 이동한 뒤 실행합니다.

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

Notebook의 모든 셀을 순서대로 실행하면 분석 결과와 그래프를 확인할 수 있습니다. 라이브러리 버전에 따라 결과가 소폭 달라질 수 있습니다.

## 파일 구성
- `analysis.ipynb`: 분석 코드, 설명, 실행 결과 및 그래프
- `requirements.txt`: 필요한 Python 라이브러리
- `data/wifi_localization.txt`: 원본 데이터

## 한계 및 AI 활용
특정 환경에서 수집된 데이터이므로 다른 건물에서의 성능, 실시간 위치 추적 및 실제 비용 절감 효과는 검증하지 않았습니다. OpenAI ChatGPT를 연구 방향 구체화, 자료 조사, 분석 코드 구현·실행, 결과 해석 및 보고서 작성 지원에 활용했습니다.
