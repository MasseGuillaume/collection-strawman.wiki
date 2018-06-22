This page is intended for Scala users (and library maintainers) that are familiar with the Scala 2.12 collections library. End-user oriented documentation will be made available later.

# Collection Users

## What are the major changes?

See the list at the top of the [2.13.0-M4 release notes](https://github.com/scala/scala/releases/tag/v2.13.0-M4).

## What are the breaking changes?

* [X] Method `to[C[_]]` has been removed (it might be reintroduced but deprecated, though)
```diff
- xs.to[List]
+ xs.to(List)
```

* [ ] `immutable.Set/Map`: the `+` operation no longer has an overload accepting multiple values
```diff
- Set(1) + (2, 3)
+ Set(1) + 2 + 3

* [ ] `mutable.Set/Map` no longer have a `+` operation
```diff
- mutable.Set(1) + 2
+ mutable.Set(1).clone() += 2
```

* [ ] `mutable.Set/Map` no longer have an `updated` method
```diff
- mutable.Map(1 -> 2).updated(1, 3)
+ mutable.Map(1 -> 2).clone() += 1 -> 3
```

* [ ] `collection.Set/Map` no longer have `+` and `-` operations
```diff
- xs + 1 - 2
+ xs ++ Set(1) -- Set(2)
```

* [ ] `collection.Map` no longer have `--` operation

* [ ] `mapValues` and `filterKeys` now return a `MapView` instead of a `Map`
```diff
- kvs.mapValues(f)
+ kvs.mapValues(f).toMap
```

* [ ] `Iterable` no longer has a `sameElements` operation
```diff
- xs1.sameElements(xs2)
+ xs1.iterator.sameElements(xs2)
```

* [ ] `collection.breakOut` no longer exists
```diff
- val xs: List[Int] = ys.map(f)(collection.breakOut)
+ val xs = ys.view.map(f).to(List)
```

* [ ] `LinearSeq` no longer has a companion-apply
```diff
- LinearSeq(1, 2, 3)
+ List(1, 2, 3)
```

* [ ] `SeqForwarder`, `MutableList`, `StreamView` no longer exist
```diff
- map.zip(iterable)
+ map.zip(iterable).toMap
```

* [ ] `zip` on `Map[K, V]` now returns an `Iterable`

Changes with [X] have an automatic migration rule. See https://github.com/scala/scala-collection-compat/ for more details on how to use it.