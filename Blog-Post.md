<img align=top src=https://raw.githubusercontent.com/yhuj79/Next-Blog/main/assets/3.png width=400>

### [pages/[email]/[title]/index.js](https://github.com/yhuj79/Next-Blog/blob/main/client/pages/%5Bemail%5D/%5Btitle%5D/index.js)

**SSG(getStaticPaths, getStaticProps)** 사용

post content 출력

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