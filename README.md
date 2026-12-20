# 2027년 교육 운영 가이드

금호건설 인사총무팀 교육 운영 가이드 대시보드입니다. e북(보고서 50쪽), 라이프 사이클 교육 체계, 교육 일정 세 가지를 한 페이지에서 봅니다.

## 웹에 올리기 (GitHub Pages)

1. 이 폴더의 내용을 저장소에 올립니다.
2. 저장소 **Settings → Pages** 로 갑니다.
3. **Source** 를 `Deploy from a branch`, 브랜치를 `main`, 폴더를 `/ (root)` 로 정하고 저장합니다.
4. 1~2분 뒤 `https://<계정>.github.io/<저장소>/` 에서 열립니다.

하위 폴더에 올렸다면 주소 끝에 그 폴더 이름을 붙입니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 대시보드 본체 |
| `data.json` | 과정·강사 정보 |
| `pages/p01.jpg` ~ `p50.jpg` | e북 지면 (보고서 50쪽) |
| `photos/` | 강사 사진 |
| `report.pptx` | PPT 원본 (다운로드 버튼이 받는 파일) |

가장 큰 파일이 3.7MB라 GitHub 웹 업로드 제한(25MB)에 걸리지 않습니다.

## 내용을 고칠 때

- 보고서를 고치면 `report.pptx` 를 바꾸고, 바뀐 쪽의 `pages/pNN.jpg` 도 다시 넣어야 e북에 반영됩니다.
- 과정·강사 내용은 `data.json` 에 있습니다.

## 로컬에서 확인

```bash
python3 -m http.server 8000
```
브라우저에서 `http://localhost:8000` 을 엽니다. `index.html` 을 더블클릭해도 열리지만, 브라우저에 따라 `data.json` 을 못 읽을 수 있습니다.
