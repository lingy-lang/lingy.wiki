**Lingy** is a **Clojure Platform** for multiple programming environments.

It is a programming language that strives to be a full implementation of what Clojure does for Java, for various other programming languages.

Currently in its youth, it is currently only working for the **Perl** programming environment.

## What is Clojure?

Clojure is a _hosted programming language_.
It is hosted on the JVM (Java Virtual Machine).

It is interoperable with Java and other JVM languages.
Clojure programs can use any libraries written for the JVM, and can itself be used to write JVM libraries.
This makes it extremely practical in the JVM world.

Clojure is a dynamic, general-purpose programming language that compiles to JVM bytecode at runtime.
This makes it _feel_ every bit as dynamic as languages like Python, Ruby or Perl.

Clojure is known for bringing Simple Concurrency, Functional Programming and Immutable Data Types to the Java world.

Clojure is a modern Lisp dialect.
It embraces the powerful code-as-data philosophy and offers a solid macro system.
Syntactically it avoids the "parentheses soup" of Lisps like Common-Lisp and Scheme by making wise usage of square brackets and curly braces.

## Lingy-Perl

Lingy is attempting to bring many of these same benefits to Perl.

Lingy programs will be able to use CPAN modules and CPAN modules can be written in Lingy.
Lingy will also be able to use Clojure libraries that either have no Java code or have their Java parts ported to Perl already.

Lingy is attempting to implement performant immutable data structures that can be used natively in Perl.
This will facilitate the concurrency and functional programming goals.

Also Lingy is working to compile to more performant VMs that bind to Perl interoperably at runtime.
This is to say that it may be possible to get performance on the same order of magnitude as Perl modules written in C, simply by writing them in Lingy.