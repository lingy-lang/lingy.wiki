This is a Living History of the Lingy programming language written by its creator [Ingy döt Net](https://github.com/ingydotnet).

## In the Beginning (2000 AD)

For the entirety of this millenium I have been actively writing open source code in multiple programming languages with a focus on publishing libraries/modules/packages to those language's code sharing facilities.
I have published over 200 distributions to Perl's CPAN.
I also have (far fewer) contributions on NPM, PyPI, RubyGems, LuaRocks, crates.io and others.

In many cases I will port and publish the same idea/library/package/framework to multiple languages.
I have long wanted to have a programming language and environment that would allow people (esp me!) to easily create new library abstractions and have them be available natively to lots of programming communities.

<details><summary>It might be useful to see some of my polyglot projects from over the years. (<i>Click Me</i>)</summary>

* [Inline.pm](https://metacpan.org/pod/Inline)
  <details>Inline is a Perl module that originally let you write C functions inside Perl code, and just run the Perl as normal.
  The compilation and binding was automatic.
  It let you easily speed up certain functions without needing to learn a very complicated Perl/C extension system.
  Inline was made extensible and over 25 languages were made to be able to mix into Perl.
  </details>

* [YAML](https://yaml.org)
  <details>YAML is a well known data serialization language that is widely used in programming, mostly for software configuration files.
  From the beginning (2001) its goal was to allow any data structures to be stored and restored in a human friendly format that could be used by any programming language that had a YAML framework available for it.
  YAML is certainly the most well known and widely used I have been involved in creating, but for me that's just the one that got lucky. :)
  </details>

* [C'Dent](https://pypi.org/project/cdent/)
  <details>Since around 2005 I have dreamed of having a language for publishing libraries to multiple language's code repositories.
  I started calling this dream language (as it was never implemented) cdent or C'Dent after a programmer friend of mine, Chris Dent.
  </details>

* [Acmeism](https://acmeism.org)
  <details>Acmeism is a name I gave to my thoughts around sharing your best ideas across language and culture barriers.
  </details>

* [Pegex](https://github.com/pegex-parser/)
  <details>Pegex is my Acmeist PEG parsing language.
  It compiles very simple grammar rules to a tree of complex regular expression and has a runtime to apply these rules as a parser.
  The same grammars can be used to make parsers in multiple programming languages.
  </details>

* [Jemplate](https://www.jemplate.net/)
  <details>
  Jemplate took Perl's famous Template::Toolkit templating framework and made it available as possibly the first template compiler for JavaScript in 2006.
  </details>

* [TestML](http://ingydotnet.github.io/testml/)
  <details>
  TestML is an Acmeist unit test DSL for writing tests once for projects meant to be ported to many languages.
  TestML code compiles to a JSON/Lisp format that I actually called "Lingy".
  Note: I should rename that compilation format to avoid confusion, but then again TestML is not that widely used.
  </details>

* [PST](https://github.com/ingydotnet/pst#description)
  <details>
  PST is a commandline wrapper around the packaging tools of nearly 40 programming languages.
  It is built over a container that has all these languages and their tools installed.
  It is meant to facilitate programming and publishing in many languages without needing to learn all the specifics of each language's publishing system.
  </details>

* [YAMLScript](https://metacpan.org/pod/YAMLScript)
  <details>
  YAMLScript is a programming language coded in YAML.
  It attempts to add all the power people seem to want and try to embed into YAML.
  It is actually just an alternate syntax for Clojure, and can be run in any language that hosts a Clojure.
  Lingy was initially created as a way to run YAMLScript in Perl and other languages lacking a Clojure platform.
  </details>

</details>

## Ingy and Lisp

I've always thought of code as data, probably because the first 10 years of my career were programming in assembly language, which literally is data.

wip...

## YAMLScript

...

## Mal

...

## Lingy

...

## Conference Driven Development

...

## The Clojure Community

...