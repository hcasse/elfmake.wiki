# ElfMake

## For users

Bored of GMake clumsy syntax, exhausted by the limitation of CMake, lost in the arcanes of autoconf, ElfMake may be the solution. It is written in Python and supports Makefile, "make.py", also in Python, bringing the whole power of such a language. Scripts are relatively easy to write and modularity is also provided.

The example below show the "Hello, World!" example:

    #!/usr/bin/python
    from elfmake import *
    import elfmake.c as c
    
    c.program("hello", "hello.c")
    make()

Save it in a file named "make.py" and launch it with:

    > python make.py

Even better, make it executable:

    > chmod +x make.py
    > ./make.py

## For developer

I'm looking for developer interested in improving development tools like ElfMake to improve current module (like C support wit libraries, lex, yacc for example) or add new modules (OCAML, Python, Java, Gnome, Qt, etc).


