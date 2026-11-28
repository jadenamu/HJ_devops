-9주차 쿠버네티스 

-kubectl get node 결과: 
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   31d   v1.37.0

-pod의 자가치유 과정(기존 6vpx4 pod 삭제):
mynginx-668c4f948b-l7486   1/1     Running             0          2s
mynginx-668c4f948b-6vpx4   1/1     Running             0          3s
mynginx-668c4f948b-8c8fp   1/1     Running             0          4s
mynginx-668c4f948b-6vpx4   1/1     Terminating         0          27s
mynginx-668c4f948b-mbplw   0/1     Pending             0          0s
mynginx-668c4f948b-6vpx4   1/1     Terminating         0          27s
mynginx-668c4f948b-mbplw   0/1     Pending             0          0s
mynginx-668c4f948b-mbplw   0/1     ContainerCreating   0          0s
mynginx-668c4f948b-6vpx4   0/1     Completed           0          27s
mynginx-668c4f948b-mbplw   0/1     ContainerCreating   0          0s
mynginx-668c4f948b-6vpx4   0/1     Completed           0          27s
mynginx-668c4f948b-6vpx4   0/1     Completed           0          27s
mynginx-668c4f948b-mbplw   1/1     Running             0          1s

-선언형: 과정이 아닌 결과를 지정하는 방식. 마치 테슬라 자동주행처럼 목적지까지 어떻게 가는지는 상관안하지만 목적지 가기만 하면 그만.

-실습 과정에서의 문제: 기존 Redis Service가 새로 만든 guestbook pod와 충돌을 이르켜 guestbook pod 상태가 error였던 문제. redis를 삭제해 해결.

