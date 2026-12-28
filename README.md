# 이스 Felghana 한글패치

Steam판 **Ys: The Oath in Felghana** 비공식 한글패치입니다. 게임 파일은 포함하지 않으며, 설치할 때 내 PC의 게임 파일에 번역과 한글 글꼴을 덧입힙니다.

**[한글패치 ZIP 다운로드](https://github.com/m4k2g1p9-coder/ys-felghana-korean-patch/releases/download/v1.70/Ys-Felghana-Korean-Patch-v1.70.zip)** · [릴리스 및 변경 내역](https://github.com/m4k2g1p9-coder/ys-felghana-korean-patch/releases/tag/v1.70)

v1.70에서 바뀐 점:

- 게임 폴더 경로에 한글·일본어 등이 들어 있거나 경로가 아주 길면 한글 대신 한자가 나와 중국어처럼 보이던 문제를 고쳤습니다. DX9판도 함께 고쳤습니다.

v1.60에서 바뀐 점:

- 난이도·레벨 업·상태 이상·화면 안내처럼 작은 글꼴로 나오던 문구(78개)가 깨지지 않고 한글로 나옵니다.
- 게임 설정 창(config.exe)의 글을 한글로 바꿨습니다.
- 남아 있던 이야기 글 등 그림 7장을 한글로 바꿨습니다.
- 번역 전수검사에서 찾은 대사·이름·그림 속 이름을 고쳤습니다.

이전 판을 지우지 않고 그 위에 바로 설치하면 됩니다. 제거하면 한글패치를 설치하기 전의 원본으로 돌아갑니다. 새로 바꾼 그림과 문구를 게임의 모든 화면에서 확인하지는 못했습니다. 이상한 글자나 자국이 보이면 화면과 함께 알려 주세요.

![타이틀 화면](images/felghana_title.jpg)
![대사 화면](images/felghana_dialog1.jpg)
![대사 화면](images/felghana_dialog2.jpg)

## 설치와 제거

1. 게임과 런처를 종료하고 ZIP을 새 폴더에 모두 풉니다.
2. 설치 .bat 파일을 실행하면 「한글패치 설치」 창이 열리고, Steam 라이브러리에서 게임 폴더를 자동으로 찾아 「게임 설치 폴더」 칸에 채웁니다. 찾지 못했거나 다른 곳에 설치했다면 [찾아보기...]로 폴더를 고르거나, 경로를 칸에 붙여 넣거나, 게임 폴더를 창 또는 설치 .bat 위에 끌어다 놓으세요. 폴더를 확인하고 [설치]를 누르면 설치되며, 진행 기록과 결과가 같은 창에 나옵니다. 설치 창은 레지스트리를 읽거나 쓰지 않습니다.
3. 원본 파일은 게임 폴더의 `KoreanPatch_Backup`에 백업됩니다. 제거는 제거 .bat을 실행해도 같은 창이 열리니 [제거] 버튼을 누르거나, Steam의 「게임 파일 무결성 확인」을 사용하세요.

## 참고

도전과제 이름은 Steam 도전과제 ID로도 쓰이므로 원문을 유지합니다. 오프닝 영상(opening.avi)에는 한국어 자막을 넣었습니다.

## 알림

- 비공식 팬 번역이며 게임 제작사와 무관합니다. 게임은 별도로 구입해야 합니다.
- 번역 오류와 화면 깨짐은 [Issues](https://github.com/m4k2g1p9-coder/ys-felghana-korean-patch/issues)로 알려 주세요.
- 글꼴은 SIL Open Font License 1.1 글꼴(나눔고딕, Noto Sans/Serif KR)을 사용하며, 라이선스 문서는 ZIP의 `licenses` 폴더에 있습니다.
