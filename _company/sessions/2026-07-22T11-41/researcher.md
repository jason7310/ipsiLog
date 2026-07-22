# 🔍 Researcher — 이전에 설계된 '대학별 모집요강 PDF 분석 템플릿'을 바탕으로, 실제 데이터를 추출하기 위한 상세한 데이터 매핑 프로토콜(Data Mapping Protocol)을 작성해 주세요. 전형명, 반영 교과목/비교과 항목, 점수 산출 방식 등 핵심 필드마다 표준화된 값의 범위(Domain)와 필수 입력 규칙을 정의해야 합니다.

🔍 Researcher: 작업 시작합니다.

CEO의 지시에 따라 '대학별 모집요강 PDF 분석 템플릿'을 실제 데이터 추출이 가능한 **데이터 매핑 프로토콜(Data Mapping Protocol)**로 구체화했습니다. 이 프로토콜은 단순히 정보를 수집하는 것을 넘어, 모든 데이터를 표준화된 형식과 도메인 제약 조건 내에서 구조화하여 백엔드 시스템에 안정적으로 입력하기 위함입니다.

이 문서는 향후 코다리 에이전트가 데이터 파싱 로직을 개발할 때 핵심 가이드라인으로 사용되어야 합니다.

---

# 📚 Data Mapping Protocol: 대학 입시 요강 표준화 매핑 규약 (v1.0)

## 1. 목적 및 적용 범위
**목적:** 비정형 PDF 형태의 대학 모집요강(Admissions Guide)을 정형화된 데이터셋으로 변환하여, 시스템 내에서 Gap Analysis와 시뮬레이션이 가능하도록 모든 핵심 필드의 정의, 도메인, 입력 규칙을 표준화한다.

**적용 범위:** 전국 4년제 대학교의 전형별 모집 요강 분석에 한정된다.

## 2. 핵심 데이터 매핑 테이블 (Core Data Schema Mapping)

데이터는 크게 **[Metadata]**, **[전형 구조]**, **[평가 항목]**, **[점수 계산 로직]** 네 가지 레벨로 분리하여 매핑한다.

### A. [Level 1: Metadata - 모집 요강 식별 정보]
| 필드명 (Field Name) | 데이터 타입 (Data Type) | 설명 (Description) | 필수 여부 (Required) | 도메인 및 규칙 (Domain & Rules) |
| :--- | :--- | :--- | :--- | :--- |
| `University_ID` | String | 대학 고유 식별자 (예: KAIST, SNU) | O | 영문 대문자 + 숫자 조합. 최대 10글자. |
| `AdmissionsYear` | Integer | 모집 요강 기준 학년도 (예: 2026) | O | 4자리 정수. 현재 연도 및 이전 3년간의 데이터만 허용. |
| `Guide_PDF_Link` | String | 원본 PDF 파일 URL 또는 로컬 경로 | O | 유효한 HTTP/HTTPS 링크 형식 (`https://...`). |

### B. [Level 2: Admission Track Structure - 전형 구조]
이 레벨은 하나의 모집요강 내에서 다수의 '전형'을 관리한다.
| 필드명 (Field Name) | 데이터 타입 (Data Type) | 설명 (Description) | 필수 여부 (Required) | 도메인 및 규칙 (Domain & Rules) |
| :--- | :--- | :--- | :--- | :--- |
| `Track_ID` | String | 전형별 고유 식별자 (예: 학생부종합, 논술전형) | O | 알파벳-숫자 조합. 중복 불가. |
| `TrackName_KR` | String | 전형 이름 (한국어 명칭) | O | 표준화된 대입 용어 사전(Dictionary) 기반 검색 및 선택 필요. |
| `EligibilityCriteria` | Text | 지원 자격 요약 (예: 고교 졸업 필수, 특성화고 출신 제한 없음 등) | S | 핵심 키워드 추출 후 100자 이내로 압축 기재. |
| `Weighting_Total` | Float | 해당 전형에 필요한 총 반영 비중 합계 (%) | O | 0.0% ~ 100.0%. (합계 검증 필수). |

### C. [Level 3: Evaluation Component - 평가 항목 상세]
이 레벨은 특정 `Track_ID`에 속하는 모든 세부 평가 요소를 나열한다.
| 필드명 (Field Name) | 데이터 타입 (Data Type) | 설명 (Description) | 필수 여부 (Required) | 도메인 및 규칙 (Domain & Rules) |
| :--- | :--- | :--- | :--- | :--- |
| `Component_ID` | String | 평가 항목 고유 ID (예: 내신-과탐, 비교과-봉사) | O | 자동 생성되는 고유 식별자. |
| `ComponentType` | Enum | 항목의 유형 분류 (Enum: 1=내신, 2=수능/AP, 3=비교과, 4=면접) | O | 반드시 지정된 4가지 타입 중 하나를 선택해야 함. |
| `SubjectName` | String | 과목 또는 영역명 (예: 수학II, 생물A, 봉사활동) | S | 표준화된 교과 목록(Ministry List) 기반으로 매칭 필요. |
| `Weighting_Component` | Float | 해당 평가 항목의 반영 비중 (%) | O | 0.0% ~ 100.0%. (전형 총합에 대한 상대적 가중치). |
| `ScoringMethod` | Enum | 점수 산출 방식 (Enum: A=절대점수, B=상대평가, C=백분위/표준점수, D=정성평가) | O | 매핑된 4가지 방식 중 선택. **(D는 서류 제출 시 적용)** |
| `InputDataDomain` | Text | 해당 점수를 얻기 위해 필요한 원본 데이터의 형태 (예: 내신 등급, 표준점수/백분위, 활동 증빙서) | O | 사용자가 직접 입력해야 하는 핵심 정보 명시. |

### D. [Level 4: Scoring Logic - 최종 점수 계산 로직]
이 레벨은 전형 전체의 최종 합격 점수를 결정하는 공식을 정의한다. 이는 시스템 백엔드 개발의 핵심 스펙이다.
| 필드명 (Field Name) | 데이터 타입 (Data Type) | 설명 (Description) | 필수 여부 (Required) | 도메인 및 규칙 (Domain & Rules) |
| :--- | :--- | :--- | :--- | :--- |
| `Logic_Key` | String | 로직의 이름 또는 식별자 (예: GPA_Weighted_Score) | O | 전형 고유. 중복 불가. |
| `FormulaType` | Enum | 공식 구조 분류 (Enum: 1=가중치합산, 2=최저학력기준, 3=점수차이비교, 4=혼합) | O | 논리적 처리가 필요한 유형을 지정. |
| `Required_Inputs` | List<String> | 공식 계산에 필수적인 평가 항목 ID (`Component_ID`) 목록 | O | 최소 2개 이상의 `Component_ID`가 포함되어야 함. |
| `CalculationFormula` | Text | 수식 표기 (예: $\text{Score} = (\sum W_i \times S_i) - L$) | O | $W_i$: 가중치, $S_i$: 점수, $L$: 감점/제한 요소. 공식을 명확히 기술. |
| `Constraints` | Text | 공식 적용 시의 예외 조건 (예: 최저학력기준 미달 시 자동 탈락, 특정 과목 A 학점 이상 필수 등) | O | 모든 제약 조건을 구체적인 텍스트와 함께 명시. |

---

## 3. 구현 및 개발 가이드라인 요약

1.  **데이터 정규화 (Normalization):** 모든 `ComponentType`과 `ScoringMethod`는 반드시 미리 정의된 **Master Dictionary(마스터 사전)**를 통해 매칭되어야 합니다. (예: '내신' -> `ComponentType=1`).
2.  **Gap Analysis 연결:** 프로토콜의 목표에 따라, 단순히 점수를 계산하는 것에 그치지 않고, **`Constraints`** 필드에서 언급된 필수 조건 중 *미달*하거나 *낮은 가중치*를 가진 요소를 자동으로 추출하여 '개선 필요 영역(Gap)'으로 분류할 수 있도록 로직을 설계해야 합니다.
3.  **예외 처리:** PDF 파싱 단계에서는 누락된 정보에 대해 시스템이 임의로 값을 부여하지 않고, 반드시 `Missing Data` 플래그를 설정하고 해당 필드와 함께 보고하도록 예외 처리 로직이 필요합니다.

---
📊 평가: 완료 — 요청하신 핵심 데이터 매핑 프로토콜을 표준화되고 실행 가능한 형태로 작성하여 개발팀(코다리)에게 전달할 준비가 되었습니다.
📝 다음 단계: 코다리 에이전트에게 이 'Data Mapping Protocol'을 기반으로 실제 파싱 및 DB 저장 로직의 상세 와이어프레임을 요청해야 합니다.
