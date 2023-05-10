## 불러오는 방법

![20230510172334](https://github.com/kimch321/NewProject/assets/107556175/f6969eb4-e127-410f-844e-e1535e07b222)
![20230510172359](https://github.com/kimch321/NewProject/assets/107556175/1da83fe6-55af-4a46-a8d4-5372ca1d9a9f)
![20230510172559](https://github.com/kimch321/NewProject/assets/107556175/4417fd4b-0557-4f03-b692-de282c55d6be)

## 데이터
- 시작과 끝의 "" 제거 후 사용

"<?xml version="1.0" encoding="utf-8" ?>
<!-- SQL XML created by WWW SQL Designer, https://github.com/ondras/wwwsqldesigner/ -->
<!-- Active URL: https://sql.toad.cz/? -->
<sql>
<datatypes db="mysql">
   <group label="Numeric" color="rgb(238,238,170)">
      <type label="Integer" length="0" sql="INTEGER" quote=""/>
       <type label="TINYINT" length="0" sql="TINYINT" quote=""/>
       <type label="SMALLINT" length="0" sql="SMALLINT" quote=""/>
       <type label="MEDIUMINT" length="0" sql="MEDIUMINT" quote=""/>
       <type label="INT" length="0" sql="INT" quote=""/>
      <type label="BIGINT" length="0" sql="BIGINT" quote=""/>
      <type label="Decimal" length="1" sql="DECIMAL" re="DEC" quote=""/>
      <type label="Single precision" length="0" sql="FLOAT" quote=""/>
      <type label="Double precision" length="0" sql="DOUBLE" re="DOUBLE" quote=""/>
   </group>

   <group label="Character" color="rgb(255,200,200)">
      <type label="Char" length="1" sql="CHAR" quote="'"/>
      <type label="Varchar" length="1" sql="VARCHAR" quote="'"/>
      <type label="Text" length="0" sql="MEDIUMTEXT" re="TEXT" quote="'"/>
      <type label="Binary" length="1" sql="BINARY" quote="'"/>
      <type label="Varbinary" length="1" sql="VARBINARY" quote="'"/>
      <type label="BLOB" length="0" sql="BLOB" re="BLOB" quote="'"/>
   </group>

   <group label="Date &amp; Time" color="rgb(200,255,200)">
      <type label="Date" length="0" sql="DATE" quote="'"/>
      <type label="Time" length="0" sql="TIME" quote="'"/>
      <type label="Datetime" length="0" sql="DATETIME" quote="'"/>
      <type label="Year" length="0" sql="YEAR" quote=""/>
      <type label="Timestamp" length="0" sql="TIMESTAMP" quote="'"/>
   </group>
   
   <group label="Miscellaneous" color="rgb(200,200,255)">
      <type label="ENUM" length="1" sql="ENUM" quote=""/>
      <type label="SET" length="1" sql="SET" quote=""/>
      <type label="Bit" length="0" sql="bit" quote=""/>
   </group>
</datatypes><table x="401" y="400" name="user">
<row name="userno" null="0" autoincrement="1">
<datatype>INT</datatype>
<default>not null</default><comment>유저번호/ 기본키</comment>
</row>
<row name="email" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<comment>로그인시 사용된다.</comment>
</row>
<row name="passwd" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>비밀번호</comment>
</row>
<row name="nickname" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'술좋아하는제이지'</default></row>
<row name="name" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<comment>실명을 의미한다.</comment>
</row>
<row name="gender" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NULL'</default><comment>성별</comment>
</row>
<row name="birth" null="0" autoincrement="0">
<datatype>DATE</datatype>
<default>'NOT NULL'</default><comment>생년월일 yyyy-mm-dd</comment>
</row>
<row name="phonenumber" null="1" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>핸드폰 번호</comment>
</row>
<key type="PRIMARY" name="">
<part>userno</part>
</key>
<comment>회원정보를 저장하는 테이블.</comment>
</table>
<table x="646" y="384" name="tuter">
<row name="tuterno" null="0" autoincrement="1">
<datatype>INT</datatype>
<default>NULL</default><comment>강사번호 기본키</comment>
</row>
<row name="userno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><relation table="user" row="userno" />
<comment>유저 정보 상속</comment>
</row>
<row name="tuterintro" null="1" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>NULL</default><comment>강사 소개. 없을수도 있음</comment>
</row>
<row name="carreer?" null="1" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>NULL</default><comment>강사를 검증할 경력 및 자격요건을 넣어야 할텐데, 어떻게 만들지 잘 모르겠다. 데이터를 보고 다시 생각해보자</comment>
</row>
<row name="addr" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>강사의 신원 확인을 위해? 거주지를 추가한다.</comment>
</row>
<key type="PRIMARY" name="">
<part>tuterno</part>
</key>
<comment>강사정보를 저장하는 테이블</comment>
</table>
<table x="308" y="786" name="manager">
<row name="managerno" null="0" autoincrement="1">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>관리자 번호/ 기본키</comment>
</row>
<row name="userno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><relation table="user" row="userno" />
<comment>유저의 정보 상속</comment>
</row>
<row name="schoolno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><relation table="school" row="schoolno" />
<comment>학원의 매니저이므로, 반드시 학원 정보를 입력해야 한다.</comment>
</row>
<row name="addr" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>관리자의 거주지를 의미.</comment>
</row>
<key type="PRIMARY" name="">
<part>managerno</part>
</key>
<comment>학원의 관리자. 관리자 이면서 강사일 경우 테이블을 어떻게 설계 해야 할까?</comment>
</table>
<table x="664" y="562" name="school">
<row name="schoolno" null="0" autoincrement="1">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>학원의 기본키.</comment>
</row>
<row name="schoolname" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>학원 이름</comment>
</row>
<row name="tuterno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NULL</default><relation table="tuter" row="tuterno" />
</row>
<row name="lno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><relation table="location" row="lno" />
<comment>위치 정보를 상속. 여기서는 학원의 위치를 나타내게 된다.</comment>
</row>
<row name="managerno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><relation table="manager" row="managerno" />
<comment>관리자번호</comment>
</row>
<row name="schoolintro" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>학원 소개</comment>
</row>
<key type="PRIMARY" name="">
<part>schoolno</part>
</key>
<comment>학원의 기본 정보</comment>
</table>
<table x="1102" y="591" name="location">
<row name="lno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>지역의 기본기</comment>
</row>
<row name="sido" null="1" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>addr을 이렇게 구분하는 이유는 사용하기 편하게 하기 위해서이다.</comment>
</row>
<row name="gugun" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>구군정보.</comment>
</row>
<row name="addr2" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>나머지 주소</comment>
</row>
<key type="PRIMARY" name="">
<part>lno</part>
</key>
<comment>지역정보</comment>
</table>
<table x="1101" y="736" name="locationimg">
<row name="locationimgno" null="0" autoincrement="1">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>기본키</comment>
</row>
<row name="lno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><relation table="location" row="lno" />
<comment>장소와 사진을 연결</comment>
</row>
<row name="url" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>사진 url</comment>
</row>
<key type="PRIMARY" name="">
<part>locationimgno</part>
</key>
<comment>장소의 사진. 학원의 사진은 곧 장소의 사진이다. 이렇게 정의한다.</comment>
</table>
<table x="623" y="236" name="tuterimg">
<row name="tuterimgno" null="1" autoincrement="1">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>강사 기본키</comment>
</row>
<row name="tuterno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><relation table="tuter" row="tuterno" />
<comment>강사 번호</comment>
</row>
<row name="url" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>사진 url</comment>
</row>
<key type="PRIMARY" name="">
<part>tuterimgno</part>
</key>
<comment>강사 이미지</comment>
</table>
<table x="853" y="202" name="class">
<row name="classno" null="0" autoincrement="1">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>클래스 번호</comment>
</row>
<row name="classname" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>강의 이름</comment>
</row>
<row name="classintro" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>강의 소개</comment>
</row>
<row name="tuterno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><relation table="tuter" row="tuterno" />
<comment>강의를 교습할 강사정보</comment>
</row>
<row name="lno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><relation table="location" row="lno" />
<comment>클래스가 이루어지는 지역정보</comment>
</row>
<row name="classtype" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>클래스 방식 선택, 날짜가 정해진 원데이클래스. 혹은 날짜가 지정되지 않고 상시 모집하는 원데이 클래스</comment>
</row>
<row name="reservtype?" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>예약 확정 방식 선택? 여기엔 여러 옵션이 올 수 있다. 일정은 협의 하는 경우도 있을 수 있고, 결재방식에 대한 정보가 올 수도 있다.</comment>
</row>
<row name="price" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>클래스 가격정보</comment>
</row>
<row name="rate" null="0" autoincrement="0">
<datatype>DECIMAL</datatype>
<default>0</default><comment>할인률</comment>
</row>
<row name="minparticipants" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>참여가능 최소인원</comment>
</row>
<row name="maxparticipants" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>참여가능최대인원</comment>
</row>
<row name="requirement" null="1" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>NULL</default><comment>준비물</comment>
</row>
<row name="hashtag" null="1" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>NULL</default><comment>,로 구분한다음 잘라서 쓰면 될듯? 물론 테이블을 나눌 수 있지만 의미상 그렇게 까지 해야할까.</comment>
</row>
<row name="rule" null="1" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>NULL</default><comment>클래스 이용규칙</comment>
</row>
<row name="duration" null="0" autoincrement="0">
<datatype>INT</datatype>
<comment>클래스의 수업시간을 말한다. 1시간, 1시간 30분..</comment>
</row>
<row name="schoolno" null="1" autoincrement="0">
<datatype>INT</datatype>
<relation table="school" row="schoolno" />
<comment>옵셔널</comment>
</row>
<key type="PRIMARY" name="">
<part>classno</part>
</key>
<comment>강의 정보가 담긴 테이블</comment>
</table>
<table x="1101" y="52" name="classproduct">
<row name="productid" null="0" autoincrement="1">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>완성품의 아이디</comment>
</row>
<row name="productname" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>완성품 이름</comment>
</row>
<row name="producttype" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'not null'</default><comment>완성품의 타입</comment>
</row>
<row name="productintro" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'0'</default><comment>상품설명</comment>
</row>
<row name="classno" null="1" autoincrement="0">
<datatype>INTEGER</datatype>
<default>NULL</default><relation table="class" row="classno" />
</row>
<key type="PRIMARY" name="">
<part>productid</part>
</key>
<comment>클래스의 완성품의 정보</comment>
</table>
<table x="1276" y="592" name="locationservices">
<row name="serviceid" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>서비스아이디</comment>
</row>
<row name="lno" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><relation table="location" row="lno" />
<comment>지역정보 상속</comment>
</row>
<row name="parking" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>0</default><comment>주차장</comment>
</row>
<row name="wifi" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>0</default><comment>와이파이</comment>
</row>
<row name="drink" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>0</default><comment>아마 술일것.</comment>
</row>
<row name="package" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>0</default><comment>포장</comment>
</row>
<key type="PRIMARY" name="">
<part>serviceid</part>
</key>
<comment>장소의 편의시설. 이 테이블의 컬럼들은 기본키와 외래키를 제외하고 모두 유/무로 표시되므로, 0과 1을 사용함으로써, boolean으로의 전환을 유리하게 한다.</comment>
</table>
<table x="1301" y="49" name="productimg">
<row name="productimgno" null="0" autoincrement="1">
<datatype>INT</datatype>
<default>NOT NULL</default><comment>기본키</comment>
</row>
<row name="productid" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NOT NULL</default><relation table="classproduct" row="productid" />
<comment>완성품과 연결</comment>
</row>
<row name="url" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<default>'NOT NULL'</default><comment>제품 사진 url</comment>
</row>
<key type="PRIMARY" name="">
<part>productimgno</part>
</key>
<comment>완성품의 이미지</comment>
</table>
<table x="1099" y="248" name="classweekdays">
<row name="weekdaysid" null="0" autoincrement="1">
<datatype>INTEGER</datatype>
<comment>기본키.</comment>
</row>
<row name="classno" null="0" autoincrement="0">
<datatype>INT</datatype>
<relation table="class" row="classno" />
<comment>클래스 연결</comment>
</row>
<row name="strdate" null="1" autoincrement="0">
<datatype>DATE</datatype>
<default>NULL</default><comment>시작날짜</comment>
</row>
<row name="enddate" null="1" autoincrement="0">
<datatype>DATE</datatype>
<default>NULL</default><comment>종료 날짜</comment>
</row>
<key type="PRIMARY" name="">
<part>weekdaysid</part>
</key>
<comment>이 테이블은 class 테이블의 컬럼이 많아 분리되었다.</comment>
</table>
<table x="1101" y="404" name="classdays">
<row name="classdayno" null="0" autoincrement="1">
<datatype>INT</datatype>
<comment>기본키</comment>
</row>
<row name="classno" null="0" autoincrement="0">
<datatype>INT</datatype>
<relation table="class" row="classno" />
</row>
<row name="days" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<comment>월,화,수,목,금,토,일</comment>
</row>
<row name="time" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<comment>즉, 이 요일의 언제 시작하는가이다.</comment>
</row>
<key type="PRIMARY" name="">
<part>classdayno</part>
</key>
<comment>클래스 기간이라고 언제나 클래스가 열리지 않는다. 보통 이 기간 중 요일과 시간을 정하여 열리게 된다.</comment>
</table>
<table x="637" y="31" name="classreview">
<row name="reviewno" null="0" autoincrement="1">
<datatype>INT</datatype>
</row>
<row name="classno" null="0" autoincrement="0">
<datatype>INT</datatype>
<relation table="class" row="classno" />
</row>
<row name="userno" null="0" autoincrement="0">
<datatype>INT</datatype>
</row>
<row name="star" null="0" autoincrement="0">
<datatype>INT</datatype>
</row>
<row name="review" null="0" autoincrement="0">
<datatype>MEDIUMTEXT</datatype>
<comment>콘텐츠</comment>
</row>
<row name="regdate" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<default>'currentdate_stamp'</default><comment>등록날짜</comment>
</row>
<key type="PRIMARY" name="">
<part>reviewno</part>
</key>
<comment>클래스 리뷰</comment>
</table>
<table x="883" y="723" name="jungsan">
<row name="jungno" null="0" autoincrement="1">
<datatype>INT</datatype>
</row>
<row name="classno" null="0" autoincrement="0">
<datatype>INT</datatype>
<relation table="class" row="classno" />
</row>
<row name="realprice" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>NULL</default></row>
<row name="man" null="0" autoincrement="0">
<datatype>INT</datatype>
<default>0</default></row>
<row name="tuterno" null="1" autoincrement="0">
<datatype>INTEGER</datatype>
<default>NULL</default><relation table="tuter" row="tuterno" />
</row>
<row name="managerno" null="1" autoincrement="0">
<datatype>INTEGER</datatype>
<default>NULL</default><relation table="manager" row="managerno" />
</row>
<key type="PRIMARY" name="">
<part>jungno</part>
</key>
<comment>정산내역이 기록되는 테이블</comment>
</table>
</sql>"
