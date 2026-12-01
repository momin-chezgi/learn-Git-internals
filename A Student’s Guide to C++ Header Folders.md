
When you see a C++ include like:

```
#include "minigit/model/commit.hpp"
```

read it as a path starting from the project’s `include/` directory:

```
include/
└── minigit/
    └── model/
        └── commit.hpp
```

The folder name `minigit` identifies which project owns the header. The folders beneath it describe the header’s role.

## Why group headers under the project name?

Imagine two libraries both have a file called `config.hpp`. If every header lived directly in `include/`, their names would collide. Putting each project’s public headers in its own folder gives them distinct paths:

```
#include "minigit/config.hpp"
#include "another_library/config.hpp"
```

The project folder also keeps its public headers together as the library grows.

## What does `include/` mean?

`include/` is a common place for headers that other parts of the program are allowed to use. It marks a boundary:

```
include/minigit/    # public declarations
src/                # implementation files
```

A header declares _what_ a module offers. A `.cpp` file contains _how_ it works. For example, `include/minigit/staging/staging_area.hpp` can declare `StagingArea::add`, while `src/staging/staging_area.cpp` implements it.

## Why not call the folder `interface`?

That name would communicate that the files are interfaces, but it would not say which project they belong to. It would also give include paths like:

```
#include "interface/model/commit.hpp"
```

That path is less distinctive if the project later uses another library with an `interface/` folder. A project-named folder provides both organization and a unique include prefix.

## How does this relate to C++ namespaces?

A project folder often mirrors the project’s namespace:

```
#include "minigit/model/commit.hpp"

namespace minigit {
    class CommitHistory;
}
```

They are related conventions, but they are separate mechanisms. The include path tells the compiler where to find a file. The namespace groups names in C++ and helps prevent name clashes.

## Is `include/minigit/` required?

No. It is a convention, not a language rule. A small program could place headers directly in `include/`, or use another arrangement. What matters is that the layout is consistent and makes public versus internal code easy to recognize.

For Mini-Git, `include/minigit/...` means “these are Mini-Git’s public headers.” The more specific subfolders—`model`, `repository`, `staging`, and so on—show which module each header belongs to.