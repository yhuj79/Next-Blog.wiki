<img align=top src=https://raw.githubusercontent.com/yhuj79/Next-Blog/main/assets/2.png width=500>

### [pages/[email]/index.js](https://github.com/yhuj79/Next-Blog/blob/main/client/pages/%5Bemail%5D/index.js)

Blog의 글 목록 페이지 ([PostList](https://github.com/yhuj79/Next-Blog/blob/main/client/src/components/PostList.js))

session의 user와 blog의 user가 일치하면 [글을 수정, 삭제 할 수 있는 컴포넌트](https://github.com/yhuj79/Next-Blog/blob/main/client/src/components/Edit.js)가 나타남

### [Server-Side-Rendering](https://nextjs.org/docs/basic-features/data-fetching/get-server-side-props)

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

getServerSideProps를 통해 데이터 출력

먼저 접속한 블로그가 데이터에 존재하는 user인지 확인<br>
존재하지 않으면 notFound return<br>
존재할 경우 해당 user의 post를 return<br>
sortDate로 post를 최신순으로 정렬