<http://blog.csdn.net/luweifeng1983/article/details/3600876>，非常全面的java总结。

#### 
```java
public class Employee {
    private static int nextId;

    private String name;
    static {
        nextId = 0;
    }

    {
        nextId++;
    }

    public Employee() {
        this.name = "Employee #" + nextId;
    }

    public static void main(String[] args){

        Employee e = new Employee();
        System.out.println(e.name);

        Employee e2 = new Employee();
        System.out.println(e2.name);

    }
}
```
