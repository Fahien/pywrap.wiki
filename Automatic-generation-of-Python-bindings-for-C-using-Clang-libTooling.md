Generating [Python bindings for C++](https://docs.python.org/2.7/extending/extending.html) means writing a lot of code, mostly repeating what we already have written in C++. This can be a tedious process for a large codebase, but can be automated using [Clang libTooling](https://clang.llvm.org/docs/LibTooling.html).

We can annotate the elements we want to *wrap* using a custom string:
```cpp
__attribute__( ( annotate( "custom" ) ) )
```

Let us consider a simple source file:
```cpp
// custom-attribute.h
#ifndef CUSTOM_ATTRIBUTE_H_
#define CUSTOM_ATTRIBUTE_H_

#define custom __attribute__( ( annotate( "custom" ) ) )

namespace cus
{

int get_answer() custom
{
	return 42;
}

} // namespace cus

#endif // CUSTOM_ATTRIBUTE_H_
```

You can dump the AST using clang++:
```cpp
$ clang++ -Xclang -ast-dump -fsyntax-only -x c++ custom-attribute.h

TranslationUnitDecl 0x7fd40f02e4e8 <<invalid sloc>> <invalid sloc>
|-[...]
`-FunctionDecl 0x7f8e99063bb8 <custom-attribute.h:4:16, line:9:1> line:6:12 get_answer 'int ()'
  |-CompoundStmt 0x7f8e99063d28 <line:7:1, line:9:1>
  | `-ReturnStmt 0x7f8e99063d10 <line:8:2, col:9>
  |   `-IntegerLiteral 0x7f8e99063cf0 <col:9> 'int' 42
  `-AnnotateAttr 0x7f8e99063c58 <line:4:31, col:48> "custom"
```
You can notice `AnnotateAttr` and the string `"custom"` at the end of the line.

Using clang-query you can prototype a match string:

```sh
$ clang-query custom-attribute.h -- -Xclang -ast-dump -fsyntax-only -x c++

clang-query> match decl( hasAttr( "attr::Annotate" ) )

Match #1:

/Users/admin/Documents/C++/attribute/custom-attribute.h:6:1: note: "root" binds here
custom int get_answer()
```

We can translate this into a [Clang Matcher](https://clang.llvm.org/docs/LibASTMatchersTutorial.html):

```cpp
// Match classes with custom attribute
auto has_annotate   = clang::ast_matchers::hasAttr( clang::attr::Annotate );
auto custom_matcher = clang::ast_matchers::decl( has_annotate ).bind( "CustomTag" );

clang::ast_matchers::MatchFinder match_finder;
match_finder.addMatcher( custom_matcher, handler );
```

The handler should have a `run` callback which will get a result of the matching as an argument. This method should override `clang::ast_matchers::MatchFinder::MatchCallback::run`:

```cpp
void CustomHandler::run( const clang::ast_matchers::MatchFinder::MatchResult& result )
{
	if ( auto decl = result.Nodes.getNodeAs<clang::Decl>( "CustomTag" ) )
	{
		if ( auto annotate = decl->getAttr<clang::AnnotateAttr>() )
		{
			if ( annotate->getAnnotation() == "custom" )
			{
				// We have found a decl with our custom annotation
				generate_bindings( decl );
			}
		}
	}
}
```

Generating the bindings means writing C code using the Python library to encapsulate the annotated [Decl](https://clang.llvm.org/doxygen/classclang_1_1Decl.html#details) (variable, function, struct, etc.).

Let us consider the function:
```cpp
int get_answer()
```
We need a Python interface with same name, parameters, and return type. Types need particular care, because there is no direct correspondence between C++ types and Python types. They need to be converted using the [Python/C API](https://docs.python.org/2.7/c-api/concrete.html) into [PyObject](https://docs.python.org/2.7/c-api/structures.html#c.PyObject)s, which means the signature of the wrapper will be something like that:
```cpp
static PyObject* py_get_answer( PyObject* self, PyObject* args );
```
You can notice it needs a `self` parameter. That is because the method should belong to a module. I choosed to create a module named after the enclosing `cus` namespace. The second parameter is a pointer to a tuple which will be ignored. This is how a method can be registered in a module symbol table:
```cpp
static PyMethodDef cus_methods[] = {
 { "get_answer", py_get_answer, METH_NOARGS, "Answer documentation" },
 { NULL, NULL, 0, NULL } // sentinel
};
```
Then an init function for the module needs to be defined:
```cpp
PyMODINIT_FUNC init_cus()
{
	Py_InitModule( "cus", cus_methods );
}
```

We can generate that code by querying all the information we need from the annotated `Decl`, using the powerful [Clang AST](https://clang.llvm.org/docs/IntroductionToTheClangAST.html). To see how I proceed you can have a look at the [Pywrap repository](https://github.com/Fahien/pywrap/).