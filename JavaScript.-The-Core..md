http://dmitrysoshnikov.com/ecmascript/javascript-the-core/

### An object

ECMAScript 는 객체를 다루는, 고도로 추상화된 객체지향 언어이다. primitives 를 지원하지만 필요할 땐 object 로 변환된다.

> object is  a collection of properties.
> object has a single prototype object.

object 의 prototype 은 내부적인 `[[Prototype]]` 속성으로 참조된다.

### A prototype chain

prototype object 는 단순한 object 이며, 자신의 prototype 을 갖는다.


