集合层次结构中的根接口。一个集合表示一组对象，称为其元素。一些集合允许重复的元素，而另一些则不允许一些被命令和其他无序。 JDK不提供这个接口的任何直接实现：它提供了更多特定子接口的实现，比如Set和List。这个接口通常用于传递集合，并在需要最大化普遍性时对其进行操作。

所有通用的Collection实现类（通常通过其一个子接口间接地实现Collection）应该提供两个“标准”构造函数：一个void（无参数）构造函数，它创建一个空集合，以及一个具有单类型参数的构造函数集合，它创建一个与它的参数具有相同元素的新集合。实际上，后者的构造函数允许用户复制任何集合，生成所需实现类型的等效集合。没有办法执行这个约定（因为接口不能包含构造函数），但是Java平台库中的所有通用Collection实现都符合。

Implementation Requirements:

    The default method implementations (inherited or otherwise) do not apply any synchronization protocol. If a Collection implementation has a specific synchronization protocol, then it must override default implementations to apply that protocol.