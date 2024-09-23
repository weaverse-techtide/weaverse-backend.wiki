1. fork 후 개인 REPO 다운로드
```
git clone https://github.com/AlbertImKr/weaverse-backend.git
```
2. Local에서 git remote 추가 
```
git remote add upstream https://github.com/weaverse-techtide/weaverse-backend.git
```
3. remote 확인
- origin은 개인 REPO
- upstream은 조직 REPO

![image](https://github.com/user-attachments/assets/604cdf3b-5af7-4594-83b4-3cef22d7037e)



4. 조직 dev 가져온다
```
git pull upstream dev
```
5. rebase main
```
git rebase main
```
6. 그리고 push 후 PR 보낸다.