Rest API List:

1. **/v1/auth/login [GET] 检查用户名和密码是否正确**
  + Parameter  
    userName: 用户名  
    password: 密码  
  + Return  
    success:  
    ```{"success":true,"msg":"Login success!"}```  
    fail:  
    ```{"success":false,"msg":"Login failed!"}```  
  + Example  
    ```localhost:8888/v1/auth/login?userName=admin&password=admin```
