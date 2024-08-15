### 1. release 브랜치로 main브랜치를 머지
### 2. github release 들어가서 태그를 하나 생성. (ex. v0.38.0)
- release브랜치 선택해서 release 생성.
### 3. 'What's changed'에 태그된 담당자들을 슬랙에서 핑하여 크로스 체크.
- prod에 올라가면 안되는 내용있는지 주의하며 체크.
### 4. actions > Manual Production Deployment에서 run workflow에 생성한 태그로 deploy 생성
### 5. 수동으로 aws에 배포 진행 가능!