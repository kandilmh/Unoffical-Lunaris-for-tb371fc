# Lunaris for the Lenovo TB371FC (unofficial)

- **최신 버전은 [3.12](https://github.com/kandilmh/Unoffical-Lunaris-for-tb371fc/releases/tag/v3.12)입니다.** 3.11에서 시스템 업데이트로 설치합니다. 3.8~3.10에서는 3.11까지 차례로 먼저 설치하세요. 3.6과 3.7은 먼저 [3.8](https://github.com/kandilmh/Unoffical-Lunaris-for-tb371fc/releases/tag/v3.8)로 업데이트하세요. 3.2부터 부트로더 잠금 상태를 기준으로 빌드하며, LTbox EDL 패키지로만 설치합니다. 설치 방법은 [v3.2 릴리스 노트](https://github.com/kandilmh/Unoffical-Lunaris-for-tb371fc/releases/tag/v3.2)를 따릅니다. 아래 fastboot 설치 안내는 3.1.3 이전 버전 기준입니다.
- 3.x(3.5까지 Lunaris 3.13, 3.6부터 Lunaris 3.14 기반)는 아직 가져오지 못한 기능과 동작하지 않는 기능이 있습니다. 설치 여부는 본인 선택입니다.
- 잠금은 [리락](https://github.com/kandilmh/TB371fc-relock)을 참조합니다. 넷플릭스는 기기 내장 pixel 속성에서 pixel tablet을 설정하고, 넷플릭스 데이터를 지운 뒤 다시 로그인하면 L1로 복구됩니다.


TB371fc용 롬이며 대부분의 기능들은 정상작동 합니다. 혹시 안되거나 하는거 있으면 알려주세요.
- AOD 기능을 구현해 두었습니다. AOD가 3초 이상 유지되면 CPU·GPU 성능을 제한하고, 끝나면 원래대로 되돌립니다. 주변 밝기에 맞춰 화면 밝기를 낮춥니다. LCD 특성상 AOD를 켜 두면 배터리가 빨리 줄어듭니다.
- AOD 중에는 화면이 실제로 꺼지지 않아 터치 칩셋이 초기화되지 않습니다. AOD가 끝날 때 터치 펌웨어를 다시 기록합니다. 이전 버전의 6시간마다 화면을 잠깐 끄는 초기화는 3.2에서 제거했습니다.
- 펜기능을 구현해뒀습니다 btb131말고 ap501 / 501u도 네이티브로 사용 가능하며 화면이 꺼지고 1분뒤 펜이 자동으로 절전모드로 진입하도록 해서 대기상태에서 배터리가 빨리 닳는것을 줄였습니다.
- 펜 호버, 팜리젝션, 실수로인한 터치방지 옵션 전부다 정상작동 합니다.

Lunaris AOSP 3.14(Android 16, 구글 앱 포함)를 Lenovo Xiaoxin Pad Pro 12.7(TB371FC,
Snapdragon 870)에 이식한 롬입니다. ZUI_16.0.474 순정 vendor 위에서 동작합니다.

개인 빌드이며 Lenovo, Lunaris 팀과는 무관합니다.

## 3.3·3.4 반영 내용 (2026-12-02 기준)

### 터치 멈춤·무응답

- 드래그가 멈추는 증상(좌표 고착)은 순정 ZUI 16.0.474에서도 같은 형태로 나타났습니다. AOD나 롬 기능이 아니라 터치 칩셋·펌웨어·드라이버 공통 경로의 문제로 보고, 롬에서는 감지 후 복구하는 방식으로 대응합니다.
- 3.3에서 바뀐 점
  - 중간점 규칙: 손가락을 움직이는데 시작점·중간점·끝점만 기록되는 고착 상태를 자동으로 감지해 터치 펌웨어를 다시 기록합니다.
  - 200 ms보다 짧은 탭은 고착으로 세지 않습니다. 글자 입력 중 펌웨어가 잘못 다시 기록되던 문제가 없어졌습니다.
  - AOD 종료 때의 펌웨어 재기록을 한 경로에서만 처리합니다. 다른 복구와 겹치지 않습니다.
  - 부팅 뒤 충전기 상태를 다시 읽어 터치 칩셋이 올바른 충전 모드로 시작합니다.
- 3.4에서 바뀐 점
  - 펌웨어를 다시 기록한 뒤 충전기 모드 명령을 다른 터치 모드와 함께 가장 먼저 보냅니다. 잠든 터치 칩셋에는 보내지 않습니다.
  - 화면이 꺼질 때 제스처 대기 명령이 실패하면 깊은 절전으로 들어갑니다.
  - 키보드 커버 확인이 터치 드라이버 잠금 안에서 동작해, 화면이 켜지는 도중 터치 칩셋을 재우지 않습니다.
- 3.3 내용을 적용한 뒤 개발 기기에서 지금까지 터치 멈춤이 재현되지 않았습니다. 다만 간헐적인 증상이라 계속 지켜봅니다. 재현되면 터치 기록기(TouchLogger) 로그와 함께 알려주세요.

### AOD

- CPU·GPU 제한은 AOD를 3초 동안 확인한 뒤에만 적용하고, 끝날 때 되돌립니다. 부팅과 AOD 종료 때 성능 설정이 겹쳐 실행되지 않습니다.
- 가장 어두운 주변 밝기에서는 더 어둡게(Extra dim)가 서서히 켜집니다. 3.4부터는 슬라이더 15에서 멈춰 색이 덜 틀어집니다.
- AOD는 패널을 켠 상태로 유지합니다. 이 패널에는 저전력 표시 명령이 없어 순정처럼 패널을 끈 AOD는 만들 수 없습니다.

### 화면

- 최대 주사율 기본값을 순정과 같은 120 Hz로 바꿨습니다(3.4). 144 Hz는 설정 > 디스플레이 > 화면 주사율에서 고를 수 있습니다.

### 충전

- 온도 단계 설정과 JEITA 온도 처리를 순정 커널 방식으로 맞췄습니다. 화면이 꺼져 있으면 제한하지 않고, PPS에는 더 높은 전류 표를 씁니다(3.3).
- 배터리 전류 부호를 순정과 같게 바꿔, 잠금화면에 실제 충전 속도가 표시됩니다(3.3).
- 배터리 모드의 바이패스 충전과 겹치던 충전 모드 메뉴를 없앴습니다. 이전에 고른 제한·보호 모드는 같은 범위의 바이패스 충전으로 옮겨집니다(3.4).

### 시스템

- Lunaris upstream 26/11 변경을 모두 반영했습니다. EdgeGo, 앱별 하이브리드 렌더링, 새 시계·잠금화면 기능, 새 부팅 애니메이션 등이 들어갑니다. 새 문자열은 모두 한국어로 번역했습니다(3.4).
- 태블릿 정보 상단 항목과 가로 잠금화면 시계 배치가 다시 올바르게 표시됩니다(3.4).
- 3.2 사용자는 시스템 업데이트에서 3.3을 먼저 설치한 뒤 3.4를 받습니다.

### 알려진 문제

- 3.2 EDL 패키지로 설치하면 설정의 저장공간이 실제 용량보다 작은 64 GB로 표시됩니다. 패키지가 순정 userdata 이미지를 그대로 기록해, 첫 부팅 때 데이터 영역이 약 48 GB로 고정되기 때문입니다. 개발용 설치 패키지에서는 수정했으며, 다음 공개 설치 패키지에 반영합니다.
- EdgeGo와 하이브리드 렌더링은 upstream의 새 기능이며 이 기기에서 오래 써 보지 않았습니다.
- 고온에서 완충이 차단되면 QC2/QC3 충전기는 다시 꽂을 때까지 5 V로 유지됩니다. PD/PPS 충전기는 영향이 없습니다.
- Play Integrity 통과는 보장하지 않습니다. 키박스는 포함하지 않습니다.

## 설치 전 확인

3.1.3 이전 fastboot 설치 기준입니다. 3.2는 릴리스 노트를 따릅니다.

- **부트로더 언락 필수.** 잠긴 상태에서는 설치할 수 없고, 언락하면 기기 데이터가 모두 초기화 됩니다.
- **LTbox를 이용하면 부트로더 언락 없이도 가능 합니다 하지만 LTbox용 image 파일 형식으로 따로 빌드 해야합니다.**
- 이 롬 사용 중에는 **부트로더를 다시 잠그지 마세요.** 부팅되지 않습니다.
- **DRM은 Widevine L3로 내려갑니다.** 언락된 기기에는 L1이 적용되지 않아 넷플릭스 등은 SD
  화질로 재생되며, 실행되지 않는 앱도 있습니다.
- 클린 설치 시 데이터가 모두 삭제되니 미리 백업하세요.
- 언락이 필요한 사람은 [언락](https://github.com/MlgmXyysd/lenovoubl) 툴로 SN파일 만들고 언락법 검색해서 하시면 금방합니다.

## 설치 (윈도우)

1. 최신 릴리스에서 `lunaris-1.2-tb371fc.7z.001`, `.002`를 받아 같은 폴더에 둡니다.
2. 7-Zip으로 `.001` 파일을 열어 압축을 풉니다.
3. 태블릿을 USB로 연결합니다. 안드로이드(USB 디버깅 켜짐), 부트로더, fastbootd 어느 상태든
   됩니다.
4. 압축을 푼 폴더의 `install_lunaris_1.2.bat`를 실행하고 안내에 따라 `Y`를 누릅니다.

adb, fastboot(platform-tools)가 폴더에 없으면 스크립트가 구글 공식 주소에서 받아 옵니다.
첫 부팅은 몇 분 정도 걸리며, 부팅 시 나오는 주황색 언락 경고는 정상입니다.

## 수동 설치

스크립트를 쓸 수 없을 때는 압축을 푼 폴더의 `manual_install.txt`에 있는 명령을 차례로
실행합니다. 리눅스는 `7z x lunaris-1.2-tb371fc.7z.001`로 압축을 풀면 됩니다.

부트로더(`adb reboot bootloader`)에서:

```
fastboot --set-active=a
fastboot --slot=a flash boot boot.img
fastboot --slot=a flash dtbo dtbo.img
fastboot --slot=a flash recovery recovery.img
fastboot --slot=a flash vbmeta vbmeta.img
fastboot reboot fastboot
```

fastbootd(화면에 fastbootd 표시)에서:

```
fastboot snapshot-update cancel
fastboot delete-logical-partition product_a
fastboot delete-logical-partition system_ext_a
fastboot delete-logical-partition product_b
fastboot delete-logical-partition system_ext_b
fastboot delete-logical-partition system_a-cow
fastboot delete-logical-partition vendor_a-cow
fastboot --slot=a flash vendor vendor.img
fastboot --slot=a flash odm odm.img
fastboot --slot=a flash system lunaris.img
fastboot --slot=a flash vbmeta_system vbmeta_system.img
fastboot -w
fastboot reboot
```

`snapshot-update cancel`, `delete-logical-partition`에서 나오는 오류는 지울 대상이 없다는
뜻이므로 무시해도 됩니다.

## 업데이트

3.2부터는 시스템 업데이트만 사용할 수 있습니다. 잠긴 부트로더에서는 Magisk로 패치한 boot와 아래 fastboot 수동 업데이트를 쓸 수 없습니다.

설정 > 시스템 > 시스템 업데이트에서 새 버전을 받아 설치합니다. 데이터, 앱, Magisk로 패치한
boot는 유지됩니다.

이전 릴리스는 정리되어 있어, 바로 전 버전이 아니면 수동으로 업데이트합니다(데이터 유지).

```
adb reboot fastboot
fastboot flash system lunaris.img
fastboot flash vbmeta_system vbmeta_system.img
fastboot reboot
```

OTA 직후에는 첫 부팅 후 몇 분 기다렸다가 수동 설치를 진행하세요.

## 부팅되지 않을 때

부트로더에서 다음을 실행합니다.

```
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
fastboot reboot
```

그래도 부팅되지 않으면 클린 설치를 진행하세요. ZUI로 돌아가려면 순정 펌웨어 전체를 설치하면
됩니다.

## 릴리스 파일

| 파일 | 설명 |
| --- | --- |
| `lunaris-1.2-tb371fc.7z.001`, `.002` | 클린 설치용 이미지, 설치 스크립트, 수동 설치 명령 (7z 분할 압축) |
| `lunaris-tb371fc-<이전>-to-1.2.zip` | 바로 전 버전에서 올리는 OTA (업데이터용) |
| `lunaris-1.2-source.tar.gz` | 빌드 스크립트 및 소스 (서명 키 제외) |
| `SHA256SUMS.txt` | 릴리스 파일과 7z 내부 파일의 체크섬 |

7z의 `boot.img`, `dtbo.img`, `recovery.img`, `odm.img`는 ZUI_16.0.474 순정 그대로입니다.
`vendor.img`는 순정 vendor에서 Widevine만 L3로 바꾼 것이고, `vbmeta.img`는 이에 맞춰 다시
서명한 것입니다.

소스에는 서명 키가 없어, 직접 빌드한 이미지는 이 릴리스의 업데이트로 사용할 수 없습니다.

## 크레딧

- Lunaris AOSP 팀: 시스템
- lenovo-sm8650(lapis) 디바이스 트리: Lenovo 펜, 충전 기능 참고
