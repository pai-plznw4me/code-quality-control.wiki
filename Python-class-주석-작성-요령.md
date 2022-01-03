# Python class 주석 작성 요령

Python class 주석은 아래와 같은 방법으로 작성되는것을 원칙으로 한다.  

class `Docstring`은 class 이름 아래에 작성하며
`Docstring` 내에는 `class` 에 대한 설명과 `__init__` 함수 설명 및 argument 도 같이 추가해 작성한다.    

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

클래스 내부의 `instance method`, `class method` 의 주석은 아래와 [`method 주석 생성 방법`](https://github.com/pai-plznw4me/code-quality-control/wiki/Method-%EC%9E%91%EC%84%B1-%EB%B0%A9%EB%B2%95) 과 동일하다.
