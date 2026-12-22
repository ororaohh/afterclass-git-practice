# GitHub 복습

자꾸 add, commit, push가 안 되었던 이유.

## **`pwd`** (print working directory)로 위치 확인 먼저!!!!!!!!!!

`git status`도 수시로 확인하기

<ins>***add 하기 전에 지금 내가 있는 폴더 위치가 어딘지 확인하기***</ins>

다른 폴더에 있는데, 추가나 수정한 걸 올리려고 add 하면 안 됨!!

1. `cd 폴더이름`은 항상 **지금 있는 폴더 안**에서 그 이름을 찾아요.
2. `cd /c/sesac`처럼 `/c/`부터 전체 경로를 쓰면 **어디에 있든** 바로 이동해요.
3. `cd ..`은 **한 칸 위 폴더로** 올라가는 명령어예요.
4. 이미 그 폴더 안에 있는데 또 `cd 폴더이름`을 하면 `No such file or directory` 에러가 나요.

```bash
cd /c
cd /c/sesac
cd 폴더이름
```

```text
/c/                                 ← 여기서만 cd sesac 가능
└── sesac/
    ├── git-practice/
    └── Sesac--AI-ComputerVision/   ← 지금 여기
        └── 03_Python/ ...
```

## 결론은,

### VS Code → GitHub

#### 파일 올리거나 수정할 때

1. 저장소 폴더로 이동하고 `pwd`로 확인
2. **`git pull`** 로 GitHub 최신 내용 먼저 받기
3. VS Code 왼쪽에서 파일 만들기 (예: `python_links.md`)
4. 내용 작성 후 **저장(`Ctrl + S`)**
5. **`git add 파일경로`** (지금 위치에서 파일까지의 경로)
6. **`git commit -m "메시지"`**
7. **`git push`**

```bash
cd /c/afterclass          # 저장소 폴더로 이동
pwd                       # 위치 확인
git pull                  # GitHub 최신 내용 먼저 받기
# 파일 만들고 내용 작성 → Ctrl + S 저장
git add prac.md           # 올릴 파일 담기
git status                # 초록색으로 담겼는지 확인
git commit -m "메시지"    # 기록 남기기
git push                  # GitHub에 올리기
```

#### 파일 삭제 후 반영할 때

파일을 지우는 것도 하나의 "변경"이라서, 만들 때처럼 **add → commit → push**를 해야 GitHub에 반영돼요.

탐색기에서 우클릭 → **Delete**로 지운 다음

```bash
cd /c/afterclass
git add 파일이름
git commit -m "파일 삭제"
git push
```

### GitHub → VS Code

얘도 폴더 위치 확인하고 → `git pull` 끝.

```bash
cd /c/sesac/Sesac--AI-ComputerVision
git pull
```

**주의할 점 하나:** 내 컴퓨터에서 **같은 파일을 고쳐 놓고 아직 커밋하지 않은 상태**라면 pull이 거절돼요. 그럴 때는 먼저 내 작업을 커밋한 다음에 pull하면 돼요.

**내가 고친 파일과 GitHub에서 바뀐 파일이 겹칠 때만** 문제가 돼요.

| 상황 | pull 결과 |
| --- | --- |
| 내 컴퓨터에서 바꾼 게 없음 | 그냥 됨 ✅ |
| 고친 게 있는데 GitHub에서 바뀐 파일과 **다른 파일** | 그냥 됨 ✅ (내 변경도 그대로 남아요) |
| 고친 게 있는데 GitHub에서 바뀐 파일과 **같은 파일** | pull이 거절돼요 ❌ → 먼저 commit 필요 |

pull이 거절되면 그때 `add` → `commit` → `pull` 순서로 하면 돼요. 그래도 **같은 줄**을 서로 다르게 고쳤다면 충돌(conflict)이 나요. 남길 내용을 고르고 저장한 뒤 `add` → `commit` → `push` 하세요.

**제일 쉬운 습관:** 작업을 시작할 때 `git pull`부터 하고, 작업이 끝나면 바로 `add` → `commit` → `push`까지 하세요. 이렇게 하면 겹칠 일이 거의 없어요.
