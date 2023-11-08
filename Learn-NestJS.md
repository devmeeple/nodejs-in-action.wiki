## 프로젝트 실행과정
0. `cd nestjs_server`
1. Docker가 실행중인가?
2. `docker compose-up` 을 사용해 개발환경 시작하기
3. 서버 시작하기

### 그래도 실행이 되지 않는다면?
```bash
docker ps # 실행중인 컨테이너 확인
docker stop [컨테이너명 또는 ID] # 컨테이너 종료
```