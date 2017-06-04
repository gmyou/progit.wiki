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
