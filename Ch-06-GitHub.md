# GitHub

## 계정 만들고 설정하기
### [SSH 사용하기](https://help.github.com/articles/connecting-to-github-with-ssh/)
* [global](https://github.com/settings/keys)
* [repository별](https://github.com/gmyou/progit/settings/keys)
* [이미 다른곳에서 사용중일때 조회하기](https://help.github.com/articles/error-key-already-in-use/)

    * [원격 저장소 바꾸기](http://minsone.github.io/git/github-managing-remotes-changing-a-remotes-url)

> Error: Key already in use

```bash
gmyou@gmyou-PC:~/workspace/javascript$ ssh -T -ai ~/.ssh/id_rsa git@github.com
Hi gmyou/socketio! You've successfully authenticated, but GitHub does not provide shell access.
```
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

[매뉴얼](https://guides.github.com/features/mastering-markdown/)
### GitHub 프로젝트 관리하기
* [멘션](https://github.com/gmyou/progit/pull/1#issuecomment-301374410)
* Unsubscribe

![unsubscribe](https://cloud.githubusercontent.com/assets/4516967/26042844/90be5156-3973-11e7-9747-eab8103f3869.PNG)
#### 브랜치 넘기기
* 기본 브랜치 변경하기
![change-branch](https://cloud.githubusercontent.com/assets/4516967/26042816/35793928-3973-11e7-9d9a-95c24824e1c1.PNG)
* 프로젝트 소유자를 다른 사용자나 Organization으로 변경할 수 있다. 저장소 설정 페이지의 **Options**탭을 보면 페이지 아래쪽에 <code>Transfer ownership</code> 항목이 있다. 여기 있는 <code>Transfer</code> 버튼으로 프로젝트를 넘길 수 있다.
![Transfer repository](https://cloud.githubusercontent.com/assets/4516967/26081757/586a1c9c-3a07-11e7-8266-20e93c8036c0.png)
[설정하기 > Danger Zone](https://github.com/nb-study/git/settings)
### README
  * 무슨 프로젝트인지
  * 설정 설치 방법
  * 사용법, 실행결과 예제
  * 라이센스
  * 기여 방법
### CONTRIBUTING
![CONTRIBUTING.md](https://camo.githubusercontent.com/71995d6b0e620a9ef1ded00a04498241c69dd1bf/68747470733a2f2f6769746875622d696d616765732e73332e616d617a6f6e6177732e636f6d2f736b697463682f6973737565732d32303132303931332d3136323533392e6a7067)
[CONTRIBUTING.md](https://github.com/gmyou/progit/blob/master/CONTRIBUTING.md)
  * 프로젝트 기여 방법
  * Pull Request 규칙 : Open시 가이드라인 참고

## Organization 관리하기
### Origaniztion 기초
[제가 한번 만들어 봤습니다](https://github.com/nb-study/git)
#### 팀
* 팀원추가
![team](https://cloud.githubusercontent.com/assets/4516967/26043123/0534608c-3976-11e7-9be1-3710986d5fea.PNG)
* [팀원권한](https://github.com/organizations/nb-study/settings/member_privileges)
* [감사 로그](https://github.com/organizations/nb-study/settings/audit-log)

## GitHub 스트립팅
[6.5 GitHub - GitHub 스크립팅](https://git-scm.com/book/ko/v2/GitHub-GitHub-%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8C%85)

* 다른 서비스와 연동하기

![Webhooks & Services](https://git-scm.com/book/en/v2/images/scripting-01-services.png)

* email 설정

![Add Service & Choose email](https://git-scm.com/book/en/v2/images/scripting-02-email-service.png)

```bash
require 'sinatra'
require 'json'
require 'mail'

post '/payload' do
  push = JSON.parse(request.body.read) # parse the JSON

  # gather the data we're looking for
  pusher = push["pusher"]["name"]
  branch = push["ref"]

  # get a list of all the files touched
  files = push["commits"].map do |commit|
    commit['added'] + commit['modified'] + commit['removed']
  end
  files = files.flatten.uniq

  # check for our criteria
  if pusher == 'schacon' &&
     branch == 'ref/heads/special-branch' &&
     files.include?('special-file.txt')

    Mail.deliver do
      from     'tchacon@example.com'
      to       'tchacon@example.com'
      subject  'Scott Changed the File'
      body     "ALARM"
    end
  end
end
```

![Webhook Debugging Information](https://git-scm.com/book/en/v2/images/scripting-04-webhook-debug.png)
### Github API
#### 기본 사용법
#### 이슈에 코멘트하기
#### Pull Request의 상태 변경하기
#### Octokit

## 요약
* 계정을 생성하는 방법
* Organization을 만드는 방법
* 저장소를 만들고 Push 하는 방법
* 다른 사람의 프로젝트에 참여하는 방법
* 다른 사람의 참여를 받아들이는 방법
