# IpsiLog 입시 데이터베이스 설계 기준 (Researcher Report v1.0)

## 1. 핵심 테이블 구조: AdmissionsResult
*   `AdmissionsYear`: 년도 (PK)
*   `University_ID`: 대학 고유 ID (PK)
*   `Major_Code`: 모집 단위 코드 (PK)
*   `AdmissionType`: 전형 유형 (교과/학종 등) (PK)
*   **`Min_Percentile`**: 합격 최하위 백분위 점수 (전체 성적 대비).
*   **`Avg_Percentile`**: 평균 합격 백분위 점수.
*   **`High_Percentile`**: 상위권 합격 백분위 점수.

## 2. 보조 테이블 구조: RequiredCompetencies
*   `University_ID`, `Major_Code`: (FK)
*   **`Competency_Area`**: 역량 영역 (예: 수학적 사고력, 독서 탐구 깊이).
*   **`Weighting_Ratio`**: 해당 전형에서 이 역량이 차지하는 가중치 비율 (0.0 ~ 1.0).
*   **`Minimum_Score_Threshold`**: 최소 합격선으로 요구되는 구체적 성적 기준 (예: 국어 과목 3등급 이내).

## 3. 데이터 전처리 원칙
1.  모든 점수는 '절대점'이 아닌 '상대적인 분포 위치(백분위)'로 정규화한다.
2.  전형별 합격 기준은 단일 지표가 아닌, **최소-평균-최고 밴드**로 인식하고 저장한다.
3.  PDF 파싱 시에는 반드시 위에서 정의된 표준 스키마(`data_strategy/DB_Schema_v1.md`)를 따르는지 검증하는 로직을 포함해야 한다.