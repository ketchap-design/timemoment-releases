# 타임모먼트 (TimeMoment) 배포 센터

지준호님이 직접 만든 안드로이드 전용 카메라 앱 **타임모먼트(TimeMoment)** 공식 APK 배포 저장소입니다. (Android 10 이상 / 아이폰·iOS 미지원)

광고·추적·악성 코드·개인정보 수집이 전혀 없는 순수 카메라 앱이며, 촬영한 사진·영상은 휴대폰 내부(`DCIM/TimelyPortrait`, `Movies/TimeMoment`)에만 저장됩니다.

## 버전별 직접 다운로드
- **v2.7.2 (Build 20 · 최신)**: [TimeMoment-v2.7.2.apk 다운로드](https://github.com/ketchap-design/timemoment-releases/raw/main/releases/TimeMoment-v2.7.2.apk) — 사진 비율 전환(`4:3` ↔ `1:1`) 시 타임스탬프 실제 픽셀 여백 기준 위치 유지
  - **사진 비율 전환 시 타임스탬프 위치 유지**: `4:3` ↔ `1:1` 비율을 바꿀 때 타임스탬프가 쏠린 쪽(좌/우, 상/하)의 실제 픽셀 여백(`marginH`, `marginV`)을 계산해 바뀐 비율에서도 똑같은 여백으로 위치(`stampX`, `stampY`)를 유지 (미리보기·저장본 사진 공통 적용, 앱 초기 레이아웃 시점에는 오작동 방지)
- **v2.7.1 (Build 19)**: [TimeMoment-v2.7.1.apk 다운로드](https://github.com/ketchap-design/timemoment-releases/raw/main/releases/TimeMoment-v2.7.1.apk) — 사진 위치 정보(GPS EXIF) 저장 ON/OFF, 3:4 기본 화각·미리보기 정상화(좌우 잘림 제거), 가로 촬영 타임스탬프 자동 회전(여백 유지·드래그 역변환·무음/일반/동영상 4:3 대응), 보조 플로팅 셔터 복제(활성 시 기본 셔터 투명+하얀 테두리 원형 전환)
  - **사진 위치 정보(GPS EXIF) 저장**: 설정 → 촬영 → `사진에 위치 정보(GPS) 저장` 토글 추가(기본 꺼짐). 켜면 위치 권한을 요청하고 일반·무음 촬영 사진 EXIF에 위도·경도·고도·UTC 시간을 함께 기록해 갤러리 지도·상세 정보에서 촬영 위치 확인 가능 (카메라 종료 시 위치 추적 자동 중지)
  - **3:4 기본 화각 정상화**: 세로로 긴 화면(약 9:19.5)에 4:3 미리보기가 강제로 꽉 차 좌우가 잘려 확대돼 보이던 문제를 고쳐 실제 센서 3:4 비율 그대로 표시(WYSIWYG), CameraX `Preview`·`ImageCapture`에 `4:3` 비율 전략 명시 및 상단 배지 위치 보정
  - **보조 셔터 활성 시 기본 셔터 투명화**: 보조 플로팅 셔터를 켜면 원래 하단 기본 셔터가 **투명 배경 + 하얀 테두리 원형**으로 바뀌어 시각적으로 깔끔하게 구분됨 (동영상 녹화 중엔 하얀 테두리 둥근 네모, 촬영·녹화 및 길게 누르기 기능은 그대로 작동, 보조 셔터를 끄면 빨간색 원복)
  - **가로 촬영 시 타임스탬프 자동 회전**: 폰을 가로(좌/우) 또는 거꾸로 돌리면 미리보기 타임스탬프가 부드럽게 정방향으로 회전 (`90° ↔ -90°` 보정)
  - **실제 픽셀 여백 기준 좌표 변환**: 세로에서 치우쳐 있는 가까운 모서리(좌/우, 상/하)의 실제 픽셀 여백을 계산해 가로 회전 후에도 똑같은 모서리 여백으로 이동
  - **가로 드래그 역변환**: 가로 상태에서 스탬프를 옮겨도 같은 여백 기준으로 저장돼 세로 복귀 시 위치 유지
  - **저장본 자동 대응**: 일반 촬영·무음 촬영(`previewView.bitmap` 정방향 회전)·동영상 모두 가로 방향 및 4:3 비율 자동 대응, 짧은 변 기준 폰트 크기 고정
  - **보조 플로팅 셔터 복제**: 하단 메인 셔터는 그대로 두고 흰 테두리 보조 빨간 셔터를 화면 어디든 추가 (메인 셔터 길게 누르기 또는 설정 → `보조 플로팅 셔터 추가 (복제)`), 두 버튼 모두 탭=촬영/녹화·드래그=위치 이동·녹화 상태 연동
  - **설정 항목 추가**: `가로 촬영 시 타임스탬프 자동 회전`(기본 켬), `보조 플로팅 셔터 추가 (복제)`, `플로팅 셔터 위치 초기화`(메인+보조 함께 초기화)
- **v2.7 (Build 18)**: [TimeMoment-v2.7.apk 다운로드](https://github.com/ketchap-design/timemoment-releases/raw/main/releases/TimeMoment-v2.7.apk) — 갤럭시 광각·일반·망원 전환 & 핀치 줌, 음식 모드(따뜻한 색감 + 원형 흐림 ON/OFF), 플로팅 셔터 이동·위치 저장, 설정 화면 버튼 표시 ON/OFF
- **v2.5 (Build 16)**: [TimeMoment-v2.5.apk 다운로드](https://github.com/ketchap-design/timemoment-releases/raw/main/releases/TimeMoment-v2.5.apk) — 타임스탬프 정밀 보정 (윗줄 날짜 비율·간격, 숫자·콜론 비대칭 간격, 줄 간격, 정확한 중앙 정렬)
- **v2.4 (Build 15)**: [TimeMoment-v2.4.apk 다운로드](https://github.com/ketchap-design/timemoment-releases/raw/main/releases/TimeMoment-v2.4.apk) — 동영상 타임스탬프 180° 거꾸로 회전·위치 오류 수정 & 전면 카메라 반전(`isMirroring`) 대응
- **v2.3 (Build 14)**: [TimeMoment-v2.3.apk 다운로드](https://github.com/ketchap-design/timemoment-releases/raw/main/releases/TimeMoment-v2.3.apk) — 동영상 타임스탬프 실시간 인코딩 ON/OFF
- **v2.2 (Build 13)**: [TimeMoment-v2.2.apk 다운로드](https://github.com/ketchap-design/timemoment-releases/raw/main/releases/TimeMoment-v2.2.apk) — 사진·동영상 모드 전환 & FHD MP4 녹화
- **v2.1 (Build 12)**: [TimeMoment-v2.1.apk 다운로드](https://github.com/ketchap-design/timemoment-releases/raw/main/releases/TimeMoment-v2.1.apk) — 설정 내 '무음 촬영(셔터 소리 끄기)' 스위치
- **v2.0 (Build 11)**: [TimeMoment-v2.0.apk 다운로드](https://github.com/ketchap-design/timemoment-releases/raw/main/releases/TimeMoment-v2.0.apk) — 정식 브랜드·올레드 아이콘·순백색 타임스탬프·보케 3단계·EXIF 사진 편집
