<img width="400" alt="스크린샷 2023-02-11 오후 10 49 36" src="https://user-images.githubusercontent.com/96750543/218261495-2f2c87ad-bd2e-426e-add3-75ffc50bc799.png">

### [pages/[email]/about/index.js](https://github.com/yhuj79/Next-Blog/blob/main/client/pages/%5Bemail%5D/about/index.js)

Blog 자기소개 페이지

**SSG(getStaticPaths, getStaticProps)** 사용

post content와 마찬가지로 about html을 dangerouslySetInnerHTML, DOMPurify을 사용하여 출력

```javascript
<div
  className="view ql-editor"
  id={styles.article}
  dangerouslySetInnerHTML={{
    __html: DOMPurify.sanitize(m.content),
  }}
/>
```

### [pages/[email]/about/edit.js](https://github.com/yhuj79/Next-Blog/blob/main/client/pages/%5Bemail%5D/about/edit.js)

블로그의 자기소개글을 업데이트

React-Quill 사용, 입력된 html 값을 DB에 fetch