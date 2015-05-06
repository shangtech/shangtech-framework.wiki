### 添加Maven依赖
添加maven仓库

```
<repository>
    <id>shangtech-repository</id>
    <name>shangtech-repository</name>
    <url>https://raw.github.com/shangtech/shangtech-repository/master</url>
</repository>
```
添加依赖

```
<dependency>
    <groupId>net.shangtech</groupId>
    <artifactId>shangtech-framework</artifactId>
    <version>2.0.0</version>
</dependency>
```

### 实体类、Dao、Service
实体类继承BaseEntity<T>