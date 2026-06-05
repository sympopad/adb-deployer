# adb-deployer (릴리스 전용)

Sympotalk ADB Deployer의 electron-updater 자동 업데이트 릴리스 호스트.

- 코드/CI: [SympotalkLauncher-APK](https://github.com/sympopad/SympotalkLauncher-APK) 모노레포 (adb-deployer/)
- 이 repo에는 릴리스 아티팩트(latest.yml, .blockmap, Setup.exe)만 게시됨
- 분리 이유: 모노레포의 /releases/latest를 런처/DPC OTA가 사용 → deployer 릴리스와 충돌 회피
