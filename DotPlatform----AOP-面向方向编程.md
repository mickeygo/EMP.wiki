**AOP 技术**  
AOP（Aspect-Oriented Programming，面向方面编程），利用一种称为“横切”的技术，剖解开封装的对象内部，并将那些影响了多个类的公共行为封装到一个可重用模块，并将其名为“Aspect”，即方面。所谓“方面”，简单地说，就是将那些与业务无关，却为业务模块所共同调用的逻辑或责任封装起来，便于减少系统的重复代码，降低模块间的耦合度，并有利于未来的可操作性和可维护性。

**DotPlatform 中 AOP**  
DotPlatform 中使用 Autofac 结合 Castle DynamicProxy2 来实现 AOP 功能。