# 프로세스 마이닝: 임대주택 수리 지연 분석

> 임대주택 수리는 왜 지연될까?

수리 요청 이벤트 로그(13,262행, 접수 1,000건)를 정제하고, 단계별 대기시간과 실작업시간을 나눠 병목을 찾았습니다.

## 결과 요약

- 분석 대상: 오접수를 제외한 정상 접수 927건
- 평균 리드타임 105.9시간 중 90.5%가 대기
- 가장 큰 병목: 실사 방문 대기 평균 76.8시간
- 접수·수리 라인을 직결하는 개선안 제안

개선 효과는 현장에서 검증하지 않았으며, 파일럿 검증이 필요합니다.

## 구성

| 파일 | 내용 |
|---|---|
| `01_data_preprocessing_pipeline.ipynb` | 결측·오기입 진단과 복원 |
| `02_process_mining_and_hypothesis_testing.ipynb` | 병목 시각화, 회귀분석 |
| `03_process_mining_analysis.sql` | 정합성 검증, 가설 확인, 케이스 단위 뷰 |
| `scripts/import_to_mysql.py` | 정제 로그를 MySQL에 적재 |

## 실행 순서

1. `pip install -r requirements.txt`
2. `01` 노트북으로 `repair_cleaned.csv` 생성
3. `scripts/import_to_mysql.py`로 MySQL에 적재
4. `03` SQL 실행 후 `case_master_view`를 `case_pivot_table.csv`로 내보내기
5. `02` 노트북 실행

## 데이터

원본 데이터는 제공받은 것이어서 저장소에 포함하지 않았습니다. 같은 이유로 노트북의 실행 결과도 비워 두었습니다.

## 기술

Python (pandas, statsmodels, scipy, matplotlib, seaborn) · MySQL
