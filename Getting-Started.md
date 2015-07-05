1. Unity에서 새 Scene을 작성한다.
2. FFani.Mation을 임포트한다.
3. 새 큐브를 하나 생성한다. Position을 0, 0, 0으로 한다.
4. 새 스크립트 C#을 작성한다. 이름은 HelloFFani.cs로 한다.
5. void Start()함수에 아래와 같이 코드를 넣는다.

`    // Use this for initialization`
    `void Start () {`
        `FFani.Mation (`
            `target: transform,`
            `propertyName: "px",`
            `to: 5.0f,`
            `duration: 2`
        `).Start ();`
    `}`

