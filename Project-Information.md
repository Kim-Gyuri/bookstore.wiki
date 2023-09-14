# 📌 프로젝트 주제 : 중고거래 웹서비스
---
회원끼리 물건을 팔 수 있는 중고 거래 서비스 만들기
## 커밋
git branches는 다음과 같이 사용하였습니다.
- main : 프로젝트 정리노트
- master : 프로젝트 V1 버전 ( sales 테이블 없고 개선하기 전 코드)
- improve : 현재 개선 중인 버전 (sales 테이블 추가, V1 문제점 개선)
---
## 서버 구조
스프링 부트로 서비스 코드를 개발하고나서, AWS EC2 서버에 프로젝트를 배포까지 해보았다. <br>
서버 아키텍처 설계는 다음과 같다. <br>
![서버구조](https://github.com/Kim-Gyuri/bookstore/assets/57389368/4bab4b9f-e893-41f9-81e7-a1cb48655848) <br><br>

AWS 인프라 관련 설정은 다음과 같다. <br>
+ AWS EC2 인스턴스 생성
+ AWS RDS 데이터베이스 생성
+ EC2와 RDS 간 연동
+ AWS EC2 서비스에 스프링 부트 프로젝트를 배포 (deploy 배포 스크립트)
+ 스프링 부트 프로젝트와 AWS RDS 연동
+ S3 연동하여 이미지 업로드

### EC2 
Amazon Linux 2 프리티어 선택

### RDS
MariaDB 프리티어 선택
> `로컬PC에서 RDS 접근 확인` :로컬PC에서 RDS 접근 확인하기 위해 Mysql workbench를 사용한다.

###  AWS S3
회원이 상품등록할 때 첨부하는 상품이미지를 관리하기 위해 AWS S3를 사용한다.
