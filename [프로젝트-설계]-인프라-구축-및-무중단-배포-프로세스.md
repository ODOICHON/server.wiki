### 인프라 구축 프로세스


사용기술 : NGINX, AWS - load balancer, certificate manager, ec2 

#### setting - load balancer 
- AWS load balancer 에서 80번 포트를 443 포트로 리다이렉트 시켜준다.
- certificate manager를 통해 발급 받은 ssl 인증서를 443 포트에 적용하였다.
- 443 포트로 접속 시, ec2-instance:80 으로 포워딩 한다.

#### setting - ec2
- nginx를 설치하여 리버스 프록시 서버를 구축하였다.
- /etc/nginx/sites-available 경로의 설정파일을 작성하여, /etc/nginx/sites-enabled 경로로 심볼릭 링크를 설정하였다.
<img width="449" alt="스크린샷 2023-03-24 오후 6 46 25" src="https://user-images.githubusercontent.com/80155336/227485465-6f83f5ed-f0d9-4ac0-a9a5-50f0e81521c5.png">  
(프론트 정적파일에 대한 프록시는 아직 설정하지 않은 상태이다.)
<hr>
  
### BLUE-GREEN 무중단 배포 프로세스

사용기술 : NGINX, github actions, AWS - s3, code-deploy

#### CI/CD 
- PR(feature -> dev) 시, github actions CI 실행
- merge(dev -> main) 시, github actions CD 실행
- 프로젝트 폴더(zip)을 AWS s3에 업로드한다.
- ec2 내부에 설치된 code-deploy agent에 의해서 s3에 있는 프로젝트 폴더(zip)가 ec2 내부로 배포된다.

#### server switch (BLUE-GREEN)
- 프로젝트폴더/scripts 내부의 스크립트 파일을 작성하여 code-deploy가 배포할때, 처리할 작업들을 나열하였다.
- appspec.yml 을 작성하여 ec2 내부에 프로젝트 배포 경로를 지정하고, 스크립트 파일(프로젝트폴더/scripts)의 작업 순서를 지정하였다. 
- run_new_was.sh -> health_check.sh -> switch.sh

#### 쉘 스크립트 처리 순서
	1. (8081 run -> 8082 switch -> 8082 restart) or (8082 run -> 8081 switch -> 8081 restart)
	2. switch 되는 포트의 서버 health check
	3. NGINX 포워딩 포트 변경