# Crewdy-toeic-monitoring

토익 학습 앱의 관측 설정. Prometheus 3.13, Loki 3.7, Grafana 13.4.

무엇을 왜 보는지는 [아키텍처](https://github.com/team-study-READY/Crewdy-toeic-docs/blob/develop/docs/01-overview/아키텍처.md) 4~6장에 있다. 이슈는 [Crewdy-toeic-docs](https://github.com/team-study-READY/Crewdy-toeic-docs)에 올린다.

## 실행

Docker가 필요하다. `.env.example`을 `.env`로 복사해 **Grafana 비밀번호를 먼저 정한다.**

```
docker compose up -d
```

| 주소 | 무엇 |
| --- | --- |
| `localhost:3000` | Grafana. 계정은 `admin`. 대시보드 「토익 학습 앱」 |
| `localhost:9090/targets` | Prometheus가 앱(8081)을 읽고 있는지 |

앱은 [Crewdy-toeic-backend](https://github.com/team-study-READY/Crewdy-toeic-backend)에서 따로 켠다. 앱이 꺼져 있으면 「서버가 멈춤」 알람이 울리는 것이 정상이다.

## 아직 없는 것

- **로그:** 앱이 Loki로 로그를 보내는 설정은 백엔드에서 만든다. 그 전에는 로그 칸이 비어 있다.
- **제출 수, AI 성공·실패, 파일 등록 결과와 AI 실패 알람:** 그 메트릭을 만드는 기능과 함께 더한다.
- **AWS:** 수집 주소와 주기(15초)는 배포할 때 바꾼다.
