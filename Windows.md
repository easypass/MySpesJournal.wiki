# 목차

[1. 개요](#개요)

[2. 설치 환경](#설치-환경)

[2.1. 부팅 USB](##부팅-USB)

[3. Windows 종류](#windows-종류)

[3.1. Windows PE](##windows-pe)

[3.2. Windows 10](##windows-10)

[4. 내 컴퓨터 셋팅](#내-컴퓨터-셋팅)

[4.1 ZBOX](#ZBOX)


***

이 곳에서는 나 나름의 기준으로 정보를 분류하며, 내가 필요한 정보만 수집하고 정리한다. 





# 개요

Windows는 크게 [Windows](https://namu.wiki/w/Microsoft%20Windows)와 [Windows PE](https://namu.wiki/w/Windows%20PE)으로 구분한다. 여기에서는 Windows와 Windows PE를 설치하기 위한 기본 환경 구축, 설치 과정, 최적화 등을 기술한다.





# 설치 환경

Windows와 Windows PE를 설치하기 위해서는 부팅 드라이버, 부팅 DVD, 부팅 USB 등이 필요하다. 여기에서는 가장 간편한 부팅 USB에 대해 기술한다. 





## 부팅 USB

최근 메인보드가 BIOS와 UEFI 타입이 사용됨에 따라 부팅 USB도 2가지 타입의 메인보드에 사용가능해야 한다. 이와 관련해서 [모바일랩](https://www.youtube.com/watch?v=4QxBhwNGTFQ)님은 RUFUS를 이용한 듀얼 부팅 USB 제작 방법을 소개하였다. [이후근](https://blog.naver.com/metalfor/220646824575)님은 UltraISO를 이용한 듀얼 부팅 USB 제작 방법을 소개하였다.

위의 2가지 방법을 직접 수행해본 결과, RUFUS를 이용한 방법은 아래와 같은 에러 로그를 남기며 실패하였다.

`
Could not locate '\efi\boot\bootx64.efi': [14] Not Found
`

UltraISO를 이용한 방법은 가뿐히 성공하였다. 





# Windows 종류


## Windows PE

### Windows 10 PE 

[정리남](https://xsns.tistory.com/28)님으로부터 기본 PE를 얻을 수 있다. 그리고 [홍차의 꿈](https://jsb000.tistory.com/787)님은 개인을 위한 PE를 만들 수 있는 방법을 소개한다.  



## Windows 10 

Windows 10의 최적화, 백업, 복원에 대해서는 [홍차의 꿈](https://jsb000.tistory.com/category)님이 작성하신 자료를 참고한다.


### 공장 초기화

Windows 10은 [PC 초기화](https://support.microsoft.com/ko-kr/help/4026528/windows-10-reset-or-reinstall) 기능을 제공한다. PC 초기화는 윈도우 10의 복구 옵션 중 하나로, DVD 또는 USB와 같은 외장 복구 드라이버를 사용하지 않는 이상 내부 드라이버 내에 복구 파티션이 구축되어 있어야 가능하다. 일반적으로 완제품 PC는 제조사에서 해당 PC에 대한 장치 드라이버를 설정한 복구 파티션을 포함된다. 따라서 완제품 PC를 사용할 때 윈도우 버전을 바꾸지 않는 이상 복구 파티션을 지우지 말아야 한다. 만약 디스크 용량 부족이나 윈도우 버전 변경으로 인해 복구 파티션을 지워야 한다면, 그리고 새로 복구 파티션을 생성해야 한다면, [정성태](https://www.sysnet.pe.kr/Default.aspx?mode=2&sub=0&detail=1&wid=11209)님의 가이드를 참고하여 진행하자. 





# 내 컴퓨터 셋팅

## ZBOX

ZBOX는 Windows 10 x64 Home 이 완제품 PC의 사양이다. 따라서 Windows 10 x64 Home 버전에 대해 셋팅을 진행한다.


### 원격 데스크톱 연결

Home 버전은 기본적으로 원격 데스크톱 연결 기능이 제한되어 있다. 따라서 내부 기능과 외부 포트를 활성화시켜야 한다.


#### 내부 기능 활성화

[코예커플](https://blog.naver.com/aiwositai?Redirect=Log&logNo=221290073233&from=postView)님의 가이드에 따라 [RDP Wrapper](https://github.com/stascorp/rdpwrap/releases)를 설치 및 구성하여 원격 데스크톱 연결 기능을 활성화할 수 있다. 


#### 외부 포트 활성화

다음으로 외부에서 원격 데스크톱 연결이 가능하도록 아래와 같이 공유기의 포트 포워딩을 통해 외부 포트를 활성화해야 한다. [사과나무](http://blog.naver.com/PostView.nhn?blogId=fineday365&logNo=100200619872)님의 가이드를 참고한다.

***

* 규칙이름 : ZBOX-RemoteControl
* 내부 IP 주소 (서버 PC) : ZBOX-BEN의 내부 아이피
* 프로토콜 : ALL
* 포트번호(외부) : 4000 ~ 4000
* 포트번호(내부) : 3389 ~ 3389

***

마지막으로 동적 DDNS를 다음과 같이 설정 및 저장하고 새로 고침한다.

***

* 사용 여부 : 사용함
* 사용자 이름 : spes
* DDNS 도메인 주소 : spes.gonetis.com

***

모든 설치 및 구성이 처리되었다면 외부 네트워크에서 아래의 주소로 원격 데스크톱 접속이 가능한지 테스트 한다.

***

* spes.gonetis.com:4000

***


### 절전 모드 해제

[사과나무](http://blog.naver.com/PostView.nhn?blogId=fineday365&logNo=100200619872)님의 가이드 중 **3) 절전모드 해제** 과정을 따라하면 ZBOX-BEN의 절전 모드를 해제한다.


### 저사양 PC를 위한 최적화

[IT ERROR FIX](https://itfix.tistory.com/141), [익스트림 매뉴얼](https://extrememanual.net/4225), [Zekes](https://zekesnote.tistory.com/1360)님의 가이드 대로 최적화를 진행한다.

그리고 [IT ERROR FIX](https://itfix.tistory.com/117)님이 [Windows Optimizer Service](http://www.newtester.com/bbs/board.php?bo_table=hack_util&wr_id=116%20%EC%B6%9C%EC%B2%98:%20https://itfix.tistory.com/117%20[IT%20ERROR%20FIX])를 이용하여 최적화를 진행한다.

또한 C 드라이버의 용량 확보를 위해 [세레스](https://prolite.tistory.com/1144)님의 가이드를 통해 윈도우 사용자 정보를 C 드라이버에서 다른 곳으로 옮길 수도 있으며, [Total Fix](https://slic.tistory.com/1428)님의 가이드 대로 윈도우 업데이트 자료의 다운로드 경로를 다른 곳으로 변경할 수도 있다.