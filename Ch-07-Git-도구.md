# 7.11 서브모듈

## 서브모듈 시작하기
* 추가하기
```bash
git submodule add [주소]
git push
```
* https://github.com/gmyou/progit/issues/4#issue-229259443
* 초기화 & 업데이트
```bash
git clone --recursive [주소]
```
* push 후 결과 
 - [메인 프로젝트](https://github.com/nb-study/git)
 - [서브모듈](https://github.com/gmyou/progit)

## 서브모듈 포함한 프로젝트 Clone
```bash
git submodule init
git submodule update
```

## 서브모듈 포함한 프로젝트 작업
### 서브모듈 업데이트하기
* 서브모듈 디렉토리에서 <code>git fetch</code> <code>git merge</code> 하기
```bash
git submodule update --remote
```

### 서브모듈 관리하기
>서브모듈 저장소에서 git submodule update 명령을 실행하면 Git은 서브모듈의 변경 사항을 업데이트한다. 하지만, 서브모듈 로컬 저장소는 “Detached HEAD” 상태로 남는다. 이 말은 변경 내용을 추적하는 로컬 브랜치(예를 들자면 ‘`master’'같은)가 없다는 것이다. 변경 내용을 추적하는 브랜치 없이 서브모듈에서 수정 작업을 하게 되면 이후에 git submodule update 명령을 실행했을 때 수정한 내용을 잃어버릴 수 있다

1. 우선 각 서므모듈 디렉토리로 가서 추적할 브랜치를 Checkout 하고 일을 시작해야 한다. 이후 서브모듈을 수정한 다음에 git submodule update --remote 명령을 실행해 Upstream 에서 새로운 커밋을 가져온다. 이 커밋을 Merge 하거나 Rebase 하는 것은 선택할 수 있다.
```bash
$ git checkout stable
Switched to branch 'stable'
```
>--rebase 옵션이나 --merge 옵션을 지정하지 않으면 Git은 로컬 변경사항을 무시하고 서버로부터 받은 해당 서브모듈의 버전으로 Reset을 하고 Detached HEAD 상태로 만든다.
>서브모듈에 커밋하지 않은 변경 사항이 있는 채로 서브모듈을 업데이트하면 Git은 변경 사항을 가져오지만, 서브모듈의 저장하지 않은 작업을 덮어쓰지 않는다.

2. 업데이트 명령을 실행했을 때 Upstream 저장소의 변경 사항과 충돌이 나면 알려준다.
```bash
$ git submodule update --remote --merge
Auto-merging scripts/setup.sh
CONFLICT (content): Merge conflict in scripts/setup.sh
Recorded preimage for 'scripts/setup.sh'
Automatic merge failed; fix conflicts and then commit the result.
Unable to merge 'c75e92a2b3855c9e5b66f915308390d9db204aca' in submodule path 'DbConnector'
```

### 서브모듈 수정 사항 공유하기

### 서브모듈 Merge하기

## 서브모듈 팁
### 서브모듈 Foreach 여행
### 유용한 Alias

## 서브모듈 사용할 때 주의할 점들

# 7.12 Bundle

# 7.13 Replace

# 7.14 Credential 저장소

## 뚜껑을 열어보면

## 맞출 Credential 캐시

# 7.15 요약
