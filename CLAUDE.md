# CLAUDE.md — monitoring

토익 학습 앱의 관측 설정 레포다. **규칙, 명세, 결정, 이슈의 원본은 [Crewdy-toeic-docs](https://github.com/team-study-READY/Crewdy-toeic-docs)에 있다.** 이 레포에는 규칙을 다시 적지 않는다.

## 먼저 읽을 곳

- [docs의 CLAUDE.md](https://github.com/team-study-READY/Crewdy-toeic-docs/blob/develop/CLAUDE.md)와 그 안의 AI 규칙. 이 레포에서도 똑같이 지킨다.
- [아키텍처](https://github.com/team-study-READY/Crewdy-toeic-docs/blob/develop/docs/01-overview/아키텍처.md) 4~6장(메트릭, 로그, 대시보드와 알람)과 9장(AWS)

## 이 레포에서

- 이슈는 docs 레포에 있다. PR 본문 첫 줄은 `Refs team-study-READY/Crewdy-toeic-docs#번호`(일부)나 `Closes …#번호`(끝냄)다.
- 문서와 설정이 다르면 문서가 기준이다. 명세가 바뀌면 docs 레포에 PR을 열고 그 주소를 본문에 적는다.
- 이 레포는 공개다. Slack Webhook URL, Grafana 비밀번호, 개인정보를 넣지 않는다 (D-010).
- 메트릭과 로그의 라벨에 계정 번호나 문제 번호를 쓰지 않는다.
