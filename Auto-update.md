# 자동 업데이트 구현을 위한 실험

## 설치파일 만들기

### [flutter_distributor](https://distributor.leanflutter.org/)를 써서 만듦
- 디테일한 설정을 위해서는 inno_setup.iss 편집 필요
- [inno_setup](https://jrsoftware.org/ishelp/index.php?topic=setupcmdline)에서 쓰이는 파라미터 등에 대해 알아두면 좋다.
- 두 버전의 테스트용 앱 제작
  - test100.exe (v1.0.0)
  - test101.exe (v1.0.1)

### 조용한 설치(SILENT)
- [inno_setup](https://jrsoftware.org) 공식 문서의 [기타 참고 사항](https://jrsoftware.org/ishelp/index.php?topic=technotes) 항목의 내용
  - To easily auto update your application, first make your application somehow detect a new version of your Setup.exe and make it locate or download this new version. Then, to auto update, start your Setup.exe from your application with for example the following command line:
'''
/SP- /silent /noicons "/dir=expand:{autopf}\My Program"
'''
    - After starting setup.exe, exit your application as soon as possible. Note that to avoid problems with updating your .exe, Setup has an auto retry feature.
Optionally you could also use the skipifsilent and skipifnotsilent flags and make your application aware of a '/updated' parameter to for example show a nice message box to inform the user that the update has completed.
- 위의 설명에 따라, cmd.exe에서
'''cmd.exe
test101.exe /SP- /SILENT /NOICONS
'''
를 실행하면 사용자가 무언가를 선택하지 않아도 설치(업데이트)가 진행된다. 사용자는 설지 진행률 정도만 화면에서 확인할 수 있다.

