## How to customise style of native elements on the native message:
1. Override the `setAttributes(NativeMessageAttrs attrs)` method
2. Get the element for which style has to be modified "getAcceptAll()"
3. Set the desired attribute  i.e. `getAcceptAll().button.setBackgroundColor(Color.GRAY);`

```java
  @Override
  public void setAttributes(NativeMessageAttrs attrs){
    // This will ensure all attributes are correctly set.
    super.setAttributes(attrs);

    // Overwrite any layout after calling super.setAttributes
    getAcceptAll().button.setBackgroundColor(Color.GRAY);
  }
```