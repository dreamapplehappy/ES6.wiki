+ Map是一种键值对集合。
+ Map的键实际上是跟内存地址绑定的，只要内存地址不一样，就视为两个键。
+ 虽然NaN不严格相等于自身，但Map将其视为同一个键。
+ 实例属性和方法
  - size属性 返回Map结构成员的总数
  - set(key, value)方法 set方法设置key所对应的键值，然后返回整个Map结构。如果key已经有值，则键值会被更新，否则就新生成该键。set方法返回的是Map本身，因此可以采用链式写法。
  - get(key)方法 get方法读取key对应的键值，如果找不到key，返回undefined。
  - has(key)方法 has方法返回一个布尔值，表示某个键是否在Map数据结构中。
  - delete(key)方法 delete方法删除某个键，返回true。如果删除失败，返回false。
  - clear()方法 clear方法清除所有成员，没有返回值。
+ 实例的遍历方法
  - 和Set结构的一样