If you need a loafing spinner which is drowned over all elements then use service `OverlayingSpinnerService`.

It provides very simple API - service has two methods which are used to show or hide spinner and two properties.

### methods

``` typescript
public showSpinner(topPercent?: number): void;
public hideSpiner(): void;
```

The first method has a parameter which determines the `y` position of the spinner in percents. (If not specified `50%` is used)

### properties

``` typescript
public get spinnerIsShown(): boolean;
public get topPercent(): number ;
```

### Note
The spinner will be removed from DOM if URL changes.

