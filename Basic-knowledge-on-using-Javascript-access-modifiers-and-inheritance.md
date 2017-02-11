This topic aims to use an easy, simple and small scenario to briefly cover some [patterns](https://en.wikipedia.org/wiki/Software_design_pattern) illustrating Javascript [access modifiers](https://en.wikipedia.org/wiki/Access_modifiers) and [inheritance](https://en.wikipedia.org/wiki/Inheritance_(object-oriented_programming)).
[b]Bear in mind that those patterns can quickly become [url=https://en.wikipedia.org/wiki/Anti-pattern]antipatterns[/url] if they're used without at least thinking twice.[/b]
So you're assumed to have at least a basic knowledge on writing Javascript and have written at least several easy, simple and small js files which work without nontrivial bugs.
The focus of this topic corresponds to 'Remembering' in the new version of the [url=http://epltt.coe.uga.edu/index.php?title=Bloom%27s_Taxonomy]Bloom's Taxonomy[/url].

Please note that the following concepts will be used:
1. [url=https://en.wikipedia.org/wiki/Final_(Java)]Final[/url] - Functions/variables that can't be redefined after their initial definitions
2. Private - Functions/variables only accessible by the enclosed class/instance/function
3. Protected - Functions/variables only accessible by the enclosed class/instance and their subclasses/instances
4. Public - Functions/variables accessible from anywhere
5. [url=https://en.wikipedia.org/wiki/Static_(keyword)]Static[/url] - Functions/variables shared by all instances of the same class

On a side note: [b]Strictly speaking, it's nearly impossible to always ensure an object method will always remain private/protected, as advanced programmers can, after thoroughly comprehended the object's [url=https://en.wikipedia.org/wiki/Application_programming_interface]API[/url], reconstruct the whole object while preserving its external behaviors, even though its internal states will most likely be lost that way. However, it's such an unreasonably tedious task for nontrivial objects having nontrivial inheritance hierarchies that only truly trivial and/or valuable objects really worth such tremendous efforts.[/b] Therefore, let's just regard them as edge cases and move on.

With all these in mind, let's get started.

[b]Situation[/b]
Suppose we're to create a lockable container that can store a single object as the encapsulated contents and can lock itself to control its access.
This object's API consists of the following:
1. isLocked() - Check whether the lockable container is locked
2. lock() - Locks the lockable container
3. tryPutContents(contents) - Tries to put the contents to the lockable container
                                                   It'll succeed only if the lockable container's unlocked and empty, otherwise it'll show the reasons of failure
4. tryTakeContents - Tries to take the contents inside the lockable container
                                 If it succeeds, the lockable container will become empty
                                It'll succeed only if the lockable container's unlocked and not empty, otherwise it'll show the reasons of failure
5. tryUnlock(key) - Tries to unlock the lockable container
                                 It'll succeed only if the key's correct, otherwise it'll show the reasons of failure

Now the lockable container's easy, simple and small, but some users might fear that eventually an outsider can pass the correct key to unlock the lockable container, take its contents, put something malicious inside, and then lock it again. The only way to know the lockable container's compromised is to inspect its contents, which can itself lead to disastrous results.
So let's create a counted lockable container, which inherits from a lockable container, that counts the number of key mismatches, and permanently locks itself if the counter reaches a preset maximum.
This object has a new method in its API:
6. keyMismatchCount - Returns the number of key mismatches

Now the counted lockable container's noticeably safer, but it has a new problem - Given enough key mismatches, it won't be able to be unlocked anymore, even with the correct key.
So let's create a resettable counted lockable container, which inherits from a counted lockable container, that lets users to reset the key mismatch count.
This object has a new method in its API:
7. tryResetKeyMismatchCount - Tries to reset the key mismatch count to 0
                                                        It'll succeed only if the lockable container's unlocked, otherwise it'll show the reasons of failure

Now the resettable counted lockable container's also noticeably safer from being not being able to be unlocked even with the correct key, but some users might just want the reset to take place automatically whenever becomes unlocked.
So let's create a resetting counted lockable container, which inherits from a counted lockable container, that automatically resets the key mismatch count to 0 whenever it becomes unlocked.

With the context in place, the following patterns can finally come into play. All files implementing all these patterns, as well as their unit tests and integration tests, can be found in my [url=https://github.com/Double-X/Lockable-Container]Lockable-Container[/url] github.

[u][i][b]Wrapped Prototype[/b][/i][/u]
It's demonstrated by the following js files:
1. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/prototype/lockableContainerPrototype.js]lockableContainerPrototype.js[/url]
2. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/prototype/countedLockableContainerPrototype.js]countedLockableContainerPrototype.js[/url]
3. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/prototype/resettableCountedLockableContainerPrototype.js]resettableCountedLockableContainerPrototype.js[/url]
4. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/prototype/resettingCountedLockableContainerPrototype.js]resettingCountedLockableContainerPrototype.js[/url]

[b]This pattern simply declares the function in the global scope, and everything else, including its [url=https://en.wikipedia.org/wiki/Prototype-based_programming]prototype[/url], inside an [url=https://en.wikipedia.org/wiki/Immediately-invoked_function_expression]immediately-invoked function expression[/url].[/b]
Note that:
1. [b]Anything declared inside the anonymous function but not in the prototype's effectively private static final.[/b]
2. [b]This pattern can lead to some duplicated private static constants if it's better than making them instance variables.[/b]
3. [b]This pattern doesn't provide private instance variable nor protected function/variable.[/b]
4. [b]This pattern causes every subclass to choose its direct parent but not vice versa.[/b]

[b]This pattern also generally leads to extremely fast object creation codes using very little memory, and it's very [url=https://en.wikipedia.org/wiki/Scalability]scalable[/url] in terms of performance when it comes to [url=https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain]extending the prototype chain[/url].[/b] It's shown by the below benchmark:
[CODE javascript]// All performance tests are done in Google Chrome 56.0.2924.87 and i3-2330M

// Base: Roughly 7MB
// Total: Roughly 25MB for 100,000 times
memoryTest.push(new LockableContainer(_callback1, _errback1, _key1));
memoryTest.push(new LockableContainer(_callback2, _errback2, _key2));
//
// Total: Roughly 25MB for 100,000 times
memoryTest.push(new ResettableCountedLockableContainer(
       _callback1, _errback1, _key1, _maxKeyMismatchCount1));
memoryTest.push(new ResettableCountedLockableContainer(
       _callback2, _errback2, _key2, _maxKeyMismatchCount2));
//
// Total: Roughly 25MB for 100,000 times
memoryTest.push(new ResettingCountedLockableContainer(
       _callback1, _errback1, _key1, _maxKeyMismatchCount1));
memoryTest.push(new ResettingCountedLockableContainer(
       _callback2, _errback2, _key2, _maxKeyMismatchCount2));
//

// Roughly 16 seconds for 100,000,000 times
new LockableContainer(_callback1, _errback1, _key1);
new LockableContainer(_callback2, _errback2, _key2);
//
// Roughly 19 seconds for 100,000,000 times
new ResettableCountedLockableContainer(
       _callback1, _errback1, _key1, _maxKeyMismatchCount1);
new ResettableCountedLockableContainer(
       _callback2, _errback2, _key2, _maxKeyMismatchCount2);
//
// Roughly 18 seconds for 100,000,000 times
new ResettingCountedLockableContainer(
       _callback1, _errback1, _key1, _maxKeyMismatchCount1);
new ResettingCountedLockableContainer(
       _callback2, _errback2, _key2, _maxKeyMismatchCount2);
//[/CODE]

So this pattern can be desirable when:
1. You don't need/want private/protected instance variables.
2. You don't need/want protected function.
3. You don't mind having duplicated private static constants.
4. You need/want extremely performant object creation codes that scale very well.
5. You need/want/don't mind every subclass to choose its direct parent but not vice versa.

In the case of the lockable container, this pattern doesn't even try to stop outsiders from directly accessing its internals, thus letting them accessing its correct key and contents, making the lockable container meaningless, pointless and useless. Therefore, this pattern isn't suitable for its implementations at all.

[u][i][b]Private Function[/b][/i][/u]
It's demonstrated by the following js files:
1. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/function/lockableContainerFunction.js]lockableContainerFunction.js[/url]
2. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/function/resettableCountedLockableContainerFunction.js]resettableCountedLockableContainerFunction.js[/url]

[b]This pattern simply wraps everything into a named function that's called rather than instantiated.[/b]
Note that:
1. [b]Anything not returned by the function's private.[/b]
2. [b]This pattern can lead to some duplicated private functions/variables.[/b]
3. [b]This pattern doesn't provide protected functions/variables.[/b]
4. [b]This pattern uses the [url=https://en.wikipedia.org/wiki/Decorator_pattern]decorator pattern[/url] to extend objects.[/b]
5. [b]There's no static function/variable at all.[/b]

[b]This pattern generally leads to quite some fast object creation codes when thew object's not extended but those codes uses quite a lot of memory, and it's not scalable at all in terms of performance when the object's extended.[/b] It's shown by the below benchmark:
[CODE javascript]// All performance tests are done in Google Chrome 56.0.2924.87 and i3-2330M

// Base: Roughly 7MB
// Total: Roughly 151MB for 100,000 times
memoryTest.push(
       LockableContainerFunction(_callback1, _errback1, _key1));
memoryTest.push(
       LockableContainerFunction(_callback2, _errback2, _key2));
//
// Total: Roughly 225MB for 100,000 times
memoryTest.push(ResettableCountedLockableContainerFunction(
       LockableContainerFunction(_callback1, _errback1, _key1),
       _errback1, _maxKeyMismatchCount1, true, false));
memoryTest.push(ResettableCountedLockableContainerFunction(
       LockableContainerFunction(_callback2, _errback2, _key2),
       _errback2, _maxKeyMismatchCount2, false, true));
//
// Roughly 49 seconds for 100,000,000 times
LockableContainerFunction(_callback1, _errback1, _key1);
LockableContainerFunction(_callback2, _errback2, _key2);
//
// Roughly 16 seconds for 1,000,000 times
ResettableCountedLockableContainerFunction(LockableContainerFunction(
        _callback1, _errback1, _key1), _errback1,
        _maxKeyMismatchCount1, isResettable, isResetting);
ResettableCountedLockableContainerFunction(LockableContainerFunction(
        _callback2, _errback2, _key2), _errback2,
        _maxKeyMismatchCount2, isResettable, isResetting);
//[/CODE]

[b]Also, this pattern uses [url=https://en.wikipedia.org/wiki/Object_composition]composition[/url] instead of inheritance to extend objects.[/b] As both a resettable counted lockable container and resetting counted lockable container needs to write the private/protected instance variable counting the number of key mismatches in a counted lockable container, the functionalities of the formers need to be included by the latter in order to extend objects only based on their APIs.

So this pattern can be desirable when:
1. You don't need/want protected function/variables.
2. You don't mind having duplicated private functions/variables.
3. You don't need/want to extend the objects at all or you don't mind suffering from poor scalability.
4. You need/want extremely fast object creation codes, even at the cost of high memory usage, and you don't need/want to extend the objects at all.
5. You need/want private functions/variables.
6. You favor [url=https://en.wikipedia.org/wiki/Composition_over_inheritance]composition over inheritance[/url].

In the case of the lockable container, this pattern can effectively, efficiently and reliably stop outsiders from directly accessing its internals, at least when they're not using tons of ridiculously insane hacks.
Unless exceptionally large amount of lockable containers can exist at the same time, this pattern should be fine.

[u][i][b]Protected Class[/b][/i][/u]
It's demonstrated by the following js files:
1. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/class/lockableContainerClass.js]lockableContainerClass.js[/url]
2. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/class/countedLockableContainerClass.js]countedLockableContainerClass.js[/url]
3. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/class/resettablecountedLockableContainerClass.js]resettablecountedLockableContainerClass.js[/url]
4. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/class/resettingcountedLockableContainerClass.js]resettingcountedLockableContainerClass.js[/url]

[b]This pattern simply wraps everything into a named function that's called by subclasses and instantiated to create new objects.[/b]
Note that:
1. [b]Anything not attached to the function's this pointer's private.[/b]
2. [b]This pattern can lead to some duplicated private functions/variables.[/b]
3. [b]This pattern provides loosely but not strictly protected functions/variables.[/b]
4. [b]There's no static function/variable at all.[/b]
5. [b]This pattern causes every subclass to choose its direct parent but not vice versa.[/b]

[b]This pattern generally leads to considerably slow codes that uses quite some memory, and it's not that scalable in terms of performance when the object's extended.[/b] It's shown by the below benchmark:
[CODE javascript]// All performance tests are done in Google Chrome 56.0.2924.87 and i3-2330M
// Base: Roughly 7MB

// Total: Roughly 134MB for 100,000 times
memoryTest.push(new LockableContainerClass(_callback1, _errback1,
       _key1, _maxKeyMismatchCount1));
memoryTest.push(new LockableContainerClass(_callback2, _errback2,
       _key2, _maxKeyMismatchCount2));
//
// Total: Roughly 220MB for 100,000 times
memoryTest.push(new ResettableCountedLockableContainerClass(_callback1,
       _errback1, _key1, _maxKeyMismatchCount1));
memoryTest.push(new ResettableCountedLockableContainerClass(_callback2,
       _errback2, _key2, _maxKeyMismatchCount2));
//
// Total: Roughly 219MB for 100,000 times
memoryTest.push(new ResettingCountedLockableContainerClass(_callback1,
       _errback1, _key1, _maxKeyMismatchCount1));
memoryTest.push(new ResettingCountedLockableContainerClass(_callback2,
       _errback2, _key2, _maxKeyMismatchCount2));
//

// Roughly 71 seconds for 10,000,000 times
new LockableContainerClass(_callback1, _errback1, _key1,
       _maxKeyMismatchCount1);
new LockableContainerClass(_callback2, _errback2, _key2,
       _maxKeyMismatchCount2);
//
// Roughly 14 seconds for 1,000,000 times
new ResettableCountedLockableContainerClass(_callback1, _errback1,
       _key1, _maxKeyMismatchCount1);
new ResettableCountedLockableContainerClass(_callback2, _errback2,
       _key2, _maxKeyMismatchCount2);
//
// Roughly 13 seconds for 1,000,000 times
new ResettingCountedLockableContainerClass(_callback1, _errback1,
       _key1, _maxKeyMismatchCount1);
new ResettingCountedLockableContainerClass(_callback2, _errback2,
       _key2, _maxKeyMismatchCount2);
//[/CODE]

Moreover, the protected functions/variables in this pattern can be compromised without too much troubles, as demonstrated by these files:
1. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/class/unprotectedLockableContainerClass.js]unprotectedLockableContainerClass.js[/url]
2. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/class/unprotectedCountedLockableContainerClass.js]unprotectedCountedLockableContainerClass.js[/url]

[b]A serious side effect is that the integrity of the whole object can be compromised, causing it to fail to work correctly.
In this case, such a jailbreak causes the compromised object to use the new versions of the protected functions/variables, while the original codes are still using their old versions.
That's why this pattern doesn't provide strictly protected functions/variables, only loosely protected ones, as it doesn't stop them to be compromised while still letting them express themselves and function as protected ones as long as they're not compromised.[/b]

So this pattern can be desirable when:
1. You need/want private and protected functions/variables.
2. You don't mind having duplicated private constants.
3. You don't mind extremely unperformant object creation codes that doesn't scale well.
4. You need/want/don't mind every subclass to choose its direct parent but not vice versa.
5. You don't mind having protected functions/variables compromised, which can compromise the integrity of the whole object as well.

In the case of the lockable container, whether this pattern's desirable 's mainly determined by the risk of the objects being compromised, which depends on actual use cases.

[u][i][b]Reversed Inheritance Hierarchy[/b][/i][/u]
It's demonstrated by the following js files:
1. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/object/lockableContainerObject.js]lockableContainerObject.js[/url]
2. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/object/countedLockableContainerObject.js]countedLockableContainerObject.js[/url]
3. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/object/resettableCountedLockableContainerObject.js]resettableCountedLockableContainerObject.js[/url]
4. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/object/resettingCountedLockableContainerObject.js]resettingCountedLockableContainerObject.js[/url]

[b]This pattern simply wraps everything into a named function, including the declaration of all subclasses, that's instantiated to create new objects.[/b]
Note that:
1. [b]Anything not attached to the function's this pointer's private.[/b]
2. [b]This pattern can lead to some duplicated private functions/variables.[/b]
3. [b]This pattern provides strictly protected functions/variables, which are those attached to the function's this pointer but not returned by the function.[/b]
4. [b]There's no static function/variable at all.[/b]
5. [b]This pattern causes every parent to choose all its subclasses but not vice versa.[/b]

[b]This pattern generally leads to exceptionally slow object creation codes that uses a stunning amount of memory, and it's rather not scalable in terms of performance when the object's extended.[/b] It's shown by the below benchmark:
[CODE javascript]// All performance tests are done in Google Chrome 56.0.2924.87 and i3-2330M
// Base: Roughly 7MB

// Total: Roughly 211MB for 100,000 times
memoryTest.push(new LockableContainerObject('LockableContainer',
       _callback1, _errback1, _key1));
memoryTest.push(new LockableContainerObject('LockableContainer',
       _callback2, _errback2, _key2));
//
// Total: Roughly 328MB for 100,000 times
memoryTest.push(new LockableContainerObject(
       'ResettableCountedLockableContainer', _callback1, _errback1,
       _key1, _maxKeyMismatchCount1));
memoryTest.push(new LockableContainerObject(
       'ResettableCountedLockableContainer', _callback2, _errback2,
       _key2, _maxKeyMismatchCount2));
//
// Total: Roughly 321MB for 100,000 times
memoryTest.push(new LockableContainerObject(
       'ResettingCountedLockableContainer', _callback1, _errback1,
       _key1, _maxKeyMismatchCount1));
memoryTest.push(new LockableContainerObject(
       'ResettingCountedLockableContainer', _callback2, _errback2,
       _key2, _maxKeyMismatchCount2));
//

// Roughly 16 seconds for 1,000,000 times
new LockableContainerObject('LockableContainer', _callback1, _errback1,
        _key1);
new LockableContainerObject('LockableContainer', _callback2, _errback2,
        _key2);
//
// Roughly 28 seconds for 1,000,000 times
new LockableContainerObject('ResettableCountedLockableContainer',
        _callback1, _errback1, _key1, _maxKeyMismatchCount1);
new LockableContainerObject('ResettableCountedLockableContainer',
        _callback2, _errback2, _key2, _maxKeyMismatchCount2);
//
// Roughly 30 seconds for 1,000,000 times
new LockableContainerObject('ResettingCountedLockableContainer',
        _callback1, _errback1, _key1, _maxKeyMismatchCount1);
new LockableContainerObject('ResettingCountedLockableContainer',
        _callback2, _errback2, _key2, _maxKeyMismatchCount2);
//[/CODE]

[b]Besides, the control in the inheritance hierarchy's reversed - Rather than letting subclasses to control which classes are their parents, this pattern lets parents to control which are their subclasses.[/b] This has the following implications:
1. [b]In the normal inheritance hierarchy, anyone can create subclasses for any public class meant to be inherited; This pattern only lets foreign classes authorized by the classes in this pattern to be the latters' subclasses.[/b]
2. [b]In the normal inheritance hierarchy, a class's protected functions/variables can risk being public if it's subclassed by classes exposing them; This pattern can prevent this from happening by strictly controlling the external behaviors of all subclasses.[/b]
3. [b]If no one has access to the source code of a class using this pattern, it won't be able to be subclassed by any new class anymore.[/b]

So this pattern can be desirable when:
1. You need/want private and protected functions/variables.
2. You don't mind having duplicated private constants.
3. You don't mind having excessively unperformant object creation codes that lacks scalability.
4. You need/want/don't mind having every parent to choose all its subclasses but not vice versa.
5. You don't mind leading to effectively final classes when no one has access to their source codes anymore.

In the case of the lockable container, this pattern can effectively, efficiently and reliably stop outsiders from directly accessing its internals, at least when they're not using tons of ridiculously insane hacks.
Unless exceptionally large amount of lockable containers can exist at the same time, this pattern should be fine.

[u][i][b]Reversed Prototype Chain[/b][/i][/u]
It's demonstrated by the following js files:
1. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/factory/lockableContainerFactory.js]lockableContainerFactory.js[/url]
2. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/factory/countedLockableContainerFactory.js]countedLockableContainerFactory.js[/url]
3. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/factory/resettableCountedLockableContainerFactory.js]resettableCountedLockableContainerFactory.js[/url]
4. [url=https://github.com/Double-X/Lockable-Container/blob/master/js/factory/resettingCountedLockableContainerFactory.js]resettingCountedLockableContainerFactory.js[/url]

[b]This pattern simply wraps everything into a named function, including the declaration of all subclasses and defintion of the prototype for creating objects, that's called once to return a function creating objects.[/b]
Note that:
1. [b]Anything not attached to the prototype's private static final function/variable.[/b]
2. [b]This pattern can lead to some duplicated private static final functions/variables.[/b]
3. [b]This pattern doesn't provide private instance variables.[/b]
4. [b]This pattern provides strictly protected functions/variables, which are those attached to the function's this pointer but not returned by the function.[/b]
5. [b]This pattern causes every parent to choose all its subclasses but not vice versa.[/b]
6. [b]This pattern is largely based on the [url=https://en.wikipedia.org/wiki/Factory_method_pattern]factory method pattern[/url].[/b]
7. [b]The prototype's created only once if this pattern's used properly.[/b]

[b]This pattern generally leads to slightly slow object creation codes that uses an acceptable amount of memory, and it's reasonably scalable in terms of performance when the object's extended.[/b] It's shown by the below benchmark:
[CODE javascript]// All performance tests are done in Google Chrome 56.0.2924.87 and i3-2330M
// Base: Roughly 7MB

// Total: Roughly 62MB for 100,000 times
memoryTest.push(_createdLockableContainerFactory('LockableContainer',
       _callback1, _errback1, _key1));
memoryTest.push(_createdLockableContainerFactory('LockableContainer',
        _callback2, _errback2, _key2));
//
// Total: Roughly 75MB for 100,000 times
memoryTest.push(_createdLockableContainerFactory(
       'ResettableCountedLockableContainer', _callback1, _errback1,
       _key1, _maxKeyMismatchCount1));
memoryTest.push(_createdLockableContainerFactory(
       'ResettableCountedLockableContainer', _callback2, _errback2,
       _key2, _maxKeyMismatchCount2));
//
// Total: Roughly 68MB for 100,000 times
memoryTest.push(_createdLockableContainerFactory(
       'ResettingCountedLockableContainer', _callback1, _errback1,
       _key1, _maxKeyMismatchCount1));
memoryTest.push(_createdLockableContainerFactory(
       'ResettingCountedLockableContainer', _callback2, _errback2,
       _key2, _maxKeyMismatchCount2));
//

// Roughly 21 seconds for 10,000,000 times
_createdLockableContainerFactory('LockableContainer', _callback1,
        _errback1, _key1);
_createdLockableContainerFactory('LockableContainer', _callback2,
        _errback2, _key2);
//
// Roughly 23 seconds for 10,000,000 times
_createdLockableContainerFactory('ResettableCountedLockableContainer',
        _callback1, _errback1, _key1, _maxKeyMismatchCount1);
_createdLockableContainerFactory('ResettableCountedLockableContainer',
        _callback2, _errback2, _key2, _maxKeyMismatchCount2);
//
// Roughly 24 seconds for 10,000,000 times
_createdLockableContainerFactory('ResettingCountedLockableContainer',
        _callback1, _errback1, _key1, _maxKeyMismatchCount1);
_createdLockableContainerFactory('ResettingCountedLockableContainer',
        _callback2, _errback2, _key2, _maxKeyMismatchCount2);
//[/CODE]

[b]Similar to the [u][i]Reversed Inheritance Hierarchy[/i][/u], the control in the inheritance hierarchy's reversed in this pattern as well.[/b]

So this pattern can be desirable when:
1. You need/want protected functions/variables.
2. You don't need/want private instance variables.
3. You don't mind having duplicated private constants.
4. You don't mind having slightly unperformant object creation codes that's decently scalable.
5. You need/want/don't mind having every parent to choose all its subclasses but not vice versa.
6. You don't mind leading to effectively final classes when no one has access to their source codes anymore.

In the case of the lockable container, this pattern can effectively, efficiently and reliably stop outsiders from directly accessing its internals, at least when they're not using tons of ridiculously insane hacks.
Unless unbelivably large amount of lockable containers can exist at the same time, this pattern should be fine.

[b]Summary[/b]
[u][i]Wrapped Prototype[/i][/u] simply declares the function in the global scope, and everything else, including its [url=https://en.wikipedia.org/wiki/Prototype-based_programming]prototype[/url], inside an [url=https://en.wikipedia.org/wiki/Immediately-invoked_function_expression]immediately-invoked function expression[/url].
This pattern can be desirable when:
1. You don't need/want private/protected instance variables.
2. You don't need/want protected function.
3. You don't mind having duplicated private static constants.
4. You need/want extremely performant object creation codes that scale very well.
5. You need/want/don't mind every subclass to choose its direct parent but not vice versa.

[u][i]Private Function[/i][/u] simply wraps everything into a named function that's called rather than instantiated.
This pattern can be desirable when:
1. You don't need/want protected function/variables.
2. You don't mind having duplicated private functions/variables.
3. You don't need/want to extend the objects at all or you don't mind suffering from poor scalability.
4. You need/want extremely fast object creation codes, even at the cost of high memory usage, and you don't need/want to extend the objects at all.
5. You need/want private functions/variables.
6. You favor [url=https://en.wikipedia.org/wiki/Composition_over_inheritance]composition over inheritance[/url].

[u][i]Protected Class[/i][/u] simply wraps everything into a named function that's called by subclasses and instantiated to create new objects.
This pattern can be desirable when:
1. You need/want private and protected functions/variables.
2. You don't mind having duplicated private constants.
3. You don't mind extremely unperformant object creation codes that doesn't scale well.
4. You need/want/don't mind every subclass to choose its direct parent but not vice versa.
5. You don't mind having protected functions/variables compromised, which can compromise the integrity of the whole object as well.

[u][i]Reversed Inheritance Hierarchy[/i][/u] simply wraps everything into a named function, including the declaration of all subclasses, that's instantiated to create new objects.
This pattern can be desirable when:
1. You need/want private and protected functions/variables.
2. You don't mind having duplicated private constants.
3. You don't mind having excessively unperformant object creation codes that lacks scalability.
4. You need/want/don't mind having every parent to choose all its subclasses but not vice versa.
5. You don't mind leading to effectively final classes when no one has access to their source codes anymore.

[u][i]Reversed Prototype Chain[/i][/u] simply wraps everything into a named function, including the declaration of all subclasses and defintion of the prototype for creating objects, that's called once to return a function creating objects.
This pattern can be desirable when:
1. You need/want protected functions/variables.
2. You don't need/want private instance variables.
3. You don't mind having duplicated private constants.
4. You don't mind having slightly unperformant object creation codes that's decently scalable.
5. You need/want/don't mind having every parent to choose all its subclasses but not vice versa.
6. You don't mind leading to effectively final classes when no one has access to their source codes anymore.

I'm planning to open another topic to explain how these pattern works in details, which will lead to a solid understanding on using Javascript access modifers and inheritance.
That's all for now. What do you think about these patterns? What do you think about Javascript access modifiers and inheritance in general? Let's drop your 2 cents here :)