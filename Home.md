Welcome to the final-annotation wiki!

## Query

使用编程方式或注解方式快速构建查询条件。

如当需要构建以下查询条件时：

```sql
WHERE name = #{value} AND age BETWEEN #{min} AND #{max}
```

* 编码

```java
new Query().where(
	name.eq("name"),
    age.between(min,max)
);
```

* 注解

```java
public class MyQuery implements IQuery{
    @Equal
    private String name;
    @Between
    private BetweenValue<Integer> age;
    
    //setter and getter
    //...
}
```

更多请查看[Query](Query)。

