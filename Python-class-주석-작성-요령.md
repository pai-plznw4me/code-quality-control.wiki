# Python class 주석 작성 요령

Python class 주석은 아래와 같은 방법으로 작성되는것을 원칙으로 한다.  
class `Docstring`은 class 이름 아래에 작성됩니다.   
Docstring 내에는 class 에 대한 설명과 `__init__` 함수 설명 및 argument 도 같이 추가해 작성합니다.    

```python
class Calculator:
    """
    Description:
     이항 연산을 하기 위한 계산기 코드 입니다.
     연산자를 선택해 어떤 연산을 수행 할지 결정 할 수 있습니다.
     현재 버전에서 연산자는 아래와 같이 2가지가 가능합니다. +, -

    Usage:
        # 더하기 연산
        calc = Calculator('+')
        calc(3, 5)

        # 빼기 연산
        calc = Calculator('-')
        calc(3,5)

    Args:
       operator: string, 지정된 연산자를 사용 가능합니다. 현재 버전에서는 2가지 연산자 기능 제공 (+, -)
    """

    def __init__(self, operator):
        self.operator = operator

    def __call__(self, a, b):
        """
        Description:
            지정된 연사자를 활용해 이항 연산을 수행 합니다.

        :param a: float,
        :param b: float,
        :return: float,
        """
        if self.operator == '+':
            return a + b

        elif self.operator == '-':
            return a - b

        else:
            raise NotImplementedError
```

작성 Docstring 의 목적은 함수의 핵심적인 기능을 요약해 설명하기 위함이며 또한
해당 함수 사용시 반드시 주의해야 하는 부분들에 대한 설명이 추가 된다.
Docstring 을 읽고 사용 유저는 해당 method 의 주요 기능을 이해 할 수 있어야 한다.
함수를 사용하기 위한 방법(Usage) 와 그리고 입력 Argument 또는 Parameter 등을 기재해야 하며 반환되는 변수에 대해 설명한다.

1.1 Description 작성
1.2 Usage 작성
1.3 Args or Params 작성
1.4 Returns 작성

한 줄 주석 작성 한 줄 주석의 목적은 Description에 소개된 기능 및 설명을 코드 수준에서 설명하기 위함이다.
한 줄 주석의 목적은 또한 사용자가 코드를 읽지 않고 한 줄 주석을 읽어 코드의 이해를 대신 하기 위함이다.

