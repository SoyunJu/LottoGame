# Lotto Game

번호 6개를 입력하면 당첨 번호를 뽑아 등수를 알려주는 Java 콘솔 게임입니다.

`Java 17` `Spring Boot`

<img src="docs/images/run.png" width="620" alt="실행 화면">

## 기능

- 1~45 범위를 벗어나거나 중복된 숫자는 다시 입력
- 중복 없는 당첨 번호 6개를 무작위로 생성
- 일치 개수로 등수를 확인하고, 다시 할지 선택

```mermaid
flowchart LR
    A[번호 6개 입력] --> B{범위 · 중복 확인}
    B -->|문제 있음| A
    B -->|통과| C[당첨 번호 생성]
    C --> D[일치 개수 비교]
    D --> E[결과 출력]
    E -->|y| A
    E -->|n| F[종료]
```

## 실행

IDE에서 `src/main/java/lotto/LottoGameApplication.java`의 `main`을 실행합니다.
