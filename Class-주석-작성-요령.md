# Class 주석 작성 요령

class 내의 주석은 총 3가지로 나뉘어진다. 

1. class docstring 
2. method docstring 
3. 한 줄 주석

Python class 주석은 아래와 같은 방법으로 작성되는것을 원칙으로 한다.   
1. class `Docstring`은 class 이름 아래에 작성한다.  
2. `Docstring` 내에는 `class` 에 대한 설명과 `__init__` 함수 설명 및 argument 도 같이 추가해 작성한다.  

method 주석은 아래와 같은 방법으로 작성되는 것을 원칙으로 한다. 
1. class 내부에 정의되어 있는 모든 method 들에 대해 [`method 주석 생성 방법`](https://github.com/pai-plznw4me/code-quality-control/wiki/Method-%EC%9E%91%EC%84%B1-%EB%B0%A9%EB%B2%95) 을 참조하여 주석을 작성한다. 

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
       operator: char

    """

    def __init__(self, operator):
        self.operator = operator

    def __call__(self, a, b):
        """
        Description:
            지정된 연사자를 활용해 이항 연산을 수행 합니다.

        :param float a: 이항 연산자 중 첫번째 인자
        :param float b: 이항 연산자 중 두번째 인자
        :return float: 이항 연사자 출력 값
        """
        if self.operator == '+':
            return a + b

        elif self.operator == '-':
            return a - b

        else:
            raise NotImplementedError

if __name__ == '__main__':
    calc = Calculator('+')
    print(calc(3, 4))
    calc = Calculator('-')
    print(calc(3, 4))
```
