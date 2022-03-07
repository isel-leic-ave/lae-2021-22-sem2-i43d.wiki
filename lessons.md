**Lessons:**
* _07-03-2022_ - [Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node](#aula-01)
* _11-03-2022_ - [Lesson 02 - Components and Metadata](#aula-02)
* _11-03-2022_ - [Lesson 03 - Programming with Metadata](#aula-03)

---

## <a name="aula-01">Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node</a>

* Bibliography and Lecturing methodology: github and slack.
* Tools: `kotlinc`, JDK 17 and gradle.
* Program outline in 3 parts:
  * Kotlin Type System and Reflection;
  * JVM Type System and Metaprogramming;
  * Iterators versus Sequences (`yield`). Generics and Reified type parameters.
* Project in 3 parts according to program outline.
***
* Managed Runtime or Execution Environment.
* Informally _virtual machine_ (VM) or _runtime_
* Historic evolution since Java to nowadays
* Examples of languages targeting JVM: Java, kotlin, Scala, Clojure.
* Examples of languages targeting Node: JavaScript, TypeScript, Kotlin.
* Java syntax similar to C and C++.
* Interoperability Java <> Kotlin supported by JVM.
* Distinguish between Programming Language `<versus>` VM
* [CLASSPATH](https://kotlinlang.org/docs/compiler-reference.html#kotlin-jvm-compiler-options)

## <a name="aula-02">Lesson 02 - Components and Metadata</a>

* **Component** - Reusable software unit, with:
  * IR - code in _intermediate representation_ (e.g. bytecodes, IL, other)
  * Metadata - auto description
  * Ready to use `=>` does not require static compilation.
  * API `=>` conforms to a public interface.
  * Indivisible `=>` 1 module (file)
* **Software development by Components**:
  * Reduce Complexity;
  * Promote Reuse.
* Developer roles:
  * Provider - provides a component with a well-known API (e.g. `Point`)
  * Client - uses the component from a provider to build an Application, or another component (e.g. `App`).
* **Unmanaged** `<versus>` **Managed**
* Static `<versus>` Dynamic link
***
* Building **unmanaged** components with static link:
    * NOT a unit, but two parts instead: _header_ + _obj_
    * Need of a header file that describes the component content
    * Different _builds_ for different architectures
    * **Structural** modifications (new _header_) `=>` compilation + link
    * **Behavioral** modifications `=>` link
* Demo with an **unmanaged** `App` using a `Point`.
* Demo with a **managed** `App` using a `Point`.
  * **Jitter** (just-in-time compiler) - compiles IR to native code (e.g. x86, amd64, ppc) at runtime
  * **Dynamic link** - `Point.class` on `App` compilation + link at runtime.
  * **Lazy Load** - `Point.class` is loaded only when needed 

## <a name="aula-03">Lesson 03 -  Programming with Metadata</a>

* Using Java disassemble tool: `javap -c ...`
* Highlight **metadata** and intermediate representation (bytecode or IL)
* Implicit definitions:
  * default constructor: `<init>` (Java)
  * call base constructir: `invokespecial Object."<init>"`
* **dependencies**: Java `classpath`
***
* Kotlin Type System
* **Reflection**  _object oriented_ API for _metadata_

