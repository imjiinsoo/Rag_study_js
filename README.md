# Rag_study_js

강의 교안 PDF를 검색·생성(RAG)에 묶어 시험 공부용 질의응답을 만들기 위한 토이 프로젝트입니두.  
강의 교안만을 바탕으로 답하는 것을 원칙으로 하여 부가적인 질문은 따로 llm 혹은 서칭하고, 시험공부 할 때 강의 교안을 직접 찾기 귀찮은 경우를 위해 만들어봄.

## 기술 스택

- Python 3.10+
- LangChain, FAISS, PyMuPDF, OpenAI API (도입 예정)

## 사전 준비

1. 저장소 클론 후 프로젝트 루트로 이동한다.
2. 가상환경을 만들고 활성화한다.
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   ```
3. 의존성은 구현에 맞춰 `requirements.txt`로 정리할 예정이다. 당장은 사용할 패키지를 직접 설치하면 된다.
4. 루트에 `.env`를 두고 `OPENAI_API_KEY` 등 필요한 값을 넣는다. (Git에는 올라가지 않음)

## 로컬 데이터

`data/`, `db/`는 `.gitignore`에 포함되어 **원격에는 올라가지 않는다.**

- 클론 후 `data/pdfs/`를 만들고 공부용 교안 PDF를 넣는다.
- 인덱스는 로컬에서 빌드해 `db/`에 둔다.

## 디렉터리 구조 (요약)

```
rag_project/
├── app/           # 진입점 (오케스트레이션)
├── processing/    # 로드 · 청킹 · 임베딩 · 인덱싱
├── db/            # 벡터 인덱스 등 (로컬 전용)
├── data/pdfs/     # 교안 PDF (로컬 전용)
├── retrieval/     # 검색
├── llm/           # 답변 생성
├── guide.md       # 모듈 역할·데이터 흐름 상세
└── README.md
```

상세한 역할과 파이프라인 설명은 **[guide.md](./guide.md)** 를 본다.

## 실행

앱 진입점은 `app/main.py`로 둘 예정이다. 구현이 쌓이면 여기에 실행 예시를 적어 둔다.

```bash
# 예시 (구현 후)
# python -m app.main
```

## 라이선스

미정.