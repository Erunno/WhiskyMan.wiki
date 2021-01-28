If you want to add a new Role to the application => register it as constant in class [Roles](https://github.com/Erunno/WhiskyMan/blob/master/WhiskyMan.Backend/WhiskyMan.Entities/Auth/RolesEnum.cs).

If you want to add Role to the attribute => use constant in mentioned class (do not use magic strings).

If you want to add more roles to the attribute => use custom attribute [AuthorizeRolesAttribute](https://github.com/Erunno/WhiskyMan/blob/master/WhiskyMan.Backend/WhiskyMan.BussinesLogic/Authentication/AuthorizeRolesAttribute.cs)

```c#
```