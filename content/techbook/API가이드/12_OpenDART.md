---
created: 2026-09-18
publish: true
tags:
- 소프트웨어개발
title: 12.API 활용가이드_OpenDART
type: techbook
---

# 12장. OpenDART (전자공시시스템)

> 공공 Open API 가이드북 — 5부. 금융·기업(공공)
> 확인 상태: DART 공식 연혁 페이지 직접 확인(1997~2020), 공식 개발가이드 + 다수 독립 오픈소스 클라이언트(Python 3종 이상)에서 파라미터·엔드포인트 완전 일치 확인. 2026년 12월 공식 개발가이드 기준으로 파라미터·응답코드·인증키 발급 절차 재확인

| 항목 | 내용 |
|---|---|
| 제공기관 | 금융감독원 |
| 포털 주소 | https://opendart.fss.or.kr |
| DART 시스템 명칭 유래 | Data Analysis, Retrieval and Transfer System |
| DART 1단계 서비스 시작 | 1999년 4월 |
| 오픈API(1차) | 2013년 8월 |
| OpenDART(현재, 2차) | 2020년 4월 정식운영 |
| 인증 방식 | 회원가입(개인/기업용 구분) 후 인증키(40자리) 신청, 회원당 1개 |
| 비용 | 무료 |
| 호출 한도 | 일반적으로 20,000건 이상 요청 시 제한(응답코드 020) |
| 재무 데이터 범위 | 2015년 사업연도 이후 |
| 활용 우선순위 | 상장사·기업분석 프로젝트의 필수 원천 |

---

### 0) 연결 고리 (Bridge)

11장이 금융회사·금융상품 데이터였다면, 이 장은 **기업 자체의 공시·재무 데이터**입니다. 투자 분석에서 가장 많이 재사용될 장입니다. 그런데 DART 자체의 역사를 조사해보니, 지금 우리가 쓰는 OpenDART가 이 시스템의 **첫 번째 API가 아니라는** 흥미로운 사실이 나왔습니다.

---

## 1) 개념 정의 및 필요성

### 1.1 1997년부터 이어진 DART의 역사, 그리고 두 번 있었던 API 출시

**핵심 정의**: OpenDART는 금융감독원 전자공시시스템(DART)의 공시서류 원문과 정기보고서 내 재무·경영 정보를 API로 제공합니다.

DART라는 이름은 "Data Analysis, Retrieval and Transfer System"의 약자입니다. 공식 연혁 페이지를 보면 이 시스템은 놀랍도록 이른 시기에 계획됐습니다.

- **1997년 11월**: 전자공시제도 추진 기본방향이 수립됩니다.
- **1998년**: "국민의 정부 100대 국정과제"로 선정(2월)되고, 종합계획(4월)을 거쳐 시스템 개발이 착수(8월)됩니다.
- **1999년 4월**: 1단계 전자공시시스템이 인터넷 서비스를 시작합니다(상장법인의 사업·반기·감사종료보고서 대상, 서면제출과 병행).
- **2000년 3월**: 2단계 서비스로 확장되어 모든 공시서류를 대상으로 하게 됩니다(2000년 1월부터는 서면제출이 아예 면제됨).
- **2002년**: 유가증권시장·코스닥시장에서 별도 접수되던 조회공시·공정공시까지 DART로 통합됩니다(7월), 주요정보통신기반시설로 지정됩니다(11월).
- **2009년 2월**: 자본시장법 시행에 맞춰 시스템이 정비됩니다.
- **2010년 10월**: K-IFRS 기반 XBRL(재무제표를 기계가 읽을 수 있는 표준 형식으로 태깅하는 방식) 공시시스템이 구축됩니다.

여기서 흥미로운 지점이 나옵니다. 공식 연혁에 **API 관련 이벤트가 두 번** 등장합니다.

- **2013년 8월**: "오픈API" 서비스가 처음 개시됩니다.
- **2020년 4월**: "Open DART 서비스 정식운영"이 다시 안내됩니다(4월 20일자 공지사항으로 별도 확인).

즉 2013년의 오픈API와 지금 우리가 쓰는 2020년의 OpenDART는 **같은 것의 연속이 아니라, 7년 간격을 둔 두 번의 별도 출시**로 보입니다(관찰 — 공식 페이지는 두 사건을 나란히 연혁에 적어뒀을 뿐, 왜 재출시했는지 이유는 명시하지 않습니다). 다만 이 사이에 XBRL 시스템 구축(2010), 통합검색(2011), 모바일 전자공시(2012), 새 DART 편집기(2014), 알람 서비스(2015), 공시정보활용마당(2016) 같은 굵직한 개편이 계속 있었던 걸 보면, **2013년의 초기 API가 이후 여러 개편을 거치며 누적된 기술부채를 안고 있다가, 2020년에 전면 재정비되어 지금의 형태로 재출시된 것**으로 추정할 수 있습니다.

> **NOTE**: 이 패턴 — "초기 API 출시 → 수년간 시스템 고도화 → API 전면 재구축" — 은 10장(ECOS, 2004년 개설 → 2022년 재구축)에서도 똑같이 나타났습니다. 장기간 운영되는 정부 시스템에서 API가 한 번에 완성되지 않고 단계적으로 재정비된다는 게, 이 가이드북 전체에서 반복 확인되는 패턴입니다.

### 1.2 왜 필요한가

사업보고서를 사람이 PDF로 열어보는 대신, 재무제표·배당·임원현황·최대주주 변동 등을 구조화된 JSON/XML로 바로 가져와 분석 파이프라인에 넣을 수 있습니다.

> **NOTE**: 인증키는 **개인회원은 계정 신청을 마치면 즉시** 발급됩니다. 기업회원은 담당자 승인을 거쳐 **1~2영업일 뒤** 발급되며, 신청할 때 1년 이내에 발급된 사업자등록증을 첨부해야 합니다. 회원 한 명이 ID와 인증키를 2개 이상 받을 수 없으니, 여러 프로그램에서 같은 키를 나눠 쓴다는 전제로 호출량을 계획하십시오(공식 인증키 신청 안내·이용약관).

---

## 2) 핵심 원리 및 구조

### 2.1 기업 식별 — corp_code 확보가 첫 단계

DART의 모든 API는 종목코드가 아니라 **고유번호(corp_code, 8자리)**로 기업을 식별합니다. 이 매핑은 별도 벌크 다운로드 API로 얻습니다.

```
GET https://opendart.fss.or.kr/api/corpCode.xml?crtfc_key={key}
```
→ 전체 상장·비상장 기업의 corp_code/종목명/종목코드 매핑이 담긴 ZIP(XML)을 반환합니다. 매번 API로 개별 검색하지 않고, 이 파일을 한 번 받아 로컬에서 이름→코드를 조회하는 방식이 일반적입니다.

이 파일에 담기는 항목은 `corp_code`, `corp_name`, `corp_eng_name`, `stock_code`, `modify_date` 다섯 가지뿐입니다. **사업자등록번호는 들어 있지 않습니다.** 사업자등록번호(`bizr_no`)와 법인등록번호(`jurir_no`)가 필요하면 corp_code로 기업개황 API(`company.json`)를 한 번 더 호출해야 합니다.

> **TIP**: 왜 종목코드가 아니라 별도의 corp_code를 쓰는지는 1.1절의 연혁으로 짐작할 수 있습니다 — DART는 상장법인뿐 아니라 **비상장 외부감사대상법인**(2012년 6월 공지에서 확인: 주주수 500인 이상 비상장 법인도 공시 의무 대상)까지 다루기 때문에, 증권시장 종목코드가 없는 기업도 식별할 수 있는 자체 코드 체계가 필요했던 것으로 보입니다.

### 2.2 공통 요청 파라미터

| 파라미터 | 타입 | 필수 | 설명 |
|---|---|---|---|
| crtfc_key | STRING(40) | Y | 발급받은 인증키 |
| corp_code | STRING(8) | Y(기업 단위 조회 시) | 고유번호 |
| bsns_year | STRING(4) | Y(정기보고서 계열) | 사업연도. 재무정보 API는 2015년 이후만 제공 |
| reprt_code | STRING(5) | Y(정기보고서 계열) | 11013=1분기, 11012=반기, 11014=3분기, 11011=사업보고서 |
| fs_div | STRING(3) | 전체 재무제표 API(`fnlttSinglAcntAll`)만 필수 | OFS=개별재무제표, CFS=연결재무제표. 주요계정 API(`fnlttSinglAcnt`)는 이 값을 받지 않고, 응답에 연결·개별을 함께 담아 줌 |
| bgn_de / end_de | STRING(8) | 공시검색 계열 | 조회기간(YYYYMMDD). end_de를 비우면 당일, bgn_de를 비우면 end_de와 같은 날 |
| page_no / page_count | STRING | 공시검색 계열 | 페이지 번호(기본 1) / 페이지당 건수(기본 10, 최대 100) |

### 2.3 대표 엔드포인트 (다수 독립 소스 교차 확인)

| 기능 | 엔드포인트 |
|---|---|
| 고유번호(corp_code 매핑) | `GET /api/corpCode.xml` (ZIP 파일 반환) |
| 공시검색 | `GET /api/list.json` (corp_code 없이 전체 시장 검색 시 기간 3개월 이내 제약 확인) |
| 기업개황 | `GET /api/company.json` (사업자등록번호·법인등록번호 포함) |
| 단일회사 주요계정 | `GET /api/fnlttSinglAcnt.json` (fs_div 요청 불필요) |
| 단일회사 전체 재무제표 | `GET /api/fnlttSinglAcntAll.json` (fs_div 필수) |
| 최대주주 변동현황 | `GET /api/hyslrChgSttus.json` |
| 임원 현황 | `GET /api/exctvSttus.json` |
| 배당에 관한 사항 | `GET /api/alotMatter.json` |
| 증자(감자) 현황 | `GET /api/irdsSttus.json` |
| 자기주식 취득/처분 현황 | `GET /api/tesstkAcqsDspsSttus.json` |
| 직원 현황 | `GET /api/empSttus.json` |
| 회계감사인 명칭 및 감사의견 | `GET /api/accnutAdtorNmNdAdtOpinion.json` |

### 2.4 응답 상태 코드 — HTTP 200이어도 실패일 수 있다

OpenDART는 요청이 실패해도 대개 HTTP 200으로 응답하고, 성공 여부는 응답 본문의 `status` 값으로 알려줍니다. 그래서 HTTP 상태만 확인하면 오류를 놓칩니다.

| status | 의미 |
|---|---|
| 000 | 정상 |
| 010 / 011 | 등록되지 않은 키 / 사용할 수 없는 키(일시 중지 등) |
| 012 | 접근할 수 없는 IP |
| 013 | 조회된 데이터가 없음 |
| 014 | 파일이 존재하지 않음 |
| 020 | 요청 제한 초과(일반적으로 20,000건 이상) |
| 021 | 조회 가능한 회사 개수 초과(최대 100건) |
| 100 | 필드의 부적절한 값(필수 파라미터 누락 포함) |
| 101 | 부적절한 접근 |
| 800 | 시스템 점검으로 서비스 중지 |
| 900 | 정의되지 않은 오류 |
| 901 | 개인정보 보유기간이 만료되어 사용할 수 없는 키 |

```mermaid
flowchart TD
    A["1999.4 DART 1단계 서비스"] --> B["2000~2012<br/>통합공시·XBRL·모바일 등 고도화"]
    B --> C["2013.8 오픈API 1차 개시"]
    C --> D["2014~2016<br/>편집기·알람·활용마당 고도화"]
    D --> E["2020.4 OpenDART 정식운영<br/>지금 쓰는 버전"]
```

---

## 3) 코드 예제 및 실행 환경

```python
# opendart_client.py — OpenDART 클라이언트
# v1.1, Python 3.11+, requests 2.x
import requests

BASE_URL = "https://opendart.fss.or.kr/api"
CRTFC_KEY = "여기에_발급받은_40자리_인증키"


def _check(data: dict) -> dict:
    """OpenDART는 실패해도 HTTP 200을 주므로 본문의 status를 확인한다(2.4절)."""
    status = data.get("status")
    if status == "013":
        return {**data, "list": []}  # 조회 결과 없음은 오류가 아니라 빈 결과로 처리
    if status != "000":
        raise RuntimeError(f"OpenDART 오류 {status}: {data.get('message')}")
    return data


def search_disclosures(corp_code: str, bgn_de: str, end_de: str) -> dict:
    """공시검색: 특정 기업의 기간 내 공시 목록."""
    params = {
        "crtfc_key": CRTFC_KEY,
        "corp_code": corp_code,
        "bgn_de": bgn_de,
        "end_de": end_de,
    }
    resp = requests.get(f"{BASE_URL}/list.json", params=params, timeout=10)
    resp.raise_for_status()
    return _check(resp.json())


def get_financial_statements(
    corp_code: str, bsns_year: str, reprt_code: str = "11011", fs_div: str = "CFS"
) -> dict:
    """단일회사 전체 재무제표 조회."""
    params = {
        "crtfc_key": CRTFC_KEY,
        "corp_code": corp_code,
        "bsns_year": bsns_year,
        "reprt_code": reprt_code,
        "fs_div": fs_div,
    }
    resp = requests.get(f"{BASE_URL}/fnlttSinglAcntAll.json", params=params, timeout=10)
    resp.raise_for_status()
    return _check(resp.json())


if __name__ == "__main__":
    # corp_code는 사전에 corpCode.xml에서 확보해뒀다고 가정 (예: 삼성전자 = 00126380)
    print(get_financial_statements("00126380", bsns_year="2025", reprt_code="11011"))
```

**실행**
```powershell
python -m venv .venv
.venv\Scripts\activate
pip install requests
python opendart_client.py
```

---

## 4) 실무 시나리오

- **재무 스크리닝 파이프라인**: `fnlttSinglAcntAll`로 여러 기업의 재무제표를 일괄 수집해 비교분석.
- **거버넌스 모니터링**: 최대주주 변동, 자기주식 취득/처분, 임원 현황을 주기적으로 조회해 이벤트를 감지.
- **비상장 기업 포함 분석**: 2.1절 TIP에서 본 것처럼 DART는 비상장 외부감사대상법인도 다루므로, 증권시장 종목코드가 없는 기업을 분석할 때도 이 API가 유효한 원천이 될 수 있습니다.
- **7장(국세청)과 결합**: `corpCode.xml`에는 사업자등록번호가 없으므로, corp_code로 기업개황(`company.json`)을 조회해 `bizr_no`를 얻은 뒤 7장 API로 휴·폐업 상태를 확인합니다. 폐업 기업을 걸러낸 다음 재무 데이터를 수집하는 순서입니다.

---

## 5) 트러블슈팅 & 주의사항

| 증상 | 원인 | 조치 |
|---|---|---|
| 전체 재무제표 API가 status 100 반환 | `fs_div` 누락 | `fnlttSinglAcntAll`은 `fs_div`(OFS/CFS) 필수. 주요계정 API(`fnlttSinglAcnt`)는 fs_div를 받지 않음 |
| 재무 API가 status 013(데이터 없음) 반환 | 2015년 이전 사업연도 조회, 또는 해당 보고서 미제출 | 재무정보는 2015년 이후만 제공. 연도·reprt_code를 확인 |
| HTTP 200인데 데이터가 없음 | 응답 본문의 `status`를 확인하지 않음 | 2.4절 표를 기준으로 `status`가 000인지 먼저 확인 |
| status 020 반환 | 호출 한도 초과(일반적으로 20,000건 이상) | 호출 주기를 늘리고, corp_code 매핑·기업개황은 로컬에 저장해 재사용 |
| status 901 반환 | 개인정보 보유기간이 만료된 키 | OpenDART 홈페이지에서 인증키를 재발급 |
| corp_code 없이 전체 검색했더니 오류/제한 | 기간이 3개월을 초과 | corp_code 없는 전체 검색은 기간 제약이 있는 것으로 확인 — 기간을 좁히거나 corp_code 지정 |
| 이름으로 기업을 못 찾음 | corp_code 매핑을 안 받음 | `corpCode.xml`을 먼저 받아 로컬 매핑 테이블 구축 |
| 2013년 무렵 자료를 참고했는데 지금과 다름 | 1.1절에서 본 2013년 1차 오픈API와 2020년 현재 OpenDART의 차이 가능성 | 2020년 이후 공식 개발가이드 기준으로 재확인 |

---

## 6) 한 줄 요약

> 💡 **Key Takeaway**: OpenDART는 종목코드가 아니라 `corp_code`로 동작합니다. 그리고 이 API는 사실 2013년에 한 번, 2020년에 다시 한 번, **두 차례에 걸쳐 출시**됐다는 걸 알아두면, 오래된 참고자료와 지금 API가 미묘하게 다를 수 있다는 걸 이해하는 데 도움이 됩니다.