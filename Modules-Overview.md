The following section describes the math operation modules included in this project. Each module implements a mathematical or activation function relevant for machine learning and neural networks, written in NASM assembly for x86-64 architecture. These modules are optimized and can be easily integrated into low-level system projects or linked to languages such as C or C++.

# 1. Logistic (Sigmoid)

## 1.1 Functional Description

This module implements the logistic (sigmoid) activation function, which is one of the most commonly used activation functions in neural networks. It maps any real number to a value between 0 and 1 with the equation:

$$\sigma (x) = \frac{1}{1+e^{-x}}$$

## 1.2 Implementation

* **Location**: `src/logistic.asm`

* **Test**: `src/tests/test-logistic.asm`

* **Input**: Floating-point number stored in `xmm0` register

* **Output**: Floating-point number stored in `xmm0` register

# 2. Hyperbolic Tangent (Tanh)

## 2.1 Functional Description

The Hyperbolic Tangent function is similar to the sigmoid function but maps the input to a range of -1 to 1 with the equation:

$$\sigma (x) = \frac{e^{2x} - 1}{e^{2x} + 1}$$

## 2.2 Implementation

* **Location**: `src/tanh.asm`

* **Test**: `src/tests/test-tanh.asm`

* **Input**: Floating-point number stored in `xmm0` register

* **Output**: Floating-point number stored in `xmm0` register

# 3. Retified Linear Unit (ReLU)

## 3.1 Functional Description

ReLU is a popular activation function in deep neural networks due to its simplicity and efficiency in computation. It returns the input value if it's greater than 0, otherwise, it returns 0:

$$\sigma (x) = max(0,x)$$

## 3.2 Implementation

* **Location**: `src/relu.asm`

* **Test**: `src/tests/test-relu.asm`

* **Input**: Floating-point number stored in `xmm0` register

* **Output**: Floating-point number stored in `xmm0` register