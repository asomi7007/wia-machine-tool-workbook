# 주식회사 위아공작기계 · 기초편 실습 자료

정적 페이지로 게시하는 핸즈온 자료입니다. 페이지 본문과 실습 파일은 비밀번호로 암호화되어 있어,
첫 화면에서 비밀번호를 입력해야 열립니다. (AES-GCM, PBKDF2-SHA256)

- `index.html` : Copilot Studio 워크북 (비밀번호 화면 + 암호화된 본문)
- `power-automate.html` : Power Automate 기초 (P1~P6)
- `p1.html`, `p2.html`, `p6.html` : 기존 주소용 이동 페이지 (power-automate.html의 해당 장으로 보냅니다)
- `deck.html` : 소개 발표 장표
- `deck-power-automate.html` : Power Automate 소개 발표 장표
- `kit/*.enc`  : 암호화된 실습 파일 (워크북 안의 다운로드 버튼으로 받습니다)

모든 페이지는 같은 비밀번호와 같은 키를 쓰므로, 한 페이지에서 입장하면 같은 탭의 다른 페이지는 다시 묻지 않습니다.
원문 편집과 다시 빌드는 작성자 로컬 원본에서 `build.py`로 수행합니다.
