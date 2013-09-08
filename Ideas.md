Parsers should be non-destructive unless there is an explicit instruction to change something, for example 1+1 should not be replaced
by the number 2, but rather should be converted to an Expression object representing the expression "1+1".

Certain objects should implement a Bindable interface, which looks like this:

```java
public interface Bindable<Against extends Bindable> {
    public Map<Variable, Against> bind(Against against);
}
```