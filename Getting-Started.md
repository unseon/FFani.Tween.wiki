### Step 1. 기본 이동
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
			duration: 2.0f
		// FFaniMation.Start() 메서드로 애니메이션을 실행한다. 
		).Start ();
```

#### iTween과의 차이점
- FFani.Mation의 경우 대상 컴포넌트를 명확히 지정해 주어야 한다.
- 대상 프로퍼티 이름을 명확히 지정해 주어야 한다.
만약 GameObject.Transform만을 애니메이션 시킨다면 iTween쪽이 보다 깔끔하게 작성할 수 있다.  그러나 대상을 위와같이 명확히 함으로써 Component의 타입에 관계없이 public property에 접근이 가능하다. 위와 같은 문제점을 보완하기 위해 축약형을 도입하였다. 

### Step 2. propertyName 지정시 축약형을 이용
오브젝트를 x, y, z 축 기준으로 회전하려면 아래와 같이 한다.

```
FFani.Mation (
    target: transform,
    propertyName: "localRotation.eulerAngles.y",
    to: 360.0f,
    duration: 2.0f
).Start ();
```
Transform.localRotation이 Quaternion형이기 때문에 eulerAngles를 이용하여 축 방향 회전을 시켜야 한다.
단순히 회전 하나 시키는 데에 이런 식으로 변수를 지정하면 매우 귀찮기 때문에 Transform에 한해서 축약형을 제공한다.

```
FFani.Mation (
    target: transform,
    // "localRotation.eulerAngles.y"의 축약형
    propertyName: "lry",
    to: 360.0f,
    duration: 2.0f
).Start ();
```

이외에도 다음과 같은 축약형을 제공한다.
```
	public static Dictionary<string, string> transformShortName = new Dictionary<string, string> {
		{"lpos", "localPosition"},
		{"lpx", "localPosition.x"},
		{"lpy", "localPosition.y"},
		{"lpz", "localPosition.z"},
		{"lrot", "localRotation.eulerAngles"},
		{"lrx", "localRotation.eulerAngles.x"},
		{"lry", "localRotation.eulerAngles.y"},
		{"lrz", "localRotation.eulerAngles.z"},
		{"lscl", "localScale"},
		{"lsx", "localScale.x"},
		{"lsy", "localScale.y"},
		{"lsz", "localScale.z"},
		{"wpos", "position"},
		{"wpx", "position.x"},
		{"wpy", "position.y"},
		{"wpz", "position.z"},
		{"wrot", "rotation.eulerAngles"},
		{"wrx", "rotation.eulerAngles.x"},
		{"wry", "rotation.eulerAngles.y"},
		{"wrz", "rotation.eulerAngles.z"},
		{"pos", "position"},
		{"px", "position.x"},
		{"py", "position.y"},
		{"pz", "position.z"},
		{"rot", "rotation.eulerAngles"},
		{"rx", "rotation.eulerAngles.x"},
		{"ry", "rotation.eulerAngles.y"},
		{"rz", "rotation.eulerAngles.z"},
	};
```

### Step 3. 그룹 애니메이션
#### 1. FFani.Serial
두 개 이상의 FFaniMation을 순차적으로 플레이시킬 경우에는 FFani.Serial을 이용한다.
```
		FFani.Serial (
			// 2초동안 회전
			FFani.Mation (
				target: transform,
				propertyName: "lry",
				to: 360.0f,
				duration: 2.0f
			),
			// 회전 후 이동
			FFani.Mation (
				target: transform,
				propertyName: "px",
				to: 5.0f,
				duration: 2.0f
			)
		).Start ();
```
iTween의 경우 순차 애니메이션 기능이 없기 때문에 일일히 delay를 통해 시간차를 두고 실행하도록 설정해야 하나, FFani.Serial의 경우 단순히 애니메이션을 나열하는 것으로 순차 실행이 가능하다.

#### 2. FFani.Parallel
만약 두 개 이상의 애니메이션을 동시에 실행시키려면 FFani.Parallel을 이용한다.
```
		FFani.Parallel (
			// 2초동안 회전
			FFani.Mation (
				target: transform,
				propertyName: "lry",
				to: 360.0f,
				duration: 2.0f
			),
			// 회전하면서 동시에 이동
			FFani.Mation (
				target: transform,
				propertyName: "px",
				to: 5.0f,
				duration: 2.0f
			)
		).Start ();
```

물론 FFani.Parallel안에 FFani.Serial을 넣거나 그 반대도 가능하다.

주의!! 그룹 애니메이션 안에 있는 애니메이션은 Start를 직접 실행하지 않도록 할 것.

### Step 4. from, to
FFani.Mation안에서 from, to를 지정하거나 생략이 가능하다.
```
		FFani.Mation (
			target: transform,
			propertyName: "px",
			from: -5.0f,
			to: 5.0f,
			duration: 2.0f
		).Start ();
```
- from, to 둘 다 지정할 경우: from 값에서 to 값으로 애니메이션 실행
- to만 지정할 경우: 현재 값에서 to 값으로 애니메이션 실행
- from만 지정할 경우: from 값에서 현재 값으로 애니메이션 실행

### Step 5. Easing 커브 설정
FFaniMation.easingCurve에서 설정한다.
```
		FFani.Mation (
			target: transform,
			propertyName: "px",
			to: 5.0f,
			delay: 2.0f,
			duration: 2.0f,
			// Easing 커브를 설정
			easingCurve: FFaniEasing.OutCubic
		).Start ();
``` 
Easing커브의 종류는 아래의 소스를 참조할 것
https://github.com/unseon/FFani.Mation/blob/master/ExampleProject/Assets/Scripts/FFaniMation/FFaniMation.cs
### Step 6. 딜레이
애니메이션을 딜레이 시키는 방법에는 두 가지가 있다.

#### 1. FFaniMation.delay
```
		FFani.Mation (
			target: transform,
			propertyName: "px",
			from: -5.0f,
			to: 5.0f,
			// 2초 후에 애니메이션이 실행됨
			delay: 2.0f,
			duration: 2.0f
		).Start ();
```
#### 2. FFani.Sleep
그룹 애니메이션 상에서 FFani.Sleep을 이용하면 보다 가독성 있게 코딩가능하다.
```
		FFani.Serial (
			FFani.Mation (
				target: transform,
				propertyName: "lry",
				to: 360.0f,
				duration: 2.0f
			),
			// 중간에 2초 쉬어줌
			FFani.Sleep(
				duration: 2.0f
			),
			FFani.Mation (
				target: transform,
				propertyName: "px",
				to: 5.0f,
				duration: 2.0f
			)
		).Start ();
```

### Step 7. 콜백
콜백 메커니즘에는 두 종류를 제공한다.
#### 1. Remind
FFaniMation.Remind를 이용하여 아래와 같이 람다를 등록한면 애니메이션 종료 후 람다가 실행된다.
```
		FFani.Mation (
			target: transform,
			propertyName: "px",
			from: -5.0f,
			to: 5.0f,
			delay: 2.0f,
			duration: 2.0f
		).Remind(
			()=> {
				Debug.Log ("Animation Finished!!");
			}
		).Start ();
```
만약 종료시 뿐만 아니라 시작시, 도중 정지시 콜백을 실행하고 싶다면 Remind 부분을 아래와 같이 작성한다.
```
		).Remind(
			onStarted:	()=> {
				Debug.Log ("Animation Started!!");
			},
			onStopped:	()=> {
				Debug.Log ("Animation Stopped!!");
			},
			onFinished:	()=> {
				Debug.Log ("Animation Finished!!");
			}
		).Start ();
```
#### 2. FFani.Action
FFani.Serial상에서 코딩의 가독성을 위해 제공된 함수
```
		FFani.Serial (
			FFani.Mation (
				target: transform,
				propertyName: "lry",
				to: 360.0f,
				duration: 2.0f
			),
			// 애니메이션 중간에 람다를 실행
			FFani.Action(
				()=>{
					Debug.Log ("FFani.Action!!!");
				}
			),
			FFani.Mation (
				target: transform,
				propertyName: "px",
				to: 5.0f,
				duration: 2.0f
			)
		).Start ();
```
### Step 8.  FFani.Prompt
만약 순차 애니메이션 도중 특정 프로퍼티를 애니메이션 없이 즉시 바꿀 경우 FFani.Promt를 이용하면 편리하다.
물론 위의 콜백 기능을 사용할 수도 있다.
```
		FFani.Serial (
			FFani.Mation (
				target: transform,
				propertyName: "lry",
				to: 360.0f,
				duration: 2.0f
			),
			// 애니메이션 없이 값을 즉시 바꿈
			FFani.Prompt(
				target: transform,
				propertyName: "py",
				to: 5.0f
			),
			FFani.Mation (
				target: transform,
				propertyName: "px",
				to: 5.0f,
				duration: 2.0f
			)
		).Start ();
```