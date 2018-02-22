# Class Name

## Overview

Class is a great class. It's primary purpose is to do X. It accomplishes this by doing Y.

## Structure

Class contains two variables:

- X, used for storing something.
- Y, used for storing another thing.
  - Note that Y will die if X goes out of scope.

## Behavior

- Class is designed to accept other classes, such as Boolean and DataPair, with its many overloaded constructors so that it can hold them within itself as a [tagged union](https://en.wikipedia.org/wiki/Tagged_union).
  - Class uses placement new to initialize the objects in place. It thus directly stores the memory required to store the object.
- The class encapsulates type

## Usage Notes

- When using Shaka Scheme, you will be using `create_node` to create `NodePtr`, which alias a type that is a managed pointer (now `std::shared_ptr<Data>` but his will change in the future).

## Example

    # Makefile
    all: example-Integer.cpp
    	g++ -std=c++11 example-Integer.cpp \
        -L./cmake-build-debug/bin/ \
        -lshaka-scheme-0.1 \
        -I./src/ \
        -o example-Integer.out
    
    
    run: ./example-Integer.out
    	./example-Integer.out
    
    # You need to make sure that you include
    # the libshaka-scheme-0.1.dll file within
    # the same directory where your executable is.
    # (we're assuming that the current directory
    # the root of the project).

With the following source file as `example-Integer.cpp`:

    #include <iostream>
    #include "shaka_scheme/system/base/Integer.hpp"
    
    int main() {
        std::cout << "Hello world!" << std::endl;
        shaka::Integer i(1);
    
        std::cout << i.get_value() << std::endl;
    }
