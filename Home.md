[Book table]
create table Book (
bookID number(20) primary key, 책아이디
bookName varchar2(100), 책제목
bookAuthor varchar2(100) 저자
price number(20), 가격
bookContent varchar2(2048),책 내용
bookChapter varchar2(2048), 목차
bookAuthorItd  varchar2(2048),작가 소개
—-CEOcoment varchar2(2048),책방지기 코멘트
publisher varchar2(30), 출판사
category varchar2(30), 카테고리
stock number(5), 수량
filename varchar2(60), 파일 올리기
—배송비 없애고 주문창에서 따로 2500원 값 더하기
);

[User table]
create table Users ( //유저로 하면 생성 불가
userID varchar2(20) primary key, 아이디
userPassword varchar2(20), 비밀번호
userName varchar2(20), 이름
userPhoneNo varchar2(50), 전화번호 
userEmail varchar2(50) 이메일
);

[ORDERS TABLE]
Create table orders(
ORDERID NUMBER(5) primary key, 오더아이디
USERID VARCHAR2(20) REFERENCES  USERS(userid), 유저아이디 외래키 지정
BOOKID NUMBER(20) REFERENCES BOOK(bookid), 책번호 외래키 지정
ORDERDATE DATE 주문날짜 (sysdate 이용
나중에 스트링으로 불러오면 시분초 다 나옴)
);