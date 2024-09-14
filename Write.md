<img align=top src=https://raw.githubusercontent.com/yhuj79/Next-Blog/main/assets/3.png width=500>

### [pages/[email]/write.js](https://github.com/yhuj79/Next-Blog/blob/main/client/pages/%5Bemail%5D/write.js)

제목, 부제목, 카테고리, 썸네일, 본문 작성 페이지

본문의 경우 [React-Quill](https://github.com/yhuj79/Next-Blog/blob/main/client/src/components/Quill.js) 사용

입력된 값들을 DB에 fetch (만약 채우지 않은 input이 있으면 경고 Modal이 실행됨)