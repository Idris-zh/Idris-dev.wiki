This post is a proposal for adding unicode support for strings in
Idris.


## How Strings Currently Work

My understanding of how strings currently work in Idris is as follows:

  - Literal strings in the Idris source code are represented as Haskell
    `String`s during compilation. The C backend escapes non-ASCII
    characters when these are written out as C-string literals.

  - Literal characters in the Idris source code are represented as
    Haskell `Char`s during compilation. These are mapped to `int`s in the
    C backend.

  - Idris has built-in types `String` and `Char`. Occurences of these
    types in Idris code are mapped in TT to the constructors `StrType`
    and `AType ITChar` of the data type `Const`. `AType` stands (as
    far as I understand) for *arithmetic type*.
    <!--
    FIXME: Where are these defined as built-ins?
    They are recognized by the `constant` parser in `ParseExpr.hs`.
    -->

  - There are the following primitive functions on `String`s and `Char`s
    which may or may not be implemented by the different backends. These
    are given in `src/IRTS/Lang.hs`.

    ~~~{.Haskell}
    -- Primitive operators. Backends are not *required* to implement all
    -- of these, but should report an error if they are unable
    data PrimFn =
        -- ---- 8< ----
        | LStrHead
        | LStrTail
        | LStrCons
        | LStrIndex
        | LStrRev
        | LStrConcat
        | LStrLt
        | LStrEq
        | LStrLen
        | LIntStr IntTy
        | LStrInt IntTy
        | LFloatStr
        | LStrFloat
        | LPrintNum
        | LPrintStr
        | LReadStr
        | LChInt IntTy
        | LIntCh IntTy
        -- ---- >8 ----
    ~~~

  - `libs/prelude/Prelude/Strings.idr` defines functions on `String`
    in terms of the primitive string functions described above.
    `libs/prelude/Prelude/Chars.idr` uses the primitive function
    `LChInt` and `LIntCh` and defines a more functions for characters
    based on these.

  - Functions for reading from and writing to file handles are defined
    in `libs/prelude/Prelude.idr` and `libs/prelude/IO.idr`. These are
    defined by calls via the foreign function interface and make use
    of the fact that `String`s and `Char`s are easily convertible to
    `FString` and `FInt`.



## The Proposal

**Scope:** My goal is to support unicode strings by making the least
invasive changes now. String handeling will no doubt be improved in
the future, but this is outside of the scope of the current changes.


The proposal consists of the following changes:

### Literals

  - Idris source files will be expected to be UTF-8 encoded (everything
    else is a compile time error).

  - Literal strings and characters are thus UTF-8 encoded.

  - Unicode escapes: It may be necessary to give characters by
    escaping some code points. Such code points can be given by
    '\\uXXXX' where 'XXXX' is the code point given as hexadecimal
    number.

    <!--
    FIXME: Figure out if this is actually true for Haskell.
    Answer: No, this does not seem to work in Haskell. I think it is
    a good idea to support it anyway.
    -->

### Built-in Types

  - The Idris built-in type `String` will be unicode capable. To
    make this as obvious as possible it will be renamed to `UStrType` in
    the internal representation.

    <!--
    FIXME: Figure out what relation the Idris-side `String` and
    `StrType` have and if having a new internal type is really
    necessary.
    -->

  - A new built-in type `ByteString` will be introduced. Internally this
    will map to the `BStrType`.

  - A `Char` will represent a unicode code point.

### Primitive Functions

  - The built-in primitive functions will need versions for unicode and
    byte strings. Some will only need to be implemented for one of the two.

      + Both unicode and byte string versions:

        `LStrHead `, `LStrTail `, `LStrCons `, `LStrIndex `,
        `LStrRev`, `LStrConcat `, `LStrLt `, `LStrEq `, `LStrLen`


      + Only unicode (byte string versions may be done in user space if
        needed):

        `LIntStr IntTy `, `LStrInt IntTy`, `LFloatStr`, `LStrFloat`,
        `LPrintNum `,


      + Only byte string:

        `LPrintStr`, `LReadStr`

        <!--
        FIXME: I am actually not sure if this is a good idea for the
        last 3. Maybe they should be unicode.
        -->

    It is expected that we will have more user space functions that wrap
    the respective primitive versions for convenience.

  - Characters will work with the new unicode characters.

    `LChInt IntTy`, `LIntCh IntTy`

    No such functions are required to work with byte characters, these
    are just bytes ;)


  - Conversion functions: Additionally, the following primitive
    functions will be introduced to convert between unicode and byte
    strings:

    `LFromUtf8`: Takes a byte string which must be legal UTF-8 and
    returns a unicode string (or produces an error if the byte string
    is not legal UTF-8).

    `LToUtf8`: Takes a unicode string and returns the UTF-8
    representation as a byte string.

    `LUStrToFStr`: Convert a unicode string to a string accepted by the
    FFI.

    `LFStrToUStr`: Convert a FFI string to a unicode string.

    Other conversion functions (e.g. `LFromUtf16`) are possible but need
    not be primitives (although this may be more efficient for backends
    which use these encodings internally for their strings).

    <!--
      + FIXME: How can this work when different backends have different
        encodings?

        Answer: I think what we will need is different functions for the
        different encodings. I can't see how other things make sense.
        This is nice and explicit.

      + FIXME: I am actually never sure which one should be called `encode`
        and which one should be called `decode`.

        Answer: I think this is OK.
    -->

### Foreign Function Interface

Another important point is the foreign function interface. For calling
C functions the case is fairly easy: We need to send C strings, which
are basically byte strings with a null byte in the end. This could be
represented in userspace.

The case is trickier for other FFIs, e.g. for JavaScript. These will
probably want to use unicode strings if their backends have these
built-in. How can we handle this in the FFI? I think the respective
backends need to be responsible for mapping unicode strings to
FString. This seems to make sense, since both the internal string as
well as the foreign string representation are backend specific.


### Functions in the Prelude

Additionally functions in the prelude, especially in `Prelude.idr` and
`IO.idr` and `Prelude/Char.idr` will have to be updated. The functions
dealing with `IO` in `Prelude.idr` and `IO.idr` will need to work with
`ByteString`s and convert to and from Unicode correctly. The character
functions will have to be beefed up to deal with all of unicode.^[I
hope that I can steal most of these things from Rust's
implementation.]  I believe that most functions `Prelude/String.idr`
can stay the way they are.


## Discussion

### Why have both Unicode Strings and Byte Strings?

At first I thought that we would really only need to have a byte
string primitive in the language. Unicode strings could simply be
decoded to and encoded from byte strings in userspace. However, since
we support several backends (which I think is actually quite a
feature) I believe that it is essential to have primitive types for
both byte strings and unicode strings. Some of the backends have a
native representation of unicode strings (e.g. JavaScript and Java)
and will want to reuse this representation (interoperability with
existing code is enough of an argument).


## Internal Representation of Unicode Strings

This still leaves us with the question of how we will encode unicode
strings in the backends we control (C and LLVM).

Note that the choice of the internal representation is fairly
orthogonal to the rest of this proposal: Since the representation is
opaque in user space it can be swapped out later.

That said, I believe that unicode strings should be UTF-8 encoded.
UTF-8 has the following advantages:

- It is the most space efficient encoding.

- It is the de-facto standard in the *nix world and on the net. This
  avoids re-encodings.

- It is not byte-order sensitive.

- It is backward compatible: 7-bit ASCII strings are falid UTF-8. No
  null bytes.

The main disadvantage is that UTF-8 does not allow O(1) string
indexing.

I think this might actually be an advantage, because indexing does not
seem to be a very common operation with strings. Furthermore, giving
up O(1) indexing allows us to choose more advanced internal
representations (e.g. finger trees of UTF-8 encoded string chunks or
something such) which will perform other common string operations
(e.g. appending and prepending) more efficiently.

Rust, Go and Ruby currently use UTF-8 as their internal representation.



## Additional Ideas (aka Future Work)

- Operations on strings should be abstracted into one or more
  typeclasses. This will allow us to swap in a different string type
  (e.g. a lazy string) where appropriate. Many properties are probably
  already covered by common typeclasses (e.g. Foldable, Traversable,
  Monoid).

- We may want to have more (non-primitive) string types (e.g. lazy
  unicode and byte strings) in the future.

- We probably want to have more efficient primitive string operations.
  This will likely include destructive update, I am not sure what the
  right way to do this is in Idris (Haskell's ST Monad?).

- Heavier string and unicode operations (e.g. transcoding,
  normalization, ...) will be implemented in a separate library (and
  may be backend specific - in C/LLVM we may want to depend on ICU).


## Related Work

* [Effects.Memory]

    - Raw memory handling for Idris' effects library


* [Data.Buffer]

    - Raw memory blocks with copy-on-write semantics.


* [Ziman's Data.Text][Data.Text]

    - Uses Idris's build in Strings for storing byte strings

    - Uses its byte strings to store encoded strings (with an encoding)

    - Can encode code points to utf-8 and back.

    - Doesn't use Data.Buffer

* [Haskell's Data.Text][Haskell.Data.Text]

* [Haskells Data.Text.ICU][Haskell.Text.ICU]

--------------------------------------------------------------------------------

## Appendix: String Encodings

Some additional thoughts on the common unicode string encodings out
there:

### UTF-8

UTF-8 has the following advantages (see also [UTF-8 Everywhere]):

- Space efficient: Common ASCII characters only take one byte. This
  is very common, because text processed by a computer (textfiles,
  XML, HTML, ...) often contain a large number of control characters.
  UTF-8 characters take at most 4 bytes, this is the same 'worst-case'
  as other encodings.

- Prevalent: UTF-8 is the default encoding on *nix systems and also
  used for much of HTML and XML and other text-based file
  formats. This means such text must not be encoded when read or
  decoded when written, which is makes this format more efficient.

- Not byte-order sensitive.

- Backwards compatible: 7-bit ASCII is valid UTF-8. No null bytes.

And the following disadvantages:

- No constant time string indexing (see separate point why I think
  this is acceptable).

UTF-8 is now used as the internal encoding for strings by Rust, Go and
Ruby.


### UTF-16

UTF-16 was initially the same as UCS-2. It was intended as a
fixed-byte-width character encoding but is now also variable
width because unicode code-points have 21 bits.

This is what Java and C# use. At least in the case of Java this was
motivated by historical reasons, in C# I am not so sure (maybe it was
chosen because this encoding is prevelant in Windows).

It can be argued that this encoding has the worst of variable-width
and fixed-width encodings: It requires a byte-order-mark and is less
memory efficient than UTF-8 for much text that is found on a computer.
One also loses constant time character indexing. *However*, 4-byte
characters appear sufficiently infrequently that many implementations
don't get them right.^[[UTF-8 Everywhere], [Should UTF-16 be
considered harmful?]].


### UTF-32 / UCS-4

UTF-32 is fixed width encoding which uses four bytes per character.

This has the advantage of giving strings which allow O(1) access.

However, this encoding is very space-inefficient. Unicode needs at
most 21 bits to represent all characters, which means that 9 of the 32
bits of each character will never be used. This is in addition to the
fact that many characters are in the 7-bit ASCII charset and will only
need one byte in UTF-8 and two bytes in UTF-16.


### Mixed Encodings

Python represents unicode strings in one of three ways: Either
as `latin-1` encoded, `UCS-2` (if there is at least one character
that is not in `latin-1`, or `UCS-4` (same as UTF-32) if there is
at least one characer that is not in `UCS-2`.

The advantage of this encoding is that all characters have the same
width. However, this encoding has the following disadvantages:

- UCS-4 is very space inefficient (see above). If there is a single
  character that is not in the base plane (such as, for example, an
  emoji simlie), then the entire string has to be UCS-4 encoded.

- Re-encoding: if a character is appended to a string and this new
  character is outside of the previously used character set the entire
  string has not only to be copied but must also be re-encoded.

- Byte-ordering: Multi-byte encodings other than UTF-8 have the byte
  ordering issue which increases the error potential.

- Re-encoding of strings from elsewhere: A lot of text nowadays is
  UTF-8 encoded and a lot of protocols have UTF-8 as their standard
  encoding^[[UTF-8 Everywhere]]. Reading these strings requires an
  additional encoding step and writing them back requires a decoding
  step.

- Encoding Complex: The implementation seems quite complex. The main
  benefit of this approach seems to be that one has constant time
  indexing.

--------------------------------------------------------------------------------

## Appendix: References

- [Armin Ronacher's summary on utf-8 for internal encodings][RonacherSummary]

- [UTF-8 Everywhere] lists arguments for using UTF-8 as the universal
  string encoding.

- [Should UTF-16 be considered harmful?] Discusses some disadvantages of UTF-16

[RonacherSummary]: http://lucumr.pocoo.org/2014/1/9/ucs-vs-utf8/
[UTF-8 Everywhere]: http://utf8everywhere.org
[Should UTF-16 be considered harmful?]: http://programmers.stackexchange.com/questions/102205/should-utf-16-be-considered-harmful
[Data.Buffer]: https://github.com/idris-lang/Idris-dev/blob/master/libs/base/Data/Buffer.idr
[Data.Text]: https://github.com/ziman/text
[Effects.Memory]: https://github.com/idris-lang/Idris-dev/blob/master/libs/effects/Effect/Memory.idr
[Haskell.Data.Text]: https://github.com/bos/text
[Haskell.Text.ICU]: https://github.com/bos/text-icu
