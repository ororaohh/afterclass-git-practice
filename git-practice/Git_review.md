# GitHub_review

## GitHub 복습

### 자꾸 add, commit, push가 안 되었던 이유

- add 하기 전에 지금 내가 있는 폴더 위치가 어딘지 확인하기!
- 다른 폴더에 있는데, 추가하거나 수정한 걸 올리려고 add 하면 안 됨!! (위치 확인은 `pwd`)

### 폴더 이동하기

- `cd 폴더이름`은 항상 지금 있는 폴더 안에서 그 이름을 찾는다.
- `cd /c/sesac`처럼 `/c/`부터 전체 경로를 쓰면 어디에 있든 바로 이동한다.
- `cd ..`은 한 칸 위 폴더로 올라가는 명령어다.
- 이미 그 폴더 안에 있는데 또 `cd 폴더이름`을 하면 `No such file or directory` 에러가 난다.

```
/c/                              ← 여기서만 cd sesac 가능
└── sesac/
    ├── git-practice/
    └── Sesac--AI-ComputerVision/   ← 지금 여기
        └── 03_Python/ ...
```

※ `cd`는 Git 명령어가 아니라서 앞에 `git`을 붙이지 않는다.

## 결론

### VS Code → GitHub

#### 파일을 올리거나 수정할 때

1. 저장소 폴더로 이동한다.
2. `git pull`로 GitHub 최신 내용을 먼저 받는다.
3. VS Code 왼쪽에서 파일을 만들고(예: `python_links.md`) 내용을 쓴 뒤 저장(Ctrl + S) 한다.
4. `git add 파일경로`
5. `git commit -m "메시지"`
6. `git push`

```bash
cd /c/afterclass            # 저장소 폴더로 이동
git pull                    # GitHub 최신 내용 먼저 받기
# 파일 만들고 내용 작성 → Ctrl + S 저장
git add prac.md             # 올릴 파일 담기
git status                  # (선택) 초록색으로 담겼는지 확인
git commit -m "메시지"      # 기록 남기기
git push                    # GitHub에 올리기
```

**파일경로 쓰는 법:** 저장소 폴더 안이면 어디서든 add할 수 있다. 대신 지금 위치에서 파일까지의 경로를 쓴다. 아래 둘은 결과가 같다.

```bash
# 저장소 맨 바깥에서
cd /c/sesac/Sesac--AI-ComputerVision
git add 03_Python/practice/python_links.md

# 파일이 있는 폴더에서
cd /c/sesac/Sesac--AI-ComputerVision/03_Python/practice
git add python_links.md
```

경로가 헷갈리면 `git status`에 나오는 경로를 복사해서 쓴다.

#### 파일을 삭제한 뒤 반영할 때

파일을 지우는 것도 하나의 "변경"이라서, 만들 때처럼 add → commit → push를 해야 GitHub에 반영된다.

VS Code 탐색기에서 우클릭 → Delete로 지운 다음:

```bash
cd /c/afterclass
git add 파일이름
git commit -m "파일 삭제"
git push
```

### GitHub → VS Code

얘도 폴더 위치를 확인하고, `git pull` 하면 끝.

```bash
cd /c/sesac/Sesac--AI-ComputerVision
git pull
```

#### 주의할 점

내가 고친 파일과 GitHub에서 바뀐 파일이 겹칠 때만 문제가 된다.

| 상황 | pull 결과 |
| --- | --- |
| 내 컴퓨터에서 바꾼 게 없음 | 그냥 됨 |
| 고친 게 있는데 GitHub에서 바뀐 파일과 다른 파일 | 그냥 됨 (내 변경도 그대로 남음) |
| 고친 게 있는데 GitHub에서 바뀐 파일과 같은 파일 | 거절됨 → 먼저 commit 필요 |

pull이 거절되면 add → commit → pull 순서로 한다.

그래도 같은 줄을 서로 다르게 고쳤다면 충돌(conflict)이 난다. 파일에서 남길 내용을 고르고 저장한 뒤 add → commit → push 한다.

#### 제일 쉬운 습관

작업을 시작할 때 `git pull`부터 하고, 작업이 끝나면 바로 add → commit → push까지 한다. 이렇게 하면 겹칠 일이 거의 없다.
