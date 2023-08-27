A ControlValueAccessor acts as a bridge between the Angular forms API and a native element in the DOM.

This interface defines 4 methods:
```
writeValue(value: T | null): void
registerOnChange(onChange: (value: T | null) => void): void
registerOnTouched(onTouched: () => void)
setDisabledState(isDisabled: boolean): void
```

registerOnChange receives a callback function that you need to call when the value changes. Similarly, registerOnTouched receives a callback function that you need to call when the input is touched.
```
private _onChange = (value: Date | null) => undefined;
public registerOnChange(fn: (value: Date | null) => void): void {
  this._onChange = fn;
}

private _onTouched = () => undefined;
public registerOnTouched(fn: () => void): void {
  this._onTouched = fn;
}


this._onChange(value);
    this._onTouched();
```
