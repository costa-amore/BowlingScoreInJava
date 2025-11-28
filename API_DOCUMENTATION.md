# BowlingResults API Documentation

## Overview
`BowlingResults` exposes a single public API, `answer`, plus a small set of public constants that describe the bowling domain rules. The API accepts a compact, human-readable string that encodes an entire line of Ten-Pin bowling and returns the total numeric score according to standard scoring rules. Internally, the implementation parses the string into frames, identifies strikes and spares, and computes the running total by looking ahead to future frames when bonus points are required.

The class is entirely static, which makes it easy to call from any context (CLI, web service, test harness, etc.) without instantiating additional objects.

## Input Encoding Quick Reference
- **Frames:** Ten frames separated by `|` characters, e.g. `9-|8/|--|...`.
- **Bonus separator:** The original Cyber-Dojo format ends regulation frames with `||` followed by the bonus balls. `BowlingResults` normalizes this to a single `|`, so you may pass either `...|X|X||XX` or `...|X|X|XX`.
- **Symbols:**
  - `X` → Strike (automatically converted to numeric `10`).
  - `/` → Spare on the second throw of a frame.
  - `-` → Miss (converted to `0`).
  - `0-9` → Literal number of pins knocked down.

> Tip: Always provide placeholders for both throws in an open frame (e.g. `9-` for knocking nine then missing).

## Public API Surface
### Class: `BowlingResults`
Located at `src/BowlingResults.java`.

| Member | Type | Description |
| --- | --- | --- |
| `LAST_FRAME` | `int` (value `9`) | Zero-based index of the 10th frame. Useful if you build higher-level helpers that iterate with the same indexing scheme. |
| `FIRST_FRAME` | `int` (value `0`) | Index of the first frame. |
| `BONUS_FRAME` | `int` (value `10`) | Index that stores the bonus throws once the raw input has been split into frames. |
| `SPARE_VALUE` | `String` (`"/"`) | Symbol used to denote a spare. |
| `STRIKE_VALUE` | `String` (`"10"`) | Internal numeric token used after converting `X` to `10`. |
| `FIRST_THROW` | `int` (`0`) | Character index representing the first throw inside a frame token. |
| `SECOND_THROW` | `int` (`1`) | Character index representing the second throw inside a frame token. |
| `MAX_NR_OF_PINS` | `int` (`10`) | Upper bound for pins knocked down in a single frame or strike bonus. |
| `answer(String all_throws_result_list)` | `int` | Computes the total score for the supplied game string. Returns the accumulated score for frames 1–10, including strike/spare bonuses. |

### Method Details: `answer`
1. **Normalize input**: `preProcessingAllResults` strips misses (`-` → `0`) and collapses the double bar separator so the string can be split reliably.
2. **Split into frames**: The normalized string is broken into an array of frame tokens (0–9 for regulation frames plus entry 10 for bonus rolls when present).
3. **Evaluate frames**: Each regulation frame is examined in order. Strikes trigger `sumOfNextTwoThrows`, spares trigger `firstThrowOfNextFrame`, and open frames are summed directly.
4. **Return total**: The method returns the accumulated integer sum for the entire game.

The method assumes the input follows the Ten-Pin grammar. Malformed inputs (missing frames, incomplete bonus rolls, unexpected characters) will result in `StringIndexOutOfBoundsException` or `NumberFormatException`. If you need defensive behavior, validate the string structure before calling `answer`.

#### Usage Example
```java
int perfectGame = BowlingResults.answer("X|X|X|X|X|X|X|X|X|X||XX");
// perfectGame == 300

int mixedGame = BowlingResults.answer("X|7/|9-|X|-8|8/|-6|X|X|X||81");
// mixedGame == 167
```

You can embed this call directly inside service logic, CLI utilities, or automated graders. Because `answer` is static, no dependency injection setup is required.

## Example Scenarios
### All Misses
```java
int gutter = BowlingResults.answer("--|--|--|--|--|--|--|--|--|--||");
// returns 0
```

### All Nines
```java
int consistent = BowlingResults.answer("9-|9-|9-|9-|9-|9-|9-|9-|9-|9-||");
// returns 90
```

### All Spares with Five Bonus
```java
int spares = BowlingResults.answer("5/|5/|5/|5/|5/|5/|5/|5/|5/|5/||5");
// returns 150
```

These inputs mirror the canonical kata samples and are also covered by the bundled JUnit tests (`BowlingResultsTest`).

## Behavioral Notes
- **Strike scoring:** A strike in frames 1–9 yields `10 + next two throws`. If consecutive strikes occur, the method correctly looks ahead across frame boundaries.
- **Spare scoring:** A spare yields `10 + next single throw`.
- **Tenth frame:** If frame 10 is a strike or spare, `sumOfTwoBonusThrows` (for strikes) or the standard spare rule (for spares) consumes the extra balls from the bonus frame entry.
- **Symbol conversion:** `getFirstThrow` and `getSecondThrow` convert symbolic characters (`X`, `-`) into numeric strings before summing, ensuring `Integer.parseInt` can succeed.

## Limitations & Best Practices
- **Input validation:** Currently, there is no user-friendly error reporting for malformed strings. Consider wrapping `answer` in a validator when exposing it to end users.
- **Localization:** The API assumes ASCII characters (`X`, `/`, `-`). Keep inputs in this canonical form.
- **Thread safety:** All state is immutable and method-local, so concurrent calls are safe.

## Testing Hooks
`src/BowlingResultsTest.java` contains parameterized JUnit 5 tests that demonstrate valid input formats and expected outputs. Use them as executable documentation and as the starting point for further test scenarios.

To run the tests (assuming you have a JDK and JUnit-capable runner configured), execute your preferred build tool or run the test class directly from your IDE.
