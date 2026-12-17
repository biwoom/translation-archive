# 비움 기존 번역 보존본

2026-12-16 · 제1판 · 2026-12-17 안내 갱신 · [비움 불교문헌](https://biwoom.github.io/text/)

비움의 현행 역경 체계를 도입하기 전에 공개한 한국어 번역 685편을 보존한다. 각 문헌의 서지와 번역 기준, 저본 및 참조 판본은 아래 문헌정보에서 확인할 수 있다. 기존 감수 기록을 현행 D·R 단계로 환산하지 않는다. 신역이 있는 문헌에서는 ‘기존 번역’을 선택한다.

| 문헌정보와 출전 | 기존 번역 |
|---|---:|
| [삼론현의](https://biwoom.github.io/text/library/d82f6271da4518/) | 19편 |
| [대승현론](https://biwoom.github.io/text/library/57e84aa08ef835/) | 53편 |
| [마하붓다왐사](https://biwoom.github.io/text/library/0e519513f4c7c9/) | 239편 |
| [담마빠다이야기](https://biwoom.github.io/text/library/2e523ea50c1cac/) | 374편 |

**목록을 읽는 법**　`biwoom.translation-archive/1`은 기존 번역의 보존 규격이다. [신역](https://biwoom.github.io/translation/)의 편·판별 감수 기록과 `biwoom.publication` 4.0.0의 공개 승인은 별도로 관리한다. 같은 문헌에서 신역이 나와도 이 목록의 ID와 열람 주소를 유지한다. 신역 때문에 보존 파일을 교체하거나 새 감수 단계로 등록하지 않는다.

## 보존과 교정

[이관 시점의 비움 원고](https://github.com/biwoom/biwoom.github.io/tree/bc1204f8d4b8c5e175701a582e4a6c54eb4c7c72/content/text)를 [text](text/) 아래에 분류·문헌·파트·문서 순으로 보존한다. [목록](catalog.json)의 키는 NFC 상대 경로다. 각 항목에 기존 식별자, 열람 주소, 최초 공개 준비일, 수정일이 있으면 그 날짜, 원본 SHA-256과 바이트 수를 기록한다. 본문·각주·출전·태그는 Markdown에 있다. 독립적으로 대조할 때 파일 전체를 바이트 단위로 읽는다.

교정본은 같은 경로에서 수정하고 해당 항목의 해시와 바이트 수, 수정일을 갱신한다. 변경 사유와 근거를 커밋에 남긴다. 비움 사이트는 검증을 마친 커밋과 목록 지문을 고정해 수신한다. 공개 전 검토 원고·개인 기록·원전 파일은 이곳에 두지 않는다.

## 이용 조건

별도 표시가 없는 비움 자체 제작 자료에는 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.ko)을 적용한다. 제3자의 자료는 각 판본과 자료별 이용 조건을 따른다. 원고에 포함된 출전과 권리 표시는 유지한다. [비움 이용 안내](https://biwoom.github.io/pages/cc0/) · [오류 제보](https://biwoom.github.io/pages/contact/)
