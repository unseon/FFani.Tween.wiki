1. Create New Scene

2. Create Sphere

  GameObject > 3D Object > Sphere

3. Make Button UI

  GameObject > UI > Button

4. Create Empty Object and name it "Main"

5. Create new C# script and name it "BasicTransform"

6. Open the BasicTransform script and add code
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
7. Add BasicTransform to Main

8. Bind OnClick() of the Button to BasicTransform.OnMoveSphere of Main

9. Play

![Play](basic_transform01.gif)

10. Add Other 2 buttons "Rotate Cube", "Fade Button"

11. Add a cube "Cube" and a button "Button"

12. Add Button Handler in the BasicTransform script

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

13. Play
![Play](basic_transform02.gif)