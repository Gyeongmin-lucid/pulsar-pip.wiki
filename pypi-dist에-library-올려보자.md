> 실행하기전에
> setup.py의 버젼 확인하고 실행하자  

1. python3 setup.py sdist   or python3 setup.py bdist_wheel
2. pip3 install twine
3. twine upload dist/*

끗!

## 3번에서 twine 명령어를 못 찾는 경우

1. bin 파일 위치 확인  
```
pip show twine
```

2. 아마도 User path에 설치되었을 것 같음 
```
/Users/gyeongmin/Library/Python/3.8/bin
```

3. link 걸어주기 (/Users/gyeongmin/.local)  
```
ln -s /Users/gyeongmin/Library/Python/3.8/bin /Users/gyeongmin/.local/bin
```

4. ~/.zshrc PATH 추가  
```
export PATH=$PATH:/Users/gyeongmin/.local/bin
```

5. 쉘 재시작  
```
. ~/.zshrc
```