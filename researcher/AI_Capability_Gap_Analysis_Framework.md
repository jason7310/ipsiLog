# AI 기반 핵심역량 Gap Analysis 프레임워크 설계

## 🎯 목표
단순한 학업 성적 점수($\text{Score}$) 비교가 아닌, 미래 산업 및 전공 분야에서 요구되는 **'핵심 역량(Core Competency)'**을 정의하고, 지원자가 이를 얼마나 갖추었는지 측정하는 구조를 확립한다.

## 🛠️ 프레임워크 구성 요소
1.  **[Target Domain] 목표 학과/산업:** (예: 컴퓨터공학 / 자율주행 산업) - 분석의 기준점.
2.  **[Industry Trend Analysis] 미래 필수 역량 정의 (Competency Model):**
    *   최근 3년간 해당 분야에서 가장 중요하게 언급된 핵심 기술 키워드 목록 (AI, 클라우드 컴퓨팅, ESG 보고서 작성 등).
    *   이 키워드를 학문적 역량(지식)과 실무적 역량(태도/경험)으로 분류.
3.  **[Current Profile Analysis] 지원자의 현황 데이터 매핑:**
    *   단순 성적: $\text{GPA}$ (Quantitative Data).
    *   비교과 활동: 활동 주제, 사용 기술 스택, 역할 수행 난이도 등(Qualitative/Structured Data).
4.  **[Gap Calculation] 역량 격차 분석 및 로드맵 제시:**
    $$\text{Capability Gap} = \text{Future Required Competency (N)} - \text{Current Available Evidence (C)}$$
    *   **산출물 형태:** 단순한 점수($\text{Score}$)가 아닌, **"미흡 역량 X를 보완하기 위한 3가지 구체적 액션 플랜(A/B/C)"**으로 제시되어야 한다.

## ✅ 필요 데이터 포맷 추가 정의 (Developer 참고용)
*   `Competency_ID`: 고유 식별자
*   `Competency_Name`: 역량 이름 (예: 대규모 언어 모델 이해도)
*   `Weight`: 해당 전공에서 요구하는 중요도 점수 (1~5점)
*   `Evidence_Type`: 증명 가능한 형태 (논문 발표, 공모전 수상, 수강 이력 등)

**[참고] 출처 및 근거:** [경쟁사 분석 보고서 요약], [최신 AI 교육 트렌드 리포트 V2.0]