### First Step. 기본 이동
#### 순서
1. Unity에서 새 Scene을 작성한다.
2. FFani.Mation을 임포트한다.
3. 새 큐브를 하나 생성한다. Position을 0, 0, 0으로 한다.
4. 새 스크립트 C#을 작성한다. 이름은 HelloFFani.cs로 한다.
5. void Start()함수에 아래와 같이 코드를 넣는다.
```
	// Use this for initialization
	void Start () {
		FFani.Mation (
			target: transform,
			propertyName: "position.x",
			to: 5.0f,
			duration: 2
		).Start ();
	}
```
6. HelloFFani.cs를 큐브의 컴포넌트에 붙인다.
7. Play를 실행시키면 큐브가 이동하고 있는 것을 볼 수 있다.
8. 만약 다른 오브젝트의 컴포넌트를 애니메이션 시키고 싶을 때에는 FFani.Mation의 target에 다른 오브젝트의 컴포넌트를 넣으면 된다.
```
		FFani.Mation (
			target: GameObject.Find("OtherObject").transform,

```

#### 코드 설명
```
		// FFaniMation 클래스의 인스턴스를 생성한다.
		FFani.Mation (
			// target: 대상 컴포넌트를 지정한다.
			target: transform,
			// property: 컴포넌트의 멤버를 지정한다.
			propertyName: "position.x",
			// to: 애니메이션 될 지점을 설정한다.
			to: 5.0f,
			// duration: 애니메이션 플레이 시간(초)을 설정한다.
			duration: 2
		// FFaniMation.Start() 메서드로 애니메이션을 실행한다. 
		).Start ();
```

#### iTween과의 차이점
만약 GameObject.Transform만을 애니메이션 시킨다면 iTween쪽이 보다 깔끔하게 작성할 수 있다.
- FFani.Mation의 경우 대상 컴포넌트를 명확히 지정해 주어야 한다.
- 대상 프로퍼티 이름을 명확히 지정해 주어야 한다.