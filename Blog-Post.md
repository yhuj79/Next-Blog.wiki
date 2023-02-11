<img align=top src=https://raw.githubusercontent.com/yhuj79/Next-Blog/main/assets/1.png width=400>

### [pages/[email]/index.js](https://github.com/yhuj79/Next-Blog/wiki/Blog-Post)

Blog의 글 목록을 [PostList](https://github.com/yhuj79/Next-Blog/blob/main/client/src/components/PostList.js) 컴포넌트 반복해서 출력

### Server-Side-Rendering

```javascript
export async function getServerSideProps(context) {
  const user = await prisma.user.findMany({
    where: {
      email: `${context.params.email}@gmail.com`,
    },
  });

  const post = await prisma.post.findMany({
    where: {
      email: `${context.params.email}@gmail.com`,
    },
  });

  function sortDate(list) {
    const sorted_list = list
      .sort(function (a, b) {
        return new Date(a.date).getTime() - new Date(b.date).getTime();
      })
      .reverse();
    return sorted_list;
  }

  if (user.length > 0) {
    const email = context.params.email;
    const postAll = sortDate(JSON.parse(JSON.stringify(post)));
    return {
      props: { postAll, email },
    };
  } else {
    return {
      notFound: true,
    };
  }
}
```

