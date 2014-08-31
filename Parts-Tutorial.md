Not every ```CupCakeMuffin``` has basic tasks to do, some of them might need to be split in smaller separate parts that work together. Parts are there for this exact purpose. Instead of having to use multiple classes where the process of accessing the CupCake API is complicated, you can use CupCakeMuffinPart. CupCakeMuffinParts are activated by a ```CupCakeMuffin``` or another ```CupCakeMuffinPart```.
They require a ```TProtocol``` class or interface, this can be your main class or any other object and is provided by the creator of the ```CupCakeMuffinPart```. This object will then be stored in the ```CupCakeMuffinPart.Host``` property.

To create a part, inherit from ```CupCakeMuffinPart<TProtocol>``` instead of the base class ```CupCakeMuffin```. As the type parameter  ```TProtocol ```, you can use your main  ```CupCakeMuffin``` class (e.g. ```CupCakeMuffinPart<MyBot>```). Everything else will be the same as working with normal  ```CupCakeMuffin``` classes.

Parts are not initialized by CupCake automatically and must be "Enabled" by another class. This class can be a  ```CupCakeMuffin``` or even another  ```CupCakeMuffinPart```.

The following syntax can be used for this purpose:
```csharp
CupCakeMuffin.EnablePart<TPart, TProtocol>(TProtocol host);
```

Because in the following example the the class calling ```EnablePart<,>(TProtocol host)``` is used as the ```TProtocol```, you can omit the host parameter. CupCake will try to cast ```this``` to the given ```TProtocol``` class.
```csharp
// These are equivalent
MyBotPart part1 = this.EnablePart<MyBotPart, MyBot>(this);
MyBotPart part2 = this.EnablePart<MyBotPart, MyBot>();
```

If you want to avoid having to specify ```TProtocol``` every time you enable a part, change your main class so it inherits from ```CupCakeMuffin<TProtocol>```. 

```csharp
public class MyBot : CupCakeMuffin<MyBot>
```
Now you can omit the second type parameter for ```EnablePart```.

```csharp
// These are equivalent as well
MyBotPart part1 = this.EnablePart<MyBotPart>(this);
MyBotPart part2 = this.EnablePart<MyBotPart>();
```