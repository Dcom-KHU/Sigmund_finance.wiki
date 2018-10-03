# Abstract
Regular Meeting. 

Date : 2018.10.03

| Attendee | Dept | : | Absentee | Dept | 
| -------- | ---- | - | -------- | ---- |
| 신은섭    | PM  |   | 한지수    | FR   |
| 채명준    | FR  |   | 이유혁    | BK   |
| 박진형    | FR  |   | | |
| 박민재    | BK  |   | | |

# Progress Review
## Planning 
- Member
  - Student_Id (학번)
  - Name (이름)
  - Grade (1, 2, 3, 4)
  - Status (재학, 휴학, 군휴학, 졸업, 휴면)
  - Email 
  - Phone_Number 
  - Position (직책, 일반회원, 회장, 부회장, 총무, 교육부장, 청소부장)

1년 이상 로그인 기록이 없을 시 휴면처리 & 메일전송  
휴면 후 2년 이상 로그인 기록 없을시 삭제, 단 졸업자 제외  
졸업자는...?  

- Finance Info (Account Book, Budget) 학기별 정리
  - Date (사용일)
  - Usage (사용처, 회비, 회식비, 스터디지원비, 기자재구입비, )
  - Detail (사용처 상세 설명)
  - User (사용자)
  - Income (들어온 돈)
  - Outcome (나간 돈)
  - Total (총액/남은금액)

장부 / 예산 두개 탭으로 구성  
보고서 기능, (사용처에 따라, 사용월에 따라 ... 등등)  

- Collect (회비, 회식비 안 낸 사람 수금 리스트)
  - Date (사용일)
  - Usage (사용처)
  - Detail (상세)
  - User (사용자)
  - Amount (걷을 돈)

안 낸 사람 리스트 보여주는 기능  
총무가 (사용일, 사용처, 상세, 걷을 돈)일괄 입력 후 사용자 그룹 선택(전부, 개별) 하면 자동으로 Collect에 표시.  
Account Book에 해당 정보와 일치하는 돈이 들어오면 자동으로 삭제.  
알림 기능, 추후 논의.  

추가 수정 삭제 로깅 

## Frontend
- Main Page

## Backend
- Member model 설계

# To Do
## Frontend
- 로그인(관리자만)
- Member Page (list, edit) 

## Backend
- 회원 테이블(관리자만)
- Member
  - ID
  - Password
  - Student_Id (학번)
  - Name (이름)
  - Grade (1, 2, 3, 4)
  - Status (재학, 휴학, 군휴학, 졸업, 휴면)
  - Email 
  - Phone_Number 
  - Position (직책, 일반회원, 회장, 부회장, 총무, 교육부장, 청소부장, Admin)

- 로그인 기능
- 멤버 조회, 수정, 삭제 기능