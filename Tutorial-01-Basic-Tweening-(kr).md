1. 새 Scene을 생성한다.

2. Sphere 오브젝트를 하나 생성한다.

  GameObject > 3D Object > Sphere

3. Button을 하나 생성한다.

  GameObject > UI > Button

4. Empty Object를 생성하고 이름을 "Main"으로 한다.

5. C# 스크립트를 생성하고 이름을 "BasicTransform"으로 한다.

6. BasicTransform 스크립트를 에디터에서 열어서 내용을 아래와 같이 한다.
    ```C#
	using UnityEngine;
	using System.Collections;

	public class BasicTransform : MonoBehaviour {

		public void OnMoveSphere() {
			FFani.Tween(
				target: GameObject.Find("Sphere").GetComponent<Transform>(),
				propertyName: "position.x",
				to: 10.0f,
				easingCurve: FFaniEasing.InOutQuad
			).Start();
		}
	}
```
7. BasicTransform을 Main에 추가한다.

8. 버튼의 OnClick을 Main에 있는 BasicTransform의 메소드 OnMoveSphere에 연결시킨다.

9. 플레이

![Play](basic_transform01.gif)

10. 버튼 두 개를 추가 생성한다. 이름은 "Rotate Cube", "Fade Button".

11. 큐브 하나와 버튼 하나를 더 생성한다. 이름은 "Cube", "Button"

12. BasicTransform 스크립트에서 "Rotate Cube", "Fade Button" 버튼용 핸들러를 작성한 후 연결시킨다.

    ```C#
	    public void OnRotateCube() {
			FFani.Tween(
				target: GameObject.Find("Cube").GetComponent<Transform>(),
				propertyName: "localRotation.eulerAngles.y",
				to: 360.0f,
				easingCurve: FFaniEasing.InOutQuad
			).Start();
		}

		public void OnFadeButton() {
			FFani.Tween(
				target: GameObject.Find("Button").GetComponent<Image>(),
				propertyName: "color.a",
				to: 0.0f,
				easingCurve: FFaniEasing.InOutQuad
			).Start();
		}
    ```

13. 플레이
![Play](basic_transform02.gif)