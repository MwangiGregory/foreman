---
name: cpp-conventions
description: "C++ conventions: design, modules, ownership, interfaces, error handling and tools. Read before designing, writing, editing or reviewing C++."
---

# C++ conventions

Two goals decide every close call: the code is **easy to change**, and it asks little of the reader.

A project's own written rules and configs win over this file. For comments, follow the `foreman:code-comments` skill.

**Existing code** may have a naming, layout or error style that differs from this file with no written rule behind it. Ask
the user once whether to move to the style here, with one or two samples: as its own group in a review, or at the end of
other work. Until they agree, match the style already there. Offer to write their answer in the project's docs, so nobody
asks again.

## When the user runs `/foreman:cpp-conventions`

This is a review: propose first, edit after approval. When the skill loads by itself during other work, skip this section
and follow the rules.

1. Scope: the files or folder the user names, otherwise the current uncommitted changes. If there are none, ask.
2. Read all of the scope and find every place that breaks a rule below. Leave the files unchanged.
3. Group similar issues. For each group print a number, the rule, how many places and in which files, and one or two
   before-and-after samples that stand for the rest. Put the groups that matter most first.
4. Ask which groups to apply, then stop and wait.
5. Apply only the approved groups, in every place counted. Report anything that turned out different from its sample.
6. The approval step is a trial, and the goal is for this skill to run on its own. If the user approved every group
   unchanged, end by asking: "Should I remove the approval step from this skill?" On a yes, rewrite this section so a
   review fixes everything it finds, then reports the groups and samples, and still asks once about existing style. Otherwise, ask which rule needs changing so the
   next review gets it right.

## Design

- Name modules and types with the problem's own words.
- Start with a **deep module**: a small public interface that hides a lot of work. Split it only when parts change for
  different reasons. Many tiny classes wired together through constructors are hard to follow.
- Keep the details out of public headers.
- A module creates its own internal parts. Pass in only what it can't own: hardware, time, network, shared resources.
  Connect the top-level modules in one place, usually `main`.
- Dependencies point inwards. Core logic includes no hardware, operating system or vendor headers. When it needs something
  from outside, the core defines the interface and the outer code implements it.
- Inherit only for "can be used in place of", never to share code.

## Files and headers

- One folder and one build target per module, as a starting point to fine-tune per project. Name it after the problem:
  `utils`, `common` and `helpers` are not modules.
- Name files and folders in `snake_case`.
- Public headers go in `include/<project>/<module>/`, with a `<submodule>/` level when needed. All other files go in
  `src/`. Tests go where the project puts them.
- Modules never depend on each other in a circle.
- One main type or topic per `.hpp` and `.cpp` pair, named after it.
- Include guards named after the full include path: `LIBRARY_LENDING_MEMBER_HPP`.
- Include public headers by full path: `<library/lending/member.hpp>`.
- Every header compiles on its own and includes what it uses. Each `.cpp` includes its own header first, then a
  blank line, so the formatter leaves it on top.
- No `using namespace` in headers.

## Ownership

- Default to C++20.
- Every resource has one clear owner and is freed by a destructor.
- Own with a plain member or local first, then `unique_ptr`. Use `shared_ptr` only when there is no single owner.
- Raw pointers and references only borrow, and the owner outlives the borrower. Borrow with `&`; use `*` only when it may be
  missing.
- Keep borrows of dynamically allocated objects brief, including spans and `string_view`s: the memory can move or be freed,
  for example when a vector grows. Use spans as parameters, not as class members. To remember an item, store its ID. A class may keep a reference to something that clearly
  outlives it, such as a driver created in `main`.
- Rule of zero: let the members do the copying, moving and freeing. If a resource has no owning type, write a small one that
  does only that, and handles all five functions or deletes copying.
- Leave out empty destructors: they stop the compiler from making the move functions.
- An interface class has `virtual ~Name() = default;`.
- Mark constructors that take one argument `explicit`.
- Create with `make_unique`, a container or a plain object, never plain `new` and `delete`.

## Threads and lifetimes

- Prefer not to share: give data to one thread, and pass copies or messages between threads.
- Data that threads must share sits inside one type that does its own locking, with `scoped_lock`. Use `std::atomic` for
  a single value.
- A thread is owned like any resource: something stops it and waits for it before the data it uses goes away.
- Break a `shared_ptr` cycle with `weak_ptr`.
- Return a value, never a reference or view to a local.
- Prefer a standard algorithm to a hand-written loop when it says what the loop is for.

## Interfaces

- **Model the problem's values as types.** A value with a rule, a unit or an identity gets a type named in the problem's
  words, such as `Volume` or `TrackId`, that can't hold a wrong value. Use the platform's time type for durations. A value
  with no meaning in the problem, such as a loop counter, stays plain.
- **Check once, at the edge:** check an uncertain value where it enters, then pass a type that is always valid.
- Use `enum class`, never a plain `enum`, and use it instead of a `bool` parameter.
- Return results instead of filling output parameters, with a small struct for several. If there may be none, return
  `std::optional`, not a flag or a special value like `-1`.
- Small values go by value, big ones by `const&`. `unique_ptr` by value takes ownership.
- Pass a run of items as `std::span`. When a C or vendor API needs a pointer and a size, convert at that call only.

## Everyday code

- Give every variable a value where you declare it, with braces: `int count{0};`. Use `( )` for a container's size: `std::vector<int>(3, 0)`.
- `const` unless it must change, in the smallest scope.
- `auto` when the type is obvious or long. Loops use `const auto&`, or `auto&` to change the items.
- Start with plain code. Use a template when the same code serves several types known at build time, with a concept on each
  parameter that has requirements. Use an interface when the type is chosen at run time.
- Make fixed values `constexpr`, and name them in `UPPER_SNAKE_CASE`: `MAX_VOLUME`. Global, `static` and class constants
  and macros use the same style. A local `const` that holds a computed result stays `snake_case`.
- Start macro names with the project name: `LIBRARY_LOG`.
- Functions that act start with a verb: `save_settings`. Yes/no functions read like a question: `is_valid`. Spell words out.

## Errors

Ask of each check: "if this is false, what do I do next?"

- **"Fix our code":** a bug. Use `assert`. Release builds remove it, so keep needed work outside it.
- **"Handle it while running":** an expected failure, such as anything from users, files, networks or hardware. Return it:
  - `optional` when "there isn't one" says enough.
  - `expected` when the caller needs to know why: `tl::expected` in C++20, `std::expected` in C++23.

Then:

- Mark functions that can fail `[[nodiscard]]`.
- Each module has its own error type, named in the problem's words: `ConfigError::out_of_range`.
- If a library throws, catch it at that call and return an error.
- Handle an error where the program can do something useful about it. Otherwise pass it up.

## Tools

- Before choosing or building a tool, research what the platform and framework already provide, such as memory checks, test
  runners, profilers and linters. Note the findings in the project.
- `.clang-format` and `.clang-tidy` are the source of truth for layout and naming. Project docs link to them. If a
  project has neither a config nor a style of its own, use the naming in [templates/.clang-tidy](templates/.clang-tidy). For a new
  project, or when the user asks, copy both from [templates/](templates/) and set `HeaderFilterRegex` to the project's
  source folders. The config needs a recent `clang-tidy`: version 14 cannot read it.
- To switch off a lint rule, do it on that one line, with the reason.
- Warnings are errors for our own code, but not for outside libraries.
- Tests run with the address and undefined-behaviour sanitizers on, and code with threads also
  runs with the thread sanitizer, in a separate build. For embedded projects, the core logic's tests run on the
  developer's computer.

## Before you finish

Find out how this project builds and runs its tests, from its docs, build files and CI. Run the tests that cover your
change. If you can't find or run them, tell the user. Then go through your diff against each section above and fix what does
not follow it, except a style you are matching under "Existing code".
