## 프로젝트 개요
Fork한 Repository 주소: https://github.com/keon/algorithms
<br>
<p align="center"><img src="https://raw.githubusercontent.com/keon/algorithms/master/docs/source/_static/logo/logotype1blue.png"></p>

### Pythonic Data Structures and Algorithms

Minimal and clean example implementations of data structures and algorithms in Python 3.

### Tests

#### Use unittest
For running all tests write down:

    $ python3 -m unittest discover tests

For running some specific tests you can do this as following (Ex: sort):

    $ python3 -m unittest tests.test_sort

#### Use pytest
For running all tests write down:

    $ python3 -m pytest tests

### Install
If you want to use the API algorithms in your code, it is as simple as:

    $ pip3 install algorithms

You can test by creating a python file: (Ex: use `merge_sort` in `sort`)

```python3
from algorithms.sort import merge_sort

if __name__ == "__main__":
    my_list = [1, 8, 3, 5, 6]
    my_list = merge_sort(my_list)
    print(my_list)
```

### Uninstall
If you want to uninstall algorithms, it is as simple as:

    $ pip3 uninstall -y algorithms

## <a href="https://github.com/19-2-SKKU-OSS/2019-2-OSS-L9/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%8C%80%EC%9B%90-%EC%86%8C%EA%B0%9C">프로젝트 팀원 소개</a>

이 페이지에서는 이번 오픈소스 소프트웨어 실습 프로젝트를 진행한 팀원에 대해서 소개하고 있습니다.

## <a href="https://github.com/19-2-SKKU-OSS/2019-2-OSS-L9/wiki/%ED%8C%80%EC%9B%90-%EB%B3%84-%EA%B8%B0%EC%97%AC-%EB%82%B4%EC%9A%A9">팀원 별 기여내용</a>

이 페이지에서는 각 팀원 별로 이번 오픈소스 소프트웨어 실습 프로젝트에 무엇을 어떻게 기여하였는지 정리하였습니다.

## <a href="https://github.com/19-2-SKKU-OSS/2019-2-OSS-L9/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%99%9C%EB%8F%99-%EB%82%B4%EC%97%AD">프로젝트 활동 내역</a>

이 페이지에서는 이번 프로젝트를 하는 과정에서 어떠한 화제나 토의가 있었는지 정리하였습니다.

## <a href="https://19-2-skku-oss.github.io/2019-2-OSS-L9/">팀 레포지토리</a>

프로젝트의 전반적인 내용과 구체적인 진척 상황, 기여 내용 및 타임라인을 작성하였습니다.