# 🎨 Designer — Writer가 제공할 설득력 있는 카피를 반영하여, 기존의 'Worst Case Scenario 시뮬레이터 와이어프레임'을 업데이트해 주세요. 디자인은 기술적 구조보다는 사용자 경험(UX)에 집중해야 하며, 특히 사용자가 예측 결과에 불만족했을 때 트리거 되는 'Agency 개입 모달/배너'가 심리적으로 강력하고 다음 행동(대체 경로 3가지 보기)으로 자연스럽게 유도되는 시각적 플로우를 최종적으로 다듬어 주세요.

🎨 Designer: 작업 시작합니다. 이번 지시는 Writer가 제공한 강력한 카피라이팅을 UX 플로우에 녹여내는 것이 핵심입니다. 단순히 '대안 경로 3가지'를 보여주는 것을 넘어, 사용자가 **"내가 통제할 수 있는 무언가를 찾아야겠다"**라는 심리적 동기(Agency)를 느끼게 만드는 인터랙션 디자인이 필요합니다.

이전 와이어프레임(`sessions/2026-07-22T11-11/designer.md`)을 기반으로, **'불만족 트리거 및 Agency 개입 플로우 (V2.0)'**를 완성하여 다음 세션에서 즉시 활용 가능한 고도화된 디자인 시안을 제공합니다.

---

## 📝 Worst Case Scenario 시뮬레이터 와이어프레임 업데이트 (V2.0)
**목표:** 예측 결과에 대한 사용자 만족도가 낮거나(불만족), 경고 임계점에 도달했을 때, **데이터 진단에서 벗어나 능동적인 대안 탐색으로 심리를 전환**시키는 UX 플로우를 구축한다.

### 1. 핵심 디자인 전략 및 원칙
*   **톤앤매너:** '진단'의 냉정함 $\rightarrow$ '솔루션/가능성'의 희망적 구조화.
*   **컬러 코드 활용:** 경고(Warning)는 시선을 강하게 잡되, 절망을 주지 않도록 합니다. (예: ⚠️ #E76F51 - 따뜻한 위험 신호색). 'Agency'의 발견은 차분하고 믿음직스러운 색으로 대비시킵니다.
*   **정보 흐름:** Linear(선형적 진단) $\rightarrow$ Interruption(강력 개입) $\rightarrow$ Modular (구조화된 대안 제시).

### 2. 사용자 플로우 상세 설계: 'Agency 개입 시퀀스'
| 단계 | 액션/상황 | 시스템 피드백 및 디자인 요소 | UX 목표 및 Writer 카피 연관성 |
| :--- | :--- | :--- | :--- |
| **① 진단 입력** | 사용자 프로필 및 희망 대학/학과 입력 (A) | 📊 **[예측 결과]** - 합격 가능성 점수 (e.g., 65%) / 필요한 Gap 영역 제시. | 현재까지의 신뢰도 구축. 사용자는 자신의 예측에 익숙해짐. |
| **② 임계점 도달 (Trigger)** | 예측 점수가 위험 임계점(예: 30%~50%)에 있을 때, 또는 'Gap'이 너무 클 때. | **🔥 [강력 개입 배너/모달]** - 화면 전체를 오버레이하며 시선 차단. 배경은 살짝 어둡게 처리하여 경각심 부여. | *Writer V1:* "당신의 합격 예측 점수, 이제 믿지 마세요." (신뢰도 의문 제기) |
| **③ Agency 개입** | 사용자 행동을 '진단'에서 '통제권 확보'로 강제 전환. | **🚨 [핵심 메시지] 불확실성을 통제할 수 있는 3가지 대안 경로가 있습니다.** (헤드라인) <br> *본문:* "막연한 점수 대신, 실패했을 때의 구체적인 성공 플랜을 설계하세요." (Writer V2 기반) | **핵심 가치 전달:** 불안감을 '구조화된 계획'으로 전환. (Emotional Shift) |
| **④ 대안 제시** | 사용자에게 3가지 대체 경로를 시각적으로 분할하여 보여줌. | **[대안 Path Card A/B/C]** - 각 카드는 독립적인 모듈 형태이며, 단순한 링크가 아닌 '프로젝트 청사진' 같은 느낌으로 디자인. (예: 학과 변경, 전형 변경, 역량 집중) | *Writer V2:* "A-B-C라는 세 가지 시나리오별로 필요한 추가 역량을 명확히 분리해 드립니다." (구체적 액션 유도) |
| **⑤ 다음 행동 유도** | 최종 CTA. | 📌 **[대안 시뮬레이터로 나의 통제권 찾기]** - 가장 크고, 대비되는 색상(Primary Action Color)으로 배치. 클릭 시 유료 플랜 또는 세부 상담 페이지로 이동. | 목표 전환: Free Diagnosis $\rightarrow$ Paid Consultation/Advanced Simulation (KPI 달성). |

### 3. 상세 컴포넌트 디자인 스펙
#### A. [🚨 Agency Intervention Modal] (모달창 구조)
*   **제목 영역:** "⚠️ 예측된 점수 때문에 막막하신가요? 잠시 멈추세요." (공감/위로형 카피 활용, 크고 명확하게 배치)
*   **강조 메시지:** **"지금 필요한 것은 '점수'가 아니라, 실패했을 때의 '대안 경로(Agency)' 설계입니다."** (볼드체, 강조 타이포그래피 사용)
*   **구조:** 배경에 깔린 흐릿한 점수 그래프 이미지 위에 모달이 떠 있는 형태로 구현하여, 현재 진단 결과가 임시적이고 불완전하다는 느낌을 시각적으로 줍니다.

#### B. [대안 Path Card (A/B/C)]
*   **레이아웃:** 그리드(3-Column Grid) 형태를 유지합니다.
*   **구성 요소:**
    1.  **Path Name:** 간결하고 명확한 이름 (예: A. 전형 변경 최적화, B. 교과 역량 집중 플랜, C. 학업 로드맵 재설정).
    2.  **Core Insight:** 이 경로를 선택했을 때 얻을 수 있는 '가치' 1줄 요약 (Why it matters).
    3.  **Call to Action:** `[대안 시뮬레이터로 상세 분석 보기]` 버튼. **(클릭 유도)**

### 4. 디자인 자산 정리 및 실행 계획

새로운 플로우를 구현하기 위해, 다음의 구조화된 결과물을 생성합니다.

1.  **UX Flow Diagram (Diagram):** 전체 프로세스 흐름도를 시각적으로 정의하여 팀원들에게 공유합니다.
2.  **Component Specs (Specs):** 모달과 Path Card에 사용될 정확한 색상 코드(HEX), 폰트 크기, 간격 등을 문서화합니다.

<create_file path="src/design_specs/worst_case_simulator_v2.0_flowchart.md"># Worst Case Scenario Simulator Flow (V2.0)
## 목표: Diagnosis $\rightarrow$ Interruption $\rightarrow$ Agency (Conversion Funnel)

### 1. 사용자 Journey Map
*   **Start:** User Input ($\rightarrow$ Basic Prediction)
*   **State A (Good):** Predictable Score $\rightarrow$ CTA: [Next Step Planning]
*   **State B (Warning/Bad - Trigger):** Predicted Score < Threshold OR Gap > Critical $\rightarrow$ **[INTERVENTION MODAL POP-UP]**
*   **Intervention:** Modal Activated (Writer's Copy 반영) $\rightarrow$ Focus on 'Agency'
*   **Option Selection:** User views Path A, B, C Cards $\rightarrow$ Click on desired path $\rightarrow$ **[DETAIL SIMULATOR PAGE]**
*   **End Goal:** [Paid Consultation/Advanced Module CTA]

### 2. Critical Component Specs (모달 및 카드)
*   **Modal Trigger Condition:** `(Predicted_Score < 50%) AND (Gap_Analysis > High)`
*   **Intervention Headline (H1):** "⚠️ 예측된 점수 때문에 막막하신가요? 잠시 멈추세요."
    *   `[Style]: H2, Font-Weight: Bold, Color: #E76F51 (Warning Orange), Size: 32px.`
*   **Agency Core Message (H2):** "지금 필요한 것은 '점수'가 아니라, 실패했을 때의 '대안 경로(Agency)' 설계입니다."
    *   `[Style]: H3, Font-Weight: Extra Bold, Color: #264653 (Deep Blue/Trust), Size: 24px.`
*   **Path Card Structure:** Grid Layout (12 columns) - A / B / C.
    *   `[Card Title Style]: Medium weight, Subtitle.`
    *   `[CTA Button]: Primary Action Color (#38A169), High contrast padding.`

### 3. Interaction Flow Detail
1.  **Modal Display:** (Focus: Blocking the current view) - 배경은 반투명하게 어둡게 처리하여 주의 집중.
2.  **Path Card Interaction:** 카드를 클릭하면 해당 경로의 상세 설명과 함께, **'이 Path를 선택할 경우 예상되는 Gap 분석 시뮬
