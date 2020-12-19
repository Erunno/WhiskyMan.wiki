If you want to alert user then use `OverlyingAlertService`.

### data

``` typescript
enum AlertType {
  Error,
  Warning,
  Succes
}
```

``` typescript
interface Alert {
  type: AlertType;
  message: string;
  surviveToNextPage?: boolean
}
````

Field `surviveToNextPage` is optional and it determines whether alert survives navigating to another page.

### methods

``` typescript
public addAlert(alert: Alert);
```

### properties

``` typescript
public get activeAlerts(): Alert[];
```
