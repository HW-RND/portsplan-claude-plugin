# PORTSPLAN for Claude

Look up vessel port calls and work history from your PORTSPLAN account, in a conversation with Claude. PORTSPLAN is a vessel scheduling service by HullWiper Korea. Every tool is read-only.

PORTSPLAN 계정을 Claude에 연결해 선박 입출항 일정과 작업 이력을 대화로 조회하는 플러그인입니다. 모든 기능은 읽기 전용입니다.

## Set up / 시작하기

1. Add the plugin in Claude. (플러그인을 추가합니다.)
2. Open its Connectors tab and connect **portsplan**. (Connectors 탭에서 portsplan을 연결합니다.)
3. Sign in on the PORTSPLAN page at app.portsplan.com and allow access. (PORTSPLAN 화면에서 로그인하고 허용합니다.)

You need a PORTSPLAN account. Sign up at https://app.portsplan.com. (PORTSPLAN 계정이 필요합니다.)

## Try asking / 이렇게 물어보세요

- Which of my vessels arrive in Busan this week? / 이번 주 부산에 입항하는 내 선박 알려줘
- Show all arrivals at Ulsan tomorrow. / 내일 울산항 전체 입항 알려줘
- When was this vessel's last hull cleaning? / 이 선박 마지막 선체 청소가 언제였어?

## Tools / 도구

| Tool | What it returns |
| --- | --- |
| `get_my_context` | Your name, role, company, number of vessels and today's date |
| `find_vessel` | Vessels matching a name, IMO or MMSI |
| `get_vessel_detail` | Particulars, owner, recent port calls and latest work |
| `search_port_calls` | Arrivals and departures at Korean ports, up to 92 days per search |
| `query_work_history` | Hull cleaning, propeller polishing and inspection records |

Times are Korea Standard Time. Port calls come from public data of the Korean Ministry of Oceans and Fisheries.

## Data and privacy / 데이터와 개인정보

- **Sent to PORTSPLAN:** the search terms needed for your question, such as a vessel name, IMO, port or date range, sent to app.portsplan.com.
- **Returned to Claude:** results your account may view, including your name, role and company name.
- **Recorded by PORTSPLAN:** the tool called, search terms, time and account, for security.
- Your password is entered only on the PORTSPLAN sign-in page. Claude never receives it.
- The plugin contains no scripts or hooks. It cannot change or delete data.

질문에 필요한 검색 조건이 PORTSPLAN 서버로 전송되고, 계정 권한으로 조회한 결과(이름, 역할, 회사명 포함)가 Claude에 전달됩니다. PORTSPLAN은 보안을 위해 호출한 도구, 검색 조건, 시각, 계정을 기록합니다.

Privacy policy: https://app.portsplan.com/policy/privacy

## Disconnect / 연결 해제

Disconnect portsplan in Claude's connector settings. (Claude의 커넥터 설정에서 연결을 해제합니다.)

## Support / 문의

info@portsplan.com
