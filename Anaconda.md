# 개념

일반 Python 통합 환경은 기본 Python과 pip 패키지만으로 구성되어 있다. 따라서 사용자는 필요로하는 여러 패키지를 하나하나 설치해야 하는 수고로움이 필요하다. 이에 반해 Anaconda는 기본 Python과 pip 패키지, 그리고 1000개가 넘는 Python 패키지를 제공하며, 여러 버전의 파이썬을 바꿔가며 사용할 수 있는 장점이 있다.  


# 구축

## Download

[Anaconda Homepage](https://www.anaconda.com/distribution/#download-section) 에서 원하는 OS 환경에 대한 버전을 다운로드 받는다.


## 설치

설치 과정 중에, "Add Anaconda to the system PATH environment variable"과 "Register Anaconda as the system Python #.#"의 옵션을 선택한다.

## 환경설정

제어판\모든 제어판 항목\시스템\고급 시스템 설정\고급\환경변수에서 Path에 아래 경로가 추가되었는지를 확인한다.

* C:\Anaconda3
* C:\Anaconda3\Library\mingw-w64\bin
* C:\Anaconda3\Library\usr\bin
* C:\Anaconda3\Library\bin
* C:\Anaconda3\Scripts

만약 Path에 경로가 추가되어 있지 않으면, 수작업으로 추가해준다.

## 검증

설치 완료 후에 CMD나 PowerShell에서 Python과 Conda가 정상적으로 설치되었는지를 확인하다.
