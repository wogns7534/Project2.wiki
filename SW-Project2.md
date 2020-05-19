## SW Project2 기본스펙
- 프로젝트 기간 : ~2020-05-22
- 지도교수 : 이기훈 교수님 (광운대학교 컴퓨터정보공학부)

## 역할 분담
#### 주재훈 (2015722001 / wogns7534)
- 1번 파일정보받아오기
- 2번 파일시간받아오기
#### 박동현 (2015722099 / pdache)
- 5번 파일 수정 날짜(월/일) 비교
#### 최진호 (2015722065 / wlsgh6346)
- 3번 파일 사이즈 비교
- 4번 파일블락수비교
#### 최현구 (2015722010 / Hyeon9mak)
- 6번 파일 수정 시간(시/분) 비교
- Wiki 페이지 작성

## 결과
### Test case 1
#### Spec Table
|spec|text1|text2|
|:---:|:---:|:---:|
|**size**|14|14|
|**number of blocks**|4|4|
|**modified date**|2020-05-19|2020-05-19|
|**modified time**|09:24|09:24|
#### result screenshot
![image](https://user-images.githubusercontent.com/37354145/82272205-dd0cfb80-99b4-11ea-909e-8a5e2fd65569.png)

---

### Test case 2
#### Spec Table
|spec|text1|text2|
|:---:|:---:|:---:|
|**size**|34146|16|
|**number of blocks**|36|4|
|**modified date**|2020-05-19|2020-05-19|
|**modified time**|09:49|09:49|
#### result screenshot
![image](https://user-images.githubusercontent.com/37354145/82272634-1f830800-99b6-11ea-8d94-578086786407.png)


---

### Test case 3
#### Spec Table
|spec|text1|text2|
|:---:|:---:|:---:|
|**size**|34146|19|
|**number of blocks**|36|4|
|**modified date**|2020-05-19|2020-05-19|
|**modified time**|09:24|09:51|
#### result screenshot
![image](https://user-images.githubusercontent.com/37354145/82272721-5bb66880-99b6-11ea-94ad-aa2de3f2a570.png)

---

### Test case 4
#### Spec Table
|spec|text1|text2|
|:---:|:---:|:---:|
|**size**|19|34148|
|**number of blocks**|4|36|
|**modified date**|2020-05-19|2020-05-19|
|**modified time**|09:51|09:53|
#### result screenshot
![image](https://user-images.githubusercontent.com/37354145/82272838-afc14d00-99b6-11ea-94dd-87a669162ce8.png)

---

### Test case 5
#### Spec Table
|spec|text1|text2|
|:---:|:---:|:---:|
|**size**|19|34146|
|**number of blocks**|4|36|
|**modified date**|2020-05-19|2020-05-17|
|**modified time**|NULL|09:55|
#### result screenshot
![image](https://user-images.githubusercontent.com/37354145/82272911-edbe7100-99b6-11ea-8dcf-ace44083b423.png)

---

### Test case 6
#### Spec Table
|spec|text1|text2|
|:---:|:---:|:---:|
|**size**|34146|34146|
|**number of blocks**|36|36|
|**modified date**|2020-05-19|2020-05-17|
|**modified time**|09:56|09:55|
#### result screenshot
![image](https://user-images.githubusercontent.com/37354145/82272955-15add480-99b7-11ea-8bd1-db228b73d22b.png)

## 사용된 기술
- git
- Node.js
- ejs
- nodemon
- express

## 사용된 언어
- HTML
- Javascript
- C

## 참고자료 (PDF)
- Project_2_git.pdf
- Project_2_Tutorial_ver3.pdf
- main.c