들어가기 이전 4개의 파일 준비  
1. README.md  
2. LICENSE.txt (그냥 MIT)  
3. setup.py  
4. setup.cfg

## 프로젝트 구조

```
.
├── LICENSE.txt
├── README.md
├── setup.cfg
├── setup.py
├── src
│   ├── __init__.py
│   └── excel.py
└── test
    ├── __init__.py
    └── test_excel.py
```

## LICENSE.txt 예제

```
Copyright (c) 2022 Gyeongmin Kim

MIT License

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```


## setup.cfg 예제

```
[metadata]
description-file=README.md
license_files=LICENSE.txt
```

## setup.py 예제

```python
from setuptools import setup, find_packages

setup(
    name='pulsar_excel',
    version='0.0.1',
    license='MIT',
    author="Gyeongmin Kim",
    author_email='kgm1306@gmail.com',
    packages=find_packages('src'),
    package_dir={'': 'src'},
    url='https://github.com/Gyeongmin-lucid/pulsar-pip',
    keywords='pulsar',
    install_requires=[
      'csv',
      'pandas',
    ],
)
```


