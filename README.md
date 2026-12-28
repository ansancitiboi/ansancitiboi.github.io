# 포트폴리오

https://ansancitiboi.github.io

HTML과 CSS만으로 만든 정적 페이지입니다. 빌드 없이 파일을 고쳐서 올리면 됩니다.

- `index.html`: 첫 화면. `linekeeper.html`: 프로젝트 페이지. DolChat은 노션으로 연결한다. `style.css`를 함께 쓴다
- `demo/`: [LineKeeper](https://github.com/ansancitiboi/linekeeper) 관제 화면을 가짜 데이터로 빌드한 결과. 직접 고치지 않는다. LineKeeper의 `frontend`에서 `npx vite build --mode demo --outDir <이 폴더>/demo --emptyOutDir`로 다시 만든다. `demo/map.html`은 첫 화면에 넣는 지도로, 직접 만든 파일이다. 데모를 다시 만들면 지워지므로 남겨 두었다가 `assets` 파일 이름만 새 `index.html`과 맞춘다
- `fonts/`: Pretendard (SIL Open Font License)

## 내 컴퓨터에서 보기

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```
