---
created: 2026-12-03
modified: 2026-12-03
publish: true
source: null
status: null
tags:
- AI
title: 2027 AI 전략 기술 트렌드 조사
type:
- report
---

```toc  
minLevel: 2
maxLevel: 2
```

# 2027 AI 전략 기술 트렌드 조사

: Gartner 10대 이슈 중심

작성일: 2026.12.03

## 요약: 2027 한눈에 보기

**2027년은 자율적으로 일하는 AI가 퍼지는 속도를 통제와 증명의 능력이 따라잡아야 하고, 전력·메모리·공급자 종속이 그 한계선을 그어 주는 해다.**

Gartner가 2026년 10월 20일 발표한 2027년 10대 전략 기술을 세 테마로 묶고, 2026년 발표와 영역별로 맞대면 다음과 같다.

```mermaid
flowchart TB
    Q["2027년 핵심 질문<br/>자율적으로 움직이는 AI를 어떻게 통제하고 증명할까"]
    subgraph T1["테마 1. 비텍스트 AI (1~3년)"]
        A1["대규모 정량 모델"]
        A2["음성 추론 모델"]
        A3["월드 모델"]
    end
    subgraph T2["테마 2. 에이전트 거버넌스 (3~5년)"]
        B1["AI 컨텍스트 플랫폼"]
        B2["코딩 에이전트 하네스"]
        B3["AI 에이전트 아이덴티티"]
        B4["자율 노출 해결"]
    end
    subgraph T3["테마 3. 지속 가능한 민첩성 (5년 이상)"]
        C1["소버린 테크"]
        C2["일회성 애플리케이션"]
        C3["웻웨어 서비스"]
    end
    Q --> T1
    Q --> T2
    Q --> T3
    T1 -.->|"자율"| K1(["자율"])
    T2 -.->|"통제 · 증명"| K2(["통제 · 증명"])
    T3 -.->|"주권 · 제약"| K3(["주권 · 제약"])
```

```mermaid
flowchart LR
    subgraph Y26["2026 (2025.10 발표)"]
        a1["도메인 특정 언어 모델"]
        a2["멀티에이전트 시스템"]
        a3["AI 네이티브 개발 플랫폼"]
        a4["선제적 사이버보안 외 3개"]
        a5["지리적 이원화"]
        a6["AI 슈퍼컴퓨팅 플랫폼"]
    end
    subgraph Y27["2027 (2026.10 발표)"]
        b1["대규모 정량 · 음성 추론 · 월드 모델"]
        b2["컨텍스트 플랫폼 · 하네스 · 에이전트 아이덴티티"]
        b3["일회성 애플리케이션"]
        b4["에이전트 아이덴티티 · 자율 노출 해결"]
        b5["소버린 테크"]
        b6["웻웨어 서비스"]
    end
    a1 -->|"언어 밖 데이터로"| b1
    a2 -->|"만들기에서 관리로"| b2
    a3 -->|"수명이 짧아진다는 전제"| b3
    a4 -->|"새 행위자의 권한 관리"| b4
    a5 -->|"스택 전체의 탈출 가능성"| b5
    a6 -->|"에너지 한계의 대안"| b6
```

핵심 키워드는 **자율, 통제, 증명, 주권, 제약** 다섯 가지다.

| 키워드 | 설명                                                 | 본문     |
| --- | -------------------------------------------------- | ------ |
| 자율  | AI가 텍스트 밖 데이터를 다루고 스스로 업무를 수행하는 범위가 넓어진다           | 2장, 3장 |
| 통제  | 에이전트가 만드는 속도를 사람의 확인만으로는 따라가지 못해 신원, 권한, 하네스가 필요하다 | 3장     |
| 증명  | 지출이 늘어도 성과, 비용, 책임을 증거로 보여야 예산과 신뢰를 얻는다            | 5장     |
| 주권  | 공급자 중단이나 종속에 대비해 빠져나올 출구를 확보하려는 수요가 커진다            | 4장     |
| 제약  | 전력과 메모리가 AI 확장의 속도와 비용을 정한다                        | 4장, 5장 |

## 1. 2027을 읽는 틀

2026년이 AI를 기본 구조로 깔고 기반을 쌓는 해였다면, 2027년은 자율적으로 움직이는 AI를 통제하고 그 성과를 증명해야 하는 해다. Gartner의 10대 목록, 지출 전망, 타 기관 예측이 모두 이 방향을 가리킨다.

### 2026과 2027 비교

역할이 비슷한 항목끼리 짝지어 2026년과 2027년을 나란히 놓으면 다음과 같다.

| 축 | 2026 (2025.10 발표) | 2027 (2026.10 발표) | 달라진 점 |
| --- | --- | --- | --- |
| 핵심 질문 | AI를 기본 구조로 설계하고, 신뢰·보안·지정학 리스크를 선제 관리한다 | AI 자율성을 넓히되 기업이 운영 통제권을 유지한다 | 구축에서 통제로 |
| 3개 테마 | 아키텍트, 합성가, 센티넬 | 비텍스트 AI 활용, 자율 에이전트 플랫폼 거버넌스, 지속 가능한 민첩성 설계 | 기반 구축에서 확장과 통제의 양면으로 |
| 모델 | 도메인 특정 언어 모델 | 대규모 정량 모델, 음성 추론 모델, 월드 모델 | 언어 모델의 특화에서 언어 밖 데이터로 |
| 에이전트 | 멀티에이전트 시스템 | AI 컨텍스트 플랫폼, 코딩 에이전트 하네스, AI 에이전트 아이덴티티 | 만드는 단계에서 관리하는 단계로 |
| 개발·소프트웨어 | AI 네이티브 개발 플랫폼 | 일회성 애플리케이션 | 소프트웨어의 수명이 짧아진다는 전제로 |
| 물리 세계 | 피지컬 AI | 월드 모델 | 피지컬 AI의 두뇌 기술이 독립 항목으로 |
| 보안 | 선제적 사이버보안, AI 보안 플랫폼, 암호화 컴퓨팅, 디지털 프로비넌스 | AI 에이전트 아이덴티티, 자율 노출 해결 | 에이전트라는 새 행위자의 권한 관리와 자율 방어로 |
| 주권 | 지리적 이원화 | 소버린 테크 | 워크로드 이전에서 기술 스택 전체의 탈출 가능성으로 |
| 컴퓨팅 | AI 슈퍼컴퓨팅 플랫폼 | 웻웨어 서비스 | 자원 통합에서 에너지 한계의 대안 탐색으로 |

```mermaid
flowchart LR
    S26["2026<br/>AI를 기본 구조로 설계한다<br/>구축"] ==>|"지출은 늘고 성과는 더디다<br/>에이전트가 업무 시스템에 들어온다<br/>전력·메모리 제약이 드러난다"| S27["2027<br/>자율성을 넓히되 운영 통제권을 유지한다<br/>통제와 증명"]
```

> 참고 : 두 해의 목록은 서로 이어지는 관계로 발표된 것이 아니어서, 위 짝짓기는 Gartner가 정한 것이 아니라 역할이 비슷한 항목끼리 묶은 비교다. 2026년 항목 중 2027년 목록에 없는 것(AI 슈퍼컴퓨팅, 암호화 컴퓨팅, 디지털 프로비넌스 등)이 중요도를 잃었다는 뜻은 아니며, 2027년 목록은 새로 부각되는 항목 위주로 구성됐다.

> 출처 : [Gartner Identifies the Top Strategic Technology Trends for 2027 (Gartner, 2026.10.20)](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027) [B]

> 출처 : [Gartner's top tech trends for 2027 expand and constrain AI capabilities (Network World, 2026.10.20)](https://www.networkworld.com/article/4238030/gartners-top-tech-trends-for-2027-expand-and-accelerate.html) [C]

> 출처 : [가트너, 2027년 10대 전략 기술 트렌드 발표 (벤처스퀘어, 2026.10.21)](https://www.venturesquare.net/1121714/) [C]

> 출처 : [가트너 선정 2026년 세계 10대 기술 트렌드 (GeekNews, 2025.10.31)](https://news.hada.io/topic?id=24045) [C]

> 출처 : [가트너, 2026년 10대 전략 기술 트렌드 제시 (SAP Korea, 2026.01.16)](https://news.sap.com/korea/?p=8156) [C]

### 달라진 점 세 가지와 이유

- **첫째, 질문이 "무엇을 구축할까"에서 "어떻게 통제하고 증명할까"로 바뀐다.**
  - 이유: 지출은 빠르게 늘지만 재무 성과는 더디게 따라온다. 투자자와 경영진이 성과 증명과 비용 통제를 요구하는 단계에 들어섰다.
  - 근거: Gartner는 세계 AI 지출이 2026년 약 $2.75조에서 2027년 약 $4조(+47.5%)로 늘 것으로 본다. 반면 McKinsey 조사에서 AI가 EBIT에 기여했다는 응답은 37%로 전년과 거의 같고, 고성과 기업은 약 6%다. Gartner는 비용 증가, 불분명한 가치, 부족한 리스크 통제로 에이전틱 AI 프로젝트의 40% 이상이 2027년 말까지 취소될 것으로 예측한다.

> 출처 : [Gartner Forecasts AI Infrastructure Spending to Represent 59% of Total Global AI Spending in 2027 (Gartner, 2026.11.12)](https://www.gartner.com/en/newsroom/press-releases/2026-11-12-gartner-forecasts-artificial-intelligence-infrastructure-spending-to-represent-59-percent-of-total-global-artificial-intelligence-spending-in-2027) [B]

> 출처 : [The state of AI in 2026: On the road to ROI (McKinsey, 2026.08)](https://www.mckinsey.com/the-state-of-ai) [B]

> 출처 : [Gartner Predicts Over 40% of Agentic AI Projects Will Be Canceled by End of 2027 (Gartner, 2025.06.25)](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) [B]

- **둘째, 에이전트가 단일 항목에서 여러 개의 통제 장치로 분화한다.**
  - 이유: 에이전트가 실제 업무 시스템에 접근해 행동하기 시작하면서, 맥락을 공급하고, 결과를 검증하고, 권한을 제한하는 장치가 각각 필요해졌다.
  - 근거: McKinsey 조사에서 매출 $10억 이상 대기업의 40%가 AI 에이전트를 확대 적용 중이다(전년 27%). IDC는 2028년까지 G2000 기업의 70%가 에이전트의 결정을 지속 검증할 수 있게 될 것으로 보며, 현재 수준은 14%다. 에이전트가 만드는 검증 격차가 2026년 목록에는 없던 항목들(컨텍스트 플랫폼, 하네스, 에이전트 아이덴티티)을 만들어냈다.

> 출처 : [The state of AI in 2026: On the road to ROI (McKinsey, 2026.08)](https://www.mckinsey.com/the-state-of-ai) [B]

> 출처 : [IDC FutureScape 2027 predicts 60% of enterprises will run a majority of their business processes AI-first by 2029 (IDC, 2026.10.27)](https://www.idc.com/resource-center/press-releases/idc-futurescape-2027-predicts-60-of-enterprises-will-run-a-majority-of-their-business-processes-ai-first-by-2029-up-from-13-in-2026/) [B]

- **셋째, 전력·메모리·공급업체 종속 같은 제약 조건이 독립 트렌드로 올라온다.**
  - 이유: AI 지출의 59%가 인프라에 들어가면서 물리적 공급 한계가 전략 변수가 됐다. 한계에 부딪힌 영역에서 대안 기술과 대안 구조가 부각된다.
  - 근거: IEA는 데이터센터 전력 수요가 2030년까지 두 배 이상, 약 945TWh로 늘 것으로 보며 2025년에 이미 17% 증가했다. SK하이닉스 CEO는 2027년을 메모리 부족의 "최악의 해"로 전망했다. 이런 제약이 웻웨어(에너지 대안)와 소버린 테크(공급업체 탈출) 항목의 배경이다.

> 출처 : [Energy and AI: Energy demand from AI (IEA, 2025.04)](https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai) [A]

> 출처 : [Key questions on energy and AI: Executive summary (IEA)](https://iea.org/reports/key-questions-on-energy-and-ai/executive-summary) [A]

> 출처 : [SK Hynix says 2027 will be the worst year for memory shortage (Tom's Hardware)](https://www.tomshardware.com/pc-components/dram/sk-hynix-says-2027-will-be-the-worst-year-for-memory-shortage-forecasts-crunch-to-last-until-2030-ceo-shares-grim-outlook-on-the-day-sk-hynix-gets-listed-on-nasdaq) [C]

## 2. 테마 1. 비텍스트 AI

비텍스트 AI는 언어 모델이 약한 수치 분석, 음성 대화, 물리 세계 예측으로 AI의 적용 범위를 넓히는 흐름이다. Gartner는 이 단계가 이미 시작됐으며 앞으로 1~3년 동안 이어질 것으로 본다.

| 키워드 | 정의 | 핵심 전망(Gartner) | 근거 수준 |
| --- | --- | --- | --- |
| 대규모 정량 모델 | 수치·시계열·시뮬레이션 데이터로 학습한 분석 특화 모델 | 2030년까지 주요 기업의 전략 예측·운영 모델링 과제 25%에서 LLM을 대체한다 | Gartner 단독, 벤더 사례 중심 (추정) |
| 음성 추론 모델 | 음성을 텍스트로 바꾸지 않고 직접 추론하는 음성 AI | 2030년까지 기업 음성 상호작용의 70% 이상을 자율 처리한다(2026년 10% 미만) | Gartner 단독, 시장 성장 신호는 복수 (추정) |
| 월드 모델 | 공간·시간·인과를 학습해 행동 전에 결과를 시뮬레이션하는 모델 | 2030년까지 로보틱스 애플리케이션의 40%가 활용한다(2025년 1% 미만) | Gartner 단독, 투자 규모는 복수 출처 확인 (추정) |

> 출처 : [Gartner's top tech trends for 2027 expand and constrain AI capabilities (Network World, 2026.10.20)](https://www.networkworld.com/article/4238030/gartners-top-tech-trends-for-2027-expand-and-accelerate.html) [C]

```mermaid
flowchart LR
    T["테마 1. 비텍스트 AI"] --> L["대규모 정량 모델<br/>수치·시계열 분석<br/>2030년 과제의 25%에서 LLM 대체"]
    T --> V["음성 추론 모델<br/>음성을 직접 추론<br/>2030년 음성 상호작용의 70% 이상 자율 처리"]
    T --> W["월드 모델<br/>행동 전 결과 시뮬레이션<br/>2030년 로보틱스의 40% 활용"]
    L --> R["키워드: 자율"]
    V --> R
    W --> R
```

### 2.1 대규모 정량 모델(Large Quantitative Models)

- **정의**: 수치, 시계열, 과학, 시뮬레이션 데이터로 학습해 위험 모델링, 성능 최적화, 시나리오 분석에 쓰는 모델이다. Gartner는 모듈형 하이브리드 신경망으로 설명한다.
- **왜 지금 부상했나**: AI가 전략적 의사결정에 투입되면서 LLM의 한계가 드러났다. LLM은 엄밀한 예측, 시뮬레이션, 정량 분석을 위해 설계된 모델이 아니고, 확률적 추정을 내놓기 때문에 정확도와 컴플라이언스 위험이 따른다.
- **근거**: Gartner는 LQM이 사후 대응이 아니라 사전 시뮬레이션 중심의 의사결정으로 옮겨가게 돕는다고 설명한다. 2026년 3월 보고서에서는 금융·과학 문제에서 다른 모델을 대체할 것으로 봤고, 2026년 10월에는 LQM이 피지컬 AI의 기반이 된다는 분석을 냈다.
- **다른 기관은 어떻게 보나**: 같은 방향의 주장은 SandboxAQ, Aviso 같은 벤더에서 나온다. 이들은 경제 대부분이 언어가 아니라 정량 관계에 기반한다고 주장한다. 다만 독립 기관의 실증 데이터는 확인되지 않아, Gartner의 25% 수치는 단독 전망(추정)으로 본다.
- **한계와 반대 시각**: LQM이라는 용어의 업계 합의가 없고 벤더 마케팅 용어와 섞여 쓰인다. 도입에는 데이터 준비, 인프라, 정량 결과를 해석할 인력이 필요하다는 점이 Gartner 자신의 권고에도 들어 있다.

> 출처 : [Large Quantitative Models Move AI From Answers to Analysis (Gartner, 2026.11.23)](https://www.gartner.com/en/articles/large-quantitative-models-ai-analysis) [B]

> 출처 : [Emerging Tech: AI Vendor Race: Large Quantitative Models Are the Engine Behind Physical AI (Gartner, 2026.10.14)](https://www.gartner.com/en/documents/8504977) [B]

> 출처 : [가트너, 2027년 10대 전략 기술 트렌드 공개 (CIO Korea, 2026.10.21)](https://www.cio.com/article/4238175/가트너-2027년-10대-전략-기술-트렌드-공개ai-자율화-속.html) [C]

> 출처 : [Beyond LLMs: How SandboxAQ's large quantitative models could optimize enterprise AI (VentureBeat)](https://venturebeat.com/ai/beyond-llms-how-sandboxaqs-large-quantitative-models-could-optimize-enterprise-ai/) [C]

### 2.2 음성 추론 모델(Voice Reasoning Models)

- **정의**: 음성을 텍스트로 변환하는 단계를 거치지 않고 오디오를 직접 추론해, 대화의 맥락과 의도를 파악하고 다음 행동을 결정하는 음성 AI이다.
- **왜 지금 부상했나**: 음성은 기업에서 가장 많은 상호작용이 일어나는 채널이다. 그런데 지난 10년간 고객 지원 자동화가 발전했는데도 정확도, 속도, 문제 해결률이 기업이 요구하는 수준에 못 미쳤다. 음성 → 텍스트 → 추론 → 음성으로 이어지는 단계형 구조에서 오디오를 직접 처리하는 구조로 옮겨가는 움직임이 2026년에 두드러졌다.
- **근거**: Gartner는 2030년까지 기업 음성 상호작용의 70% 이상을 자율 처리할 것으로 본다(2026년 10% 미만). 시장 신호는 있다. Twilio는 자체 음성 셀프서비스 사용량이 전년 대비 50% 넘게 늘었다고 밝혔고, 업계 매체는 2026년을 음성 AI가 기업 도입의 문턱을 넘은 해로 평가한다.
- **다른 기관은 어떻게 보나**: 성장 방향은 일치하지만 속도에는 온도차가 있다. 컨택센터 고객사는 작게 시작하고 있고, 여러 단계를 자율 처리하는 복잡한 업무는 다음 단계로 남아 있으며 구축 역량과 비용이 이미 부담이라는 보도가 있다. 음성 도입의 가장 큰 기술 장벽은 지능이 아니라 응답 지연이라는 벤더의 진단도 있다.
- **한계와 반대 시각**: 70%는 Gartner 단독 전망(추정)이고, "자율 처리"의 정의(상담 종결인지, 일부 대응인지)가 공개돼 있지 않다. 현재 집계되는 성장 수치는 대부분 벤더가 직접 발표한 것이다.

> 출처 : [Why Voice AI Adoption Is Accelerating in 2026 (CX Today, 2026.06.10)](https://www.cxtoday.com/contact-center/why-voice-ai-adoption-is-accelerating-in-2026/) [C]

> 출처 : [What Are Contact Centers Actually Doing With AI? (CMSWire, 2026.10.29)](https://www.cmswire.com/contact-center/what-are-contact-centers-actually-doing-with-ai/) [C]

> 출처 : [Enterprise agentic AI (Dialpad)](https://www.dialpad.com/blog/enterprise-agentic-ai/) [C]

### 2.3 월드 모델(World Models)

- **정의**: 물리적·가상 환경의 추상적 표현을 학습해, 공간, 시간, 인과를 이해하고 행동하기 전에 미래 상태를 시뮬레이션하는 모델이다.
- **왜 지금 부상했나**: 로봇과 자율주행은 현실에서 학습 데이터를 모으기 어렵고 위험하며, 드문 상황은 반복 재현하기도 어렵다. 시뮬레이션 안에서 정책을 시험하고 학습 데이터를 만들 수 있는 모델이 필요해졌다. 로보틱스·자율주행·공간 컴퓨팅 투자가 이 모델의 개발 속도를 높이고 있다.
- **근거**: 세계경제포럼(WEF)은 월드 모델을 2026년 10대 신흥 기술 보고서에서 다뤘다. Yann LeCun의 AMI Labs가 $10.3억을 조달했고, 이 분야의 2026년 조달액은 $32억으로 추정된다(Dealroom). NVIDIA는 오픈 모델인 Cosmos 3을 공개했다. Gartner는 2030년까지 로보틱스 애플리케이션의 40%가 월드 모델을 쓸 것으로 본다.
- **다른 기관은 어떻게 보나**: 투자 흐름은 복수 출처에서 일치한다. 반면 접근법은 갈려 있다. 잠재 표현을 예측하는 방식(JEPA), 영상 생성형 시뮬레이터(Cosmos, Genie), 행동까지 예측하는 4D 모델이 각자 다른 벤치마크로 경쟁한다. 데이터 병목과 인프라 제약 때문에 실제 배치가 늦어질 수 있다는 분석도 있다.
- **한계와 반대 시각**: 1%에서 40%로 가는 Gartner 전망은 단독 수치(추정)다. "월드 모델"이 영상 생성 모델과 물리 시뮬레이터를 모두 가리키는 등 용어 범위가 넓어 도입률 집계 기준이 불분명하다.

> 출처 : [How world models could help AI navigate the physical world (World Economic Forum, 2026.08.14)](https://www.weforum.org/stories/artificial-intelligence/world-models-help-ai-navigate-physical-world/) [B]

> 출처 : [Into the Omniverse: How open world models push the frontier of physical AI (WWT, 2026.09.11)](https://www.wwt.com/article/partner-pov-into-the-omniverse-how-open-world-models-push-the-frontier-of-physical-ai) [C]

> 출처 : [World models: the week physical AI shipped a robot hand (AI Weekly, 2026.05.13)](https://aiweekly.co/issues/world-models-the-week-physical-ai-shipped-a-robot-hand) [C]

> 출처 : [When AI learns to think in three dimensions: world models, robotics, and the physics problem (NEXT, 2026.02)](https://nextconf.eu/2026/02/when-ai-learns-to-think-in-three-dimensions-world-models-robotics-and-the-physics-problem/) [C]

## 3. 테마 2. 에이전트 거버넌스

에이전트 거버넌스는 에이전트에게 맥락을 주고, 만든 결과를 검증하고, 권한을 부여하고, 드러난 취약점을 스스로 막게 하는 네 가지 통제 장치를 묶은 테마다. Gartner는 이 테마를 3~5년 범위로 본다. 에이전트가 만드는 속도를 사람의 확인 속도가 따라가지 못한다는 문제의식이 네 항목에 공통으로 깔려 있다.

| 키워드 | 통제 대상 | 핵심 전망(Gartner) | 근거 수준 |
| --- | --- | --- | --- |
| AI 컨텍스트 플랫폼 | 에이전트가 읽는 데이터의 의미 | 의미 중심의 AI 준비 데이터로 2027년까지 에이전트 정확도 최대 80% 향상, 비용 최대 60% 절감 | Gartner 단독 (추정) |
| 코딩 에이전트 하네스 | 에이전트가 만든 코드와 작업 흐름 | 사람의 사후 검토에서 폐쇄 루프 통제로 이동("거버넌스 역전") | 정성 전망, 조사 수치는 벤더 중심 |
| AI 에이전트 아이덴티티 | 에이전트의 신원과 권한 | 2028년까지 기업 침해의 25%가 에이전트 오남용에서 비롯 | Gartner 단독 (추정) |
| 자율 노출 해결 | 발견된 취약점의 차단 | 취약점 격리 시간이 수 주에서 48시간 미만으로 단축(2031년) | Gartner 단독 (추정) |

> 출처 : [Gartner's top tech trends for 2027 expand and constrain AI capabilities (Network World, 2026.10.20)](https://www.networkworld.com/article/4238030/gartners-top-tech-trends-for-2027-expand-and-accelerate.html) [C]

```mermaid
flowchart LR
    AG["자율 에이전트<br/>만드는 속도가 확인 속도를 앞선다"] --> C1["AI 컨텍스트 플랫폼<br/>무엇을 읽는가: 데이터의 의미"]
    AG --> C2["코딩 에이전트 하네스<br/>무엇을 만들었나: 코드와 작업 흐름 검증"]
    AG --> C3["AI 에이전트 아이덴티티<br/>누구인가: 신원과 권한"]
    AG --> C4["자율 노출 해결<br/>무엇이 뚫렸나: 취약점 자동 차단"]
    C1 --> K["키워드: 통제 · 증명"]
    C2 --> K
    C3 --> K
    C4 --> K
```

> 출처 : [Gartner Identifies the Top Strategic Technology Trends for 2027 (Gartner, 2026.10.20)](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027) [B]

### 3.1 AI 컨텍스트 플랫폼(AI Context Platform)

- **정의**: 데이터의 구조보다 의미(정의, 관계, 규칙, 권한)를 먼저 정리해 에이전트가 기업 데이터를 올바르게 해석하게 만드는 계층이다. 의미 계층(semantic layer)과 온톨로지가 핵심 요소다.
- **왜 지금 부상했나**: 에이전트는 데모에서는 뛰어나지만 기업 환경에서는 개념이 흩어져 있고, 규칙이 암묵적이며, 같은 지표도 시스템마다 정의가 다르다. 모델을 더 좋은 것으로 바꿔도 이 문제는 남는다. 병목이 모델의 추론력에서 맥락의 품질로 옮겨 간 것이다.
- **근거**: Gartner는 의미 중심의 AI 준비 데이터가 2027년까지 에이전트 정확도를 최대 80% 높이고 비용을 최대 60% 낮출 것으로 본다. 공개 벤치마크에서는 기업 SQL 데이터베이스에 지식 그래프를 붙이자 GPT-4의 정답률이 16%에서 54%로 올랐다는 사례가 있다. 2026년 상반기에는 Databricks, AWS, Microsoft, Snowflake가 같은 달(6월)에 맥락 계층 도구를 잇달아 내놓았다.
- **다른 기관은 어떻게 보나**: 방향은 일치한다. 데이터 관리 업계는 2026년을 맥락 연결에 집중한 해로 정리하고, MIT Sloan 연구자들도 데이터 접근 권한만으로는 AI가 데이터를 이해하지 못한다고 지적한다. 다만 "최대 80%"와 "최대 60%"는 최선의 경우를 말하는 상한이며, 평균 효과를 뜻하지 않는다.
- **한계와 반대 시각**: 의미 계층과 온톨로지는 수십 년 된 개념이고, 구축 관행은 아직 성숙하지 않았다는 연구 지적이 있다. 근거로 든 사례 대부분이 데이터 플랫폼 벤더의 자료여서 판매 논리와 구분해서 읽어야 한다.

> 출처 : [The Agent Context Layer for Trustworthy Data Agents (Snowflake, 2026.03.19)](https://www.snowflake.com/content/snowflake-site/global/en/blog/agent-context-layer-trustworthy-data-agents) [C]

> 출처 : [Upgrade your context, not your model (AWS Builder Center)](https://builder.aws.com/content/3LZDluXvDBDcbYbWdjJDzjYKPkE/upgrade-your-context-not-your-model) [C]

> 출처 : [Data management vendors race to connect AI with context (TechTarget, 2026)](https://www.techtarget.com/data-technologies/news/366646161/Data-management-vendors-race-to-connect-AI-with-context) [C]

> 출처 : [Why a semantic layer is pivotal to your AI strategy (MIT Sloan Management Review)](https://mitsloan.mit.edu/ideas-made-to-matter/why-a-semantic-layer-pivotal-to-your-ai-strategy) [B]

### 3.2 코딩 에이전트 하네스(AI Coding Agent Harness)

- **정의**: 코딩 에이전트가 코드를 쓰고, 테스트하고, 고치는 과정을 둘러싸는 통제 구조다. 사람이 결과를 나중에 검토하던 방식을, 에이전트의 작업 안에서 검증이 계속 돌아가는 폐쇄 루프로 바꾼다. Gartner는 이를 "거버넌스 역전"이라 부른다.
- **왜 지금 부상했나**: 코드가 만들어지는 속도가 확인되는 속도를 앞질렀다. Sonar의 2027 조사(개발자와 엔지니어링 관리자 1,026명)에서 AI가 생성하거나 크게 거든 코드는 커밋의 65%로, 전년 42%에서 올랐고 응답자들이 2027년에야 닿을 것으로 본 수준에 1년 만에 도달했다. 같은 조사에서 76%가 AI 코드를 검증 속도보다 빨리 만든다고 답했고, 커밋 전에 항상 확인하는 비율은 48%에서 39%로 떨어졌다.
- **근거**: Qodo 조사에서는 응답 조직의 89%가 AI 관련 운영 장애를 겪었고, 기존 절차가 충분하다고 본 엔지니어링 리더는 3.7%였다. Forrester는 2027년 AI 플랫폼 결정의 4분의 3을 하네스가 좌우한다고 보고, AI가 만든 코드가 일으키는 대규모 장애를 2027년 예측에 포함했다.
- **다른 기관은 어떻게 보나**: IDC는 2028년까지 G2000 기업의 70%가 에이전트의 결정을 지속적으로 검증하게 될 것으로 보며 현재 수준은 14%다. 검증이 병목이라는 진단은 세 기관이 같다. McKinsey 조사에서는 응답자의 32%가 에이전트 코딩 도구로 직접 만들 수 있다는 이유로 소프트웨어 구매를 접었다고 답해, 코드 생산이 늘수록 검증 수요도 늘 것임을 뒷받침한다.
- **한계와 반대 시각**: Sonar와 Qodo는 코드 검증 제품을 파는 회사이므로 "검증이 병목"이라는 결론이 판매 논리와 겹친다. 개발자 자기 보고식 조사여서 실제 코드 품질과 장애율을 직접 측정한 값이 아니다. 조사마다 "AI 생성 코드" 정의가 달라 비율을 서로 견주기도 어렵다(JetBrains 조사는 에이전트가 전부 작성한 비율을 약 47%로 보고했는데 응답 구성이 다르다).

> 출처 : [State of Code Developer Survey Report 2027 (Sonar, 2026)](https://www.sonarsource.com/blog/state-of-code-developer-survey-report-2027/) [C]

> 출처 : [2026 State of AI Code Quality (Qodo)](https://www.qodo.ai/?p=22117) [C]

> 출처 : [How much code do developers really let agents write? (JetBrains Research, 2026.08)](https://blog.jetbrains.com/research/2026/08/how-much-code-do-developers-really-let-agents-write/) [C]

> 출처 : [Most devs don't trust AI-generated code, but fail to check it anyway (The Register, 2026.01.09)](https://www.theregister.com/2026/01/09/devs_ai_code/) [C]

> 출처 : [IDC FutureScape 2027 predicts 60% of enterprises will run a majority of their business processes AI-first by 2029 (IDC, 2026.10.27)](https://www.idc.com/resource-center/press-releases/idc-futurescape-2027-predicts-60-of-enterprises-will-run-a-majority-of-their-business-processes-ai-first-by-2029-up-from-13-in-2026/) [B]

### 3.3 AI 에이전트 아이덴티티(AI Agent Identity)

- **정의**: 에이전트마다 검증 가능한 신원을 부여하고, 실행 중의 의도, 목적, 행동, 맥락을 계속 대조해 권한을 조정하는 방식이다. Gartner는 이를 동적 복합 신원 모델이라고 부른다.
- **왜 지금 부상했나**: 기존 신원 체계(Active Directory, LDAP, 초기 PAM)는 사람을 기준으로 설계됐고 기계는 예외였다. 에이전트는 인증만 하는 것이 아니라 스스로 행동하므로, 사람 계정처럼 한 번 권한을 주고 두는 방식이 맞지 않는다. 누가 시켰고 무엇을 했는지 추적할 수 없으면 책임 소재가 사라진다.
- **근거**: Gartner는 2028년까지 기업 침해의 25%가 에이전트 오남용에서 비롯될 것으로 본다. 규모는 이미 크다. Palo Alto Networks 2026 조사(리더 2,900여 명)는 사람 한 명당 기계 신원이 평균 109개이고 AI 에이전트가 가장 빠르게 느는 부분이며 향후 12개월간 에이전트가 85% 늘 것이라고 한다. 같은 조사에서 에이전트의 34%, 기계 신원의 37%가 재무 기록 등 가치 높은 시스템에 접근할 수 있다.
- **다른 기관은 어떻게 보나**: 방향은 같지만 비율은 기관마다 다르다. CyberArk 2025 조사는 82:1, KPMG 2026은 약 80:1, Palo Alto 2026은 109:1이다. 정의(서비스 계정, 인증서, 토큰 포함 여부)와 표본이 달라서이며, "수십 배에서 100배 이상"이라는 규모로 보는 것이 맞다. 싱가포르 IMDA의 에이전트 거버넌스 프레임워크(2026.01)도 에이전트 신원 관리를 핵심 통제로 꼽는다.
- **한계와 반대 시각**: 신원 비율 수치는 대부분 보안 벤더의 설문이고 벤더가 신원 제품을 판다. Gartner의 25%는 단독 전망(추정)이며 "에이전트 오남용"의 범위가 공개돼 있지 않다.

> 출처 : [Machine identities outnumber humans 109 to 1 (Help Net Security, 2026.05.14)](https://www.helpnetsecurity.com/2026/05/14/2026-identity-security-landscape-report/) [C]

> 출처 : [2026 Identity Security Landscape (Palo Alto Networks)](https://www.paloaltonetworks.com/idira/idira-identity-security-landscape) [C]

> 출처 : [Machine identities outnumber humans 82 to 1 (VentureBeat, CyberArk 조사 인용)](https://venturebeat.com/infrastructure/machine-identities-outnumber-humans-82-to-1-legacy-iam-cant-keep-up) [C]

> 출처 : [Identity breaches are on the rise (TechRadar, 2026)](https://www.techradar.com/pro/security/identity-breaches-are-on-the-rise-and-are-only-getting-worse-so-how-can-your-business-stay-safe) [C]

### 3.4 자율 노출 해결(Autonomous Exposure Remediation)

- **정의**: 취약점이나 설정 오류 같은 노출을 찾아 우선순위를 매기고 검증한 뒤 격리하거나 고치는 과정을, 사람의 티켓 처리 없이 정해진 가드레일 안에서 자동으로 실행하는 방식이다.
- **왜 지금 부상했나**: 공격 쪽은 이미 AI로 빨라졌는데 방어 쪽의 수리 속도는 그대로다. 2026년 4월 Anthropic이 Project Glasswing의 일부로 공개한 최첨단 모델처럼, 운영 소프트웨어의 취약점을 사람 연구자 수준의 깊이로 자율 탐지하고 악용하는 능력이 알려지면서 취약점 발견량이 급증할 것이라는 우려가 커졌다.
- **근거**: Google Mandiant의 M-Trends 2026은 평균 악용 소요 시간을 마이너스 7일로 집계했다. 패치가 나오기 전에 악용이 시작되는 경우가 평균적으로 나타났다는 뜻이다. 반면 Verizon 2026 DBIR에서 중요 취약점의 패치 중앙값은 32일에서 43일로 늘었다. 공격은 패치보다 앞서는데 수리는 더 느려진 것이다. Gartner는 2031년까지 취약점 격리 시간이 수 주에서 48시간 미만으로 줄 것으로 본다.
- **다른 기관은 어떻게 보나**: 방향에는 공감대가 있다. Cloud Security Alliance는 발견과 수리의 간극이 가장 큰 문제라고 하고, Qualys는 자율 수리로 CISA KEV 취약점의 수리 시간을 14일로 줄였다고 주장한다(업계 평균 1개월 19일). 다만 시기는 다르다. Gartner의 "2031년 48시간"은 6년 뒤 목표이고 Qualys의 14일은 이미 달성했다는 현재 값이어서 서로 같은 지표가 아니다.
- **한계와 반대 시각**: 2025년에 공개된 취약점 48,172건 중 원격 악용이 가능하고 실제 무기화된 것은 357건에 그쳤다는 분석이 있다. 모든 노출을 빨리 고치는 것보다 어느 것이 진짜 위험인지 가려내는 일이 먼저라는 뜻이다. 자동 패치가 운영 시스템을 깨뜨릴 위험이 있어, 가드레일과 단계 배포가 같이 가야 한다. Qualys 수치는 판매 제품의 성과 주장이며 마이너스 7일은 관찰된 캠페인에 한정된 평균이다.

> 출처 : [The AI-Driven Patch Wave (Cloud Security Alliance, 2026.05.10)](https://labs.cloudsecurityalliance.org/research/ai-accelerated-patch-wave-enterprise-remediation-model-v1-cs/) [C]

> 출처 : [The Autonomous Engine Behind Remediation, and What Finally Makes It Safe (Qualys, 2026.09.17)](https://blog.qualys.com/product-tech/2026/09/17/the-autonomous-engine-behind-remediation-and-what-finally-makes-it-safe) [C]

> 출처 : [The Mythos Inflection Point (Qualys, 2026.04.10)](https://blog.qualys.com/product-tech/2026/04/10/the-mythos-inflection-point-dealing-with-the-upcoming-vulnerability-disclosure-avalanche-and-compressed-exploitation-window) [C]

> 출처 : [AI-Driven Exploitation Is Destroying (The Hacker News, 2026.06)](https://thehackernews.com/2026/06/ai-driven-exploitation-is-destroying.html) [C]

> 출처 : [Analysis of one billion CISA KEV remediation records (BleepingComputer, 2026)](https://www.bleepingcomputer.com/news/security/analysis-of-one-billion-cisa-kev-remediation-records-exposes-limits-of-human-scale-security) [C]

## 4. 테마 3. 지속 가능한 민첩성

지속 가능한 민첩성은 바뀌는 환경에서 오래 버티기 위한 설계를 묶은 테마다. 기술 스택에서 빠져나올 출구를 확보하고(소버린 테크), 소프트웨어를 오래 쓰는 자산에서 쓰고 버리는 소모품으로 다루고(일회성 애플리케이션), 전력 한계를 다른 컴퓨팅 방식으로 우회하려는 시도(웻웨어 서비스)가 여기에 든다. Gartner는 이 테마를 5년 이상의 장기 항목으로 분류한다. 세 항목 모두 예측 시점이 2029~2031년이어서 앞의 두 테마보다 수치의 불확실성이 크다.

| 키워드 | 정의 | 핵심 전망(Gartner) | 근거 수준 |
| --- | --- | --- | --- |
| 소버린 테크 | 핵심 공급자에서 기술적·법적으로 현실적인 탈출구를 주는 하드웨어, 소프트웨어, 데이터베이스, AI 모델 | 2030년까지 미국·중국 밖 규제 대상 조직의 75% 이상이 디지털 주권 전략 채택 | Gartner 문서 간 표현 차이 있음 |
| 일회성 애플리케이션 | 목적을 다하면 의도적으로 폐기하도록 만든 용도 한정 앱 | 신규 애플리케이션의 80%가 일회성 (2029·2030·2031년으로 문서마다 다름) | Gartner 단독, 시점 불일치 (추정) |
| 웻웨어 서비스 | 살아 있는 신경세포를 연산 자원으로 쓰고 서비스로 접근하는 방식 | 2030년까지 저전력 AI를 우선하는 기업의 25%가 생물학적 컴퓨팅 도입 | Gartner 단독 (추정) |

> 출처 : [Gartner Identifies the Top Strategic Technology Trends for 2027 (Gartner, 2026.10.20)](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027) [B]

```mermaid
flowchart LR
    P["제약 조건<br/>공급자 종속 · 소프트웨어 수명 단축 · 전력 한계"] --> S1["소버린 테크<br/>공급자에서 빠져나올 출구"]
    P --> S2["일회성 애플리케이션<br/>쓰고 버리는 소프트웨어"]
    P --> S3["웻웨어 서비스<br/>저전력 대안 컴퓨팅"]
    S1 --> K1["키워드: 주권"]
    S2 --> K1
    S3 --> K2["키워드: 제약"]
```

> 출처 : [Gartner's top tech trends for 2027 expand and constrain AI capabilities (Network World, 2026.10.20)](https://www.networkworld.com/article/4238030/gartners-top-tech-trends-for-2027-expand-and-accelerate.html) [C]

### 4.1 소버린 테크(Sovereign Tech)

- **정의**: 데이터, 운영, 기술, AI 전 단계에서 특정 공급자나 국가에 묶이지 않도록 설계하는 기술 묶음이다. Gartner는 핵심 공급자에서 기술적·법적으로 현실적인 탈출구를 주는 하드웨어, 소프트웨어, 데이터베이스, AI 모델로 정의한다. 데이터를 국내에 두는 데이터 레지던시보다 넓은 개념이다.
- **왜 지금 부상했나**: 공급자의 서비스 중단이나 지정학적 차단이 실제 위험으로 인식되기 시작했다. 유럽에서는 미국 CLOUD Act가 미국 기업에 해외 저장 데이터까지 제출을 요구할 수 있어 우려가 컸다. Gartner는 2025년 서유럽 CIO의 61%가 지정학 때문에 현지 클라우드 공급자 의존을 늘릴 것으로 조사했다.
- **근거**: Gartner는 2030년까지 미국·중국 밖의 규제 대상 조직 75% 이상이 디지털 주권 전략을 채택하고, 2029년까지 EU 조직의 90% 이상이 전략을 갖출 것으로 본다. 소버린 클라우드 지출은 2026년 $800억으로 전년 대비 35.6% 늘 전망이다. 2027년에는 국가의 35%가 지역 특화 AI 플랫폼에 묶일 것으로 예상하며 이 비율은 2025년 5%에서 오른 것이다.
- **다른 기관은 어떻게 보나**: 수요와 현실의 격차가 크다. Synergy Research에 따르면 AWS, Microsoft, Google이 유럽 클라우드의 70%를 차지하고 유럽 업체는 15%다. 유럽 업체 점유율은 2017년 29%에서 2022년 15%로 떨어진 뒤 정체돼 있다. 주권 요구가 계약에 반영되고 있어도 점유율은 아직 움직이지 않았다. 규제 쪽은 오히려 속도를 늦췄다. EU AI Act 디지털 옴니버스는 고위험 AI 의무를 2027년 12월 2일(독립형)과 2028년 8월 2일(제품 내장형)로 미뤘다.
- **한계와 반대 시각**: Gartner의 75%는 문서마다 대상이 다르다. 2025년 11월 보도자료는 "미국 밖 모든 기업", 2027 트렌드 해설은 "미국·중국 밖 규제 대상 조직"이라고 쓴다. 대상이 좁아졌으므로 후자를 기준으로 읽어야 한다. Gartner는 완전한 주권이 현실적으로 불가능하다고 직접 말하고, 에어갭 클라우드는 기능이 적으며 혁신 예산이 주권 사업으로 옮겨 간다는 지적도 한다. 국가가 AI 주권에 GDP의 1%를 투자해야 한다는 전망은 비용 부담의 크기를 보여 준다.

> 출처 : [Gartner Predicts Digital Sovereignty Will Be a Core Component of National Security Strategies by 2030 (Gartner, 2026.11.11)](https://www.gartner.com/en/newsroom/press-releases/2026-11-11-gartner-predicts-digital-sovereignty-will-be-a-core-component-of-national-security-strategies-by-2030) [B]

> 출처 : [Gartner Survey Reveals Geopolitics Will Drive 61% of CIOs and IT Leaders in Western Europe to Increase Reliance on Local Cloud Providers (Gartner, 2025.11.12)](https://www.gartner.com/en/newsroom/press-releases/2025-11-12-gartner-survey-reveals-geopolitics-will-drive-61-percent-of-cios-and-information-technology-leaders-in-western-europe-to-increase-reliance-on-local-cloud-providers) [B]

> 출처 : [Gartner Predicts 35% of Countries Will Be Locked Into Region-Specific AI Platforms by 2027 (Gartner, 2026.01.29)](https://www.gartner.com/en/newsroom/press-releases/2026-01-29-gartner-predicts-35-percent-of-countries-will-be-locked-into-region-specific-ai-platforms-by-2027) [B]

> 출처 : [Europe set to treble sovereign cloud investment (The Register, 2026.02.09)](https://www.theregister.com/off-prem/2026/02/09/europe-set-to-treble-sovereign-cloud-investment/4798815) [C]

> 출처 : [European cloud providers hold 15% of local market share (DatacenterDynamics, Synergy Research 인용)](https://www.datacenterdynamics.com/en/news/european-cloud-providers-hold-15-of-local-market-share-synergy-research) [C]

> 출처 : [EU AI Act Update: Digital Omnibus Finalizes 8 Compliance Changes (Orrick, 2026.07.29)](https://www.orrick.com/en/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes) [C]

> 출처 : [How geopatriation is reshaping global cloud strategies (ITPro)](https://www.itpro.com/infrastructure/how-geopatriation-is-reshaping-global-cloud-strategy) [C]

### 4.2 일회성 애플리케이션(Disposable Applications)

- **정의**: 특정 업무 목적을 위해 만들고, 목적이 끝나거나 의미를 잃으면 의도적으로 폐기하는 애플리케이션이다. Gartner는 이 항목에서 문제의 중심이 만드는 일에서 언제 버릴지 아는 일로 옮겨 간다고 설명한다.
- **왜 지금 부상했나**: 기존 IT 운영 모델은 소프트웨어가 비싸고 느리게 만들어진다는 희소성을 전제로 짜였다. 그래서 한 번 만든 앱을 몇 년씩 유지·확장했다. AI 코딩 에이전트로 앱을 며칠, 몇 시간 만에 만들 수 있게 되면서 이 전제가 흔들린다. 만드는 비용이 내려가면 오래 쓸 이유도 줄어든다.
- **근거**: Gartner는 이 변화가 소프트웨어 지출 구조를 건드린다고 본다. 에이전트가 사람 대신 여러 앱을 거쳐 업무를 처리하면서 2030년까지 기업용 앱 지출 최대 $2,340억이 영향을 받는다. 이는 2030년 기업용 SaaS 지출의 약 20%다. McKinsey 조사에서는 응답자의 32%가 에이전트 코딩 도구로 직접 만들 수 있다는 이유로 소프트웨어 구매를 접은 적이 있다. 앞서 본 Sonar 조사에서 AI가 만들거나 크게 거든 코드가 커밋의 65%라는 수치와 같은 방향이다.
- **다른 기관은 어떻게 보나**: 같은 Gartner 안에서도 속도 판단이 갈린다. 2026년 3월 Gartner 문서는 에이전트가 기존 앱을 대규모로 대체하는 일은 2030년까지 매우 어렵다고 본다. 즉 새로 만드는 앱은 일회성으로 흐르더라도 기존 핵심 시스템은 쉽게 바뀌지 않는다는 뜻이다. 일회성 앱이 낳는 부담은 벤더도 지적한다. ServiceNow는 쓰고 버린 앱이 방치된 데이터, 잊힌 접근 권한, 아무도 추적하지 않는 에이전트를 남긴다고 경고한다.
- **한계와 반대 시각**: 80%라는 수치는 연도가 문서마다 다르다. 전략 예측(2029년, 사용 기간 1년 미만으로 정의), 트렌드 요약(2030년), 2026년 11월 해설(2031년)이 모두 80%를 쓴다. 정의와 시점이 달라 한 숫자로 확정하지 말고 2029~2031년 범위의 단독 전망(추정)으로 읽어야 한다. 앱을 쉽게 만들수록 거버넌스 부담이 커진다는 점도 Gartner가 직접 인정한다. 개발을 막아 앱 난립을 통제하려는 접근은 혁신만 막는 패배하는 전략이라는 것이 Gartner의 입장이다.

> 출처 : [Disposable Applications Shift Focus From Building to Retiring (Gartner, 2026.11.16)](https://www.gartner.com/en/articles/disposable-applications-ai) [B]

> 출처 : [Gartner's Top Strategic Technology Trends for 2027: Disposable Applications (Gartner, 2026.10.16)](https://www.gartner.com/en/documents/8387981) [B]

> 출처 : [Gartner Says $234 Billion in Enterprise Application Software Spend Is at Risk from Agentic AI (Gartner, 2026.07.01)](https://www.gartner.com/en/newsroom/press-releases/2026-07-01-gartner-says-us-dollars-234-billion-in-enterprise-application-software-spend-is-at-risk-from-agentic-artificial-intelligence) [B]

> 출처 : [The state of AI in 2026: On the road to ROI (McKinsey, 2026.08)](https://www.mckinsey.com/the-state-of-ai) [B]

> 출처 : [Software's fast fashion moment leads to AI waste (ServiceNow)](https://www.servicenow.com/workflow/ai/software-fast-fashion-moment-leads-ai-waste.html) [C]

### 4.3 웻웨어 서비스(Wetware as a Service)

- **정의**: 실험실에서 키운 인간 뇌 오가노이드(신경세포 덩어리)를 전극에 연결해 연산에 쓰고, 이를 클라우드로 접근하게 하는 방식이다. 전기 자극에 신경세포가 반응하는 정도를 디지털의 1과 0에 대응시킨다. Cortical Labs(호주)와 FinalSpark(스위스)가 하드웨어를 팔거나 클라우드 접근을 제공한다.
- **왜 지금 부상했나**: AI의 전력 수요가 한계에 부딪히고 있다. IEA는 데이터센터 전력 수요가 2030년까지 두 배 이상, 약 945TWh가 될 것으로 보며 2025년에만 17% 늘었다. 칩 공급 부족도 겹친다. 생물학적 뉴런은 연구실에서 계속 키울 수 있어 NVIDIA 같은 칩 제조사의 공급에 의존하지 않는다는 점이 부각된다.
- **근거**: Gartner는 저전력 AI를 우선하는 기업의 25%가 2030년까지 생물학적 컴퓨팅을 도입할 것으로 본다. 에너지 효율은 연구자들이 크게 주장한다. FinalSpark 공동 창업자는 생물학적 뉴런이 인공 뉴런보다 100만 배 에너지 효율적이라고 말하고, 회사의 목표는 100,000분의 1의 에너지로 AI를 구현하는 것이다. 존스홉킨스 연구는 AI 에너지를 100만~100억 분의 1로 줄일 수 있다고 본다.
- **다른 기관은 어떻게 보나**: 다른 컨설팅 기관의 같은 예측은 확인되지 않는다. 이 항목은 가장 외로운 전망이다. 과학 쪽 시각도 신중하다. 전문가들은 바이오컴퓨팅이 실리콘을 대체하기보다 보완할 것으로 본다.
- **한계와 반대 시각**: 효율 주장이 100,000배에서 100억 배까지 크게 달라 검증된 값이 아니다. AFP 보도에 따르면 현재 연산 능력은 세계를 돌리는 하드웨어와 경쟁하기에는 매우 멀다. 오가노이드 수명은 최대 약 6개월이고, 한 연구팀은 실험 도중 오가노이드가 죽어 처음부터 다시 해야 했다. 의식 여부를 둘러싼 윤리 질문도 남는다. 25%라는 도입률은 Gartner 단독 전망(추정)이며, 도입의 정의(연구용 접근인지 운영 환경 투입인지)가 공개돼 있지 않다.

> 출처 : [Energy demand from AI (IEA, 2025.04)](https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai) [A]

> 출처 : [Scientists use human mini-brains to power computers (Dawn/AFP, 2025.10.18)](https://www.dawn.com/news/1949654) [C]

> 출처 : [Scientists want to build 'living' computers (National Geographic, 2025.07.17)](https://www.nationalgeographic.com/science/article/brain-cells-organoids-computers-ai-energy) [C]

> 출처 : [These Living Computers Are Made from Human Neurons (Scientific American)](https://scientificamerican.com/article/these-living-computers-are-made-from-human-neurons) [C]

> 출처 : [Biocomputing (Journal of Medical Internet Research, 2026)](https://www.jmir.org/2026/1/e100949/PDF) [A]

## 5. 2027 전망

**2027년은 AI에 쓰는 돈과 AI가 스스로 하는 일이 함께 커지는 해이지만, 그 돈이 값을 했는지 보여 주고 AI의 행동에 책임질 사람을 정해 두는 일이 성패를 가르는 해다.**

지출은 늘고 있지만 성과는 아직 따라오지 않고, AI가 스스로 움직일수록 비용과 책임의 문제가 커진다. 여기에 전력과 메모리 공급이 속도를 제한한다.

```mermaid
flowchart TB
    D["2027년 정의<br/>돈과 자율성이 함께 커지고, 증명과 책임이 성패를 가른다"]
    A1["논거 1<br/>지출은 늘고 성과는 제자리"] --> D
    A2["논거 2<br/>비용은 사용량만큼 늘어 예측이 어렵다"] --> D
    A3["논거 3<br/>에이전트가 늘수록 책임 문제가 커진다"] --> D
    A4["논거 4<br/>전력과 메모리가 속도를 제한한다"] --> D
    A5["논거 5<br/>현장 관심이 일하는 AI로 옮겨 간다"] --> D
```

### 5.1 논거

- **논거 1. 돈은 빠르게 늘지만 성과는 그만큼 늘지 않았다.**
  - Gartner는 2027년 세계 AI 지출을 약 4조 달러로 전망한다. 2026년보다 47.5% 늘어난 규모다(Gartner 단독 전망, 추정). Forrester는 2027년 세계 기술 지출이 6조 달러를 넘고, 기업 기술 지출 5달러 중 1달러가 AI로 갈 것으로 본다. 반면 McKinsey 조사에서 AI가 영업이익(EBIT)에 도움이 됐다고 답한 응답자는 37%로 1년 전과 비슷하고, 도움이 크다고 답한 고성과 기업은 약 6%에 머문다. 돈은 늘었는데 성과를 낸 기업은 늘지 않았다는 뜻이다. 그래서 Forrester는 이미 2026년 예측에서 계획된 AI 지출의 25%가 2027년으로 미뤄질 것으로 봤고, 2027년에는 알려진 대기업 최소 3곳이 대표 AI 도입을 되돌리거나 1년 미룰 것으로 본다.

> 출처 : [Gartner Forecasts AI Infrastructure Spending to Represent 59% of Total Global AI Spending in 2027 (Gartner, 2026.11.12)](https://www.gartner.com/en/newsroom/press-releases/2026-11-12-gartner-forecasts-artificial-intelligence-infrastructure-spending-to-represent-59-percent-of-total-global-artificial-intelligence-spending-in-2027) [B]

> 출처 : [Predictions 2027: Disruption Unleashed (Forrester, 2026.10.21)](https://www.forrester.com/blogs/predictions-2027-disruption-unleashed/) [B]

> 출처 : [Predictions 2026: AI Moves From Hype To Hard Hat Work (Forrester, 2025.10.08)](https://www.forrester.com/blogs/predictions-2026-ai-moves-from-hype-to-hard-hat-work) [B]

> 출처 : [The state of AI in 2026: On the road to ROI (McKinsey, 2026.08.25)](https://www.mckinsey.com/the-state-of-ai) [B]

- **논거 2. AI 비용은 쓰는 만큼 늘어나, 미리 가늠하기 어렵다.**
  - AI는 호출할 때마다 비용이 든다. 에이전트가 스스로 호출을 늘리면 사람이 사용량을 예상하기 어렵다. McKinsey 조사에서 응답자의 약 20%는 토큰 비용 같은 운영비 때문에 AI 사용을 제한했다고 답했다. Gartner는 2028년까지 Global 500 기업의 60%가 AI가 호출되는 순간 비용을 보고 통제하는 AI FinOps를 도입하고, 2030년에는 공개 AI를 운영하는 조직의 80%가 호출을 일부러 늘려 비용만 키우는 "비용 소진 공격"을 겪을 것으로 본다(Gartner 단독 전망, 추정).

> 출처 : [Gartner Unveils Top Strategic Predictions for 2027 and Beyond (Gartner, 2026.09.15)](https://www.gartner.com/en/newsroom/press-releases/2026-09-15-gartner-unveils-top-strategic-predictions-for-2027-and-beyond) [B]

> 출처 : [Things to come: Agentic explosions, AI costs, and the rise of the evidence custodian (Cyber Daily, 2026.09.15)](https://www.cyberdaily.au/digital-transformation/14187-things-to-come-agentic-explosions-ai-costs-and-the-rise-of-the-evidence-custodian) [C]

> 출처 : [Gartner: here's how AI will remake business in the next three years (ITPro, 2026.09.15)](https://itpro.com/technology/gartner-heres-how-ai-will-remake-business-in-the-next-three-years) [C]

> 출처 : [The state of AI in 2026: On the road to ROI (McKinsey, 2026.08.25)](https://www.mckinsey.com/the-state-of-ai) [B]

- **논거 3. 에이전트가 늘수록 "누가 책임지는가"가 자동화 자체보다 어려운 문제가 된다.**
  - McKinsey 조사에서 매출 10억 달러 이상 대기업의 40%가 AI 에이전트를 확대 적용하고 있다(1년 전 27%). Gartner는 2030년까지 Global 500 기업의 80%가 CIO나 최고AI책임자(CAIO)를 AI 행동의 증거를 보관하는 책임자로 계약에 명시할 것으로 본다. IDC는 2028년까지 G2000 기업의 70%가 에이전트의 결정을 계속 검증하고(현재 14%), 계약의 75%에 에이전트 행위에 대한 책임 조항이 들어갈 것으로 본다. 규제 일정도 가까이 있다. EU AI Act의 고위험 AI 의무는 2027년 12월 2일부터 적용된다.

> 출처 : [The state of AI in 2026: On the road to ROI (McKinsey, 2026.08.25)](https://www.mckinsey.com/the-state-of-ai) [B]

> 출처 : [The 2027 Gartner Strategic Predictions Explain Why AI Adoption Was the Easy Part (Gartner, 2026)](https://www.gartner.com/en/articles/strategic-predictions) [B]

> 출처 : [IDC FutureScape 2027 predicts 60% of enterprises will run a majority of their business processes AI-first by 2029 (IDC, 2026.10.27)](https://www.idc.com/resource-center/press-releases/idc-futurescape-2027-predicts-60-of-enterprises-will-run-a-majority-of-their-business-processes-ai-first-by-2029-up-from-13-in-2026/) [B]

> 출처 : [EU AI Act Update: Digital Omnibus Finalizes 8 Compliance Changes (Orrick, 2026.07.29)](https://www.orrick.com/en/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes) [C]

- **논거 4. 전력과 메모리가 AI 확대의 속도를 제한한다.**
  - IEA는 데이터센터 전력 소비가 2030년까지 두 배 이상 늘어 약 945TWh에 이를 것으로 본다. 일본 전체 전력 소비보다 조금 많은 규모다. SK하이닉스 CEO는 2027년을 공급 면에서 업계 역사상 최악의 해로 전망했고, 수요가 2030년 이후에도 공급을 웃돌 것이라고 말했다. 다만 공급 업체 자신의 발언이라 회사 이해관계와 맞물렸을 수 있다. UBS는 DRAM 부족이 2028년 2분기까지 이어질 것으로 보는 반면, Bloomberg Intelligence는 부족이 2026년 2분기에 정점을 찍었고 2028년에는 공급 과잉 위험이 있다고 본다. 공급을 늘릴 신규 공장(SK하이닉스 용인 첫 공장)은 2027년 2월 가동을 목표로 한다.

> 출처 : [Energy demand from AI (IEA, 2025.04)](https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai) [A]

> 출처 : [SK Hynix says 2027 will be the worst year for memory shortage (Tom's Hardware, 2026.07.11)](https://www.tomshardware.com/pc-components/dram/sk-hynix-says-2027-will-be-the-worst-year-for-memory-shortage-forecasts-crunch-to-last-until-2030-ceo-shares-grim-outlook-on-the-day-sk-hynix-gets-listed-on-nasdaq) [C]

> 출처 : [UBS doubles its DRAM price forecast as memory demand outpaces supply by 17 points through 2027 (Wccftech, 2026.07.03)](https://wccftech.com/ubs-doubles-its-dram-price-forecast-as-memory-demand-outpaces-supply-by-17-points-through-2027/) [C]

> 출처 : [Wait! Michael Burry Is Right About the Memory Boom Ending? This Analyst Says Yes (24/7 Wall St., 2026.07.06)](https://247wallst.com/investing/2026/07/06/wait-michael-burry-is-right-about-the-memory-boom-ending-this-analyst-says-yes/) [C]

> 출처 : [SK hynix Announces New Facility Investment for Yongin Semiconductor Cluster (SK hynix, 2026.02.25)](https://news.skhynix.com/en/?p=807) [A]

- **논거 5. 현장의 관심이 "보여 주는 AI"에서 "일하는 AI"로 옮겨 간다.**
  - CES 2027은 2027년 1월 6일부터 9일까지 라스베이거스에서 열린다. 주최 측인 CTA 대표는 AI가 여전히 가장 큰 주제이지만 이야기의 성격이 바뀌고 있다고 말했다. 공식 일정에는 차량 안 에이전트 AI와 책임, 피지컬 AI 예산(PwC), 로봇의 현장 확산(McKinsey) 같은 세션이 들어 있다. 지난해 CES 2026 감사 결과 AI 관련 참가자는 39,929명(+22%), 로보틱스 관련 참가자는 19,605명(+26%)으로 늘었다. CES 2027의 공식 메가트렌드는 개막 전이라 확정되지 않았다.

> 출처 : [CES 2027 preview: AI enters its deployment era (GamesBeat, CTA CEO 인터뷰)](https://gamesbeat.com/?p=338381) [C]

> 출처 : [CES 2027 Trends to Watch, presented by CTA (CES)](https://www.ces.tech/schedule/ces-2027-trends-to-watch-presented-by-cta/) [A]

> 출처 : [CES 2027 schedule, January 6 (CES)](https://www.ces.tech/schedule?date=2027-01-06) [A]

> 출처 : [CES 2026 Audit Shows Four Percent Growth in Participation as Innovators Showed Up in Las Vegas (CES, 2026.03.31)](https://www.ces.tech/press-releases/ces-2026-audit-shows-four-percent-growth-in-participation-as-innovators-showed-up-in-las-vegas) [A]

> 출처 : [CES 2027 Returns January 6-9 with AI, Connected Mobility, and New Opportunities for Audio (audioXpress, 2026.10.08)](https://audioxpress.com/news/ces-returns-january-with-ai-connected-mobility-and-new-opportunities-for-audio) [C]

### 5.2 Gartner 전략 예측 수치 설명

Gartner는 2026년 9월 "2027년과 그 이후"에 대한 전략 예측 10개를 발표했다. 수치마다 의미와 나온 배경을 정리하면 다음과 같다.

| Gartner 예측 | 설명 | 나온 배경 |
| --- | --- | --- |
| 2030년 말까지 100억 개 이상의 자율 에이전트가 공공 서비스에 몰려 처리 능력을 넘긴다 | 민원, 예약, 조회처럼 사람이 쓰던 창구에 에이전트가 대신 몰려들어 시스템이 감당하지 못하게 된다 | 에이전트가 사람 대신 호출하는 횟수가 사람 수를 크게 넘을 수 있어서다 |
| 2030년까지 공개 AI를 운영하는 조직의 80%가 비용 소진 공격을 겪는다 | 서비스를 멈추게 하는 대신 AI를 일부러 많이 호출시켜 이용료만 키우는 공격이다 | AI는 호출할 때마다 비용이 들어, 요청만 늘려도 운영사 비용이 오르기 때문이다 |
| 2028년까지 Global 500 기업의 60%가 AI 비용 통제(AI FinOps)를 AI 호출 단계에 넣는다 | 월말에 비용을 정산하는 대신, AI가 호출되는 순간 비용을 보고 제한하거나 줄인다 | 에이전트가 스스로 호출을 늘리면 월말 정산 때는 이미 비용이 나간 뒤라서다 |
| 2029년까지 AI 도입 조직의 60%가 AI 총비용을 가치나 이익과 연결하는 전담 기능을 둔다 | AI에 쓴 돈이 얼마를 벌거나 아꼈는지 따지는 부서나 역할이 생긴다 | 지출은 커지는데 성과 증명이 따라오지 않아서다(논거 1) |
| 2030년까지 Global 500 기업의 80%가 CIO나 CAIO를 "증거 보관 책임자"로 계약에 명시한다 | AI가 한 일에 문제가 생기면 기록을 내놓고 책임질 사람을 미리 정해 둔다 | 에이전트의 결정을 나중에 입증하지 못하면 책임질 곳이 사라지기 때문이다(논거 3) |
| 2030년까지 다국적 기업 현장 근로자의 80%가 피지컬 AI의 지원을 받는다 | 현장 직원 10명 중 8명이 로봇이나 웨어러블 같은 물리 환경의 AI 도움을 받는다 | 월드 모델이 발전하면서 로봇이 현장 업무에 들어가는 속도가 빨라진다는 판단이다. "지원"의 범위는 확인되지 않는다 |
| 2030년까지 기업 소유 에너지 자산이 10조 달러에 이른다 | 대기업이 직접 발전·저장 설비를 갖춰 전력을 확보한다 | AI 데이터센터의 전력 수요를 전력망이 감당하지 못해서다(논거 4) |

> 출처 : [Gartner Unveils Top Strategic Predictions for 2027 and Beyond (Gartner, 2026.09.15)](https://www.gartner.com/en/newsroom/press-releases/2026-09-15-gartner-unveils-top-strategic-predictions-for-2027-and-beyond) [B]

> 출처 : [The 2027 Gartner Strategic Predictions Explain Why AI Adoption Was the Easy Part (Gartner, 2026)](https://www.gartner.com/en/articles/strategic-predictions) [B]

> 출처 : [Things to come: Agentic explosions, AI costs, and the rise of the evidence custodian (Cyber Daily, 2026.09.15)](https://www.cyberdaily.au/digital-transformation/14187-things-to-come-agentic-explosions-ai-costs-and-the-rise-of-the-evidence-custodian) [C]

> 출처 : [LIVE From Gartner: 10 Bold Predictions for CIOs in 2027 and Beyond (National CIO Review, 2026.10.21)](https://nationalcioreview.com/articles-insights/live-from-gartner-10-bold-predictions-for-cios-in-2027-and-beyond/) [C]

### 5.3 2027년의 세 가지 전개

2027년은 크게 세 가지로 전개될 수 있다. 낙관은 통제 장치가 빠르게 자리 잡아 성과가 증명되는 경우, 현실은 도입은 계속되지만 증명은 일부 기업에 몰리는 경우, 비관은 비용·보안·공급 문제가 겹쳐 대형 프로젝트 중단이 번지는 경우다.

| 시나리오 | 전제 | 2027년 말 모습 | 가능성과 근거 | 주요 위험 | 확인할 신호 |
| --- | --- | --- | --- | --- | --- |
| 낙관 | 컨텍스트 플랫폼, 코딩 에이전트 하네스, 에이전트 아이덴티티가 빠르게 갖춰지고 AI FinOps가 비용을 잡는다 | EBIT 기여 응답이 37%를 넘고 고성과 기업 비율(약 6%)이 늘어난다 | 낮음~중간. 도구는 쏟아지지만 고성과 기업 비율은 1년째 제자리다 | 도구를 도입해도 성과로 이어지지 않는다 | McKinsey 후속 조사의 EBIT 응답 비율, 고성과 기업 비율 |
| 현실 | 도입은 계속되지만 성과 증명은 일부 기업에 몰리고, 일부 대형 프로젝트는 지연된다 | 지출은 Gartner 전망에 가깝게 늘고, 프로젝트 취소·지연 보도와 책임·비용 통제 도입이 함께 늘어난다 | 가장 높음. 지출 전망과 성과 지표가 이미 엇갈리고 있다 | 메모리·전력 제약이 일정을 늦춘다 | 대기업의 도입 지연·철회 발표, EU AI Act 2027년 12월 2일 대응 |
| 비관 | 비용 폭증, 에이전트 관련 보안 사고, 메모리 부족이 겹친다 | 대형 프로젝트 중단이 늘고 지출 증가율이 꺾인다 | 낮음~중간. 뒷받침할 사건이 아직 보도로 확인되지 않아 확률은 매기지 않는다 | 한 번의 대형 사고가 규제 강화로 이어진다 | 비용 소진 공격과 에이전트 관련 침해 보도, DRAM 가격 |

종합하면 2027년은 AI 지출이 줄어드는 해가 아니라, 지출을 정당화할 증거를 요구받는 해가 될 가능성이 가장 높다. 

근거는 세 가지다. 
- 첫째, 지출 전망(Gartner, Forrester)은 오르는데 EBIT 기여 응답(McKinsey)은 제자리다. 
- 둘째, 세 기관(Gartner, IDC, Forrester)이 모두 검증, 비용, 책임을 병목으로 짚는다. 
- 셋째, IEA 전망과 메모리 업계 발언이 물리적 공급 제약을 확인해 준다. 
- 남는 불확실성은 두 가지다. Gartner 수치 대부분이 Gartner 단독 전망(추정)이라는 점, 그리고 AI 성과가 설문 응답 기준이라 실제 재무 성과와 다를 수 있다는 점이다.

```mermaid
flowchart TB
    NOW["2026년 12월 현재<br/>지출 전망은 오르고 EBIT 기여 응답은 37%로 제자리"]
    NOW --> O["낙관<br/>통제 장치가 빠르게 자리 잡는다<br/>가능성 낮음~중간"]
    NOW --> R["현실<br/>도입은 계속되고 증명은 일부 기업에 몰린다<br/>가능성 가장 높음"]
    NOW --> P["비관<br/>비용·보안·메모리 문제가 겹친다<br/>가능성 낮음~중간"]
    O --> O2["신호: McKinsey 후속 조사의 EBIT 응답 비율"]
    R --> R2["신호: 대기업 도입 지연·철회 발표, EU AI Act 12월 2일 대응"]
    P --> P2["신호: 비용 소진 공격·에이전트 침해 보도, DRAM 가격"]
```

> 출처 : [The state of AI in 2026: On the road to ROI (McKinsey, 2026.08.25)](https://www.mckinsey.com/the-state-of-ai) [B]

> 출처 : [Predictions 2027: Disruption Unleashed (Forrester, 2026.10.21)](https://www.forrester.com/blogs/predictions-2027-disruption-unleashed/) [B]

> 출처 : [Predictions 2027: Artificial Intelligence (Forrester, 2026)](https://www.forrester.com/go?objectid=res202186) [B]

## 6. 시사점과 2027 정의

2027년을 정의하는 핵심 키워드는 자율, 통제, 증명, 주권, 제약 다섯 가지다. Gartner 10대 항목과 타 기관 전망이 이 다섯 개로 모인다.

### 6.1 핵심 키워드 확정

| 키워드 | 묶는 항목                                                 | 설명                                        | 근거 수준                                      |
| --- | ----------------------------------------------------- | ----------------------------------------- | ------------------------------------------ |
| 자율  | 대규모 정량 모델, 음성 추론 모델, 월드 모델(2장), 에이전트 확산(3장·5장)        | AI가 텍스트 밖의 데이터를 다루고 스스로 업무를 수행하는 범위가 넓어진다 | 에이전트 확산은 확인(McKinsey), 비텍스트 항목의 도입 수치는 추정  |
| 통제  | AI 컨텍스트 플랫폼, 코딩 에이전트 하네스, AI 에이전트 아이덴티티, 자율 노출 해결(3장) | 에이전트가 만드는 속도를 사람의 확인만으로는 따라가지 못한다         | 방향은 3개 기관 일치, 수치는 Gartner 단독(추정)           |
| 증명  | 하네스(검증), 에이전트 아이덴티티(추적), AI FinOps·증거 보관(5장)          | 지출은 늘어도 성과·비용·책임을 증거로 보여야 한다              | 지출과 EBIT 응답의 엇갈림은 확인, 해결 속도는 추정            |
| 주권  | 소버린 테크, 일회성 애플리케이션(4장)                                | 공급자 중단·종속에 대비해 빠져나올 출구를 확보하려는 수요가 커진다     | 수요는 확인(Gartner 조사), 실제 점유율 변화는 미미(Synergy) |
| 제약  | 웻웨어 서비스, 전력·메모리 제약(4장·5장)                             | 전력과 메모리가 AI 확장의 속도와 비용을 정한다               | 전력(IEA)·메모리(업계 발언)는 확인, 웻웨어는 추정            |

> 참고 : 비텍스트 AI는 별도 키워드로 세우지 않고 자율의 한 축으로 묶었다. Gartner의 첫 테마가 자율성의 영역을 넓히는 내용이고, 실제 도입 근거는 통제 항목보다 약하기 때문이다.

```mermaid
flowchart LR
    K1["자율<br/>비텍스트 AI · 에이전트 확산"] --> DEF
    K2["통제<br/>컨텍스트 · 하네스 · 아이덴티티 · 노출 해결"] --> DEF
    K3["증명<br/>검증 · 추적 · AI FinOps · 증거 보관"] --> DEF
    K4["주권<br/>소버린 테크 · 일회성 앱"] --> DEF
    K5["제약<br/>전력 · 메모리 · 웻웨어"] --> DEF
    DEF(["2027년 = 자율을 통제와 증명이 따라잡는 해<br/>제약과 종속이 한계선을 긋는다"])
```

### 6.2 2027년의 한 문장 정의

**2027년은 자율적으로 일하는 AI가 퍼지는 속도를 통제와 증명의 능력이 따라잡아야 하고, 전력·메모리·공급자 종속이 그 한계선을 그어 주는 해다.**

이 문장은 2026년과의 차이도 보여 준다. 2026년의 질문이 "AI를 어떻게 기본 구조로 세울까"였다면, 2027년의 질문은 "자율적으로 움직이는 AI를 어떻게 통제하고 증명할까"다.

> 참고 : 이 정의는 2026년 12월 시점의 자료에 따른 것이다. CES 2027의 공식 메가트렌드가 확정되면 보완할 수 있다.

### 6.3 범용 시사점

조직 운영, 기술·조달, 제도 환경의 세 관점에서 정리하면 다음과 같다.

- **조직 운영·거버넌스 관점**
  - 에이전트를 사용자 계정과 다른 통제 대상으로 본다. 사람 한 명당 기계 신원이 수십~100개 수준이라는 조사가 있고, 기존 신원 체계는 사람을 기준으로 설계됐다(3.3).
  - 도입 전에 성과 지표와 사용 단위 비용을 정해 둔다. 지출 증가와 성과 정체가 동시에 나타나고 있어, 증명 체계가 없으면 추가 예산을 받기 어렵다(5.1 논거 1·2).
  - 에이전트의 행동 기록과 책임자를 미리 정한다. 책임 조항과 증거 보관 요구가 계약·규제로 들어오는 추세다(5.1 논거 3).
- **기술·조달·투자 관점**
  - 모델 교체보다 맥락(의미 계층)과 검증 구조를 먼저 본다. 모델을 바꿔도 틀린 답이 남는 사례와, 코드 생성 속도가 검증 속도를 앞지른 사례가 같은 방향을 가리킨다(3.1·3.2).
  - 공급자 종속의 출구를 계약과 구조에 반영하되, 완전한 주권은 현실적이지 않다. 주권 수요는 커지고 시장 점유율은 아직 변하지 않아, 비용과 효과의 균형을 봐야 한다(4.1).
  - 메모리·전력 제약을 일정 리스크로 반영한다. 2027년이 공급 최악의 해라는 업계 발언과 이를 다르게 보는 분석이 공존하므로 여유를 둔다(5.1 논거 4).
  - 일회성 앱이 늘수록 폐기 절차를 함께 설계한다. 만드는 비용이 내려가면 방치된 데이터와 권한이 쌓이는 부담이 생긴다(4.2).
- **제도·정책 환경 관점**
  - 규제 일정이 시장 속도와 어긋난다. EU는 고위험 AI 의무를 2027년 12월 2일로 미루었지만, 주권과 책임 요구는 계약과 조달 단계에서 이미 앞서 움직인다(4.1).
  - 에이전트 신원과 책임을 다루는 제도 틀이 나오기 시작했다. 신원 비율이나 침해 위험 수치는 벤더 조사가 많아, 정책 근거로는 독립 기관의 측정이 필요하다(3.3).
  - 전력과 공급망이 AI 정책의 변수가 된다. 데이터센터 전력 수요와 메모리 부족은 AI 지원 정책이 컴퓨팅 확보만으로는 부족할 수 있음을 보여 준다(5.1 논거 4).

## 별첨. 참고자료 및 출처

본문에 인용한 자료를 신뢰도 등급별로 정리했다. A는 생산 주체가 직접 낸 원문과 통계, B는 컨설팅·리서치 기관의 가공·추정 자료, C는 언론·업계 블로그·벤더 자료다. B만 있는 수치는 본문에 (추정)으로 표시했다.

### A. 1차 자료

- [Energy demand from AI (IEA, 2025.04)](https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai)
- [Key questions on energy and AI: Executive summary (IEA)](https://iea.org/reports/key-questions-on-energy-and-ai/executive-summary)
- [CES 2026 Audit Shows Four Percent Growth in Participation as Innovators Showed Up in Las Vegas (CES, 2026.03.31)](https://www.ces.tech/press-releases/ces-2026-audit-shows-four-percent-growth-in-participation-as-innovators-showed-up-in-las-vegas)
- [CES 2027 Trends to Watch, presented by CTA (CES)](https://www.ces.tech/schedule/ces-2027-trends-to-watch-presented-by-cta/)
- [CES 2027 schedule, January 6 (CES)](https://www.ces.tech/schedule?date=2027-01-06)
- [SK hynix Announces New Facility Investment for Yongin Semiconductor Cluster (SK hynix, 2026.02.25)](https://news.skhynix.com/en/?p=807)
- [Biocomputing (Journal of Medical Internet Research, 2026)](https://www.jmir.org/2026/1/e100949/PDF)

### B. 2차 자료

- [Gartner Identifies the Top Strategic Technology Trends for 2027 (Gartner, 2026.10.20)](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027)
- [Gartner Unveils Top Strategic Predictions for 2027 and Beyond (Gartner, 2026.09.15)](https://www.gartner.com/en/newsroom/press-releases/2026-09-15-gartner-unveils-top-strategic-predictions-for-2027-and-beyond)
- [The 2027 Gartner Strategic Predictions Explain Why AI Adoption Was the Easy Part (Gartner, 2026)](https://www.gartner.com/en/articles/strategic-predictions)
- [Gartner Forecasts AI Infrastructure Spending to Represent 59% of Total Global AI Spending in 2027 (Gartner, 2026.11.12)](https://www.gartner.com/en/newsroom/press-releases/2026-11-12-gartner-forecasts-artificial-intelligence-infrastructure-spending-to-represent-59-percent-of-total-global-artificial-intelligence-spending-in-2027)
- [Gartner Predicts Over 40% of Agentic AI Projects Will Be Canceled by End of 2027 (Gartner, 2025.06.25)](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)
- [Large Quantitative Models Move AI From Answers to Analysis (Gartner, 2026.11.23)](https://www.gartner.com/en/articles/large-quantitative-models-ai-analysis)
- [Emerging Tech: AI Vendor Race: Large Quantitative Models Are the Engine Behind Physical AI (Gartner, 2026.10.14)](https://www.gartner.com/en/documents/8504977)
- [Disposable Applications Shift Focus From Building to Retiring (Gartner, 2026.11.16)](https://www.gartner.com/en/articles/disposable-applications-ai)
- [Gartner's Top Strategic Technology Trends for 2027: Disposable Applications (Gartner, 2026.10.16)](https://www.gartner.com/en/documents/8387981)
- [Gartner Predicts Digital Sovereignty Will Be a Core Component of National Security Strategies by 2030 (Gartner, 2026.11.11)](https://www.gartner.com/en/newsroom/press-releases/2026-11-11-gartner-predicts-digital-sovereignty-will-be-a-core-component-of-national-security-strategies-by-2030)
- [Gartner Survey Reveals Geopolitics Will Drive 61% of CIOs and IT Leaders in Western Europe to Increase Reliance on Local Cloud Providers (Gartner, 2025.11.12)](https://www.gartner.com/en/newsroom/press-releases/2025-11-12-gartner-survey-reveals-geopolitics-will-drive-61-percent-of-cios-and-information-technology-leaders-in-western-europe-to-increase-reliance-on-local-cloud-providers)
- [Gartner Predicts 35% of Countries Will Be Locked Into Region-Specific AI Platforms by 2027 (Gartner, 2026.01.29)](https://www.gartner.com/en/newsroom/press-releases/2026-01-29-gartner-predicts-35-percent-of-countries-will-be-locked-into-region-specific-ai-platforms-by-2027)
- [Gartner Says $234 Billion in Enterprise Application Software Spend Is at Risk from Agentic AI (Gartner, 2026.07.01)](https://www.gartner.com/en/newsroom/press-releases/2026-07-01-gartner-says-us-dollars-234-billion-in-enterprise-application-software-spend-is-at-risk-from-agentic-artificial-intelligence)
- [IDC FutureScape 2027 predicts 60% of enterprises will run a majority of their business processes AI-first by 2029 (IDC, 2026.10.27)](https://www.idc.com/resource-center/press-releases/idc-futurescape-2027-predicts-60-of-enterprises-will-run-a-majority-of-their-business-processes-ai-first-by-2029-up-from-13-in-2026/)
- [The state of AI in 2026: On the road to ROI (McKinsey, 2026.08.25)](https://www.mckinsey.com/the-state-of-ai)
- [Predictions 2027: Disruption Unleashed (Forrester, 2026.10.21)](https://www.forrester.com/blogs/predictions-2027-disruption-unleashed/)
- [Predictions 2026: AI Moves From Hype To Hard Hat Work (Forrester, 2025.10.08)](https://www.forrester.com/blogs/predictions-2026-ai-moves-from-hype-to-hard-hat-work)
- [Predictions 2027: Artificial Intelligence (Forrester, 2026)](https://www.forrester.com/go?objectid=res202186)
- [How world models could help AI navigate the physical world (World Economic Forum, 2026.08.14)](https://www.weforum.org/stories/artificial-intelligence/world-models-help-ai-navigate-physical-world/)
- [Why a semantic layer is pivotal to your AI strategy (MIT Sloan Management Review)](https://mitsloan.mit.edu/ideas-made-to-matter/why-a-semantic-layer-pivotal-to-your-ai-strategy)

### C. 3차 자료

- [Gartner's top tech trends for 2027 expand and constrain AI capabilities (Network World, 2026.10.20)](https://www.networkworld.com/article/4238030/gartners-top-tech-trends-for-2027-expand-and-accelerate.html)
- [Gartner forecasts 15% global IT spending growth, recaps top tech predictions (Network World, 2026.10.22)](https://www.networkworld.com/article/4238707/gartner-forecasts-15-global-it-spending-growth-recaps-top-tech-predictions.html)
- [Gartner: here's how AI will remake business in the next three years (ITPro, 2026.09.15)](https://itpro.com/technology/gartner-heres-how-ai-will-remake-business-in-the-next-three-years)
- [Things to come: Agentic explosions, AI costs, and the rise of the evidence custodian (Cyber Daily, 2026.09.15)](https://www.cyberdaily.au/digital-transformation/14187-things-to-come-agentic-explosions-ai-costs-and-the-rise-of-the-evidence-custodian)
- [LIVE From Gartner: 10 Bold Predictions for CIOs in 2027 and Beyond (National CIO Review, 2026.10.21)](https://nationalcioreview.com/articles-insights/live-from-gartner-10-bold-predictions-for-cios-in-2027-and-beyond/)
- [가트너, 2027년 10대 전략 기술 트렌드 발표 (벤처스퀘어, 2026.10.21)](https://www.venturesquare.net/1121714/)
- [가트너, 2027년 10대 전략 기술 트렌드 공개 (CIO Korea, 2026.10.21)](https://www.cio.com/article/4238175/가트너-2027년-10대-전략-기술-트렌드-공개ai-자율화-속.html)
- [가트너 선정 2026년 세계 10대 기술 트렌드 (GeekNews, 2025.10.31)](https://news.hada.io/topic?id=24045)
- [가트너, 2026년 10대 전략 기술 트렌드 제시 (SAP Korea, 2026.01.16)](https://news.sap.com/korea/?p=8156)
- [SK Hynix says 2027 will be the worst year for memory shortage (Tom's Hardware, 2026.07.11)](https://www.tomshardware.com/pc-components/dram/sk-hynix-says-2027-will-be-the-worst-year-for-memory-shortage-forecasts-crunch-to-last-until-2030-ceo-shares-grim-outlook-on-the-day-sk-hynix-gets-listed-on-nasdaq)
- [UBS doubles its DRAM price forecast as memory demand outpaces supply by 17 points through 2027 (Wccftech, 2026.07.03)](https://wccftech.com/ubs-doubles-its-dram-price-forecast-as-memory-demand-outpaces-supply-by-17-points-through-2027/)
- [Wait! Michael Burry Is Right About the Memory Boom Ending? This Analyst Says Yes (24/7 Wall St., 2026.07.06)](https://247wallst.com/investing/2026/07/06/wait-michael-burry-is-right-about-the-memory-boom-ending-this-analyst-says-yes/)
- [CES 2027 preview: AI enters its deployment era (GamesBeat)](https://gamesbeat.com/?p=338381)
- [CES 2027 Returns January 6-9 with AI, Connected Mobility, and New Opportunities for Audio (audioXpress, 2026.10.08)](https://audioxpress.com/news/ces-returns-january-with-ai-connected-mobility-and-new-opportunities-for-audio)
- [EU AI Act Update: Digital Omnibus Finalizes 8 Compliance Changes (Orrick, 2026.07.29)](https://www.orrick.com/en/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes)
- [Into the Omniverse: How open world models push the frontier of physical AI (WWT, 2026.09.11)](https://www.wwt.com/article/partner-pov-into-the-omniverse-how-open-world-models-push-the-frontier-of-physical-ai)
- [World models: the week physical AI shipped a robot hand (AI Weekly, 2026.05.13)](https://aiweekly.co/issues/world-models-the-week-physical-ai-shipped-a-robot-hand)
- [When AI learns to think in three dimensions: world models, robotics, and the physics problem (NEXT, 2026.02)](https://nextconf.eu/2026/02/when-ai-learns-to-think-in-three-dimensions-world-models-robotics-and-the-physics-problem/)
- 기계 신원·보안·코딩 에이전트·컨텍스트 관련 벤더 조사·업계 글(Sonar, Qodo, JetBrains Research, Palo Alto Networks, CyberArk, Qualys, Cloud Security Alliance, Snowflake, AWS, TechTarget, Help Net Security, The Register 등)은 2~4장 각 항목 아래 출처 줄에 원문 링크가 있다.

### 데이터 한계

- Gartner 전략 예측의 아티클 본문은 확인 범위에 포함되지 않았다. 보도자료·언론 보도로 확인한 수치이므로 수치의 정확한 문구·대상(Global 500 등)은 원문 확인이 권장된다.
- 본문의 Gartner 지출 전망(AI 지출 약 $4조, IT 지출 $7.35조)은 Gartner 단독 전망이라 (추정)으로 표시했다. 실제 지출과 차이가 날 수 있다.
- McKinsey의 EBIT 기여 37%·고성과 6%는 설문 응답 기준이다. 실제 재무 성과와 다를 수 있다.
- 벤더 조사(코딩 에이전트, 기계 신원, 보안 등)는 자사 제품과 이해관계가 있고 표본·정의가 제각각이다. 내용의 방향을 보는 용도로만 쓰고 절대값은 범위로 제시했다.
- 출처마다 달라지는 수치는 본문에 그대로 밝혔다: 일회성 애플리케이션 시점(2029년·2030년·2031년), 소버린 테크 75% 목표의 정의, 기계 신원 대 사람 비율(조사별 80~109 대 1).
- 메모리 공급 전망은 판단이 갈린다. SK하이닉스 CEO와 UBS는 부족이 길어진다고 보고, Bloomberg Intelligence는 2026년 2분기에 정점이었을 가능성을 제기했다. 전자는 공급 업체 또는 투자사의 입장이다.
- CES 2027의 공식 메가트렌드와 기조연설은 개막(2027년 1월 6일) 전이라 확정되지 않았다. 본문의 CES 근거는 사전 일정과 주최 측 발언이며, 2026년 참가자 증가율(+22%, +26%)은 CES 2026 감사 결과다.
- 2026년과 2027년 항목을 영역별로 짝짓는 것은 Gartner가 제시한 구분이 아니라 역할이 비슷한 항목끼리 묶은 비교다.
- 시나리오의 가능성은 판단 근거를 단 정성 표현이며 확률 수치가 아니다. 자료 시점은 2026년 12월 3일이다.