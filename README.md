<div align="center">

# git-study

**Learn Git Branching을 단계별로 풀며 정리한 Git 학습 노트**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Learn Git Branching](https://img.shields.io/badge/Learn_Git_Branching-1E90FF?style=flat-square)

</div>

> 2024년 3월 [Learn Git Branching](https://learngitbranching.js.org/?locale=ko)을 풀면서 단계마다 배운 명령어를 정리했습니다. 원격 저장소 첫 단계까지 진행했습니다.

## 노트를 따라 직접 해 보기

이 저장소에는 실행할 코드가 없습니다. 노트의 명령어는 모두 [Learn Git Branching](https://learngitbranching.js.org/?locale=ko) 사이트에서 직접 입력해 볼 수 있습니다. 설치할 것은 없고 브라우저만 있으면 됩니다. 아래는 사이트에 처음 들어가서 첫 레벨을 통과하기까지 실제로 진행한 화면입니다.

### 1단계. 사이트 열기

[https://learngitbranching.js.org/?locale=ko](https://learngitbranching.js.org/?locale=ko)에 들어가면 한국어 환영 창이 뜹니다. 초록 화살표를 눌러 넘깁니다.

<img src="https://github.com/user-attachments/assets/a45db775-f775-4790-90f0-f8a0738bc622" width="760" alt="환영 창">

연습할 수 있는 git 명령어 목록이 나옵니다. 계속 초록 화살표를 누릅니다.

<img src="https://github.com/user-attachments/assets/8b913cd5-ca54-480d-8612-e6cf9e972086" width="760" alt="사용 가능한 명령어">

### 2단계. 레벨 고르기

레벨 선택 창이 뜹니다. **메인** 탭이 노트의 1~4단계, **원격** 탭이 노트의 원격 저장소 부분에 해당합니다. 처음이라면 `git 기본`의 **1**번을 누릅니다. 창을 닫았다가 다시 열고 싶으면 왼쪽 터미널에 `levels`를 입력합니다.

<img src="https://github.com/user-attachments/assets/1d39ee8b-a1b8-4edd-9696-4b07489f92e8" width="760" alt="레벨 선택 창">

| 노트 | 사이트 레벨 |
|:--|:--|
| [1단계 기본기](#1단계-기본기) | 메인 › git 기본 |
| [2단계 이동과 되돌리기](#2단계-이동과-되돌리기) | 메인 › 다음 단계로 |
| [3단계 작업 옮기기](#3단계-작업-옮기기) | 메인 › 코드 이리저리 옮기기 |
| [4단계 잡기술](#4단계-잡기술) | 메인 › 종합선물세트 |
| [원격 저장소](#원격-저장소) | 원격 › Push & Pull |

<img src="https://github.com/user-attachments/assets/1ef32719-addf-4da7-802a-ee645702e3f2" width="760" alt="원격 탭 레벨 목록">

### 3단계. 설명 읽기

레벨을 고르면 개념 설명이 먼저 나옵니다. 초록 화살표로 넘기면서 읽습니다.

<img src="https://github.com/user-attachments/assets/deb05d07-6d05-4780-ba0f-90a30730c727" width="760" alt="레벨 설명">

중간에 데모 창이 나오면 가운데 버튼(여기서는 `git commit`)을 눌러 명령이 커밋 그래프를 어떻게 바꾸는지 봅니다. 오른쪽 그림에 새 커밋 `C2`가 생기고 `main*`이 따라 내려옵니다.

<img src="https://github.com/user-attachments/assets/8e243281-8a5f-41d7-91d2-2fa97a61bf02" width="760" alt="데모 창">

설명이 끝나면 레벨의 목표가 나옵니다. 체크 표시를 누르면 창이 닫히고 연습 화면이 됩니다.

<img src="https://github.com/user-attachments/assets/8566f862-5a80-4d97-8cd1-6d4e531480e0" width="760" alt="레벨 시작 화면">

왼쪽이 명령을 입력하는 터미널이고, 오른쪽이 지금 저장소 모양입니다. `목표 보기` 버튼을 누르면 만들어야 하는 모양이 오른쪽 분홍 창에 나옵니다.

### 4단계. 명령어 입력하기

왼쪽 아래 `<div align="center">

# git-study

**Learn Git Branching을 단계별로 풀며 정리한 Git 학습 노트**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Learn Git Branching](https://img.shields.io/badge/Learn_Git_Branching-1E90FF?style=flat-square)

</div>

> 2024년 3월 [Learn Git Branching](https://learngitbranching.js.org/?locale=ko)을 풀면서 단계마다 배운 명령어를 정리했습니다. 원격 저장소 첫 단계까지 진행했습니다.

 옆에 명령어를 입력하고 Enter를 누릅니다. 첫 레벨의 목표는 커밋 두 번입니다.

```
git commit
```

<img src="https://github.com/user-attachments/assets/525291d0-c3d4-4aff-9995-a986806d3644" width="760" alt="명령어 입력">

한 번 입력하면 `C2` 커밋이 생깁니다. 분홍 창의 목표(`C3`까지)와 비교하면 하나가 더 필요합니다.

<img src="https://github.com/user-attachments/assets/635cdb4b-1372-4d31-a48d-f0e228ea3fd1" width="760" alt="첫 번째 커밋 후">

### 5단계. 레벨 통과

`git commit`을 한 번 더 입력하면 목표와 같은 모양이 되면서 `해결 완료!!!`가 뜹니다.

<img src="https://github.com/user-attachments/assets/cfee8065-b7ca-4d62-870e-43dbf4ead7c7" width="760" alt="해결 완료">

몇 개의 명령으로 풀었는지, 모범 답안과 비교한 결과가 나옵니다. `확인`을 누르면 다음 레벨로 넘어갑니다.

<img src="https://github.com/user-attachments/assets/f3fc514f-e093-49b5-ac28-3c32454d368b" width="760" alt="레벨 통과 결과">

### 알아 두면 좋은 명령

사이트 터미널에서만 쓰는 명령입니다.

| 명령 | 하는 일 |
|:--|:--|
| `levels` | 레벨 선택 창 열기 |
| `hint` | 현재 레벨 힌트 보기 |
| `show goal` / `hide goal` | 목표 모양 보이기 / 숨기기 |
| `undo` | 방금 입력한 명령 되돌리기 |
| `reset` | 현재 레벨 처음 상태로 되돌리기 |
| `show solution` | 모범 답안 보기 |

진행 상황은 브라우저에 저장되므로 같은 브라우저로 다시 들어오면 이어서 할 수 있습니다.

---

## 목차

| 단계 | 다룬 내용 |
|:--|:--|
| [1단계](#1단계-기본기) | commit, branch, merge, rebase |
| [2단계](#2단계-이동과-되돌리기) | HEAD, 상대 참조(`^`, `~`), `branch -f`, reset, revert |
| [3단계](#3단계-작업-옮기기) | cherry-pick, 인터랙티브 rebase |
| [4단계](#4단계-잡기술) | `commit --amend`, tag, describe |
| [원격](#원격-저장소) | clone, fetch, pull, push, `pull --rebase` |

---

## 1단계 기본기

- **commit**: 부모 커밋과 달라진 점을 스냅샷으로 저장합니다. 커밋하면 이전 커밋이 부모가 되고 새 커밋이 자식이 됩니다.
- **branch**: 특정 커밋을 가리키는 참조입니다.
  - `git branch <브랜치명>` 브랜치 생성
  - `git checkout <브랜치명>` 해당 브랜치로 이동
- **merge**: 두 부모를 가리키는 커밋 하나를 만들어 합칩니다.
  - `git merge <브랜치명>` 현재 브랜치에 해당 브랜치를 합침
- **rebase**: 커밋들을 복사해 다른 곳에 옮겨 놓습니다. 커밋 흐름이 한 줄로 정리돼 로그와 이력이 깔끔해집니다.

## 2단계 이동과 되돌리기

**HEAD와 상대 참조**

- HEAD는 지금 체크아웃된 커밋, 곧 현재 작업 중인 커밋입니다.
- HEAD를 분리한다는 것은 HEAD를 브랜치 대신 커밋에 붙인다는 뜻입니다.
- `git log`로 커밋 해시를 보고 이동할 수 있습니다. 해시는 전부 쓸 필요 없이 구분될 만큼만 적으면 됩니다.
- 해시 대신 상대 참조로도 이동할 수 있습니다.
  - `^` 한 커밋 위로 이동. 예: `git checkout bugFix^`
  - `~<num>` 여러 커밋 위로 이동. 예: `git checkout HEAD~2`
- `-f` 옵션으로 브랜치를 특정 커밋에 강제로 옮길 수 있습니다. 예: `git branch -f main HEAD~3`은 main 브랜치를 HEAD에서 세 커밋 뒤로 옮깁니다.

**작업 되돌리기**

- `git reset`: 브랜치가 예전 커밋을 가리키도록 옮깁니다. 히스토리를 고쳐 쓰기 때문에 다른 사람과 함께 쓰는 원격 브랜치에는 쓸 수 없습니다. 예: `git reset HEAD~1`
- `git revert`: 이전 커밋과 정반대 내용의 새 커밋을 만들어 되돌립니다. 예: `git revert HEAD`

## 3단계 작업 옮기기

- `git cherry-pick <Commit1> <Commit2> ...`: 지정한 커밋들의 복사본을 현재 위치(HEAD) 아래에 만듭니다.
- 인터랙티브 rebase (`git rebase -i HEAD~4`): 옮길 커밋 목록을 해시, 메시지와 함께 보여 주는 화면이 뜹니다.
  - 커밋 순서를 바꿀 수 있습니다.
  - `pick`을 빼서 원하지 않는 커밋을 제외할 수 있습니다.
  - squash로 커밋을 합칠 수 있습니다(연습 사이트에서는 지원하지 않음).

## 4단계 잡기술

- 커밋 하나만 가져오기, `git commit --amend`로 커밋 내용 고치기
- **tag**: 특정 커밋에 영구적인 이정표를 붙입니다. 커밋이 더 생겨도 태그는 움직이지 않고, 태그를 체크아웃한 상태에서 작업을 이어 갈 수는 없습니다. 예: `git tag <이름> <위치>`
- **describe**: 가장 가까운 태그를 기준으로 현재 위치를 설명합니다.
  - `git describe <ref>`: ref를 생략하면 지금 체크아웃된 곳을 기준으로 합니다.
  - 출력 형식은 `<tag>_<numCommits>_g<hash>`입니다. tag는 가장 가까운 부모 태그, numCommits는 그 태그에서 몇 커밋 떨어져 있는지, hash는 설명하는 커밋의 해시입니다.

## 원격 저장소

원격 저장소는 백업 역할을 하고 협업을 가능하게 합니다.

| 명령어 | 하는 일 |
|:--|:--|
| `git clone` | 원격 저장소의 복사본을 로컬에 만듭니다. 로컬에 `o/main` 같은 원격 브랜치가 생기고, 원격 저장소가 갱신될 때만 바뀝니다. 주 원격 저장소 이름은 보통 `origin`입니다. |
| `git fetch` | 원격에는 있고 로컬에는 없는 커밋을 내려받아 원격 브랜치가 가리키는 곳을 갱신합니다. 로컬 브랜치는 바꾸지 않습니다. |
| `git pull` | `git fetch` + `git merge` |
| `git pull --rebase` | `git fetch` + `git rebase` |
| `git push` | 변경 내용을 원격 저장소에 올려 새 커밋을 합치고 갱신합니다. |

**원격 저장소 거부**: main 브랜치에 직접 커밋을 막고 pull request를 쓰도록 규칙이 걸린 원격 저장소가 있습니다. 이때는 다른 브랜치를 만들어 그 브랜치로 push해야 합니다. 이 부분은 정리하면서도 이해하기 어려웠습니다.

---

## 파일 구조

```
README.md   학습 노트 (이 문서)
내용        README 초기 버전 (1단계 일부)
```
