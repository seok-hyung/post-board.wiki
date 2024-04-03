```js
const handler = async (req: any, res: any) => {
  if (req.method === 'POST') {
    const db = (await connectDB).db('board');
    await db.collection('post').deleteOne(req.body);

    // res.status(200).redirect('/list'); // 문제의 코드
    res.status(200).json({ message: 'Post successfully deleted' });
  }
};
export default handler;
```

개발에서 클라이언트와 서버 간의 통신은 주로 HTTP 요청과 응답을 통해 이루어집니다. **클라이언트(웹 브라우저에서 실행되는 JavaScript)가 서버에 데이터를 요청하면, 서버는 그에 대한 응답을 보냅니다. 이 응답의 형태는 클라이언트가 요청할 때 기대하는 형태와 일치해야 합니다.**

문제의 상황에서 클라이언트는 서버로부터 JSON 형태의 응답을 기대하고 있었습니다. JSON은 웹 API 통신에서 데이터를 주고받는 데 널리 사용되는 포맷입니다. 예를 들어, 클라이언트는 다음과 같은 형태의 JSON 응답을 기대할 수 있습니다


```js
// json
{
  "message": "성공적으로 처리되었습니다."
}

```
**그런데 서버 코드에서는 res.status(200).redirect('/list');를 사용해 클라이언트로 하여금 다른 URL로 리디렉션하도록 응답을 보내고 있었습니다.** 이는 서버가 클라이언트의 요청을 받고, 그에 대한 대신 클라이언트를 새로운 주소로 보내라는 지시를 내리는 것입니다. 이 경우 서버는 HTML 페이지를 가리키는 URL로 리디렉션하는 응답을 보냅니다.

**문제는 클라이언트 측 코드가 이 리디렉션 응답을 받았을 때, 이를 JSON으로 해석하려고 시도한다는 점입니다.** fetch 함수를 사용하여 서버에 요청을 보낸 후, 응답을 받아 .json() 메소드를 호출하여 이 응답을 JSON으로 파싱하려고 합니다. 그런데, 실제로 받은 응답은 리디렉션을 위한 HTTP 응답이며, 이는 JSON 형태가 아닙니다. 대신, 클라이언트가 리디렉션될 새로운 페이지의 HTML을 가리키고 있습니다. 클라이언트가 이 HTML 문서를 JSON으로 오인하여 파싱하려고 할 때, **Unexpected token '<', "<!DOCTYPE "... is not valid JSON**와 같은 오류가 발생합니다. 이 오류 메시지는 HTML 문서가 JSON 형식이 아니라는 것을 의미합니다.

따라서, 서버가 클라이언트의 요청에 대해 JSON이 아닌 HTML 형태의 리디렉션 응답을 보내는 것이 문제의 원인입니다. 클라이언트는 JSON 응답을 기대하고 있었으나, 서버는 그 기대와 다르게 행동했기 때문입니다. 해결 방법으로는 서버가 클라이언트의 기대에 맞는 JSON 형태의 응답을 보내야 합니다.
