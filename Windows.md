[1. 개요](#개요)


# 개요


윈도우 OS는 Windows 그 자체와 Windows PE가 있다. 

가장 Windows는 **Windows 10** 이다. 

[홍차의 꿈](https://jsb000.tistory.com/category)에서는 Windows 10의 최적화, 백업, 복원 등을 다룬 정보를 제공한다.


# Windows PE

## PE 제작
홍차의 꿈님은 [PE 제작 방법](https://jsb000.tistory.com/787) 을 소개하였다. 

## Windows 10 PE
[정리남](https://xsns.tistory.com/28)의 PE를 사용한다. 

# 듀얼 부팅 USB 제작 방법
[모바일랩](https://www.youtube.com/watch?v=4QxBhwNGTFQ)님은 RUFUS를 이용하여 BIOS와 UEFI용 메인보드 모두에 적용 가능한 듀얼 부팅 USB 제작 방법을 소개하였다.  
[이후근](https://blog.naver.com/metalfor/220646824575)님은 UltraISO를 이용하여 BIOS와 UEFI용 메인보드 모두에 적용 가능한 듀얼 부팅 USB 제작 방법을 소개하였다.

두 가지 가이드를 바탕으로 직접 듀얼 부팅용 USB를 제작해본 결과, 나에게는 RUFUS보다는 UltraISO 기반의 방법이 더 적합하였다. RUFUS 기반의 듀얼 부팅용 USB는 UEFI용 메인보드로의 첫 번째 접근 이후에는 

`
Could not locate '\efi\boot\bootx64.efi': [14] Not Found
`

라는 Error를 발생시켜 실제 부팅을 할 수 없었다.


# 공장 초기화
윈도우 10은 [PC 초기화](https://support.microsoft.com/ko-kr/help/4026528/windows-10-reset-or-reinstall) 기능을 제공한다. PC 초기화는 윈도우 10의 복구 옵션 중 하나로, DVD 또는 USB와 같은 외장 복구 드라이버를 사용하지 않는 이상 내부 드라이버 내에 복구 파티션이 구축되어 있어야 가능하다. 일반적으로 완제품 PC에는 제조사에서 해당 PC에 대한 장치 드라이버를 설정한 복구 파티션이 포함된다. 따라서 완제품 PC를 사용할 때 윈도우 버전을 바꾸지 않는 이상 복구 파티션을 지우지 말자. 만약 디스크 용량 부족이나 윈도우 버전 변경으로 인해 복구 파티션을 지워야 한다면, [정성태](https://www.sysnet.pe.kr/Default.aspx?mode=2&sub=0&detail=1&wid=11209) 의 글을 참고하자. 

# ZBOX의 Windows10 x64 Home 최적화

## 원격 데스크톱 연결

[코예커플](https://blog.naver.com/aiwositai?Redirect=Log&logNo=221290073233&from=postView)님의 가이드에 따라 원격 데스크톱 연결이 가능하도록 [RDP Wrapper](https://github.com/stascorp/rdpwrap/releases)를 설치 및 구성한다. 

다음으로 외부에서 원격 데스크톱 접속이 가능하도록 공유기의 포트 포워딩을 다음과 같이 설정한다. 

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
spes.gonetis.com:4000


# 절전 모드 해제
[사과나무](http://blog.naver.com/PostView.nhn?blogId=fineday365&logNo=100200619872)의 가이드 중 **3) 절전모드 해제** 과정을 따라하면 ZBOX-BEN의 절전 모드를 해제할 수 있다.


# 저사양 PC 윈도우즈10 최적화
[IT ERROR FIX](https://itfix.tistory.com/141)님의 가이드 대로 최적화를 진행한다.
[익스트림 매뉴얼](https://extrememanual.net/4225)님의 가이드 대로 최적화를 진행한다.
[Zekes](https://zekesnote.tistory.com/1360)님의 가이드 대로 최적화를 진행한다.
[IT ERROR FIX](https://itfix.tistory.com/117)이 알려주신 Windows Optimizer Service를 이용하여 최적화를 진행한다.

[세레스](https://prolite.tistory.com/1144)님의 가이드는 윈도우 사용자 정보를 C 드라이버에서 다른 곳으로 옮길 수 있는 정보를 제공한다.

[Total Fix](https://slic.tistory.com/1428)님은 윈도우 업데이트 자료의 다운로드 경로를 다른 곳으로 변경할 수 있는 가이드를 제공한다.

 
