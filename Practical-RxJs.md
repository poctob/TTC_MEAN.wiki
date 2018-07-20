# Practical RxJS

## By: Johann Forrest

## July 5th 2018


### RxJS Overview 2

#### “RxJS is a library for reactive programming using Observables, to

#### make it easier to compose asynchronous or callback-based code.”

- RxJS Docs

#### So what does that mean for me?...

#### RxJS is useful for reacting to changing variables in your code. It also

#### gives you a diverse set of operators you can use to give you a

#### funnel-like approach to handling change in your application.


### ReactiveX is not just for JavaScript 3

```
● Java: RxJava
● JavaScript: RxJS
● C#: Rx.NET
● C#(Unity): UniRx
● Scala: RxScala
● Clojure: RxClojure
● C++: RxCpp
● Lua: RxLua
● Ruby: Rx.rb
● Python: RxPY
● Go: RxGo
● Groovy: RxGroovy
● JRuby: RxJRuby
● Kotlin: RxKotlin
● Swift: RxSwift
● PHP: RxPHP
● Elixir: reaxive
● Dart: RxDart
```
```
Languages Platforms
```
```
● RxNetty
● RxAndroid
● RxCocoa
```

### So what’s the difference between Observables

### and other ways of dealing with async data

```
4
```
#### Dealing with asynchronous data:

setInterval: https://codepen.io/maximilian-schwarzmueller/pen/gRJjov?editors=

Promises: https://codepen.io/maximilian-schwarzmueller/pen/jwoppJ?editors=

Async / Await: https://codepen.io/maximilian-schwarzmueller/pen/BZeOav

Observables: https://codepen.io/maximilian-schwarzmueller/pen/ZyNjwY


### Observables, Observers and Subscriptions 5

```
Observable Observer
```
```
Observables:
```
- A wrapper around a data source
- Useful for (but not limited to) asynchronous data
- Can deal with a stream of data, or multiple values over time
- Can emit an “event” whenever the data source changes

```
Observer:
```
- Executes code whenever the observable has a new value, returns an error, or whenever the
    observable is done emitting.


### Observables, Observers and Subscriptions 6

```
Observable Observer
```
```
Observables:
```
- A wrapper around a data source
- Useful for (but not limited to) asynchronous data
- Can deal with a stream of data, or multiple values over time
- Can emit an “event” whenever the data source changes

```
Observer:
```
- Executes code whenever the observable has a new value, returns an error, or whenever the
    observable is done emitting.
- Connects to an Observable through a subscription
- Listens to Observables, and tells the Observable that something cares whether it changes.

```
Subscription
```

### Observers 7

```
Observable Observer
```
```
Observers can implement up to 3 methods (or none):
```
- next(value)
    - Called whenever a new value is emitted
- error()
    - Whenever the Observable throws an error
- complete()
    - When the observable is done. No more values will be emitted in the future.
    - Some Observables may never finish. ex) a listener on a button

```
Subscription
```

### A Stream 8

```
Observable 5 2 11
```
```
Complete
```
```
Observer next()^ error()^ complete()^
```
## [ 5, 2, 11 ]


### RxJS 5 -> RxJS 6 9

```
RxJS recently released some somewhat breaking changes...
Since Angular 6 uses RxJS 6, that means there are some compatibility issues that may need to be
addressed.
```
```
The quick fix: npm install --save rxjs-compat
```
- Ensures backwards compatibility
- Old code shouldn’t require any changes
- Very small overhead, doesn’t add much to your bundle size.


### RxJS 5 -> RxJS 6 10

```
So what changed?
```
- Package structure
- Updated imports + operators
- pipe(...);
- Which led to some operators requiring renaming because they were javascript keywords
(do, catch, switch, finally, throw)


### RxJS 5 -> RxJS 6 11

Import { Observable } from ‘rxjs/Observable’ (^) Import { Observable } from ‘rxjs’
Package structure
Import ‘rxjs/add/operator/map’ Import { map } from ‘rxjs/operators’
Import ‘rxjs/add/observable/fromPromise’ Import { fromPromise } from ‘rxjs
Before (RxJs 5) After (RxJS 6)


### RxJS 5 -> RxJS 6 12

someObservable$
.distinct(...)
.map(...)
.filter(...)
.throttle(...)
.subscribe(...)

```
someObservable$
.pipe(
distinct(...),
map(...),
filter(...),
throttle(...)
)
.subscribe(..)
```
```
Pipable Operators
```
```
Before (RxJs 5) After (RxJS 6)
```

### RxJS 5 -> RxJS 6 13

```
.do()
```
```
Package structure
```
```
.catch()
```
Before (RxJs 5) (^) After (RxJS 6)
.switch()
.finally()
.throw()
tap()
catchError()
switchAll()
finalize()
throwError()


### Observables vs. Subjects vs. BehaviorSubjects 14

```
Observable Observer
```
```
Subscription
```
```
(Behavior)Subject Observer
```
```
Subscription
```
```
Observable
```
```
Subject and
BehaviorSubject
```
```
next()
error()
complete()
```
```
example
```

### Observable Creation Methods 15

```
Observable.create
```
- An alias for the Observable constructor
- Takes a function that passes in an observer
- Often difficult to create a complex observable
    from the creation method, so RxJS provides
    several other creation helper methods

```
const bar = Rx.Observable.create(function (observer) {
try {
console.log('Hello');
observer.next( 42 );
observer.next( 100 );
observer.next( 200 );
setTimeout(function () {
observer.next( 300 );
observer.complete();
observer.next( 400 );
}, 1000 );
} catch (err) {
observer.error(err);
}
});
```
```
Output:
```
```
hello
42
100
200
300 // a second later
done
```

### Observable Creation Methods 16

```
Observable.fromEventPattern
```
- Takes 2 arguments
    - A function to add an event handler
    - A function to remove the event handler
- The “add event handler” function is called when
    the observable is subscribed to
- The “remove event handler” function is called
    when the observable is unsubscribed to /
    completed

```
function addClickHandler(handler) {
document.addEventListener('click', handler);
}
```
```
function removeClickHandler(handler) {
document.removeEventListener('click', handler);
}
```
```
const clicks = Rx.Observable.fromEventPattern(
addClickHandler,
removeClickHandler
);
clicks.subscribe(x => console.log(x));
```
```
Output:
```
```
Mouse event logged to console whenever the
user clicks on the document
```

### Observable Creation Methods 17

```
Observable.fromEvent
```
- Creates an Observable around an event emitter
    - Can be DOM events or something like
       Nodes EventEmitter

```
const clicks = Rx.Observable.fromEvent(document, 'click');
clicks.subscribe(ev => console.log(ev));
```
```
Output:
```
```
Mouse event logged to console whenever the
user clicks on the document
```

### Observable Creation Methods 18

```
Observable.fromPromise
```
- Converts a promise to an observable
- Emits the promise’s resolved value

```
const result = Rx.Observable.fromPromise(fetch('http://myserver.com/'));
result.subscribe(x => console.log(x), e => console.error(e));
```
```
Output:
```
```
Whatever value is resolved in the promise
```

### Observable Creation Methods 19

```
Observable.interval
```
- Creates an Observable which emits sequential
    numbers every specified time interval

```
const numbers = Rx.Observable.interval( 1000 );
numbers.subscribe(x => console.log(x));
```
```
Output:
```
```
1
2( 1 second later)
3( 1 second later)
4( 1 second later)
5( 1 second later)
```

### Observable Creation Methods 20

```
Observable.range
```
- Creates an Observable that emits a sequence
    of numbers within a specified range

```
const numbers = Rx.Observable.range( 1 , 10 );
numbers.subscribe(x => console.log(x));
```
```
Output:
```
```
Emits values 1 through 10 then completes
```

### Observable Creation Methods 21

```
Observable.timer
```
- Creates an Observable that starts emitting after
    an initial delay, then emits sequential numbers
    after each period

```
var numbers = Rx.Observable.timer( 3000 , 1000 );
numbers.subscribe(x => console.log(x));
```
Output: (^)
emits 0 after 3 seconds and consecutive
numbers with one second delay.


### Observable Operators 22

```
Observable operators are what make RxJS so powerful. By piping operators together, you can easily
```
- transform your data from one type to another
- filter out values that you aren’t interested in
- control the timing of events
- Orchestrate your asynchronous code


### Observable Operators: Transformation Operators 23

```
map
```
- Turns your values into transformed values
- The logic for the transformation gets passed
    into the map function
- Similar to Array.map but for values over time


### Observable Operators: Transformation Operators 24

```
switchMap
```
- Triggers the emission of a value on an
    Observable whenever a different Observable
    emits a value
- Useful for when dealing with http requests
    - An Observable emission triggers an http
       request.
    - If the observable fires the same http
       request multiple times, it is often useful to
       take action on only the latest request, and
       cancel the observable stream for the old
       requests (autocomplete api)

```
example
```

### Observable Operators: Transformation Operators 25

```
flatMap / mergeMap
```
- Useful for combining values from 2 different
    Observables into 1

```
example
```

### Observable Operators: Transformation Operators 26

```
bufferTime
```
- Collect emitted values until the provided time
    has passed, then emit all as an array


### Observable Operators: Filtering Operators 27

```
filter
```
- Emit values that pass the provided condition
- Much like Array.filter, but over time.


### Observable Operators: Filtering Operators 28

```
filter
```
- Emit values that pass the provided condition
- Much like Array.filter, but over time.


### Observable Operators: Filtering Operators 29

```
take
```
- Emits a provided number of values, then
    completes


### Observable Operators: Filtering Operators 30

```
first
```
- Emits the first value ( like take(1) ), or the first
    value to pass a given expression


### Observable Operators: Filtering Operators 31

```
distinctUntilChanged
```
- Only emit when the current value is different
    than the last one
- Uses === comparison by default
- Can take a comparison function


### Observable Operators: Filtering Operators 32

```
debounceTime
```
- Discard values that take less than the specified
    time between output


### Observable Operators: Combination Operators 33

```
withLatestFrom
```
- Provide the last value from another observable


### Sources 34

#### Academind:

#### https://www.youtube.com/channel/UCSJbGtTlrDami-tDGPUV9-w

#### Medium:

#### https://medium.com/@neelbommisetty/creation-observables-rxjs-cr

#### eation-operators-f9d1f827c60c

#### Learn RxJS:

#### https://www.learnrxjs.io/operators/

#### ReactiveX.io:

#### http://reactivex.io/



