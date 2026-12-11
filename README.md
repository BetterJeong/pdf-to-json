# PDF를 JSON으로 변환하기

PyMuPDF로 PDF의 페이지별 텍스트를 뽑아 JSON 파일로 저장하는 코드입니다. 결과는 페이지 순서대로 텍스트 문자열을 담은 배열입니다.

- 기간: 2023.09
- 기술: Python, PyMuPDF(`fitz`)

## 구성

| 경로 | 내용 |
| --- | --- |
| `pdf-to-json.py` | `extract_text_from_pdf()`로 페이지별 텍스트를 리스트에 담고, `save_text_to_json()`으로 UTF-8 JSON(`ensure_ascii=False`, 들여쓰기 4칸)으로 저장 |

결과 형식

```json
[
    "1쪽 텍스트",
    "2쪽 텍스트"
]
```

## 실행 방법

```
pip install PyMuPDF
python pdf-to-json.py
```

- 실행한 폴더의 `example.pdf`를 읽어 `output.json`으로 저장합니다. 파일 아래쪽 `pdf_path`, `json_path`를 바꿔 다른 파일에 씁니다.
- `fitz`는 PyMuPDF의 모듈 이름입니다. `fitz`라는 이름의 패키지가 아니라 `PyMuPDF`를 설치합니다.
