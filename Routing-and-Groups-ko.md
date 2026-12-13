<sub>[English](Routing-and-Groups)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/router-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/router-light.png" width="100%" alt="Router editor">
</picture>

## Router

- 규칙을 위에서부터 검사해 **처음 맞는 규칙**의 출력으로 보냅니다. 맞는 규칙이 없으면 **기본** 출력으로 갑니다. 규칙마다 출력이 따로 있고, 보낼 곳은 내보내는 쪽 블록, 차단, 다른 Router입니다.
- **조건**: 도메인(하위 포함 / 정확히 / 키워드), IP·대역, GeoIP 국가(`kr, jp, us`), Geosite 분류(`google, netflix, category-ads-all`), 목적지 포트(`443, 8000-9000`), 프로그램 이름(`chrome.exe`), 내부망.
- 한 규칙 안에서 주소 조건(도메인, IP, GeoIP, Geosite, 내부망)은 하나만 맞아도 되고, 포트와 프로그램은 함께 맞아야 합니다. 값 여러 개는 쉼표로 구분합니다.
- **간편** 보기는 조건마다 한 줄이고, 프로그램 선택기와 템플릿(광고·추적기 → 차단, 로컬 네트워크 → Direct, 한 나라 사이트 등)을 씁니다. **고급** 보기는 모든 항목을 보여 줍니다.
- **클라이언트 IP / 대역**(`192.168.0.10, 10.0.0.0/24`)으로 LAN 기기마다 다른 길로 보내고, **보낸 카드**로 규칙을 적은 카드에만 적용합니다(여러 카드가 Router 하나를 함께 쓸 때). 둘 다 포트·프로그램처럼 함께 맞아야 합니다.
- 프로그램 규칙은 이 PC에서 나가는 연결에만 적용됩니다. GeoIP·Geosite 규칙 파일은 ProxyDock이 직접 받아 하루마다 갱신하고, 받지 못하면 이전 사본을 씁니다.

## IF

- 조건 하나로 **then / else**를 가릅니다.
- **수동 스위치** 모드는 조건 없이 켜면 then, 끄면 else로 보냅니다. 킬 스위치로 쓰기 좋습니다. 블록, 목록 카드, 트레이 메뉴와 상태창에서 켜고 끕니다.

## 그룹

- **auto**: 가장 빠른 멤버를 씁니다. 테스트 주소와 간격(10~3600초), 허용 오차(0~5000ms)를 정합니다. 다른 멤버가 허용 오차 이상 빨라야만 바꿉니다.
- **failover**: 순서대로 처음 살아 있는 멤버를 씁니다. 죽으면 다음으로 가고 그 멤버가 실패할 때까지 머뭅니다.
- **select**: 직접 고른 멤버를 씁니다. 편집기, 블록 우클릭 메뉴, 트레이에서 바꿉니다(실행 중인 카드는 재시작).
- 멤버는 편집기에서 고르거나 캔버스에서 그룹의 **members** 출력에 잇습니다. 멤버가 하나도 없으면 오류입니다. 부하 분산은 없습니다.

## DNS 블록

- 카드 바로 뒤에 두는 통과 블록입니다(카드 → DNS → 라우터·출구). 지나가는 카드는 자기 DNS 설정 대신 이 블록으로 이름을 찾고 트래픽은 그대로 지나갑니다. 라우터나 출구 뒤에 두면 효과가 없습니다.
- **서버**: 일반(UDP), TCP, DoT(`tls://`), DoH(`https://`), DoQ(`quic://`), HTTP/3(`h3://`), `local`(PC의 DNS). 서버마다 거쳐 갈 출구(예: 회사 DNS는 회사 VPN으로), 기본 서버, 동시 질의(race, 최대 5개), 주소 종류를 정합니다.
- **규칙**: 위에서부터 도메인·접미사·키워드·Geosite를 보고 다른 서버에 묻거나, 없는 이름(NXDOMAIN)이나 널 주소(0.0.0.0)로 답합니다.
- **레코드**: hosts 파일처럼 A·AAAA·CNAME·TXT를 고정으로 답합니다. `*.이름`은 그 아래 이름 전부입니다.
- TUN 카드는 앱의 DNS 질의 자체에 답합니다. DNS 서버 받는 쪽도 이 블록에 이어 쓸 수 있습니다.

## 경유(체인)와 UDP

- 출구의 **경유**를 고르면 그 연결이 다른 출구를 거쳐 나갑니다(예: 사내 프록시를 거쳐 Shadowsocks 서버로). 체인 위에서도 UDP가 됩니다. 이중 VPN(WireGuard 안의 WireGuard)도 됩니다.
- Hysteria와 Hysteria2는 QUIC(UDP)이라 **다른 출구를 거칠 수 없습니다**.
- WireGuard와 TUIC은 UDP가 필요해서 HTTP·HTTPS·SOCKS4 프록시나 Direct를 거칠 수 없습니다. 거칠 수 있는 것은 Shadowsocks, Hysteria·Hysteria2, WireGuard, SOCKS5, VLESS, VMess, Trojan, TUIC, 구독입니다.
- Direct는 체인의 끝이고, 그룹을 거쳐 나가는 체인은 없습니다. 편집기와 검사가 맞지 않는 조합을 오류로 알려 줍니다.

## 패스스루와 무선 연결 쌍

- **패스스루**는 선 정리용 상자입니다. 입력과 출력의 수(레인)를 정하고 **직선** 또는 **자유 배선**으로 안쪽 배선을 편집합니다. 레인마다 이름 칩(더블클릭으로 이름 변경)이 있고, 접으면 작은 블록이 되지만 안쪽 선은 계속 보입니다.
- **무선 연결 쌍**은 떨어진 두 블록을 선 없이 잇습니다. 입력 블록과 출력 블록에 같은 쌍 번호가 붙습니다.
- 둘 다 실행 비용은 없고 길만 정리합니다.

---

← [블록 종류](Block-Types-ko) · [처음](Home-ko) · [로그·통계·연결 테스트](Logs-and-Statistics-ko) →
