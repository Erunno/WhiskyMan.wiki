If you need to display some validation messages near to validated input use angular component `app-bottle-description-edit`.

### requirements
You have to use the reactive way of implementing forms since one of the required parameters is `FormGroup`.

### parameters
Names are chosen so that they could be read fluently when used.
``` typescript
<app-validation-message for="address.street" [in]="form" [with]="errorMessages"></app-validation-message>
```

#### required
``` typescript
@Input() public in: FormGroup;
@Input() public for: string;
```
`for` is FormControl accessor in `in` which is also provided as a parameter.

*Bare in mind that accessor is dependent on nested FormGroups so it can have a format like this: 'userData.username'*

#### optional
``` typescript
@Input() public with: ValidationMessageDictionary;
```
With this parameter, you can customize your validation messages.

`with` has the type `ValidationMessageDictionary` which is a dictionary with string keys (keys in FormConstrol.error dictionary - see [angular form validations](https://angular.io/guide/form-validation)) and value can be either string (validation message itself - it is not element-specific) or another dictionary (where keys are names of inputs (like *username*) - not accessors ---> last bit of `for` is taken)

note: if you decide to use a more complex version (element-specific dictionary) you can use special key `__default__`. Its value will be used if an element name is not in your dictionary.

note: There are some default values, so you don't have to create `ValidationMessageDictionary` (see object defaultMessages in [implementation](https://github.com/Erunno/WhiskyMan/blob/%232-add_description/WhiskyMan.Angular/src/app/areas/x_shared/components/validation-message/validation-message.component.ts))

``` typescript
export type ElementSpecificMessageDictionary = { [s: string]: string }
export type ValidationMessageDictionary = { [s: string]: string | ElementSpecificMessageDictionary }
```

### example

#### html template
``` html
<form [formGroup]="profileForm">

  <label>Username</label>
  <input type="text" formControlName="username">
  <app-validation-message for="username" [in]="form" [with]="errorMessages"></app-validation-message>

  <div formGroupName="address">

    <label>Street</label>
    <input type="text" formControlName="street">
    <app-validation-message for="address.street" [in]="form" [with]="errorMessages"></app-validation-message>

    <label>Zip</label>
    <input type="number" formControlName="zip">
    <app-validation-message for="address.zip" [in]="form" [with]="errorMessages"></app-validation-message>

    <label>Number</label>
    <input type="number" formControlName="number">
    <app-validation-message for="address.number" [in]="form" [with]="errorMessages"></app-validation-message>

  </div>
</form>
```
#### codebehind
Form definition

``` typescript
profileForm = new FormGroup({
  username: new FormControl('', Validators.required),
  address: new FormGroup({
    street: new FormControl('', Validators.required),
    zip: new FormControl('', [Validators.required, Validators.max(1000000)]),
    number: new FormControl('', [Validators.required, Validators.max(1000)])
  })
});
```

error messages
``` typescript
errorMessages = {
  'required': {
     'street': 'street is required field',
     '__default__': 'field is required'
   },
   'max': 'value is too big'
}
```


