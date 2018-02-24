# Integer

## Overview
The **Integer** class identifies values as integers and includes the operations and comparisons on integer values.  This class can be implicitly converted into Real and Rational types, since, conceptually, integers are both real and rational.

## Structure
Holds a single `int` with the name `value`.

## Behavior
Has the arithmetic operations used for integers `+, -, *, /, %, |`. The |, or operator, is used to produce an integer value from the `/`, divide operator.  Also has the comparison operations `==, >, <, >=, <=, !=`. The code also does not allow the user to set the value of `value`.

## Example

	#include <iostream>
	#include "shaka_scheme/system/base/Real.hpp"
	#include "shaka_scheme/system/base/Rational.hpp"
	#include "shaka_scheme/system/base/Integer.hpp"	int main() {
	std::cout<<"Integer"<<std::endl;
	shaka::Integer i(-34);
	std::cout<<i.get_value()<<std::endl;
	}

