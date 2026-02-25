<div align="center">
  <img src="https://img.shields.io/badge/python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white">
  <img src="https://img.shields.io/badge/xgboost-EB5B2A?style=for-the-badge">
  <img src="https://img.shields.io/badge/LightGBM-025E8C?style=for-the-badge">
</div>

# 📖 프로젝트 주제 : 학생 시험 성적 영향 요인 분석
- 학습 습관 및 생활 환경 데이터(학습 시간, 출석률, 수면 시간, 학습 방법 등)가 시험 성적(exam_score)에 미치는 영향을 통계적으로 분석하고, 머신러닝 모델로 성적을 예측하는 데이터 분석 프로젝트

## 1. Project Overview
- <b>주제</b> : 학습 습관·생활 환경 요인을 활용한 시험 성적(exam_score) 예측 및 영향 요인 규명
- <b>데이터셋</b> : Kaggle Exam Score Prediction Dataset (예: age, study_hours, class_attendance, sleep_hours, gender, course, study_method, internet_access, exam_score)
- <b>핵심 목표</b> :
  - 성적에 가장 큰 영향을 주는 핵심 요인 도출(상관/회귀/가설검정)
  - 예측 모델 비교(Linear Regression vs XGBoost vs LightGBM) 및 최적 모델 선정
- <b>프로젝트 기간</b> : 2026.01.28 ~ 2026.01.30

## 2. Data Dictionary (주요 핵심 변수)
- 수치형/범주형 변수를 분리해 성적 영향 요인을 체계적으로 분석

| 변수명 | 설명 | 비고 |
| :--- | :--- | :--- |
| age | 학생 나이 | 수치형 |
| study_hours | 하루 평균 학습 시간 | 수치형 |
| class_attendance | 전체 수업 대비 출석 비율 | 수치형 |
| sleep_hours | 하루 평균 수면 시간 | 수치형 |
| gender | 성별 | 범주형 |
| course | 수강 과목/과정 유형 | 범주형 |
| study_method | 주 학습 방법(예: self-study, coaching 등) | 범주형 |
| internet_access | 인터넷 접근 가능 여부 | 범주형 |
| exam_score | 시험 성적 | Target(회귀) |

## 3. Problem Definition
- <b>배경</b> : 교육 현장에서 학습 습관/환경 데이터를 활용해 성취도를 분석하고 성적 향상 요인을 규명하려는 데이터 기반 접근이 확산
- <b>문제</b> : 시험 성적은 여러 요인이 복합적으로 작용하므로, 단일 요인 관찰만으로는 핵심 영향 요인과 상대적 중요도를 판단하기 어려움
- <b>분석 질문</b> :
  - 시험 성적(exam_score)에 가장 큰 영향을 미치는 요인은 무엇인가?
  - 예측 모델 성능은 어느 정도까지 향상되는가?

## 4. Analysis Flow (SCQA 요약)
- <b>S</b> : 학습 습관·환경 데이터 기반 성취도 예측 필요 증가
- <b>C</b> : 다양한 요인이 복합 작용 → 핵심 요인 파악 난이도 높음
- <b>Q</b> : exam_score에 가장 큰 영향 요인은 무엇인가?
- <b>A</b> : 통계 분석 + 머신러닝으로 영향도 비교 및 예측 성능 검증

## 5. 통계분석 핵심 인사이트
- <b>다중 회귀 결과</b> :
  - 모델 설명력 R² = 0.713 수준으로, 주요 변수들이 성적 변동의 상당 부분을 설명
  - 성적 향상 요인: 학습 시간(study_hours)이 가장 결정적이며, 출석률(class_attendance)도 유의미한 기여
  - 성적 저해/제한 요인: 수면 시간(sleep_hours)은 상대적으로 영향이 작고, 변수별 영향 크기 차이가 뚜렷함

- <b>상관관계(히트맵) 결과</b> :
  - 학습 시간: 성적과 높은 양의 상관(약 0.76) → 핵심 지표
  - 출석률: 중간 수준 양의 상관(약 0.36)
  - 수면 시간: 낮은 수준 양의 상관(약 0.17)
  - 결론적으로 성적 향상에 가장 직접적인 핵심 요인은 “학습 시간”으로 확인

- <b>범주형 변수 가설검정 요약</b> :
  - course(수강 과정): 성적 분포 차이가 유의미(p < 0.05)
  - study_method(학습 방법): 성적 차이가 매우 유의미(p < 0.01)
  - gender(성별), internet_access(인터넷 접근): 성적 차이가 통계적으로 유의하지 않음

## 6. 모델링 평가지표 (RMSE)
- 다양한 모델 성능 비교 결과, LightGBM이 최저 RMSE를 달성하여 최종 모델로 선정

| Model | RMSE | 비고 |
| :--- | :---: | :--- |
| Linear Regression | 8.87241 | 해석 용이, 기본 베이스라인 |
| XGBoost | 8.78302 | 오차 감소, 성능 개선 |
| LightGBM | 8.76376 | 최저 RMSE, 최종 선정 |

## 7. Feature Importance / SHAP (옵션)
- <b>특성 중요도</b> : 학습 시간(study_hours)이 가장 큰 영향 요인
- <b>추가 핵심 변수</b> : 출석률(class_attendance), 학습 방법(study_method)이 상위 영향 변수로 확인
- <b>SHAP 해석</b> :
  - 학습 시간이 증가할수록 예측 성적이 상승하는 방향성이 뚜렷함
  - 출석률 역시 성적 상승에 기여
  - 수면 시간은 보조적인 역할로 해석 가능

예시 이미지(파일명은 output 폴더에 맞춰서 수정)
![Feature Importance](output/feature_importance.png)
![SHAP Summary](output/shap_summary.png)

## 8. Conclusion
- 결론1 : 학습 시간(study_hours)은 시험 성적에 가장 결정적인 핵심 요인
- 결론2 : 출석률(class_attendance)은 성적 예측에 유의미한 보조 핵심 변수
- 결론3 : 학습 방법(study_method)은 범주형 변수 중 성취도 차이를 가장 크게 만드는 요인
- 결론4 : 생활 환경 요인은 전반적으로 영향이 제한적이며, 성적 개선은 환경 개선보다 학습 시간 확보/관리 전략이 더 중요
- 제안 : 학습 시간과 출석 관리를 중심으로 한 코칭/관리 시스템이 성적 개선에 효과적인 방향

# 보고서 / 코드
- 📄 프로젝트 보고서(PDF) : [2차 프로젝트 보고서](report/2차프로젝트%20이재혁.pdf)
- 📓 분석코드(ipynb) : [분석코드](분석코드/2차_미니프로젝트_분석코드.ipynb)

# 🔗 배지 및 이모지 공식 소스 링크
| 용도 | 사이트 이름 | 링크 |
| :--- | :--- | :--- |
| 배지 생성 | Shields.io | https://shields.io/ |
| 로고/색상 검색 | Simple Icons | https://simpleicons.org/ |
| 이모지 검색 | Emoji Cheat Sheet | https://github.com/ikatyang/emoji-cheat-sheet |