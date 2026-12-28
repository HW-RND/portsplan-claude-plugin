---
name: port-call-briefing
description: PORTSPLAN에서 선박 입출항 일정을 조회해 정리한다. "이번 주 부산 입항", "내 선박 입항 예정", "울산항 출항 일정", port calls, ETA, arrivals, departures를 물을 때 사용.
---

# 입출항 브리핑

1. "이번 주", "내일" 같은 상대 날짜가 있으면 `get_my_context`로 오늘 날짜(KST)를 확인한다.
2. 특정 선박을 물으면 `find_vessel`로 `vessel_id`를 찾는다. 후보가 여러 척이면 IMO와 함께 보여 주고 고르게 한다.
3. `search_port_calls`를 호출한다.
   - 기본은 `scope: my_vessels`다. 항만의 모든 선박을 물을 때만 `port_all`을 쓰고 항만을 함께 지정한다.
   - 한 번에 최대 92일까지 조회된다. 더 긴 기간은 나누어 조회한다.
   - 입항만 물으면 `direction: arrival`, 출항만 물으면 `departure`로 좁힌다.
4. 결과를 시간순 표로 정리한다: 선박, 항만·선석, 입항, 출항, 상태.

## 답변 규칙

- 총 건수는 직접 세지 말고 결과의 `count`를 쓴다. 결과가 잘렸으면 일부만 표시했다고 알린다.
- 예정(ETA·ETD)과 실제(ATA·ATD)를 구분하고, 시각이 KST임을 밝힌다.
- 결과가 0건이면 조회한 기간과 범위를 알리고, 내 선박만 조회했다면 항만 전체 조회를 제안한다.
- 출처, 조회 시각, `screen_url`을 마지막에 붙인다.
