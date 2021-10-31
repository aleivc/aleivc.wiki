## 对象，函数，构造函数
函数其实是对象的一种，任何函数都可以作为构造函数，但是并不能将任意函数都叫做构造函数，只有当一个函数通过new关键字调用的时候才可以成为构造函数.

```javascript
var Parent = function() {}
// 定义一个函数，它只是普通函数

var p1 = new Parent();
// 此时 Parent 不再是普通函数，它现在是构造函数，因为通过new 关键字调用了它。
```

## __proto__, constructor, prototype
__proto__, constructor 是对象所独有的;
prototype属性是函数所独有的.

prototype 设计之初就是为了实现继承， 让 由特定函数创建的所有实例共享属性和方法，
也就是说让某一个构造函数实例化的所有对象都可以找到公共的方法和属性，
有了 prototype, 就不需要为每一个实例创建重复的属性和方法，那些不需要共享的才创建在构造函数中。

### p1 如何知道他的构造函数的原型对象上有某个方法呢？ 
__proto__ 属性是对象独有的，它的含义是告诉我们一个对象的原型对象是谁，也就是是prototype是谁
prototype 属性是函数所独有的，它可以存储该构造函数产生的实例可以调用的公共方法和属性.

所以 p1 -> __proto__ -> Parent() -> Parent().prototype -> __proto__ -> Object.prototype
p1 是个对象，它是通过Parent() 构造出来的， p1的__proto__ 指向Parent().parototype, Parent()是个函数，它有一个原型对象叫做 Parent().prototype, p1 不但可以调用自定义在
Parent()上的属性和方法，还可一调用Parent().prototype上的公共属性和方法，

现在， Parent().prototype也是个对象，对象有独有的__proto__属性.
而 Parent().prototype通过 __proto__指向 Object.prototype.

### undefined 是怎么回事? 
p1调用方法或属性的过程，
1. 先在p1对象本身寻找
2. 没有找到则通过p1.__proto__在Parent().prototype上找,
3. 还没有找到则通过 Parent().prototype.__proto__在Object.prototype上找,
4. 还没有找到就返回undefined, 因为 Object.prototype.__proto__ == null;