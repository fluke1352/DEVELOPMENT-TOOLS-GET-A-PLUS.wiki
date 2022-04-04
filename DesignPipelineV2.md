# DesignPipelineV2

**ผลการ Test และ Coverage Test อยู่ใน Console ของ Jenkins**
***

ออกแบบ Pipeline เพื่อส่งมอบซอฟต์แวร์ไปยังผู้ใช้ เพื่อเกิดความราบรื่น โดยใช้หลักการของ Automation หรือการทำทุกอย่างให้เป็นอัตโนมัติ โดยมีวิธีการดังต่อไปนี้

* Pull Code
* Download Dependency
* Unit Testing


### Pipeline
+ [Frontend Pipeline](https://github.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/blob/main/Frontend/wannaplay-webapp/Jenkinsfile)
+ [Backend Pipeline](https://github.com/fluke1352/DEVELOPMENT-TOOLS-GET-A-PLUS/blob/main/Backend/Jenkinsfile)

# Frontend Pipeline

### Pull Code

* ดึง Code ทั้งหมดจาก Branch main

## Build frontend
|Date|Build|Build success|Build failure|
|:----:|:----:|:----:|:----:|
|02/04/2565|21|17|4|
|03/04/2565|3|2|1|

## Build frontend
|Date|Build|Build success|Build failure|
|:----:|:----:|:----:|:----:|
|02/04/2565|7|6|1|
|03/04/2565|3|3|0|

```
  stage('Pull code') {
    steps {
      checkout scm
    }
  }
```

### Download Dependency

* ดาวน์โหลด Dependency และติดตั้งโดยใช้คำสั่ง npm install
* โชว์ Code coverage

```
  stage('Download dependency') {
        steps {
            dir('Frontend/wannaplay-webapp') {
                sh 'npm install'
            }
        }
    }
```

### Run unit test && Code Coverage Report

* รัน unit test โดยใช้คำสั่ง npm run test

```
  stage('Run unit test') {
         steps {
               dir('Frontend/wannaplay-webapp') {
                    sh 'npm run test'
               }
         }
    }
```

# Backend Pipeline

### Pull Code

* ดึง Code ทั้งหมดจาก Branch main

```
  stage('Pull code') {
    steps {
      checkout scm
    }
  }
```

### Download Dependency

* ดาวน์โหลด Dependency และติดตั้งโดยใช้คำสั่ง npm install

```
  stage('Download dependency') {
        steps {
            dir('Frontend/wannaplay-webapp') {
                sh 'npm install'
            }
        }
    }
```

### Run unit test && Code Coverage Report

* รัน unit test โดยใช้คำสั่ง npm run test
* โชว์ Code coverage

```
  stage('Run unit test') {
        steps {
            dir('Backend') {
                sh 'npm run test'
            }
                
        }
    }
```