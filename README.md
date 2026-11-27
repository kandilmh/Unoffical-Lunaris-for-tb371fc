# Lunaris for the Lenovo TB371FC (unofficial)

- **최신 버전은 3.2입니다.** 3.2부터 부트로더 잠금 상태를 기준으로 빌드하며, LTbox EDL 패키지로만 설치합니다. 설치 방법은 [v3.2 릴리스 노트](https://github.com/kandilmh/Unoffical-Lunaris-for-tb371fc/releases/tag/v3.2)를 따릅니다. 아래 fastboot 설치 안내는 3.1.3 이전 버전 기준입니다.
- 3.x(Lunaris 3.13 기반)는 아직 가져오지 못한 기능과 동작하지 않는 기능이 있습니다. 설치 여부는 본인 선택입니다.
- 잠금은 [리락](https://github.com/kandilmh/TB371fc-relock)을 참조합니다. 넷플릭스는 기기 내장 pixel 속성에서 pixel tablet을 설정하고, 넷플릭스 데이터를 지운 뒤 다시 로그인하면 L1로 복구됩니다.


TB371fc용 롬이며 대부분의 기능들은 정상작동 합니다. 혹시 안되거나 하는거 있으면 알려주세요.
- AOD 기능을 구현해 두었습니다. 대기 시간을 위해 AOD 중에는 CPU·GPU 성능을 제한하고, 주변 밝기에 맞춰 화면 밝기를 낮춥니다. LCD 특성상 AOD를 켜 두면 배터리가 빨리 줄어듭니다.
- 3.2의 AOD 주사율은 30~144 Hz 자동입니다. AOD 중 30 Hz 고정을 다시 넣는 것을 검토하고 있습니다(아래 진행 중인 작업 참고).
- AOD 중에는 화면이 실제로 꺼지지 않아 터치 칩셋이 초기화되지 않습니다. 3.2는 AOD가 끝날 때 터치 펌웨어를 다시 기록합니다. 이전 버전의 6시간마다 화면을 잠깐 끄는 초기화는 3.2에서 제거했습니다.
- 펜기능을 구현해뒀습니다 btb131말고 ap501 / 501u도 네이티브로 사용 가능하며 화면이 꺼지고 1분뒤 펜이 자동으로 절전모드로 진입하도록 해서 대기상태에서 배터리가 빨리 닳는것을 줄였습니다.
- 펜 호버, 팜리젝션, 실수로인한 터치방지 옵션 전부다 정상작동 합니다.

Lunaris AOSP 3.13(Android 16, 구글 앱 포함)을 Lenovo Xiaoxin Pad Pro 12.7(TB371FC,
Snapdragon 870)에 이식한 롬입니다. ZUI_16.0.474 순정 vendor 위에서 동작합니다.

개인 빌드이며 Lenovo, Lunaris 팀과는 무관합니다.

## 진행 중인 작업 (2026-11-28 기준)

### 터치 멈춤·무응답

- 오래 사용하면 드래그가 멈추거나, 장시간 AOD 뒤 터치가 전혀 반응하지 않는 증상이 간헐적으로 있습니다. 두 증상은 근거가 서로 달라 따로 조사하고 있습니다.
- 3.2에는 드래그 멈춤을 감지하면 터치 펌웨어를 다시 기록하는 복구가 들어 있습니다. 개발 기기에서는 복구 규칙을 다듬은 테스트 커널(#28)을 사용했고, 11월 22~27일 동안 자동 복구가 3번 동작했습니다. 공개 빌드에는 아직 넣지 않았습니다.
- 지금은 같은 기기를 순정 ZUI 16.0.474로 되돌려, 충전기를 연결한 채 화면을 12~24시간 켜 두는 비교 측정을 하고 있습니다. 순정에서도 같은 증상이 나오는지 보고, 기기·터치 펌웨어 쪽 문제와 롬 쪽 문제를 나눕니다.
- 지금까지 확인한 순정과의 차이입니다.
  - 순정은 화면이 꺼지면 터치 칩셋을 제스처 대기 상태로 재우고, 화면이 꺼진 시간의 대부분을 깊은 절전으로 보냅니다.
  - Lunaris는 AOD를 켜 두면 패널이 꺼지지 않아 터치 칩셋이 계속 깨어 있고, 기기도 깊은 절전에 들어가지 않습니다.
  - 기본 최고 주사율은 순정 120 Hz, Lunaris 144 Hz입니다.

### AOD 개선 (설계 단계)

- 이 패널의 커널 설정에는 저전력 표시 명령이 없습니다. 그래서 AOD 중에도 화면은 일반 화면과 같은 방식으로 켜져 있습니다.
- 검토 중인 항목입니다. 넣을 때는 한 번에 하나씩 넣고 확인합니다.
  - 화면이 꺼지거나 켜지는 1초 안팎의 전환 구간을 AOD로 잘못 판단하는 문제 수정
  - AOD 중 1분마다 144 Hz로 올라갔다 내려오는 주사율을 30 Hz로 고정
  - 터치 초기화 명령 순서 정리(충전 모드 명령 포함)
  - AOD 중 터치 칩셋만 순정과 같은 제스처 대기 상태로 전환(실험 옵션, 기본 꺼짐)
- 순정 비교 측정 결과를 보고 적용 여부와 순서를 정합니다.

### 알려진 문제

- 3.2 EDL 패키지로 설치하면 설정의 저장공간이 실제 용량보다 작은 64 GB로 표시됩니다. 패키지가 순정 userdata 이미지를 그대로 기록해, 첫 부팅 때 데이터 영역이 약 48 GB로 고정되기 때문입니다. 다음 설치 패키지에서 수정하고, 이미 설치한 기기의 복구 방법도 함께 안내합니다.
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

빠른 소통을 원한다면 https://m.dcinside.com/board/andtabcus/22927이쪽으로 연락주면 어지간하면 하루 이내로 답장 가능합니다

## 크레딧

- Lunaris AOSP 팀: 시스템
- lenovo-sm8650(lapis) 디바이스 트리: Lenovo 펜, 충전 기능 참고
