Clara offers first-class integration with Java in two ways:

* Java Beans are treated as first-class facts in Clara. 
* Clara offers a simple Java API

Rules can be loaded very simply by using the [clara.rules.RuleLoader](http://rbrush.github.io/clara-rules/javadoc/clara/rules/RuleLoader.html).

```java
static final WorkingMemory emptyMemory = RuleLoader.loadRules("clara.examples.java.shopping");
```

The returned [WorkingMemory](http://rbrush.github.io/clara-rules/javadoc/clara/rules/WorkingMemory.html) is an immutable object, and any changes like adding facts or fire rules creates a new WorkingMemory, just as the direct Clojure use does. (Don't fear: internally, the new WorkingMemory shares most of its state with the previous version, so this is efficient!)

Because the working memory is immutable, it's safe to load your ruleset and save an instance of your WorkingMemory as a static object. Rather than re-created a working memory every time (which can be relatively expensive), we can simply hold onto an "empty" working memory, and reuse it any time we want to start with a blank slate for a new set of facts.

We can then use our working memory. Here we insert some facts -- JavaBeans for a Customer and an Order object:

```java
// Create some facts to add to the working memory.
List facts = Arrays.asList(new Customer("Tim", true), new Order(250));

// Insert some facts and fire the rules.
WorkingMemory memory = emptyMemory.insert(facts).fireRules();
```

Finally, we run a query against our working memory and print the results. The name of the query
is simply the _namespace/query-name_, and the _getResult_ method on each result returns the value of the specified field in the query:

```java
for (QueryResult result: memory.query("clara.examples.java.shopping/get-promotions")) {
    System.out.println("Query result: " + result.getResult("?promotion"));
}
```

The full source code for this example is [here](https://github.com/rbrush/clara-examples/blob/master/src/main/java/clara/examples/java/ExampleMain.java).

##Resources 
* [Clara API JavaDoc](http://rbrush.github.io/clara-rules/javadoc/index.html)
* [Clara Java Example](https://github.com/rbrush/clara-examples/tree/master/src/main/java/clara/examples/java)