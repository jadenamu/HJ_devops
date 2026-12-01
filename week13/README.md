13주차 깃 옵스

-GitOps: Git 저장소에 시스템이 유지해야 할 상태를 기록하고 실제 쿠버네티스 클러스터의 상태를 Git과 일치시키는 운영 방식

-Argo CD: Git 저장소와 쿠버네티스 클러스터의 상태를 자동으로 동기화하는 CD 도구

-모니터링: 시스템의 상태를 지속적으로 관찰하여 장애를 발견하고 원인을 분석


-실습 내용:
실습1: Git의 replicas를 수정하여 pod의 갯수를 변경
실습2: Pod를 10개로 강제 변경하고 자가치유로 4개로 복구되는 것을 확인
실습3: git revert를 이용해 pod를 다시 2개로 롤백
실습4: configmap을 생성하고 git에서 삭제하여 prune 기능 확인
실습5: 방명록 코드 수정, 이미지 빌드 및 argo CD 자동 배포
모니터링: metrics server를 활성화하고 kubectl top으로 자원 사용량 확인
grafana: prometheus와 grafana를 설치하여 메트릭 시각화
부하 테스트: 반복적인 http 요청을 보내 사용량 변화 관찰
