# FoxKVM

Windows와 macOS 간 다중 PC 키보드·마우스·클립보드·파일·사운드를 하나로 공유하는 경량 KVM 프로그램입니다.

![FoxKVM 미리보기](assets/preview.png)

## 주요 기능

- **다중 PC(1:N) 마우스·키보드 공유**: 여러 대의 Windows / macOS PC를 하나의 키보드·마우스로 끊김 없이 제어합니다.
- **자유 모니터 배치**: 캔버스에서 모니터를 드래그해 실제 책상 배치와 동일하게 정렬합니다(경계 자동 스냅).
- **텍스트·이미지 클립보드 실시간 공유**: 한 PC에서 복사한 텍스트나 이미지를 다른 PC에 바로 붙여넣을 수 있습니다.
- **고속 파일 전송**: 선택한 파일을 연결된 PC로 즉시 전송합니다.
- **저지연 사운드·마이크 공유**: 스피커와 마이크 입력 장치를 PC 간 양방향으로 공유하고 멀티 프리셋으로 관리합니다.
- **화면 잠금 및 연결 일시정지**: 단축키(`Scroll Lock`, `F12` 등)로 마우스를 현재 PC에 고정하거나 공유를 일시 중단할 수 있습니다.
- **시스템 시작 시 자동 실행**: Windows 시작프로그램 및 macOS 로그인 항목 등록을 지원합니다.

## 다운로드 및 실행 방법

[Releases](https://github.com/NightFox0486/FoxKVM/releases) 페이지에서 OS에 맞는 실행파일을 다운로드하세요.

- **Windows**: `FoxKVM-Windows-x64.exe` 실행
  - 최초 실행 시 **Windows Defender 방화벽** 창이 나타나면 **개인/공용 네트워크 허용**을 선택하세요.
  - 메인 PC(호스트)와 보조 PC(연결) 역할을 환경설정에서 지정하고 상대 PC의 IP를 입력합니다.
  - **마이크 공유 권장 설정**: 다른 PC의 마이크를 Windows에서 고음질(48kHz)로 사용하려면 [VB-Cable](https://vb-audio.com/Cable/)을 설치하세요. 설치 후 FoxKVM이 `CABLE Output(VB-Audio Virtual Cable)`을 자동으로 인식하며, 디스코드·화상회의 입력 장치에서 `CABLE Output(VB-Audio Virtual Cable)` 또는 `기본값`을 선택하면 됩니다.
- **macOS (Apple Silicon)**: `FoxKVM-macOS-arm64.zip` 압축 해제 후 `FoxKVM.app` 실행
  - **시스템 설정 → 개인정보 보호 및 보안 → 손쉬운 사용**에서 `FoxKVM`을 허용해야 마우스·키보드 제어가 동작합니다.
  - 사운드 공유 사용 시 **화면 및 시스템 오디오 녹음** 권한을 허용하세요.
  - (선택) 다른 앱에서 macOS 가상 마이크/스피커 장치가 필요한 경우 압축 내 `mac_virtual_audio/install_driver.sh`를 실행해 `FoxKVMAudio.driver`를 설치할 수 있습니다.
- **Ubuntu Linux (x64 / ARM64·라즈베리파이)**: `FoxKVM-Ubuntu-x64` 또는 `FoxKVM-Ubuntu-arm64` 다운로드 후 실행 권한 부여 및 실행
  - `chmod +x FoxKVM-Ubuntu-arm64 && ./FoxKVM-Ubuntu-arm64` (x64 PC는 `FoxKVM-Ubuntu-x64`)
  - **Xorg(X11) 세션**에서 동작합니다. (로그인 화면 우측 하단 톱니바퀴에서 `Ubuntu on Xorg` 선택)
  - 클립보드 및 자체 가상 오디오(PipeWire/PulseAudio) 사용 시 필수 패키지 설치: `sudo apt install xclip pulseaudio-utils libportaudio2` (별도 유료/외부 드라이버 불필요)

## 기본 단축키 및 사용 포트

| 항목 | 값 |
| --- | --- |
| 기본 전환 / 화면 잠금 단축키 | `Scroll Lock` (환경설정에서 `Pause`, `F12`, `F11` 변경 가능) |
| 비상 로컬 복귀 단축키 | `Ctrl + Alt + Backspace` |
| 키보드 / 마우스 / 제어 동기화 | `TCP / UDP 15800` |
| 파일 및 이미지 클립보드 전송 | `TCP 15801` |
| 실시간 오디오 스트리밍 | `UDP 15802` |
