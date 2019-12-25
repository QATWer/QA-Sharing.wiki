# 目标
人人积累测试知识, 人人分享测试知识

# 知识分类
## 测试基础
### 1 测试基础

### 2 测试用例设计

### 3 Defects

### 4 探索性测试

### 5 敏捷测试

### 6 需求分析

## 自动化测试
### 1 自动化测试框架
#### 自动化测试框架分类
#### 自动化测试框架设计

### 2 UI自动化
#### 2.1 UI测试理论篇
#### 2.2 工具框架实践篇
##### Web
- Selenium    
- Cypress  
- TestCafe  
- [CodeceptJS](https://github.com/QATWer/QA-Sharing/wiki/UI%E6%B5%8B%E8%AF%95%E6%A1%86%E6%9E%B6%E4%B9%8BCodeceptJS)  
- Protractor   

##### Mobile
Appium  
RobertFramework  

### 3 API测试
#### [3.1 API测试理论篇](https://github.com/QATWer/QA-Sharing/wiki/API%E6%B5%8B%E8%AF%95%E7%90%86%E8%AE%BA)
#### 3.2 工具框架实践篇
- [Jmeter](https://github.com/QATWer/QA-Sharing/wiki/API%E6%A1%86%E6%9E%B6%E6%90%AD%E5%BB%BA%E4%B9%8BJmeter)
- [Postman](https://github.com/QATWer/QA-Sharing/wiki/API%E6%A1%86%E6%9E%B6%E6%90%AD%E5%BB%BA%E4%B9%8BPostman)
- [Gatling](https://github.com/QATWer/QA-Sharing/wiki/API%E6%A1%86%E6%9E%B6%E6%90%AD%E5%BB%BA%E4%B9%8BGalting)
- RestAssured
- [Supertest](https://github.com/QATWer/QA-Sharing/wiki/API%E6%B5%8B%E8%AF%95%E6%A1%86%E6%9E%B6%E4%B9%8BSuperTest)
- [[SpringBoot+Dubbo]](https://github.com/QATWer/QA-Sharing/wiki/API%E6%A1%86%E6%9E%B6%E6%90%AD%E5%BB%BA%E4%B9%8B%5BSpringBoot-Dubbo%5D)

### 4 性能测试
#### 4.1 性能测试理论篇
#### 4.2 工具框架实践篇

### 5 单元测试
#### 5.1 单元测试理论篇
#### 5.2 工具框架实践篇
- SpringBoot
- Junit
- TestNG

### 6 安全测试
#### 6.1 安全测试理论篇
#### 6.2 工具框架实践篇

## 测试类型
### 1 数据测试
### 2 AI测试
### 3 区块链测试
### 4 Mobile测试
### 5 Web测试

## 测试管理
### 1 敏捷测试策略
### 2 测试计划和测试报告
### 3 需求管理
### 4 测试用例设计管理
### 5 Defects管理

## 流程改进和敏捷落地
### 1 敏捷流程实践
### 2 持续集成和交付
### 3 [卡片模板（故事卡/技术卡/Defects卡)](https://github.com/QATWer/QA-Sharing/wiki/%E5%8D%A1%E7%89%87%E6%A8%A1%E6%9D%BF)

## QA In Production
### 1 线上QA实践
[参考资料1](http://insights.thoughtworkers.org/qa-in-production-practice/)  
[参考资料2](https://martinfowler.com/articles/qa-in-production.html)
### 2 用户数据分析
### 3 日志分析
### 4 [线上事故处理流程](https://github.com/QATWer/QA-Sharing/wiki/%E7%BA%BF%E4%B8%8A%E4%BA%8B%E6%95%85%E5%BA%94%E6%80%A5%E5%A4%84%E7%90%86%E6%B5%81%E7%A8%8B)

## 测试技术
### 1 数据库
### 2 Git
### 3 Docker
### 4 Linux命令
### 5 网络

## 团队管理和培训

## 公司资源
### [Onboarding](https://drive.google.com/drive/folders/0B-bcoHbY3N0FdUZvMmZmMVZWbms)
### [洞见](http://insights.thoughtworkers.org/category/software-testing/)
### [技术雷达](https://www.thoughtworks.com/radar)

## 如何编辑
## 1 如何编辑Guide?
可以直接账号登录，编辑Wiki。具体语法请参考 [Markdown语法](https://help.github.com/en/articles/getting-started-with-writing-and-formatting-on-github)

## 2 如何上传文件到repository?
### 2.1 账号验证
1. 从"ssh_files" folder下拿到两个key文件和一个配置文件，放到 “/users/xxxx/.ssh”
2. 如果你有多个git账号，可以编辑配置文件
```
id_rsa_twqa
Host github.com
   User git
   Hostname github.com
   IdentityFile ~/.ssh/id_rsa
Host github.com
   User git
   Hostname github.com
   IdentityFile ~/.ssh/id_rsa_twqa
```
### 2.2 使用git add/commit/push命令上传至Github上