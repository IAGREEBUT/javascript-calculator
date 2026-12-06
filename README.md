# javascript-calculator-precourse

A JavaScript-based string calculator implemented as the first assignment of the **Woowahan Tech Course (우아한테크코스)**.

This assignment focuses not only on implementing a working calculator but also on interpreting requirements, identifying edge cases, and developing a solution through a structured problem-solving process.

## Overview

The application extracts positive integers from an input string, splits them using specified delimiters, and returns their sum.

### Requirements

- Support comma (`,`) and colon (`:`) as default delimiters.
- Support custom delimiters defined between `//` and `\n` at the beginning of the input.
- Return `0` when the input is empty or contains no numbers.
- Throw an error with a message starting with `[ERROR]` when invalid input is provided.

### Examples

| Input | Output | Description |
|---|---:|---|
| `""` | `0` | Empty input |
| `"1,2"` | `3` | Comma delimiter |
| `"1,2:3"` | `6` | Multiple default delimiters |
| `"//;\n1;2;3"` | `6` | Custom delimiter |
| `"//?\n1?2?3"` | `6` | Custom delimiter |

## Problem Analysis & Approach

Before implementation, I broke down the requirements into smaller questions and considered different input scenarios to define the expected behavior.

### 1. Delimiter Rules

I analyzed how delimiters should be recognized and handled.

- Default delimiters: comma (`,`) and colon (`:`).
- Custom delimiters: characters defined between `//` and `\n`.
- Considered how custom delimiter declarations should be parsed and applied to the input.

### 2. Input Validation

I defined validation rules to distinguish valid numeric input from invalid input.

Key considerations included:

- How to handle negative numbers.
- How to handle characters that are neither numbers nor valid delimiters.
- How to handle malformed custom delimiter declarations.
- How to handle empty input or input without numbers.

Defining these cases before implementation helped separate input validation from the calculation logic.

### 3. Error Handling

Invalid input should throw an `Error` with a message starting with `[ERROR]`, as required by the assignment.

This ensures that invalid input is handled explicitly rather than silently producing an incorrect result.

## Implementation Approach

I approached the problem by separating input parsing, delimiter handling, validation, and calculation into distinct steps.

1. **Parse custom delimiters:** Identify custom delimiter declarations at the beginning of the input.
2. **Collect delimiters:** Combine default delimiters with custom delimiters.
3. **Normalize the input:** Convert recognized delimiters into a common separator.
4. **Split the input:** Extract individual numeric values into an array.
5. **Validate values:** Check that each extracted value follows the input rules.
6. **Calculate the sum:** Use `Array.reduce()` to calculate the total.

This approach keeps parsing and validation separate from the calculation logic, making each step easier to understand and maintain.

## Project Structure
- `src/`: Application source code, including input parsing, validation, and calculation logic.
- `__test__/`: Jest test cases for custom delimiter handling and error handling.

## Testing

Implemented Jest tests to verify core calculator behavior and error handling.

- **Custom Delimiter:** Verified that the calculator correctly processes input using a custom delimiter.
- **Error Handling:** Verified that negative number inputs trigger an error with the `[ERROR]` prefix.
- **Asynchronous Input Mocking:** Used Jest mocks to simulate user input through `MissionUtils.Console.readLineAsync`.
- **Output Verification:** Used Jest spies to verify that the expected calculation result is printed.



# 1주차 : 문자열 덧셈 계산기

## 1. 구현할 기능 목록
***
### 1) 입력값 받기 
- "덧셈할 문자열을 입력해 주세요."라는 문구와 함께 값을 입력받는다

### 2) 결과값 계산
#### &nbsp;&nbsp;&nbsp;&nbsp; 2-1) 입력받은 문자열에 존재하는 구분자를 찾아낸다
- , 또는 : 이외 커스텀 구분자를 찾아내 구분자 리스트에 저장한다
        
#### &nbsp;&nbsp;&nbsp;&nbsp; 2-2) 2번에서 구한 구분자를 이용하여, 입력받은 문자열에서 숫자(양수)를 찾아낸다
- 구분자 리스트를 활용하여, 문자열에서 숫자를 찾아내 숫자 리스트에 저장한다

#### &nbsp;&nbsp;&nbsp;&nbsp; 2-3) 숫자를 더해서 결과값을 구한다.
- 숫자 리스트의 값들을 전부 더해서 값을 구한다.

### 3) 에러 메세지 구체화
#### &nbsp;&nbsp;&nbsp;&nbsp; 3-1) 커스텀 구분자 형식이 올바르지 않은 경우 (//(문자)\n 형식을 지키지 않음)
  - 문자가 2자 이상인 경우 ex. `//#$\n2#$3#$5`
  - //과 \n을 올바르게 사용하지 못한 경우 ex. `/$\n1$2` or `#\n` ... 
#### &nbsp;&nbsp;&nbsp;&nbsp; 3-2) 사전에 약속된 커스텀 구분자를 사용하지 않은 경우
  - ex) `1,3/4` => "/"구분자는 숫자가 아니며, 사전정의된 구분자가 아님   
<br/><br/><br/>
   
## 2. 기능 요구사항 분석
***
### 2.1. 기능요구사항
***
입력한 문자열에서 `숫자`를 추출하여 더하는 계산기를 구현한다.

- 쉼표(,) 또는 콜론(:)을 구분자로 가지는 문자열을 전달하는 경우 구분자를 기준으로 분리한 각 숫자의 `합`을 반환한다.
    - 예: "" => 0, "1,2" => 3, "1,2,3" => 6, "1,2:3" => 6
- 앞의 기본 구분자(쉼표, 콜론) 외에 커스텀 구분자를 지정할 수 있다. 커스텀 구분자는 `문자열 앞부분`의 "//"와 "\n" 사이에 위치하는 `문자`를 커스텀 구분자로 사용한다.
    - 예를 들어 "//;\n1;2;3"과 같이 값을 입력할 경우 커스텀 구분자는 세미콜론(;)이며, 결과 값은 6이 반환되어야 한다.
- 사용자가 잘못된 값을 입력할 경우 "[ERROR]"로 시작하는 메시지와 함께 `Error`를 발생시킨 후 애플리케이션은 종료되어야 한다.      
  <br/><br/>
### 2.2. 기능요구사항 분석
***
#### 1) 구분자
##### &nbsp;&nbsp;&nbsp;&nbsp; 1-1) 한 문자열에서 구분자는 여러개 사용 가능한가? YES
- 기능 요구사항 첫 번째 예시에서 ,와 :를 동시 사용했으므로, 커스텀 구분자에도 적용된다고 판단함
  - ex. `//?\n//!\n1?4!5,3` => 1+4+5+3 = 13
#### &nbsp;&nbsp;&nbsp;&nbsp; 1-2) 커스텀 구분자에 숫자도 가능한가? YES
  - 숫자는 문자의 하위개념이므로, 가능하다고 판단함
  - ex. `//1\n213` => 2+3 = 5
#### &nbsp;&nbsp;&nbsp;&nbsp; 1-3) 커스텀 구분자는 한 글자 여야 하는가? YES
- 문자열이 아닌 "문자"라고 언급했으므로, 한 글자만 인정하도록 한다. 
- ex. `//!@\n2!@3` => 커스텀 구분자가 문자열이므로, 에러로 처리한다.

#### 2) 연산해야하는 숫자
#### &nbsp;&nbsp;&nbsp;&nbsp; 2-1) 음수 입력을 고려한다
- 입력조건에 "양수"라고 명시했으므로, "음수"는 고려하지 않는다
  - ex. `-1,2,3` => "-"를 커스텀 구분자로 지정하지 않았으므로, 에러처리한다.
  - ex. `//-\n1-3:4` => (1+3+4) = 8
#### &nbsp;&nbsp;&nbsp;&nbsp; 2-2) 연산해야할 숫자가 나오지 않은 경우 0으로 처리한다.
  - `""` => 0이라는 구문에 따라, 인정되는 연산자의 나열은 0으로 판단한다.
  - ex. `1,3,:4` => 1+3+0+4 = 8
