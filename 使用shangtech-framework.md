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
实体类继承BaseEntity，Dao接口继承IBaseDao，Dao实现类继承BaseDao，Service接口继承IBaseService，Service实现类继承BaseService   
BaseEntity只有一个Id属性，这个不继承也没关系。   
IService接口有如下方法

```
//添加记录
void save(T entity);

//删除记录
void delete(long id);
	
//更新记录
void update(T entity);
	
//根据主键查询
T find(Long id);
	
//查询所有记录
List<T> findAll();
	
//查询所有记录并制定排序方式，orderBy的值应该为“id desc”或者多个排序“id desc, code asc, xxx”
List<T> findAll(String orderBy);
	
Pagination<T> findPage(QueryBean queryBean, Pagination<T> pagination);
Pagination<T> findAllByPage(Pagination<T> pagination);
Pagination<T> findAllByPage(Pagination<T> pagination, String orderBy);
```
Service使用示例

```

```