# Waiter Service - Spring Boot Docker 微服務 ⚡

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Docker](https://img.shields.io/badge/Docker-支援-blue.svg)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 專案介紹

這是一個基於 Spring Boot 的咖啡廳服務系統，展示如何將微服務應用程式打包成 Docker 鏡像進行部署。專案主要解決傳統部署流程複雜、環境一致性差等問題，透過容器化技術實現快速部署和跨平台運行。

> 💡 **為什麼選擇 Docker 容器化？**
> - **環境一致性**：確保開發、測試、生產環境完全一致
> - **快速部署**：一鍵部署，無需複雜的環境配置
> - **跨平台支援**：支援 x86_64 和 ARM64 (Apple Silicon) 架構
> - **版本管理**：透過 Docker 標籤進行版本控制

### 🎯 專案特色

- **微服務架構**：採用 Spring Boot 微服務設計模式
- **容器化部署**：完整的 Docker 建置和部署流程
- **跨架構相容**：支援 Intel 和 Apple Silicon 處理器
- **健康監控**：整合 Spring Boot Actuator 進行系統監控
- **資料持久化**：使用 H2 記憶體資料庫，支援 JPA

## 技術棧

### 核心框架
- **Spring Boot 3.4.5** - 微服務框架，提供自動配置和內嵌伺服器
- **Spring Data JPA** - 資料存取層，簡化資料庫操作
- **Spring Boot Actuator** - 應用程式監控和健康檢查
- **Hibernate 6.6.13** - ORM 框架，處理物件關聯對應

### 開發工具與輔助
- **Maven** - 專案建置和依賴管理工具
- **Docker** - 容器化技術，實現跨平台部署
- **Dockerfile Maven Plugin** - Maven 與 Docker 整合插件
- **H2 Database** - 輕量級記憶體資料庫，適合開發和測試

## 專案結構

```
docker-demo/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── tw/fengqing/spring/springbucks/waiter/
│   │   │       ├── WaiterServiceApplication.java    # 應用程式啟動類別
│   │   │       ├── controller/
│   │   │       │   └── CoffeeController.java       # REST API 控制器
│   │   │       ├── model/
│   │   │       │   ├── Coffee.java                 # 咖啡實體類別
│   │   │       │   └── CoffeeOrder.java            # 咖啡訂單實體類別
│   │   │       └── repository/
│   │   │           ├── CoffeeRepository.java        # 咖啡資料存取層
│   │   │           └── CoffeeOrderRepository.java   # 訂單資料存取層
│   │   └── resources/
│   │       ├── application.properties               # 應用程式設定檔
│   │       └── data.sql                            # 初始資料腳本
│   └── test/
├── Dockerfile                                       # Docker 鏡像建置檔案
├── pom.xml                                         # Maven 專案配置
└── README.md                                       # 專案說明文件
```

## 快速開始

### 前置需求
- **Java 21** - 確保已安裝 JDK 21 或更新版本
- **Maven 3.6+** - 專案建置工具
- **Docker Desktop** - 容器化運行環境
- **Git** - 版本控制工具

### 安裝與執行

1. **克隆此倉庫：**
```bash
git clone https://github.com/SpringMicroservicesCourse/spring-microservices.git
cd Chapter\ 10\ 運行中的Spring\ Boot/docker-demo
```

2. **編譯專案：**
```bash
mvn clean compile
```

3. **建置 Docker 鏡像：**
```bash
mvn clean package -DskipTests
```

4. **執行 Docker 容器：**
```bash
docker run --name waiter-service -d -p 8080:8080 springbucks/waiter-service:0.0.1-SNAPSHOT

docker exec -it waiter-service /bin/bash
```

5. 查看 log 
```bash
docker logs waiter-service
```

6. **驗證應用程式：**
```bash
curl http://localhost:8080/actuator/health

curl http://localhost:8080/coffee/1
```

## 進階說明

### 環境變數
```properties
# 應用程式設定
SERVER_PORT=8080
SPRING_PROFILES_ACTIVE=default

# 資料庫設定 (H2 記憶體資料庫)
SPRING_DATASOURCE_URL=jdbc:h2:mem:testdb
SPRING_DATASOURCE_DRIVER_CLASS_NAME=org.h2.Driver
SPRING_DATASOURCE_USERNAME=sa
SPRING_DATASOURCE_PASSWORD=

# JPA 設定
SPRING_JPA_DATABASE_PLATFORM=org.hibernate.dialect.H2Dialect
SPRING_JPA_HIBERNATE_DDL_AUTO=create-drop
```

### Docker 相關設定
```xml
<!-- pom.xml 中的 Docker 配置 -->
<properties>
    <!-- Docker 為了相容性必須使用 1.4.6 版本搭配 jnr-unixsocket 0.38.14 版本 -->
    <dockerfile-maven-plugin.version>1.4.6</dockerfile-maven-plugin.version>
    <jnr-unixsocket.version>0.38.14</jnr-unixsocket.version>
    <docker.image.prefix>springbucks</docker.image.prefix>
</properties>
```

### Dockerfile 說明
```dockerfile
# 使用 OpenJDK 21 作為基礎鏡像
FROM openjdk:21

# 設定工作目錄
WORKDIR /app

# 複製 JAR 檔案到容器中
COPY target/waiter-service-0.0.1-SNAPSHOT.jar app.jar

# 暴露應用程式端口
EXPOSE 8080

# 啟動應用程式
CMD ["java", "-jar", "app.jar"]
```

## 重要程式碼說明

### 應用程式啟動類別
```java
@SpringBootApplication
public class WaiterServiceApplication {
    
    public static void main(String[] args) {
        SpringApplication.run(WaiterServiceApplication.class, args);
    }
    
    /**
     * 配置 Hibernate 6 模組，用於 JSON 序列化時處理延遲載入
     * 避免 LazyInitializationException 問題
     */
    @Bean
    public Hibernate6Module hibernate6Module() {
        return new Hibernate6Module();
    }
}
```

### REST API 控制器
```java
@RestController
@RequestMapping("/coffee")
public class CoffeeController {
    
    /**
     * 取得所有咖啡品項
     * @return 咖啡清單
     */
    @GetMapping
    public List<Coffee> getAllCoffees() {
        return coffeeRepository.findAll();
    }
    
    /**
     * 根據 ID 取得特定咖啡
     * @param id 咖啡 ID
     * @return 咖啡物件
     */
    @GetMapping("/{id}")
    public Coffee getById(@PathVariable Long id) {
        return coffeeRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("Coffee not found"));
    }
}
```

## 參考資源

- [Spring Boot 官方文件](https://spring.io/projects/spring-boot)
- [Docker 官方文件](https://docs.docker.com/)
- [Dockerfile Maven Plugin](https://github.com/spotify/dockerfile-maven)
- [Spring Boot Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)

## 注意事項與最佳實踐

### ⚠️ 重要提醒

| 項目 | 說明 | 建議做法 |
|------|------|----------|
| 架構相容性 | Apple Silicon 支援 | 使用 `jnr-unixsocket:0.38.14` |
| Docker 版本 | 插件版本相容性 | 使用 `dockerfile-maven-plugin:1.4.6` |
| 記憶體配置 | JVM 堆疊大小 | 根據容器資源調整 `-Xmx` 參數 |
| 健康檢查 | 應用程式狀態監控 | 定期檢查 `/actuator/health` 端點 |

### 🔒 最佳實踐指南

- **版本管理**：使用 Maven 的 `dependencyManagement` 統一管理依賴版本
- **容器化**：確保應用程式完全容器化，避免環境依賴
- **監控整合**：善用 Spring Boot Actuator 進行系統監控
- **跨平台測試**：在 Intel 和 ARM 架構上進行測試驗證

### 🐛 常見問題排解

#### 1. Docker 建置失敗 (Apple Silicon)
```bash
# 錯誤訊息：invalid type: ssize_t
# 解決方案：使用相容的插件版本
<dockerfile-maven-plugin.version>1.4.6</dockerfile-maven-plugin.version>
<jnr-unixsocket.version>0.38.14</jnr-unixsocket.version>
```

#### 2. 容器啟動失敗
```bash
# 檢查容器日誌
docker logs waiter-service

# 檢查端口衝突
docker ps -a | grep 8080
```

#### 3. 應用程式無法連線
```bash
# 檢查容器狀態
docker ps | grep waiter-service

# 測試健康檢查端點
curl http://localhost:8080/actuator/health
```

## 授權說明

本專案採用 MIT 授權條款，詳見 LICENSE 檔案。

## 關於我們

我們主要專注在敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。喜歡把先進技術和實務經驗結合，打造好用又靈活的軟體解決方案。

## 聯繫我們

- **FB 粉絲頁**：[風清雲談 | Facebook](https://www.facebook.com/profile.php?id=61576838896062)
- **LinkedIn**：[linkedin.com/in/chu-kuo-lung](https://www.linkedin.com/in/chu-kuo-lung)
- **YouTube 頻道**：[雲談風清 - YouTube](https://www.youtube.com/channel/UCXDqLTdCMiCJ1j8xGRfwEig)
- **風清雲談 部落格**：[風清雲談](https://blog.fengqing.tw/)
- **電子郵件**：[fengqing.tw@gmail.com](mailto:fengqing.tw@gmail.com)

---

**📅 最後更新：2025-08-08**  
**👨‍💻 維護者：風清雲談團隊**
