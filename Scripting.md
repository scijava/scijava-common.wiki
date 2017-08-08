SciJava Common includes a [ScriptLanguage plugin
type](https://github.com/scijava/scijava-common/tree/master/src/main/java/org/scijava/script)
that provides support for
[JSR-223-compliant](https://en.wikipedia.org/wiki/Scripting_for_the_Java_Platform)
scripting plugins.

In addition to being usable directly as a `javax.script.ScriptEngineFactory`,
each such plugin also provide some functionality on top, such as the ability
to generate lines of script code based on SciJava events.

The following languages are available as core SciJava scripting plugins:
* [BeanShell](https://github.com/scijava/scripting-beanshell)
* [Clojure](https://github.com/scijava/scripting-clojure)
* [Groovy](https://github.com/scijava/scripting-groovy)
* [Java](https://github.com/scijava/scripting-java)
* [JavaScript](https://github.com/scijava/scripting-javascript)
* [JRuby](https://github.com/scijava/scripting-jruby)
* [Jython](https://github.com/scijava/scripting-jython)
* [Kotlin](https://github.com/scijava/scripting-kotlin) __[EXPERIMENTAL]__
* [MATLAB](https://github.com/scijava/scripting-matlab)
* [Renjin](https://github.com/scijava/scripting-renjin)
* [Scala](https://github.com/scijava/scripting-scala)
