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
* MySQL 설치
* Ruby 설치 
* DevKit 설치
* Redmine 설치

## MySQL 설치
1. "제어판>Windows 방화벽>고급 설정"으로 이동 후에 TCP Port 3306에 대한 인바운드 규칙 "MySQL"을 생성한다.
1. [MySQL Community Server](https://dev.mysql.com/downloads/mysql/5.7.html#downloads)에서 [64bit](https://dev.mysql.com/downloads/file/?id=485477) 버전을 다운받는다.
1. 다운로드 받은 MySQL을 "C:\MySQL"로 압축해제한다.
1. "제어판>시스템>고급 시스템 설정>고급 탭>환경 변수>시스템 변수"로 이동 후에 시스템 변수 Path에 MySQL의 실행 경로 "C:\MySQL\bin"을 등록한다.
1. 관리자권한으로 cmd 명령프롬프트를 실행하고 MySQL의 설치 경로 "C:\MySQL"로 이동한다.
1. 프롬프트에서 "copy con my.ini" 명령어를 입력하고 실행한다.
1. 프롬프트에서 Ctrl+Z를 입력하여 my.ini 파일을 저장한다.
1. 프롬프트에서 "notepad my.ini" 명령어를 입력하고 실행한다.
1. my.ini 파일에서 아래 내용을 입력하고 저장한다.

`[mysqld]`
`basedir=C:/MySQL/`
`datadir=C:/MySQL/data`
`port=3306`
`sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES`

1. 프롬프트에서 "md data" 명령어를 입력하고 실행한다.
1. 프롬프트에서 경로를 MySQL의 실행 경로 "C:\MySQL\bin"으로 이동한다.
1. 프롬프트에서 "mysqld --install" 명령어를 입력하고 실행한다.
1. 프롬프트에서 "mysqld --initialize" 명령어를 입력하고 실행한다.
1. 프롬프트에서 경로를 "C:\MySQL\data"로 이동한다.
1. 프롬프트에서 "dir" 명령어를 입력하고 실행하여 파일 확장자가 err인 파일을 찾는다.
1. 파일 확장자가 err인 파일의 이름이 ZBOX라고 한다면, 프롬프트에서 "notepad ZBOX.err" 명령어를 입력하고 실행한다.
1. ZBOX.err 파일의 가장 마지막 라인에서 비밀번호<Ex.)Mv!)hlkw/4f+>를 확인한다.

`A temporary password is generated for root@localhost: Mv!)hlkw/4f+`

1. 프롬프트에서 경로를 MySQL의 실행 경로 "C:\MySQL\bin"으로 다시 이동한다.
1. 프롬프트에서 "mysqld" 명령어를 입력하고 실행한다.
1. 프롬프트에서 "net start MySQL" 명령어를 입력하고 실행한다.
1. 프롬프트에서 "mysql -u root -p" 명령어를 입력하고 실행한다.
1. 프롬프트에서 암호 입력을 원한다면 위의 ZBOX.err 파일에서 확인된 비밀번호를 입력한다.
1. 프롬프트에서 "ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';" 명령어를 입력하여 자신의 MySQL 비밀번호를 root로 변경한다.
1. Redmine에서 사용할 데이터베이스(redmine)를 생성하기 위해 프롬프트에서 "create database redmine character set utf8;" 명령어를 입력하고 실행한다.
1. Redmine에서 사용할 사용자(redmine)를 생성하기 위해 프롬프트에서 "create user 'redmine'@'localhost' identified by 'redmine';" 명령어를 입력하고 생성한다.
1. 사용자(redmine)에게 데이터베이스(redmine)에 대한 모든 권한을 부여하기 위해 프롬프트에서 "grant all privileges on redmine.* to 'redmine'@'localhost';" 명령어를 입력하고 실행한다.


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
1. 프롬프트에서 "ruby dk.rb install" 명령어를 입력하고 실행한다.
1. "제어판>시스템>고급 시스템 설정>고급 탭>환경 변수>시스템 변수"로 이동 후에 시스템 변수 Path에 DevKit의 실행 경로 "C:\DevKit\bin"을 등록한다.

## Redmine 설치
1. [redmine.org](http://www.redmine.org/projects/redmine/wiki/RedmineInstall)의 Ruby interpreter 버전을 확인하고 설치할 Redmine 버전을 결정한다.
1. [Redmine Releases](http://www.redmine.org/releases/)에서 결정한 버전을 다운받는다.
1. 다운로드 받은 Redmine을 경로 "C:\Redmine"에 압축해제한다.
1. 관리자권한으로 cmd 명령프롬프트를 실행하고 Redmine의 경로 "C:\Redmine\config"으로 이동한다.
1. 프롬프트에서 "copy database.yml.example database.yml" 명령어를 입력하고 실행한다.
1. 프롬프트에서 "notepad database.yml" 명령어를 입력하고 실행한다.
1. database.yml 파일에서 "development:"와 "test:" 영역을 모두 #으로 주석처리한다. "production:" 영역에서 host의 값을 localhost로 수정한다. username의 값을 redmine으로 수정한다. password의 값을 redmine으로 수정한다. 그리고 저장한다.
1. 프롬프트에서 경로를 "C:\Redmine"으로 이동한다.
1. 프롬프트에서 "bundle install –-without development test postgresql sqlite rmagick" 명령어를 입력하고 실행한다.
1. 프롬프트에서 "gem install mysql2" 명령어를 입력하고 실행한다.
1. [MySQL Connectors](https://downloads.mysql.com/archives/c-c/)에서 [64bit](https://downloads.mysql.com/archives/get/file/mysql-connector-c-6.1.11-winx64.zip)을 다운받는다.
1. 다운로드 파일을 압축해제하고 lib 폴더에 있는 libmysql.dll 파일을 복사하여 C:\Ruby\bin 폴더에 붙여넣어준다.
1. 프롬프트에서 "rake generate_secret_token" 명령어를 입력하고 실행한다.
1. 프롬프트에서 "rake db:migrate RAILS_ENV=production" 명령어를 입력하고 실행한다.
1. Redmine을 한글로 설정하기 위해 프롬프트에서 "rake redmine:load_default_data RAILS_ENV=production" 명령어를 입력하고 실행한다. 그리고 입력 요청에 ko를 입력한다.

## Redmine 내부 실행 (테스트)
1. 관리자권한으로 cmd 명령프롬프트를 실행하고 Redmine 설치 경로 "C:\Redmine"으로 이동한다.
1. 프롬프트에서 "bundle exec rails server webrick -e production" 명령어를 입력하고 실행한다.
1. 웹브라우저에서 "localhost:3000"입력하고 초기 화면이 나오도록 대기한다.
1. Redmine 초기 화면이 나오면 사용자명은 admin으로, 패스워드는 admin으로 입장한다.
1. admin의 패스워드를 바꾸라는 화면이 나오면 원하는 패스워드로 변경한다.

## Redmine 외부 실행
1. Redmine이 설치된 PC의 아이피<Ex)192.168.1.2>를 확인하기 위해 관리자권한으로 cmd 명령프롬프트를 실행하고 "ipconfig /all" 명령어를 실행한다.
1. "제어판>Windows 방화벽>고급 설정"으로 이동 후에 TCP Port 8080에 대한 인바운드 규칙 "Redmine Web Port"을 생성한다.
1. 공유기 설정에서 Redmine이 설치된 PC 아이피/포트에 대해 포트 8080으로 포트포워드를 설정한다.
1. 프롬프트를 Redmine 설치 경로 "C:\Redmin"으로 이동하고 "bundle exec rails server webrick -b 192.168.1.2 -p 8080 -e production" 명령어를 실행한다.


## Redmine 서버 자동 실행
1. 배치파일을 만든다.

  `@echo off`
  `set PATH=C:\Ruby\bin;%PATH%`
  `cd /D "C:\Redmine"`
  `echo Start...`
  `bundle exec rails server webrick -b 192.168.1.2 -p 8080 -e production`
  `echo Running...`

2. [님](https://iamaman.tistory.com/2095)님의 가이드에 따라 예약 작업으로 등록한다.
2. [님](https://writingdeveloper.tistory.com/287)님의 가이드에 따라 윈도우 예약 작업으로 등록한다.



## Redmine 데이터베이스 자동 백업
1. 배치파일을 만든다.

  `@echo off`
  `set HOUR=%time:~0,2%`
  `set MINUTE=%time:~3,2%`
  `set SECOND=%time:~6,2%`
  `echo Running dump...`
  `C:\MySQL\bin\mysqldump -uredmine -predmine --result-file="E:\SystemBackup\MySQLBackup\%DATE% %HOUR%시 %MINUTE%분 %SECOND%초.sql" 데이터베이스명`
  `echo Done!`

1. [님](https://writingdeveloper.tistory.com/287)님의 가이드에 따라 윈도우 예약 작업으로 등록한다.




 






