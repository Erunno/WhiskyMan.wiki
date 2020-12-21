All test classes which test mapping have to inherit from class `MappingTest`. This class provides three overloads of one method. In test class use following indenting and naming convention if possible: 

```c#
[Test]
public void User_ForAuthModel()
    => TestMapping<User, UserForAuthModel>(
        input: GetUserEntityWithNoCollections(),
        expected: GetUserForAuthModel(),
                
        // don't check following properties
        nameof(UserForAuthModel.PasswordHash),
        nameof(UserForAuthModel.PasswordSalt)
        );
```

### Naming convention
Name of the test method has to be in format of `<name of source class>_<name of destination class>`

### Code
Don't create an instance of a tested class in the method itself - write a private factory method and name it as 
``` c#
Get<name_of_created_class>
```
``` c# 
`Get<name_of_created_class><special_properties_of_instance>`.
```

**!!!!** Always use explicit type parameters as it is very easy to make a typo. *(Type inference can be sometimes very harmful)*

