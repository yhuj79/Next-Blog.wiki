<img width="500" alt="스크린샷 2023-02-11 오후 10 49 36" src="https://github.com/user-attachments/assets/0f5baa6c-a073-4e6a-848a-edddcbf51e7c">

### [pages/[email]/about/index.js](https://github.com/yhuj79/Next-Blog/blob/main/client/pages/%5Bemail%5D/about/index.js)

Blog 자기소개 페이지

### [ISR(Incremental-Static-Regeneration)](https://nextjs.org/docs/pages/building-your-application/data-fetching/incremental-static-regeneration)

증분적 정적 재생성

동적 경로 Pre-Rendering을 위해 [getStaticPaths](https://nextjs.org/docs/basic-features/data-fetching/get-static-paths)를 사용하여 path 명시<br>
fallback blocking으로 설정하여 최초에 없던 path에 대한 요청이 들어온 경우, SSR(Server-Side-Rendering) 방식으로 제작한 정적 페이지를 제공<br>
[getStaticProps](https://nextjs.org/docs/pages/building-your-application/data-fetching/get-static-props)는 빌드 타임에 호출되어, 페이지에 필요한 데이터를 미리 가져와서 HTML 파일을 생성

SSG(Static-Site-Generation)와의 차이점 : revalidate 옵션을 통해 명시된 숫자마다 페이지가 새로 렌더링

### [dangerouslySetInnerHTML](https://reactjs.org/docs/dom-elements.html)

post content와 마찬가지로 about html을 dangerouslySetInnerHTML, DOMPurify를 사용하여 출력

dangerouslySetInnerHTML은 사용자가 입력할 수 있는 HTML 태그 부분에 악의적인 스크립트가 포함된 코드를 삽입해서
사용자의 정보를 가져오는 XSS(Cross Site Scripting) 공격의 위험이 있기 때문에 XSS 공격을 방지하는 
DOMPurify를 함께 사용하였음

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

블로그의 소개 글 업데이트

React-Quill 사용, 입력된 html 값을 DB에 fetch