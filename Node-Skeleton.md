# 1.
https://github.com/JustKode/Node_Skeleton
여기에 있는 프로젝트 설계를 기본으로 합니다. api 폴더의 express router를 사용하여 라우팅을 해주고, 미들웨어나 모듈이 추가 되었다면 이야기 해 주세요!<br><br>
Swagger를 통해서 API-Docs를 관리 합니다. api는 swagger.yaml에 작성 해 주시고, model 설계는 ORM을 사용하는 경우 model 폴더에 해 주세요!<br><br>
* Member
  * Student_Id (학번)
  * Name (이름)
  * Grade (1, 2, 3, 4)
  * Status (재학, 휴학, 군휴학, 졸업, 휴면)
  * Email
  * Phone_Number
  * Position (직책, 일반회원, 회장, 부회장, 총무, 교육부장, 청소부장)
<br>1년 이상 로그인 기록이 없을 시 휴면처리 & 메일전송
<br>휴면 후 2년 이상 로그인 기록 없을시 삭제, 단 졸업자 제외
<br>졸업자는...?
<br><br>
* Finance Info (Account Book, Budget) 학기별 정리
  * Date (사용일)
  * Usage (사용처, 회비, 회식비, 스터디지원비, 기자재구입비, )
  * Detail (사용처 상세 설명)
  * User (사용자)
  * Income (들어온 돈)
  * Outcome (나간 돈)
  * Total (총액/남은금액)
<br>장부 / 예산 두개 탭으로 구성
<br>보고서 기능, (사용처에 따라, 사용월에 따라 ... 등등)
<br><br>
* Collect (회비, 회식비 안 낸 사람 수금 리스트)
  * Date (사용일)
  * Usage (사용처)
  * Detail (상세)
  * User (사용자)
  * Amount (걷을 돈)
<br>안 낸 사람 리스트 보여주는 기능
<br>총무가 (사용일, 사용처, 상세, 걷을 돈)일괄 입력 후 사용자 그룹 선택(전부, 개별) 하면 자동으로 Collect에 표시.
<br>Account Book에 해당 정보와 일치하는 돈이 들어오면 자동으로 삭제.
<br>알림 기능, 추후 논의.