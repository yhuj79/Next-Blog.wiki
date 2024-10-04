<img align=top src=https://github.com/user-attachments/assets/a33aadb7-e45b-4a4f-9290-e500d9f0399f width=500>

### [components/Quill,.js](https://github.com/yhuj79/Next-Blog/blob/main/client/src/components/Quill.js)

블로그의 새 글 작성, 글 수정을 담당

수정의 경우 existingContents props를 받아 input에 삽입

### [Dynamic Import](https://nextjs.org/docs/advanced-features/dynamic-import)

에디터는 모두 브라우저의 객체를 참조하기 때문에 Next.js에서 Quill은 SSR을 끄고 사용해야 한다.

```javascript
const ReactQuill = dynamic(
  async () => {
    const { default: RQ } = await import("react-quill");
    return ({ forwardedRef, ...props }) => <RQ ref={forwardedRef} {...props} />;
  },
  {
    ssr: false,
  }
);
```

참조 : https://velog.io/@kip/ssr%EC%8B%9C-%EC%97%90%EB%94%94%ED%84%B0-%EC%A0%81%EC%9A%A9dynamic

### ImageHandler

```javascript
  const imageHandler = () => {
    const input = document.createElement("input");
    input.setAttribute("type", "file");
    input.setAttribute("accept", "image/*");
    input.click();

    input.addEventListener("change", async () => {
      const editor = quillRef.current.getEditor();
      const file = input.files[0];
      const range = editor.getSelection(true);
      setLoadQuill(true);

      try {
        const storageRef = ref(
          storage,
          `user/${sliceEmail}/contents/${Date.now()}`
        );
        await uploadBytes(storageRef, file).then((snapshot) => {
          getDownloadURL(snapshot.ref).then((url) => {
            editor.insertEmbed(range.index, "image", url);
            editor.setSelection(range.index + 1);
            setLoadQuill(false);
          });
        });
      } catch (error) {
        setLoadQuill(false);
        console.log(error);
      }
    });
  };
```

Quill에 이미지를 넣으면 base64 형식으로 에디터에 저장이 되는데, 문자열이 너무 길어서 서버에 저장이 되지 않는 이슈가 있음

따라서 이런 방식을 사용하지 않고 이미지 업로드 시 firebase storage에 파일을 저장하고 그 이미지 주소를 에디터에 삽입

참조 : [React-Quill Editor 이미지 처리하기 (Firebase Storage)](https://yhuj79.github.io/React/230214)