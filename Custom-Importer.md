Simple Custom Importer, Reading the Tile Property `AddComp` and Adding an Component with the name given by this property.

```
[Tiled2Unity.CustomTiledImporter]
class CustomImporterAddComponent : Tiled2Unity.ICustomTiledImporter
{
    public void HandleCustomProperties(UnityEngine.GameObject gameObject,
        IDictionary<string, string> props)
    {
        // Simply add a component to our GameObject
        if (props.ContainsKey("AddComp"))
        {
            gameObject.AddComponent(props["AddComp"]);
        }
    }
 
    public void CustomizePrefab(GameObject prefab)
    {
        // Do nothing
    }
}
```