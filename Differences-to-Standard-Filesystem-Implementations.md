# Differences Between Actual std::filesystem Implementations and ghc::filesystem
This page tries to collect test cases from the unit tests that currently fail when run against an existing C++17 std::filesystem implementation of more current enough compilers.

## 30.10.8.4.6 path native format observers [fs.path.native.obs]

```cpp
  CHECK( fs::u8path("\xc3\xa4/\xe2\x82\xac\xf0\x9d\x84\x9e").u16string() == std::u16string(u"\u00E4/\u20AC\U0001D11E") )
due to unexpected exception with messages:
  filesystem error: Cannot convert character sequence: Illegal byte sequence
```
**GCC 8.1, 8.2, 8.3:** I had observed this with GCC 8.1/8.2 on Ubuntu 18.04 and macOS, and GCC 8.3.0 on Wandbox. The compiler doesn't recognize the valid Unicode codepoint U+1D11E. (see [GCC issue 90281](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=90281))

## 30.10.8.6.1 path inserter and extractor [fs.path.io]

For an `std::ostringstream` filled by:

```cpp
std::ostringstream os;
os << fs::path("/root/foo bar");
```

and this failure:

```cpp
  CHECK( os.str() == "\"\\\\root\\\\foo bar\"" )
with expansion:
  ""/root/foo bar"" == ""\\root\\foo bar""

  CHECK( os.str() == "\"\\\\root\\\\foo\\\"bar\"" )
with expansion:
  ""/root/foo\"bar"" == ""\\root\\foo\"bar""
```


**MSVC++ 14.16:** The standard describes the effect of the path inserter as: *"Equivalent to: os << quoted(p.string<charT, traits>());"* and `fs::path::string` is one of the native format observers that MSVC returns a backslashed path for. Still the stream inserter outputs the generic format (that Windows API will accept) and this seems inconsistent.

## 30.10.15.2 canonical [fs.op.canonical]

```cpp
  CHECK_THROWS_AS( fs::canonical(""), fs::filesystem_error )
because no exception was thrown where one was expected:
```

**Clang 7, GCC <8.3, MSVC++ 14.16:** This seems to be a violation of the standard, as 30.10.15.2 (4) specifies
*"`!exists(p)` is an error."* and the compiler reports `false` for `exists("")`.
My guess is, they first call `absolute(p)` and after that, `p` is not empty and `exists(absolute(""))` is normally `true` as it is the current directory path.

With GCC 8.3.0, the GCC implementation also treats this as an error.


## 30.10.15.3 copy [fs.op.copy]

```cpp
  REQUIRE_NOTHROW( fs::copy("dir1", "dir3", fs::copy_options::create_symlinks | fs::copy_options::recursive) )
due to unexpected exception with message:
  filesystem error: in copy: Is a directory [dir1] [dir3]
```

**Clang 7, GCC 8, MSVC++ 14.16:** The compilers complain about a copy call with `fs::copy_options::recursive` combined
with `fs::copy_options::create_symlinks` or `fs::copy_options::create_hard_links` if the
source is a directory. There is nothing in the standard that forbids this combination
and it is the only way to deep-copy a tree while only create links for the files.
There is [LWG #2682](https://wg21.cmeerw.net/lwg/issue2682) that supports this
interpretation, but the issue ignores the usefulness of the combination with recursive
and part of the justification for the proposed solution is "we did it so for almost two years".
But this makes `fs::copy` with `fs::copy_options::create_symlinks` or `fs::copy_options::create_hard_links`
just a more complicated syntax for the `fs::create_symlink` or `fs::create_hardlink` operation to create
a single link. I'm not sure, if that was the intention of the original writing.
As there is another issue related to copy, with a different take on the description,
I keep my version the way I read the description, as it is not contradicting the standard and useful. I might need
to change that, if the final solution the LWG comes up with will lead to a definitive wording in the standard.

*Note:* As the current draft leading to C++20 explicitly defines this as an error, I guess, I will adapt to this behaviour, even if I think it is a strange reduced usability of the `create_symlink` option.

## 30.10.15.12 equivalent [fs.op.equivalent]

```cpp
  CHECK_THROWS_AS( fs::equivalent("foo", "foo3"), fs::filesystem_error )
because no exception was thrown where one was expected:
  This test expects LWG #2937 result conformance.

  CHECK( ec )
with expansion:
  system:0
with message:
  This test expects LWG #2937 result conformance.

  CHECK_THROWS_AS( fs::equivalent("foo3", "foo"), fs::filesystem_error )
because no exception was thrown where one was expected:
  This test expects LWG #2937 result conformance.

  CHECK( ec )
with expansion:
  system:0
with message:
  This test expects LWG #2937 result conformance.
```

**GCC 8:** With [LWG #2937](http://www.open-std.org/jtc1/sc22/wg21/docs/lwg-defects.html#2937) was specified,
that it is an error if either of the given path objects doesn't resolve to an existing file and `ghc::filesystem`
follows this rule (but there is a define at the top, where this can be disabled). Clang 7 follows 2937
