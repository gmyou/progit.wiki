
# 7.14 Credential 저장소

**제공 옵션**

* 일단 기본적으로 아무런 설정도 하지 않으면 어떤 비밀번호도 저장하지 않는다. 이 경우 인증이 필요한 때 매번 사용자 이름과 비밀번호를 입력해야 한다.

* “cache” 모드로 설정하면 일정 시간 동안 메모리에 사용자 이름과 비밀번호 같은 인증정보를 기억한다. 이 정보를 Disk에 저장하지는 않으며 메모리에서도 **15분** 까지만 유지한다.

```bash
$ git config --global credential.helper cache
```

* “store” 모드로 설정하면 인증정보를 Disk의 텍스트 파일로 저장하며 계속 유지한다. 계속 유지한다는 말은 리모트의 인증정보를 변경하지 않는 한 다시 인증정보를 입력하지 않아도 접근할 수 있다는 말이다. “store” 모드를 사용할 때 주의할 점은 인증정보가 사용자 홈 디렉토리 아래에 **일반 텍스트 파일**로 저장된다는 점이다.

```bash
$ git config --global credential.helper 'store --file ~/.my-credentials'
```

* Mac에서 Git을 사용하는 경우 “osxkeychain” 모드를 사용하면 Mac에서 제공하는 Keychain 시스템에 사용자 이름과 비밀번호를 현재 로그인 계정에 속하게 저장한다. “store” 모드하면 인증정보를 Disk에 저장하고 인증정보가 만료되지 않는 점은 같지만, **Safari 브라우저가 인증정보를 저장하는 것과 같은 수준**으로 암호화해서 저장한다는 점이 다르다.

* Windows 환경에서는 “wincred” 라는 Helper가 있다. “osxkeychain” Helper와 비슷하게 동작하며 Windows Credential Store를 사용하여 안전하게 인증정보를 저장한다



## 뚜껑을 열어보면

*     get - 사용자 이름과 비밀번호를 요구하는 액션
*     store - Helper에서 인증정보를 저장하는 액션
*     erase - Helper에서 인증정보를 삭제하는 액션
Git은 이 결과를 받아서 사용한다.





> git-crediential 명령 대신 git-credential-store 명령을 직접 사용한다.

```bash
$ git credential-store --file ~/git.store store (1)
protocol=https
host=mygithost
username=bob
password=s3cre7
$ git credential-store --file ~/git.store get (2)
protocol=https
host=mygithost

username=bob (3)
password=s3cre7
```


## 맞춤 Credential 캐시
