# Redmine 설치판
Redmine은 

[Redmine](http://www.redmine.org/)

[REDMINE 커뮤니티](http://www.redmine.or.kr/projects/community/wiki/Redmine_%EC%84%A4%EC%B9%98_%EB%B0%8F_%EC%82%AC%EC%9A%A9%EB%B2%95)


# Redmine windows10 설치
전체 설치 순서는 [PSEG](http://pseg.or.kr/pseg/infoinstall/2975)님의 가이드를 따른다.

* MySQL 
* devkit
* Ruby
* Redmine

## MySQL
MySQL 설치는 [PSEG](http://pseg.or.kr/pseg/infoinstall/2975)와 [M00min](https://moomini.tistory.com/64)님의 가이드를 따른다.


### MSVCP120.dll 문제
[주소남](https://kakao777.tistory.com/1401)의 가이드 대로 파일을 설치한다.



[1](https://stackoverflow.com/questions/48518242/how-can-i-solve-error-innodb-operating-system-error-number-87-in-a-file-oper?noredirect=1&lq=1)
[2](https://linuking.com/GNHome/LinuxEtc/3932)
[3](https://aspdotnet.tistory.com/2101)
[4](https://hongjinseob.wordpress.com/2017/10/24/redmine-3-4-3-%EC%84%A4%EC%B9%98/)




# Redmine 설치 방법 최종본
이 방법은 [홍진섭](https://hongjinseob.wordpress.com/2017/10/24/redmine-3-4-3-%EC%84%A4%EC%B9%98/)님의 가이드를 따른다. 이 가이든 Ruby 버전이 2.3까지만 적용 가능하다.

설치 환경은 다음과 같다.
* Windows10 x64bit Home

설치 순서는 다음과 같다.
* Ruby 설치 
* DevKit 설치
* Redmine 설치

## Ruby 설치
1. Ruby [홈페이지](https://rubyinstaller.org/downloads/)에서 DevKit이 포함되어 있지 않은 [Ruby 2.3.3(x64)](https://dl.bintray.com/oneclick/rubyinstaller/rubyinstaller-2.3.3-x64.exe)를 다운받는다.
1. 경로 "C:\Ruby"에 Ruby 설치를 시작한다.
1. 설치 시에는 "Add Ruby executables to your PATH"를 체크인하여 Ruby를 시스템 변수 Path에 추가한다.
1. 설치가 끝나면 "제어판>시스템>고급 시스템 설정>고급 탭>환경 변수>시스템 변수"로 이동 후에 시스템 변수 Path를 확인하여 Ruby가 등록되었는지 확인한다.
1. 만약 시스템 변수 Path에 Ruby가 등록되지 못했다면, Path를 편집하여 Ruby의 실행 경로 "C:\Ruby\bin"를 등록한다.
1. 관리자권한으로 cmd 명령프롬프트를 실행하고 Ruby의 실행 경로가 있는 "C:\Ruby\bin"으로 이동한다.
1. 프롬프트에서 "gem install bundler -v 1.17.3" 명령어를 입력하고 실행한다.

## DevKit 설치
1. Ruby [홈페이지](https://rubyinstaller.org/downloads/)에서 Ruby 2.3과 64bit에서 사용 가능한 [DevKit](https://dl.bintray.com/oneclick/rubyinstaller/DevKit-mingw64-64-4.7.2-20130224-1432-sfx.exe)을 다운받는다.
1. 다운로드 받은 DevKit을 "C:\DevKit"으로 압축해제한다.
1. 관리자권한으로 cmd 명령프롬프트를 실행하고 DevKit의 설치 경로 "C:\DevKit"으로 이동한다.
1. 프롬프트에서 "ruby dk.rb init" 명령어를 입력하고 실행한다.
1. 프롬프트에서 "notepad config.yml" 명령어를 입력하고 실행한다. 
1. config.yml 파일에서 가장 하단에 Ruby의 설치 경로 "- C:\Ruby"를 추가하고 저장한다.
1. 프롬프트에서 "rub dk.rb install" 명령어를 입력하고 실행한다.
1. "제어판>시스템>고급 시스템 설정>고급 탭>환경 변수>시스템 변수"로 이동 후에 시스템 변수 Path에 DevKit의 실행 경로 "C:\DevKit\bin"을 등록한다.

## Redmine 설치
1. [redmine.org](http://www.redmine.org/projects/redmine/wiki/RedmineInstall)의 Ruby interpreter 버전을 확인하고 설치할 Redmine 버전을 결정한다.
1. [Redmine Releases](http://www.redmine.org/releases/)에서 결정한 버전을 다운받는다.
1. 다운로드 받은 Redmine을 경로 "C:\Redmine"에 압축해제한다.
1. 관리자권한으로 cmd 명령프롬프트를 실행하고 Redmine의 경로 "C:\Redmine\config"으로 이동한다.
1. 프롬프트에서 "copy database.yml.example database.yml" 명령어를 입력하고 실행한다.
1. 프롬프트에서 "notepad database.yml" 명령어를 입력하고 실행한다.
1. database.yml 파일에서 "development:"와 "test:" 영역을 모두 #으로 주석처리한다. "production:" 영역에서 host의 값을 localhost에서 127.0.0.1로 수정한다. password의 값을 ""에서 root로 수정한다. 그리고 저장한다.
1. 프롬프트에서 "bundle install –-without development test postgresql sqlite rmagick" 명령어를 입력하고 실행한다.
1. 프롬프트에서 "gem install mysql2" 명령어를 입력하고 실행한다.



 






