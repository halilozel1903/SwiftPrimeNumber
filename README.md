# Swift Prime Number

[![CI](https://github.com/halilozel1903/SwiftPrimeNumber/actions/workflows/ci.yml/badge.svg)](https://github.com/halilozel1903/SwiftPrimeNumber/actions/workflows/ci.yml)

A Swift playground that finds the prime numbers up to a limit.

A **prime number** is greater than 1 and can only be divided by 1 and itself.

## How it works

- `isPrime(_:)` rejects even numbers first, then tries only odd divisors up to the square root of the number.
- `findPrimes(upTo:)` returns every prime from 2 through the limit.

```swift
isPrime(97)           // true
findPrimes(upTo: 20)  // [2, 3, 5, 7, 11, 13, 17, 19]
```

The playground prints the primes up to 100:

```text
Prime numbers up to 100: [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]
```

## Run

From the terminal, with Swift 5 or newer:

```bash
swift Contents.swift
```

In Xcode, clone the repository into a folder whose name ends with `.playground`, then open that folder:

```bash
git clone https://github.com/halilozel1903/SwiftPrimeNumber.git SwiftPrimeNumber.playground
open SwiftPrimeNumber.playground
```
