+ Set的属性
  - Set.prototype.constructor 构造函数，默认就是Set函数
  - Set.prototype.size 返回Set示例的成员总数
+ Set实例的方法
  - 操作方法
    + add(value) 向Set里面添加 **返回Set结构本身**
    + delete(value) 从Set里面删除某个值 **返回Boolean值**
    + has(value) 判断Set里面是否含有某个值 **返回Boolean值**
    + clear() 清除所有成员，没有返回值
  - 遍历方法
    + keys 返回一个键名的遍历器 
    + values 返回一个键值的遍历器
    + entries 返回一个键值对的遍历器
    + forEach 使用回调函数遍历每一个成员