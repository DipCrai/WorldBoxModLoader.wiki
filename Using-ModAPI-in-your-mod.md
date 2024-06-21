#### ModAPI.LoadTexture(string fullPath, FilterMode filterMode = FilterMode.Point)
```cs
using UnityEngine;
using WorldBoxModLoader.ModAPI;

namespace SampleMod
{
    public class Mod
    {
        public static void Main()
        {
            GameObject sampleObject = new GameObject("SampleObject");
            SpriteRenderer spriteRenderer = sampleObject.AddComponent<SpriteRenderer>();
            Texture2D texture = Utils.LoadTexture("texture.png");
            spriteRenderer.material.SetTexture("_NORMALMAP", texture);
        }
    }
}
```
----
#### ModAPI.LoadSprite(string fullPath, FilterMode filterMode = FilterMode.Point, int pixelsPerUnit = 20)
```cs
using UnityEngine;
using WorldBoxModLoader.ModAPI;

namespace SampleMod
{
    public class Mod
    {
        public static void Main()
        {
            GameObject sampleObject = new GameObject("SampleObject");
            SpriteRenderer spriteRenderer = sampleObject.AddComponent<SpriteRenderer>();
            spriteRenderer.sprite = Utils.LoadSprite("sprite.png");
        }
    }
}
```
----
#### ModAPI.LoadSound(string fullPath)
```cs
using UnityEngine;
using WorldBoxModLoader.ModAPI;

namespace SampleMod
{
    public class Mod
    {
        public static void Main()
        {
            GameObject sampleObject = new GameObject("SampleObject");
            AudioSource audioSource = sampleObject.AddComponent<AudioSource>();
            audioSource.clip = Utils.LoadSound("sound.mp3");
        }
    }
}
```
----
#### ModAPI.CreateSimplePowerButton([NotNull] string buttonName, UnityAction buttonAction, Sprite buttonIcon)
#### ModAPI.GetTab(string tabName)
#### ModAPI.AddButtonToTab(PowerButton button, PowersTab tab, Vector2 position)
```cs
using UnityEngine;
using WorldBoxModLoader.ModAPI;

namespace SampleMod
{
    public class Mod
    {
        public static void Main()
        {
            GameObject sampleObject = new GameObject("SampleObject");
            SampleComponent sampleComponent = sampleObject.AddComponent<SampleComponent>();

            PowerButton powerButton = Utils.CreateSimplePowerButton("Multiplayer menu", sampleComponent.Toggle, Utils.LoadSprite("icon.png"));
            PowersTab powersTab = Utils.GetTab("Tab_Main");
            Utils.AddButtonToTab(powerButton, powersTab, Vector2.zero);
        }
    }
    public class SampleComponent : MonoBehaviour
    {
        public void Toggle()
        {
            gameObject.active = !gameObject.active;
        }
    }
}
```