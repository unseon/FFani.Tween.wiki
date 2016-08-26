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