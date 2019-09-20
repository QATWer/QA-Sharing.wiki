# 参考资料
## 内部  
1 [API Testing](https://github.com/QATWer/QA-Sharing/blob/master/API%20Testing.pptx)

## 外部  
1 https://www.soapui.org/learn/functional-testing/api-testing-101.html  
2 https://dzone.com/articles/api-testing-and-automation-101-the-essential-guide  
3 https://www.guru99.com/api-testing.html  
4 https://www.softwaretestingmaterial.com/best-api-testing-tools/  
5 https://matthewlehner.net/rails-api-testing-guidelines  
6 https://smartbear.com/learn/api-testing/practical-tips-for-api-security/  

# 工具框架选择篇
| 工具/框架  | 开源/免费 | 语言 | 上手容易度 | 支持类型 | CI/CD | BDD | Mocking | 其他 |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Jmeter  | 开源 | 基于 |容易||||||
| Postman  | 免费版/企业版  |||||||
| SoapUI  | 免费版/企业版  |||||||
| Katalon Studio  ||||||||
| RestAssured  ||||||||
| SuperTest  ||||

# 框架搭建篇  
##  测试框架组成
### 1 测试执行管理框架(组织测试用例执行，测试报告日志管理) 
### 2 API处理框架（请求响应）
### 3 断言框架
### 4 Mocking框架： 
#### Mountebank: JS
#### WireMock: Java
#### Sinon: JS

### 5 CI/CD框架
Jenkins
CircleCI
GoCD

## 项目可采取的框架搭建  
### 1 工具
1 Postman + Newman + Jenkins  
2 Jmeter + Jenkins  

### 2 框架
1 RestAssured  
2 Jest + SuperTest + Jenkins 
3 Mocha + SuperTest + Jenkins