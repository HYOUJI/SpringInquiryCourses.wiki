### Spring MVC 프레임워크를 활용한 지금 까지 수강한 과목을 조회하는 프로그램입니다.
크게 기능은 4가지 입니다.   
1. 학기별 이수 학점 조회 및 상세보기   
2. 이수 구분별 학점 조회    
3. 수강신청   
4. 수강신청 조회   

- Course 라는 클래스에 수강년도, 학기, 과목코드, 과목명, 교과구분, 학점을 한꺼번에 넣음. 
(year, semester, code, name, classify, credit)
- form을 이용하여 code, name, classify, credit 을 받아 DB에 저장.
- year와 semester를 각각 2017, 1을 주고 DB를 조회하여 수강신청한 과목을 조회.

