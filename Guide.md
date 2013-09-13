Developer documentation is in progress.

## Defining rules
Rules are typically defined with **defrule**, which has this structure:

![defrule railroad diagram](http://rbrush.github.io/clara-rules/railroad/diagram/RULE.png)

A simple rule looks like this:

```clj
(defrule free-lunch-with-gizmo
  "Anyone who purchases a gizmo gets a free lunch."
  [Purchase (= item :gizmo)]
  =>
  (insert! (->Promotion :free-lunch-with-gizmo :lunch)))
```

Where _Purchase_ is a Clojure Record or Java JavaBean containing an _item_ field. If there exists a purchase that matches the _:gizmo_ keyword, a new promotion is inserted into working memory, by simply creating a new Promotion record.

## Defining queries
Queries are typically defined with **defquery**, which has the following structure:

![defquery railroad diagram](http://rbrush.github.io/clara-rules/railroad/diagram/QUERY.png)

A sample query looks like this:

```clj
(defquery get-promotions
  "Query to find promotions for the purchase."
  []
  [?promotion <- Promotion])
```



## Using the

Developer documentation will be coming here.

For now, refer to the [introduction](Introduction), [architecture overview](Architecture), and [clara examples](https://github.com/rbrush/clara-examples) project to see how to use the system.

## Additional Resources
* [Railroad diagram of Clara syntax](http://rbrush.github.io/clara-rules/railroad/index.html)
* [Clojure API Documentation](http://rbrush.github.io/clara-rules/doc/index.html)
* [Java API Documentation](http://rbrush.github.io/clara-rules/javadoc/index.html)