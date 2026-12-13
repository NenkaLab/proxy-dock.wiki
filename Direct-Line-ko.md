<sub>[English](Direct-Line)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/direct-line-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/direct-line-light.png" width="100%" alt="Direct line settings">
</picture>

## 무엇에 쓰나

PC 전체 네트워크를 VPN·TUN·다른 앱이 잡고 있어도, 블록의 **네트워크 인터페이스**를 **회선 직결**로 하면 그 블록만 네트워크 카드로 바로 나갑니다. VPN의 스플릿 터널링 설정을 건드릴 필요가 없습니다.

## 사용법

- **설정 > 회선 직결**에서 이름을 붙여 VM을 추가하고 네트워크 카드(유선 / Wi-Fi), 메모리(200~2048MB), 주소(DHCP 또는 고정 주소·게이트웨이·DNS)를 정한 뒤 **만들기**를 누릅니다. 처음 만들 때와 네트워크 카드를 바꿀 때는 경고가 뜨고, 체크박스로 책임에 동의해야 [만들기]가 눌립니다.
- 그다음 출구 블록의 네트워크 인터페이스에서 "회선 직결 (이름)"을 고릅니다. 편집기에 실제 IP가 드러난다는 ⚠ 경고가 붙습니다.
- VM이 여러 개여도 됩니다. 삭제하면 VM과 ProxyDock이 만든 가상 스위치가 지워집니다.

## VM 설정과 상태

- **켜기 스위치**: 끄면 VM과 그 VM을 쓰는 카드가 멈춥니다. 꺼진 VM은 카드가 쓸 수 없습니다.
- **VM 계속 켜 두기**: 끄면 마지막 카드가 멈출 때 VM도 꺼지고, 켜면 계속 돌며 앱 시작 때 켜 둔 VM도 시작합니다.
- **상태 감시**: 정상 / 불안정 / 네트워크 카드 연결 없음 / 공유기에서 주소 못 받음 / 게이트웨이 응답 없음 / VM 응답 없음과 가동 시간, 최근 실패, 복구 횟수를 보여 줍니다. **지금 확인**으로 바로 검사합니다.
- **자동 복구**: 인터넷에 닿지 않으면 주소를 다시 요청하고, 그래도 안 되면 VM을 재시작합니다(1시간에 최대 3번, 카드는 계속 실행).
- **최대 속도**(Windows): VM 네트워크 카드의 속도 제한이며 바로 적용됩니다.
- 관리자 도우미가 실행당 한 번 권한을 받아 VM을 만들고 127.0.0.1 포트로 이어 줍니다. VM 안 SOCKS5에는 시작할 때마다 바뀌는 무작위 계정이 걸려 있어 PC의 다른 프로그램은 이 길을 쓸 수 없습니다. VM 이미지는 처음 만들 때 릴리스에서 받아 SHA256SUMS로 검증합니다.

## 플랫폼별

| 플랫폼 | 방식 |
|---|---|
| Windows | Hyper-V(Pro / Enterprise / Education)의 브리지 스위치에 붙은 초소형 Linux VM. 관리자 권한 필요 |
| Linux | VM 없이 네트워크 네임스페이스(macvlan, Wi-Fi는 ipvlan). `ip`(iproute2)와 pkexec 필요. 컨테이너에서만 시험 |
| macOS (Apple 실리콘) | Virtualization.framework VM. 아직 실제 Mac에서 시험하지 않음 |

## 주의

- 이 트래픽은 실제 IP 주소가 드러나고 VPN의 킬스위치·DNS 보호가 적용되지 않습니다. 회사·학교 VPN이라면 정책 위반일 수 있고, 켜서 생기는 결과는 사용자 책임입니다.
- VM은 공유기에 새 기기(고유 MAC과 IP)로 보입니다. 회선당 주소 하나만 주는 제공자는 주소를 주지 않을 수 있습니다.

---

← [설정·백업](Settings-and-Backup-ko) · [처음](Home-ko) · [문제 해결](Troubleshooting-ko) →
