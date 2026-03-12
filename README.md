Fundamental constants and enumerations.

Some of their values are commonly known, for example, the `HOURS_COUNT_IN_STELLAR_DAY` is **24** and 
  `MAXIMAL_DAYS_IN_MONTH` is **31**.
However, without being stored to the constants with clear names, it will be the 
  [magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming)).
Such constants even should be out-of-box in programming language.


## Content

### Email

| Constant name                    | Type                                 | Value                                                  |
|----------------------------------|--------------------------------------|--------------------------------------------------------|
| `Email.MAXIMAL_CHARACTERS_COUNT` | ushort                               | 320                                                    |
| `Email.MINIMAL_CHARACTERS_COUNT` | byte                                 | 3                                                      |
| `Email.VALID_PATTERN`            | System.Text.RegularExpressions.Regex | `/^\w+(?:[.-]?\w+)*@\w+(?:[.-]?\w+)*(?:\.\w{2,3})+$/u` |
