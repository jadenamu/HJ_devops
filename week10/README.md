-10 주차 쿠버네티스 배포

-Pod를 5개로 scale 후 get pods 결과:
NAME                         READY   STATUS    RESTARTS      AGE
guestbook-5cbd546874-bb48l   1/1     Running   0             4m41s
guestbook-5cbd546874-f4ct7   1/1     Running   0             4m41s
guestbook-5cbd546874-k26fr   1/1     Running   0             4m41s
guestbook-5cbd546874-q6knv   1/1     Running   0             4m41s
guestbook-5cbd546874-qgr7r   1/1     Running   0             4m41s

-v2 배포 후 rollout history:
REVISION  CHANGE-CAUSE
4         v1: 롤백 완료
8         v1: 롤백 완료
9         v1: 롤백 완료

-롤백 후 history:
REVISION  CHANGE-CAUSE
4         v1: 롤백 완료
9         v1: 롤백 완료
10        v1: 롤백 완료
