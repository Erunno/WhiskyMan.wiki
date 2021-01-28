If you want to add a new Role to the application => register it as constant in class [Roles](https://github.com/Erunno/WhiskyMan/blob/master/WhiskyMan.Backend/WhiskyMan.Entities/Auth/RolesEnum.cs).

If you want to add Role to the attribute => use the constant in mentioned class (do not use magic strings).

If you want to add more roles to the attribute => use custom attribute [AuthorizeRolesAttribute](https://github.com/Erunno/WhiskyMan/blob/master/WhiskyMan.Backend/WhiskyMan.BussinesLogic/Authentication/AuthorizeRolesAttribute.cs)

```c#
public class MyController : Controller
{
    [AuthorizeRoles(Role.Administrator, Role.Assistant)]
    public ActionResult AdminOrAssistant()
    {                       
        return View();
    }
}
```

***

**DO NOT** place any other fields to the `Roles` class since [this](https://github.com/Erunno/WhiskyMan/blob/master/WhiskyMan.Backend/WhiskyMan.Repositories/DatabaseStartup/UpdateRolesOperation.cs) operation is run before REST API is started (it uses reflection to figure out which roles are newly added)


