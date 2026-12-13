<sub>[English](Block-Types)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/proxies-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/proxies-light.png" width="100%" alt="Proxies">
</picture>

## 받는 쪽 블록

| 종류 | 설명 |
|---|---|
| SOCKS5 | 아이디/비밀번호 인증 선택 |
| SOCKS4 / 4a | 인증이 없으니 이 PC 안에서만 쓰세요 |
| HTTP | 인증 선택. PC 시스템 프록시로 쓸 수 있음 |
| HTTPS | HTTP 프록시를 TLS로. 인증서를 지정하거나 자동 생성(클라이언트는 인증서 검증을 꺼야 함) |
| SOCKS5 + HTTP | 한 포트에서 SOCKS5와 HTTP를 함께 받음(첫 바이트로 구분). 인증 선택. PC 시스템 프록시로 쓸 수 있음 |
| Shadowsocks 서버 | 2022(blake3)와 AEAD 암호, 비밀번호 생성, 공유 링크 복사 |
| Hysteria2 서버 | 비밀번호, Salamander 난독화, 클라이언트당 속도 제한. 외부에 열면 공식 Hysteria2 코어와 ProxyDock 인증 서버(차단·IP당 제한)를 함께 씀 |
| WireGuard 서버 | 서버 키 생성, 기기 추가(키·주소 자동), 기기별 `.conf` 저장·복사. 터널 네트워크와 기기가 접속할 주소를 지정 |
| 포트 포워딩 | TCP / UDP / 둘 다. 지정한 주소:포트로 이어 줌 |
| DNS 서버 | 다른 기기나 이 PC용 DNS 서버(UDP·TCP, 기본 53번). 이어 둔 DNS 블록의 서버·규칙·레코드로 답하고 없으면 PC의 DNS로 답함 |
| TUN | 모든 앱의 트래픽. 스택 mixed / system / gvisor, strict route, Fake-IP DNS, 프로그램 규칙 |

## 받는 쪽 공통 설정

- **앱 시작 시 실행**, **자동 재시작**(멈추거나 시작에 실패하면 3초 뒤부터 점점 늘려 최대 1분 간격으로 재시도).
- **사이트 이름 알아내기**(스니핑): 연결 첫 부분(TLS, HTTP, QUIC)에서 사이트 이름을 읽어, IP 주소로 접속하는 앱에도 도메인 규칙과 허용 도메인이 적용됩니다. TUN 카드는 항상 합니다.
- **PAC 파일 포트**(HTTP, SOCKS5 + HTTP, SOCKS5 카드): 카드가 실행 중일 때 `http://<카드 주소>:<포트>/proxy.pac`에서 자동 프록시 설정 파일을 줍니다. 브라우저·Windows·휴대폰의 "자동 프록시"에 그 주소를 넣으면 되고, 내부 주소는 바로 연결합니다. 카드 메뉴에 "PAC 파일 주소 복사"가 있습니다.
- **주소·포트**: `127.0.0.1`은 이 PC만, `0.0.0.0`은 다른 PC도 허용. **가용성 확인** 버튼으로 포트가 비었는지 봅니다.
- **카드별 설정(덮어쓰기)**: 허용 도메인, 내부망 차단, 유휴 시간 제한, 연결 기록, 종료 기록, DNS 서버, DNS도 내보내는 쪽으로. 체크를 풀면 이 카드만 다른 값을 씁니다. 기본값은 **설정**의 프록시 기본값을 따릅니다.
- **TUN**은 관리자 권한이 필요합니다. Windows에서는 시작할 때 UAC가, macOS·Linux에서는 암호 입력이 뜹니다. **strict route**는 TUN을 우회하려는 트래픽도 막지만 Windows에서 IPv6를 깨뜨릴 수 있으니 필요할 때만 켜세요. **Fake-IP DNS**는 앱에 가짜 주소(198.18.x.x)를 주고 실제 이름은 트래픽이 나가는 쪽에서 찾아 DNS 누출을 막습니다.

## 내보내는 쪽 블록

| 종류 | 설명 |
|---|---|
| Direct | 이 PC에서 바로 연결. 출발 주소 지정, 네트워크 인터페이스 선택, IP 버전(자동은 사이트마다 IPv4·IPv6 속도를 재서 빠른 쪽 먼저 / IPv4 먼저 / IPv6 먼저 / IPv4만 / IPv6만) |
| HTTP / HTTPS / SOCKS4 / SOCKS5 | 상위 프록시. 계정 지정 가능 |
| Shadowsocks | 2022와 AEAD 암호. 플러그인 obfs / v2ray-plugin(websocket) / ShadowTLS(v1·v2·v3) |
| Hysteria2 | SNI, 인증서 검증 또는 지문 고정, Salamander 난독화, Brutal(실제 회선 속도 업/다운 Mbps, 0이면 BBR 자동), 포트 호핑(예: 20000-30000, 간격 초) |
| Hysteria (v1) | 인증 문자열, 난독화, 업/다운 Mbps(둘 다 필요), UDP 프로토콜만 |
| WireGuard | 유저스페이스 터널. 개인 키, 주소, 서버 공개 키, preshared 키, allowed IPs, MTU, keepalive. `.conf` 가져오기 |
| VLESS | 보안 none / TLS / REALITY(공개 키·short ID·SNI), flow `xtls-rprx-vision`, 전송 tcp / ws / grpc / httpupgrade / http / quic, uTLS 지문 |
| VMess | 암호 선택, alterId(0이면 최신 서버), TLS, 같은 전송 방식들 |
| Trojan | 비밀번호, TLS, 같은 전송 방식들 |
| AnyTLS | 비밀번호, TLS(SNI·검증·uTLS 지문) |
| TUIC | v5, 혼잡 제어 bbr / cubic / new_reno, UDP 릴레이 native / quic |
| SSH | 사용자 + 비밀번호 또는 개인 키(붙여 넣기나 파일 경로), 키 암호, 서버 호스트 키(비우면 확인 안 함). TCP만, UDP는 지나가지 않음 |
| 구독 | 구독 URL 하나가 블록 하나. 서버를 직접 고르거나(select) 가장 빠른 서버 자동(auto). 자동 갱신, 사용량·만료일 표시 |
| 그룹 | 여러 출구를 하나처럼([라우팅·그룹](Routing-and-Groups-ko)) |
| 차단(Block) | 연결을 거부하는 출구(아래 차단 방식 참고) |

## 내보내는 쪽 공통 설정

- **경유(Through)**: 이 출구의 연결이 다른 출구를 거쳐 나갑니다(체인). 캔버스에서도 이을 수 있습니다.
- **네트워크 인터페이스**: 특정 네트워크 카드(Tailscale, WireGuard, VPN 앱, Wi-Fi 등)로 내보냅니다. PC의 라우팅은 그대로입니다. **회선 직결**을 고르면 VM으로 나갑니다([회선 직결](Direct-Line-ko)).
- **SNI**: **서버에서 감지**를 누르면 서버 인증서를 읽어 SNI를 채우고 SHA-256 지문을 보여 줍니다. IP로 접속하거나 이름을 검사하는 서버(공식 Hysteria2 등)에서 유용합니다.
- **TLS 핸드셰이크 나누기**(TCP 조각 / TLS 레코드 / 둘 다)와 **ECH**(Encrypted Client Hello): TLS 핸드셰이크의 사이트 이름을 필터가 못 보게 합니다. ECH는 서버가 지원해야 하고, 설정이 비어 있으면 DNS에서 찾습니다. REALITY에는 안 되고, 나누기는 QUIC(Hysteria, TUIC)에 안 됩니다.
- **멀티플렉스**(Shadowsocks, Trojan, VMess, Vision 없는 VLESS): h2mux·smux·yamux로 여러 연결을 몇 개에 실어 보냅니다. 패딩과 **TCP Brutal**(손실이 많은 회선용 고정 업로드/다운로드 속도)도 있습니다. 서버도 켜져 있어야 하며, ProxyDock의 Shadowsocks 서버 카드에는 "멀티플렉스 받기"가 있습니다. Clash `smux`도 읽습니다.
- **인증서 지문 고정**: 지정하면 그 지문의 인증서만 받습니다. 자체 서명 인증서 서버는 검증을 끄고 지문 고정을 쓰는 편이 좋습니다.
- **연결 확인**: 저장하지 않은 지금 설정으로 이 출구를 거쳐 HTTPS 사이트에 접속해 봅니다.

## 공유 링크와 구독

- **공유 링크**: `ss://`(SIP002와 옛 base64, plugin 포함), `vless://`, `vmess://`, `trojan://`, `anytls://`, `tuic://`, `hysteria2://`·`hy2://`(Salamander·포트 호핑 포함), `hysteria://`, `socks://`·`socks5://`, `http://`·`https://`. 포트가 있고 경로가 없는 주소만 프록시로 읽습니다(웹 페이지 주소는 읽지 않음).
- 클립보드에서 블록 추가, 편집기에 링크 붙여넣기, 서버 받는 쪽 링크 복사를 지원합니다. WireGuard는 `.conf` 파일을 가져옵니다(첫 peer).
- **구독**: 제공자가 주는 서버 목록 주소입니다. 공유 링크 목록(평문 또는 base64)과 Clash YAML(ss, vmess, vless+REALITY, trojan, anytls, hysteria2, hysteria, tuic, socks5, http, wireguard)을 읽습니다. 지원하지 않는 항목은 건너뜁니다.
- **받을 때 앱 이름**: 제공자가 앱에 따라 다른 목록을 줄 때 ProxyDock / Clash / v2rayN 중 고릅니다. 목록이 비어 오면 Clash를 시도해 보세요.
- 구독 주소와 서버 정보는 암호화해 저장하므로 오프라인에서도 시작됩니다. 제공자가 알려 주는 사용량과 만료일이 블록에 표시됩니다. 가장 빠른 서버 자동 모드는 몇 분마다 서버를 재서 안 되는 서버를 피합니다.

## 차단 방식

차단(Block) 블록은 **어떻게 거부할지** 고릅니다.

| 방식 | 동작 |
|---|---|
| 연결: 거부 / 버리기 / 정상 종료 / 붙잡아 두기 | TCP RST·UDP ICMP 거부 / 응답 없음 / TCP FIN / 타르핏(최대 15분) |
| DNS(TUN 카드, 도메인·geosite 조건만) | 없는 이름(NXDOMAIN) / 널 주소(0.0.0.0, ::) |
| TLS | TLS 경고(종류 선택) / 이름별 자체 서명 인증서(인증서 오류) |
| HTTP | 상태 코드(403·404·410·451·503) / 빈 페이지(200) |

## sing-box 엔진이 필요한 기능

번들 sing-box 엔진이 있어야 하는 항목에는 편집기에 안내가 붙습니다: 네트워크 인터페이스 지정, Salamander, TUN의 Fake-IP DNS, DNS 서버 지정(DoT·DoH·DoQ·HTTP/3), 인증서 지문 고정(sing-box 1.15부터). 외부에 연 Hysteria2 서버는 공식 Hysteria2 코어를 함께 씁니다. 둘 다 릴리스에 들어 있습니다.

---

← [캔버스](Canvas-ko) · [처음](Home-ko) · [라우팅·그룹](Routing-and-Groups-ko) →
