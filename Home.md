Welcome to the basic-utils wiki!

## 1.6.4
_2024-10-13_
- Upgraded dependencies

## 1.6.3
_2023-03-08_
- Upgraded dependencies

## 1.6.2
_2022-12-22_
- Upgraded dependencies
- Fixed maven warnings
- Changed three existing dependencies to be test dependencies

## 1.6.1
_2022-12-13_
- `State` uses `JsonOrdered` instead of `JSONObject`. Thus the returned json is in insert order.

## 1.6.0
_2022-12-13_
- Added `JsonOrdered`
- Upgraded dependencies  

## 1.5.7
_2022-09-13_
- Upgraded dependencies  

## 1.5.5
_2022-09-07_
- `Thrower` now supports validation of longs

## 1.5.3
_2022-08-30_
- `EnvironmentVariables` added.
`EnvironmentVariables` supports a dynamic set of environment variable readers. Out of the box three readers exist: `SystemEnvVarReader`, `PropertyFileEnvVarReader` and `HttpEnvVarReader`.

## 1.4.3
_2022-06-01_
- Upgraded dependencies  

## 1.4.2
_2021-10-21_
- Upgraded dependencies  

## 1.41
_2020-11-19_
- New method `Thrower.throwIfNotMatchesRegex`

## 1.40
_2020-10-21_
- Upgraded dependencies  

## 1.39
_2020-01-03_
- Upgraded dependencies  

## 1.38
_2019-07-24_
- Upgraded dependencies  

## 1.37
_2019-04-09_
- Crypto moved to its own [repo](https://github.com/Schinzel/crypto)  

## 1.36
_2019-03-06_
- ICipher
    - New method: `encrypt(byte[])`
    - New method: `decryptToByteArray(byte[])`
- CipherLibrary
    - New method: `encrypt(int, byte[])`
    - New method: `decryptToByteArray(byte[])`


## 1.35
_2018-10-04_
- New interface `IName.getMyName()` and new method `ConfigVar.getValue(IName)`. The purpose of this interface is to let enums implement the interface as to get less verbose code when working with enums and ConfigVars.
- Removed Codacy as the code coverage broke again. 

## 1.34
_2018-08-09_
- Str
    - New method: `throwRuntime`. Throws the string held as a runtime exception.

## 1.33
_2018-08-07_
- Str
    - `getString` -> `asString`
    - `castToUtf8Bytes` -> `asUtf8Bytes`
    - `castToInt` -> `asInt`
    - `castToLong` -> `asLong`
- Thrower
    - Reinstated: All `throwIfVar[...]`-methods now return the value to check.
    - New method: `createInstance`. Creates instance that allows chaining of methods. 

## 1.32
_2018-06-22_
- New utility classes for intuitive concise file operations:
    - FileReader
    - FileWriter
    - ResourceReader
- Upgraded dependencies
- Reinstated EmptyObjects
- Cache
    - Added method `getValues` 
- Timekeeper. More concise method names:
    - `startLap` -> `start`
    - `stopLap` -> `stop`
    - `stopAndStartLap` -> `stopAndStart`
- Thrower
    - Added method: `throwIfVarEmpty(List/Map)`
    - Moved to package `thrower`
    - Removed Thrower instance return

## 1.31
_2017-10-27_
- Checker 
    - `is[Not]Empty(List<T>)` -> `is[Not]Empty(Iterable<T>)`
    - `isEmptyVarArgs` change check from (null or zero length or first element null) to (null or zero length or (length zero and first element null))

- Str
    - Renamed method `pln` -> `writeToSystemOut`
    - Renamed method `plnWithPrefix` -> `writeToSystemOutWithPrefix`

## 1.30
_2017-10-01_
- Timekeeper
    - Laps are returned in insertion order.
- ValuesWithKeys
    - Can set custom maps to override the default TreeMap with alphabetical sort order. 
    - `getUsingWildCards` renamed to `getWithWildCards`

## 1.29
_2017-09-15_
- RandomUtil: Greatly improved performance of `nextInt(min, max)`
- Named the package after the class `ValuesWithKeys` instead of the `namedvalues`

## 1.28
_2017-09-14_
- `ValuesWithKeys` and `IValueWithKey` are the new names instead of `NamedValues` and `INamedValue`.
- Thrower
    - Remove method `throwIfTrue(boolean expression, String message, String... keyValues)`
    - All `throwIfVar[...]`-methods now return the value to check.

## 1.27
_2017-08-08_
- RandomUtil: Bug fix: negative values for random int should be allowed. 

## 1.26
_2017-07-12_
- Checker
    - `is[Not]EmptyVarArgs(T...)` changed to `is[Not]EmptyVarArgs(String...)` as it is hard to avoid compiler and lint warnings when combining generics and varargs.
- EmptyObjects removed. Instead use:
    - Java's own `Collections.emptyList/Map`
    - Apache Commons Lang `StringUtils.EMPTY`
    - Apache Commons Lang `ArrayUtils.EMPTY_STRING_ARRAY`
- Ratio removed. Use Apache commons [BigFraction](http://commons.apache.org/proper/commons-math/userguide/fraction.html) instead
- State
    - Uses LinkedHashMaps instead of HashMaps as to preserve insertion order.
    - StateBuilder has new methods `ifTrue` and `endIf` for conditional adding of properties.
    - StateBuilder new method `addChildren(NamedValues)` for more concise syntax.
- Str
    - Renamed methods `a(int/float/double/long)` to `af` (as in append and format). 
    - Added methods for `a(int/float/double/long/boolean)` for appending without formatting. 
- SubString
    - Removed builder methods for setting start and end occurrence. 
    - Methods `startDelimiter` and `endDelimiter` has a second optional argument for setting occurrence. 
    - Occurrence is now set with enum for clearer code.
    - Can now find last occurrence of start or end delimiter.
- Timekeeper
    - Removed method `stop` for easier use. Is automatic when using `getResults`.
    - New method `stopAndStartLap` for more concise code. 
    - New method `getResults` for getting time measurement tree. 

## 1.25
_2017-07-12_
- Renamed `KeyValues` And `IValueKey` to `NamedValues` and `INamedValue`

## 1.24
_2017-07-02_
- ConfigVar - For loading (Heroku) config variables.
- Str
    - `writeToTempFile`
    - `appendToFile`
## 1.23
_2017-06-23_
- Removed JsonOrdered. Replaced with JSONObject constructor that takes a map as argument. 

## 1.22
_2017-06-22_
- Renamed Aes256 to more descriptive Aes256Gcm

## 1.21
_2017-06-22_
- Crypto added. Features:
    - Password protection
    - Encryption
    - Protection of PII

## 1.20
_2017-06-14_
- Removed Apache Commons dependency. Now only depends on Guava, JSON ordered and Lombok. 
- Replaced Hamcrest with jAssert
- Str
    - Added method plnWithPrefix.
    - Added methods castToInt, castToLong, castToUtf8Bytes
- Thrower
    - Removed the more verbose error message. 
    - Added method throwIfNull
- UTF8 handles null arguments gracefully

## 1.19
_2017-06-03_
- Added Str.ifTrue(cond) and Str.endIf()
- State and SubString toString returns the same as getString

## 1.18
_2017-05-09_
- SubStringer
    - Renamed to SubString
    - Rewritten with immutable design
- Thrower
    - More distinct methods names when working with variables. All methods validating variables 
    are named throwIfVar[...], e.g. throwIfVarEmpty
    - added throwIf[True/false] with a chained message method. 
- Timekeeper
    - Added method toStr
   

## 1.17
_2017-04-23_
- Checker now has isNotEmpty methods. 
- MapBuilder removed. Use Guava ImmutableMap.Builder instead.
- State
    - Property builders added
    - Properties optionally has units
- Str
    - Create constructor accepts string argument
    - Added windows line break white space
- SubStringer
    - Added method contains
    - Moved to its own package
    - Now supports finding a specific occurrence of a delimiter
    - Clearer method names
- Timekeeper output has units

## 1.16
_2017-03-24_
- StateBuilder handles null values without throwing errors.
- State has a public getStr

## 1.15
_2017-03-10_
- MiscUtil renamed to Sandman
- Sandman.snooze renamed to snoozeMillis
- Ratio added

