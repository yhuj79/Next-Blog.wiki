<img align=top src=https://raw.githubusercontent.com/yhuj79/Next-Blog/main/assets/4.png width=400>

### [pages/[email]/[title]/index.js](https://github.com/yhuj79/Next-Blog/blob/main/client/pages/%5Bemail%5D/%5Btitle%5D/index.js)

### [ISR(Incremental-Static-Regeneration)](https://nextjs.org/docs/pages/building-your-application/data-fetching/incremental-static-regeneration)

증분적 정적 재생성

동적 경로 Pre-Rendering을 위해 [getStaticPaths](https://nextjs.org/docs/basic-features/data-fetching/get-static-paths)를 사용하여 path 명시<br>
fallback blocking으로 설정하여 최초에 없던 path에 대한 요청이 들어온 경우, SSR(Server-Side-Rendering) 방식으로 제작한 정적 페이지를 제공<br>
[getStaticProps](https://nextjs.org/docs/pages/building-your-application/data-fetching/get-static-props)는 빌드 타임에 호출되어, 페이지에 필요한 데이터를 미리 가져와서 HTML 파일을 생성

SSG(Static-Site-Generation)와의 차이점 : revalidate 옵션을 통해 명시된 숫자마다 페이지가 새로 렌더링

### [PostGrid](https://github.com/yhuj79/Next-Blog/blob/main/client/src/components/PostGrid.js)

session의 user와 blog의 user가 일치하면 [글을 수정, 삭제 할 수 있는 컴포넌트](https://github.com/yhuj79/Next-Blog/blob/main/client/src/components/Edit.js)가 나타남

문자열로 이루어진 content html을 dangerouslySetInnerHTML, DOMPurify을 사용하여 출력

```javascript
<div
  className="view ql-editor"
  id={styles.article}
  dangerouslySetInnerHTML={{
    __html: DOMPurify.sanitize(m.content),
  }}
/>
```