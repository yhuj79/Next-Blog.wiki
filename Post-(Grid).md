<img align=top src=https://raw.githubusercontent.com/yhuj79/Next-Blog/main/assets/4.png width=400>

### [pages/[email]/[title]/index.js](https://github.com/yhuj79/Next-Blog/blob/main/client/pages/%5Bemail%5D/%5Btitle%5D/index.js)

### [Static-Site-Generation](https://nextjs.org/docs/basic-features/data-fetching/get-static-props)

글이 동적 경로이기 때문에 [getStaticPaths](https://nextjs.org/docs/basic-features/data-fetching/get-static-paths)를 사용하여 지정한 모든 경로를 정적으로 사전 렌더링 (prisma user 조회)<br>
fallback blocking으로 설정하여 최초에 없던 path에 대한 요청이 들어온 경우 SSR처럼 동작<br>
정적 생성으로 인해 글을 수정했을 경우 실제 반영에 약간의 딜레이가 있음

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