Welcome to the HNC wiki!

HNC is a macro language for C. It is not embedded in C but uses a new syntax and 
a new type system to express C programs. It can be used by humans to prototype
programs or separate functions in C or as an intermediate language for C generators.

When it's ready,

```
	fold f x0 l =
		x = x0
		p = l
		while *p != NULL
			x := f x *p
			p := p->next
		x		

	x = fold (\x y -> x + y + 1) 0 l
```

will get expanded into

```
	int x = 0;
	list_int *p = l;
	while (*p != NULL)
	{
		x += y + 1;
		p = p->next;
	}
```	
A key point is that control abstractions such as the one provided by the `fold` macro
above, though ubiqutous in code, cannot be abstracted away in C. Also note less 
punctuation, a full polymorphic type inference and genuine C memory model.


* [[The HN Compiler Design|Compiler-Design]]
* [[The Type Checker|Checker]]
* [[The IR Optimizer|Optimizer]]
* [[The C++ Generator|Cpp-Generator]]
