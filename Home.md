RxSwift: Reactive extensions for Swift
======================================

This is a Swift port of Reactive extensions.

[https://github.com/Reactive-Extensions](https://github.com/Reactive-Extensions)

Like the original Rx, it's intention is to provide easy composition of asynchronous and event based programs.

It tries to port as many concepts from the original Rx as possible, but some concepts were adapted for more pleasant and performant integration with iOS/OSX environment.

# Why

Writing correct asynchronous programs is hard because every line of code has to deal with following concerns:

* Resource management (disposal of memory allocations, sockets, file handles)
* Asynchronous operations (composition, cancellation, deadlocks)
* Error handling

Solving these problems over and over again is tedious and error prone experience. Rx is a level of abstraction that hides all of that complexity and makes writing performant and correct programs easy.

Also, it's pretty flexible. It's easy to integrate existing imperative APIs in a couple of lines of code.

## How does Rx solve those concerns?

Rx introduces a concept that everything is a sequence of values, and programming comes down to transforming input sequences to output sequences. 
That doesn't mean every variable in your system should be modeled as Rx observable sequence.
Actually, it's usually a good idea to have as few variables as possible.

## What's so special about sequences? 

Everybody is familiar with sequences. Lists/sequences are probably one of the first concepts programmers learn.
They are easy to visualize and easy to reason about.

Here is a sequence of numbers


```
--1--2--3--4--5--6--| // it terminates normally
```

Here is another one with characters

```
--a--b--a--a--a---d---X // it terminates with error
```

Some sequences are finite, and some are infinite, like sequence of button taps

```
---tap-tap-------tap--->
```

These diagrams are called marble diagrams.

[http://rxmarbles.com/](http://rxmarbles.com/)

## How do sequences solve anything? 

If everything is a sequence, and every operation is just a transformation of input sequence into output sequence then it's pretty straightforward to compose operations.

```
op1 >- op2 >- op3 >- op4
```

This is not exactly a new idea, remember unix/linux pipes 

```
git diff | grep bug | less # communicate by sequence of bytes
```

# Example

This is Rx code taken from Rx example app inside repository

```swift
searchText >- throttle(300, $.mainScheduler) >- distinctUntilChanged >- map { query in
    API.getSearchResults(query)
} >- switchLatest >- map { results in
    convertResults(results)
}
```

Every search value can be considered an element of a infinite sequence of all search values over time. Every function is this composition takes a sequence of values, and transforms it in some way. On a conceptual level, these are the transformations:

* throttle - after new search value arrives, wait for 300 ms, if there is new value in the meantime, wait for another 300 ms
* distinctUntilChanged - if received value is difference, then send it, otherwise don't send anything
* map - transforms sequence of search values into a sequence of "search results"
* switchLatest - if a new search request arrives and old request hasn't finished, old request is cancelled and new search request starts
* map - transforms a sequence of search results into view models suitable for user interface ingestion

## Error handling

Error handling is pretty straightforward. If one sequence terminates with error, then all of the dependant sequences will terminate with error. It's usual short circuit logic.

Swift doesn't have a concept of exceptions so this project introduces a concept of `Result` enum.
(For Haskell programmers this is an [`Either`](https://hackage.haskell.org/package/category-extras-0.52.0/docs/Control-Monad-Either.html) monad)

```
public enum Result<ResultType> {
    case Success(ResultType)
    case Error(ErrorType)
}
```

To enable writing more readable code, a few `Result` operators are introduced

```
result1 >== { okValue in    // success chaining operator
    // executed on success
    return ?
} >>! { error in            // error chaining operator
    //  executed on error
    return ?
} 
```

If some action needs to be peformed only after a successfull computation `>>>` is used.

```
result1 >>> {              
    // executed on success
    return ?
}
```

`>==` and `>>>` were chosen because they are the closest sequence of characters to standard monadic bind `>>=` and `>>` function.
`>>!` was chosen because `!` is easily associated with error.