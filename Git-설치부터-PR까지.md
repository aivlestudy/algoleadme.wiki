# 📄 Git 설치부터 PR까지

## 1. GitHub Desktop 설치

[GitHub Desktop](https://desktop.github.com/)을 받아 설치하고, 본인 **GitHub 계정으로 로그인**합니다.

## 2. 레포지토리 Clone

1. **File → Clone repository...** 를 누릅니다.
2. **URL** 탭에 `https://github.com/aivlestudy/algoleadme` 를 입력합니다.
3. **Local path** 에 레포를 저장할 폴더를 고릅니다. _(새 폴더를 하나 만들어서 쓰는 걸 추천합니다.)_
4. **Clone** 을 누르면 원격 레포의 파일이 그 폴더로 그대로 복사됩니다.

## 3. 브랜치 만들기

`main` 에서 바로 작업하지 않고, **문제마다 브랜치를 새로 만듭니다.**

1. 상단 **Current branch** 가 `main` 인지 확인하고, **Fetch origin → Pull origin** 으로 최신 상태로 맞춥니다.
2. **Current branch → New branch** 를 누릅니다.
3. 이름은 **`차시-아이디`** 로 짓습니다. 예) `1-RublerubitZ`

## 4. 문제 풀고 파일 저장

**본인 아이디 폴더** 안에 **문제 유형 폴더**를 만들고, 그 안에 풀이 코드를 저장합니다.

```
RublerubitZ/
└── BFS/
    └── 숨바꼭질.py
```

문제 유형을 모르겠다면 문제 페이지의 **알고리즘 분류**를 참고하세요. _(백준은 문제 페이지 아래쪽에 있습니다.)_

## 5. Commit & Push

1. 왼쪽 아래 Summary 에 **`날짜 문제이름`** 으로 커밋 메시지를 적습니다. 예) `2026.11.18 숨바꼭질`
2. **Commit to 1-RublerubitZ** 를 누릅니다.
3. 위쪽 버튼이 **Publish branch** (또는 **Push origin**)로 바뀌면 눌러서 올립니다.

## 6. PR 만들기

Push 하고 나면 **Preview Pull Request** 버튼이 생깁니다. 누르면 GitHub 의 PR 작성 화면으로 넘어갑니다.

여기서부터는 [📄 PR 작성하는 방법](PR-작성하는-방법)을 보고 작성해주세요.

<br>

<details>
<summary>터미널(CLI)로 하는 경우</summary>

```bash
git switch main && git pull
git switch -c 1-RublerubitZ

# 풀이 파일 저장 후
git add RublerubitZ/
git commit -m "2026.11.18 숨바꼭질"
git push -u origin 1-RublerubitZ
```

push 결과에 나오는 링크로 들어가면 PR 을 만들 수 있습니다.

</details>
