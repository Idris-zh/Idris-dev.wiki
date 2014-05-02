This page is a placeholder for information regarding adding unicode support to Idris.

## Ideas for the Implementation

@edwinb suggested adding internal UChar and UString datatypes for unicode chars and strings and switching the parser over once they work well. This seems like a good idea.

## Internal representation

It seems that UTF-8 will be good for an internal representation of strings. This is what Rust does, see also [this overview][RonacherSurvey].

## Related work

[Ziman's Data.Text](https://github.com/ziman/text)

[Data.Buffer](https://github.com/idris-lang/Idris-dev/pull/816)

[RonacherSurvey]: http://lucumr.pocoo.org/2014/1/9/ucs-vs-utf8/