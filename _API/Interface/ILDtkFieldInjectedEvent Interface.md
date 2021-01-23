### `ILDtkFieldInjectedEvent` Interface
An interface that contracts a function to fire after an entity's fields is finished injection. 
Use this for immediately reacting to the values being provided to an instantiated entity.
``` 
public void OnLDtkFieldsInjected()
{
    //Initialization code for LDtk fields...
}
```
The order of execution is as follows:  
`Awake`, `OnEnable`, `OnLDtkFieldsInjected`, `Start`  
**` LDtkInjectableFieldAttribute` does not require an implementation of this interface to work. `ILDtkInjectedFieldEvent` is optional when needed.**  
<br/>