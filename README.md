# 안테나 설계 및 이론 · 기출 50

DSO6350 기말 객관식 50문항 문제풀이 웹앱 (암기 모드, 정답표, 실전 10문항, 오답노트, 숫자 바뀌는 심화 변형 18유형).
순수 HTML/JS 정적 사이트 — 빌드 없음. Firebase Auth(Google) + Firestore 로 진도·오답·별표 동기화.

## 1. Firebase 설정
1. Firebase 콘솔 > 프로젝트 선택(또는 새로 만들기) > 웹 앱(</>) 추가 → 구성 값을 `firebase-config.js` 에 붙여넣기
2. Authentication > 로그인 방법 > **Google** 사용 설정
3. Authentication > 설정 > **승인된 도메인**에 `<github아이디>.github.io` 추가
4. Firestore Database 만들기 → 규칙 탭에 `firestore.rules` 내용 붙여넣고 게시

## 2. GitHub Pages 배포
```bash
git init && git add . && git commit -m "antenna quiz"
git branch -M main
git remote add origin https://github.com/<github아이디>/antenna-quiz.git
git push -u origin main
```
저장소 Settings > Pages > Source: `Deploy from a branch`, Branch: `main` / `(root)` → 저장.
1~2분 뒤 `https://<github아이디>.github.io/antenna-quiz/` 에서 열림.

## 저장 구조
Firestore `ant50/{uid}` → `{ s: {solved, wrong, star, adv}, updatedAt }`
로그인 전에는 localStorage 에만 저장되고, 로그인하면 기기 기록과 클라우드 기록을 합쳐서 저장합니다.
