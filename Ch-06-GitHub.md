# GitHub

## 계정 만들고 설정하기
### SSH 사용하기
### 아바타
### 사용자 이메일 주소
### 투팩터 인증
* 앱 / SMS 인증


## GitHub 프로젝트에 기여하기
### 프로젝트 Fork하기
* Full Request : 복사본 > Push > 원 저장소에 기여 
### GitHub 플로
1. master에서 토픽 브랜치를 만든다.
2. 뭔가 수정해서 커밋한다.
3. 자신의 GitHub 프로젝트에 브랜치를 Push한다.
4. GitHub에 Pull Request를 연다.
5. 토론하면서 그에 따라 계속 커밋한다.
6. 프로젝트 소유자는 Pull Reuqest를 Merge하고 닫는다.
### Pull Request 만들기
```bash
$ git clone https://github.com/gmyou/blink
$ cd blink
$ git checkout -b slow-blink
$ sed -i '' 's/10000/30000/' blink.ino
$ git diff --word-diff
$ git commit -a -m 'three seconds is better'
$ git push origin slow-blink
```
[MD](https://github.com/gmyou/progit/pull/1)

## GitHub 프로젝트 관리하기

## Organization 관리하기

## GitHub 스트립팅

## 요약
