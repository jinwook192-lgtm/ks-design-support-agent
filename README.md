# ⚙️ KS규격을 활용한 기계/금속분야 설계 지원 AI 에이전트

> **세종사이버대학교 AI 응용소프트웨어공학과**  
> 「일상을 바꿀 생성형 AI·AI 에이전트 활용 공모전」 출품작 | 제작자: **24910852 남진욱**

---

## 1. 프로젝트 개요
현업에서 도면 제작 및 설비·기계 설계를 수행할 때 방대한 **KS B(기계)·KS D(금속)** 표준 규격에서 필요한 치수, 끼워맞춤 공차, 재질 기준을 일일이 찾아 대조하는 데 많은 시간과 휴먼 에러 위험이 발생합니다.  
본 프로젝트는 **RAG(검색 증강 생성)**와 **의도 라우팅(Router Agent)** 구조를 결합하여, 공신력 있는 KS 규격 원문 근거를 바탕으로 **검색·추천·적합성 검토**까지 한 번에 수행하는 도메인 특화 AI 에이전트입니다.

---

## 2. 주요 기능
1. **① KS 규격 정밀 검색 (`SEARCH`):** 개정 명칭(예: 구 SS400 → 현 SS275) 및 강종별 항복강도·인장강도·치수 허용차 등 핵심 기준치를 근거 규격 번호와 함께 조회
2. **② 설계 조건별 표준 부품·재질 추천 (`RECOMMEND`):** 하중, 진동, 부식, 압력 등 사용 환경 조건을 입력하면 적합한 KS 표준 부품과 소재 후보를 비교 추천
3. **③ 설계 사양의 규격 적합성 검토 (`VERIFY`):** 사용자가 입력한 배관 압력 사양, 축·구멍 끼워맞춤 공차, 평행 키 치수 등을 KS 기준치와 대조하여 **적합/부적합 판정 및 수정 권고안** 제시

---

## 3. 시스템 아키텍처 및 기술 스택
- **LLM & Embedding:** Google Gemini API (`gemini-2.5-flash`, `gemini-embedding-001`)
- **Agent & RAG Framework:** LangChain (Structured Output 기반 의도 분류 라우터 + RAG 체인)
- **Vector Database:** FAISS (`faiss-cpu`)
- **Web Interface:** Gradio (`gradio`)
- **Language:** Python 3.x (Google Colab / Jupyter Notebook)

---

## 4. 실행 방법
```bash
# 1. 저장소 클론
git clone [https://github.com/본인아이디/ks-design-support-agent.git](https://github.com/본인아이디/ks-design-support-agent.git)
cd ks-design-support-agent

# 2. 필수 패키지 설치
pip install -r requirements.txt

# 3. Jupyter Notebook 또는 Google Colab에서 .ipynb 파일 실행 후 Gemini API Key 입력