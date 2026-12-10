# klms-heartbeat

private 수집기(klms-assistant)를 1시간마다 실행시키는 체인이에요. 쿠키는 이 저장소에 없어요.

- `wait` 잡이 environment `heartbeat-wait`의 60분 대기 타이머로 기다림 (Actions 시간 안 씀)
- `tick` 잡이 다음 체인을 띄우고 수집기를 실행 (`COLLECTOR_TOKEN` 시크릿 사용)
- 2시간마다 cron이 체인이 살아 있는지 보고, 끊겼으면 다시 시작 (2시간 넘게 안 끝난 실행은 멈춘 것으로 봄)
