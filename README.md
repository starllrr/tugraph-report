# TuGraph 图数据库实验报告

> **作业一**：TuGraph 平台部署、建模、增删改查与聚合查询

| 项目 | 内容 |
| --- | --- |
| 课程名称 | 专业综合实践 |
| 姓名 | 翟小乐 |
| 学号 | 2023311020 |
| 实验环境 | Windows 11 64 位 + Docker Desktop + TuGraph（OpenCypher） |

本实验基于 Docker 部署 TuGraph，完成图模型定义、数据导入、节点与关系的增删改查，并自行设计了按职称分组计数的聚合查询。

## 目录

- [一、实验环境](#一实验环境)
- [二、TuGraph 平台安装与部署](#二tugraph-平台安装与部署得分点-1)
- [三、模型建立、数据导入与增删改查](#三模型建立数据导入与增删改查得分点-2)
- [四、聚合查询设计](#四聚合查询设计得分点-3)
- [五、报告提交](#五报告提交得分点-4)
- [六、实验小结](#六实验小结)
- [附：仓库结构](#附仓库结构)

## 一、实验环境

| 项目 | 配置 |
| --- | --- |
| 操作系统 | Windows 11 64 位 |
| 运行方式 | Docker Desktop 容器部署 |
| 图数据库 | TuGraph（镜像 `tugraph/tugraph-runtime-centos7`，latest） |
| 查询语言 | OpenCypher |
| 端口映射 | 7070（Web 浏览器）、7687（Bolt）、9090（RPC） |

## 二、TuGraph 平台安装与部署（得分点 1）

### 2.1 部署步骤

本实验采用 Docker 镜像方式部署 TuGraph，无需本地编译安装：

1. 在 Windows 上安装并启动 Docker Desktop（启用 WSL2 后端），确认命令行可执行 `docker` 命令。

2. 拉取 TuGraph 镜像：

   ```bash
   docker pull tugraph/tugraph-runtime-centos7
   ```

3. 启动 TuGraph 容器，做端口映射并指定启动服务：

   ```bash
   docker run -d -p 7070:7070 -p 7687:7687 -p 9090:9090 \
     --name tugraph_demo tugraph/tugraph-runtime-centos7 lgraph_server
   ```

4. 使用 `docker ps` 查看容器状态，确认 `tugraph_demo` 处于 `Up` 状态；浏览器访问 <http://localhost:7070> 进入 TuGraph Browser 界面。

5. 登录信息：用户名 `admin`，密码 `73@TuGraph`。登录成功后进入图项目管理首页。

   ![图1-1 TuGraph 系统登录成功首页](images/fig-1-1-login.png)

   *图 1-1　TuGraph 系统登录成功首页*

## 三、模型建立、数据导入与增删改查（得分点 2）

### 3.1 图模型设计

设计"教师—课程"授课关系图，包含两个点类型（顶点）和一个边类型（关系）。

![图3-1 图模型定义（teacher —teach→ course）](images/fig-3-1-schema.png)

*图 3-1　图模型定义（teacher —teach→ course）*

**点类型 `teacher`（教师）**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | INT64 | 主键，教师编号 |
| `name` | STRING | 教师姓名 |
| `title` | STRING | 职称 |

**点类型 `course`（课程）**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `cid` | STRING | 主键，课程编号 |
| `cname` | STRING | 课程名称 |
| `credit` | INT64 | 学分 |

**边类型 `teach`（授课）**：起点 `teacher`，终点 `course`，表示教师讲授某门课程。

### 3.2 数据导入

通过 Cypher 语句逐条写入节点与关系。初始数据共 3 名教师、3 门课程、4 条授课关系。

写入教师节点：

```cypher
CREATE (t:teacher {id:1, name:'王老师', title:'教授'})
CREATE (t:teacher {id:2, name:'李老师', title:'副教授'})
CREATE (t:teacher {id:3, name:'赵老师', title:'讲师'})
```

写入课程节点：

```cypher
CREATE (c:course {cid:'C001', cname:'图数据库', credit:3})
CREATE (c:course {cid:'C002', cname:'数据结构', credit:4})
CREATE (c:course {cid:'C003', cname:'操作系统', credit:3})
```

写入授课关系：

```cypher
MATCH (t:teacher {id:1}), (c:course {cid:'C001'}) CREATE (t)-[r:teach]->(c)
MATCH (t:teacher {id:1}), (c:course {cid:'C002'}) CREATE (t)-[r:teach]->(c)
MATCH (t:teacher {id:2}), (c:course {cid:'C002'}) CREATE (t)-[r:teach]->(c)
MATCH (t:teacher {id:3}), (c:course {cid:'C003'}) CREATE (t)-[r:teach]->(c)
```

数据导入后，查询全部教师及其讲授的课程，共返回 4 条授课记录。

```cypher
MATCH (t:teacher)-[r:teach]->(c:course) RETURN t.name, c.cname
```

![图3-2 查询全部教师与课程（初始数据）](images/fig-3-2-initial-query.png)

*图 3-2　查询全部教师与课程（初始数据）*

### 3.3 增（新增节点与关系）

新增一名教师（`id:4`，孙老师，副教授），并建立其讲授操作系统（`C003`）的关系：先创建节点，再通过 `MATCH` 匹配两个节点创建 `teach` 边。

```cypher
CREATE (t:teacher {id:4, name:'孙老师', title:'副教授'})
```

```cypher
MATCH (t:teacher {id:4}), (c:course {cid:'C003'}) CREATE (t)-[r:teach]->(c)
```

执行结果：`created 0 vertices, created 1 edges`，即成功创建 1 条授课关系。

![图3-3 新增关系（created 1 edges）](images/fig-3-3-insert-edge.png)

*图 3-3　新增关系（created 1 edges）*

### 3.4 改（更新属性）

将编号 `id:3` 的赵老师职称由"讲师"更新为"副教授"，使用 `SET` 子句修改节点属性并返回结果。

```cypher
MATCH (t:teacher {id:3}) SET t.title = '副教授' RETURN t.name, t.title
```

执行结果：赵老师职称已更新为副教授。

![图3-4 更新教师职称（SET）](images/fig-3-4-update-set.png)

*图 3-4　更新教师职称（SET）*

### 3.5 删（删除关系与节点）

先删除孙老师（`id:4`）与操作系统（`C003`）之间的授课关系，使用 `DELETE` 删除边 `r`。

```cypher
MATCH (t:teacher {id:4})-[r:teach]->(c:course {cid:'C003'}) DELETE r
```

执行结果：`deleted 0 vertices, deleted 1 edges`，成功删除 1 条关系。

![图3-5 删除授课关系（deleted 1 edges）](images/fig-3-5-delete-edge.png)

*图 3-5　删除授课关系（deleted 1 edges）*

关系删除后，再删除孙老师节点本身。

```cypher
MATCH (t:teacher {id:4}) DELETE t
```

执行结果：`deleted 1 vertices, deleted 0 edges`，成功删除 1 个节点。

![图3-6 删除教师节点（deleted 1 vertices）](images/fig-3-6-delete-vertex.png)

*图 3-6　删除教师节点（deleted 1 vertices）*

### 3.6 查（最终结果核对）

完成增删改操作后，重新查询全部授课关系，最终数据恢复为 4 条记录：王老师—图数据库、王老师—数据结构、李老师—数据结构、赵老师—操作系统。

![图3-7 增删改查后的最终查询结果](images/fig-3-7-final-query.png)

*图 3-7　增删改查后的最终查询结果*

## 四、聚合查询设计（得分点 3）

自行设计一个按职称分组统计教师人数的聚合查询，使用 `count()` 聚合函数配合分组，统计每种职称下各有多少名教师。

### 4.1 聚合查询思路

查询目的：了解教师队伍的职称分布。按职称字段 `t.title` 分组，对每组教师节点计数 `count(t)`，返回职称与对应人数。

### 4.2 查询语句

```cypher
MATCH (t:teacher)
RETURN t.title AS 职称, count(t) AS 教师人数
ORDER BY 教师人数 DESC
```

说明：`count(t)` 为聚合函数，统计匹配到的教师节点数量；`RETURN` 中未被聚合的 `t.title` 作为分组键，实现按职称分组计数。

### 4.3 运行结果

| 职称（title） | 教师人数（count(t)） |
| --- | --- |
| 副教授 | 2 |
| 教授 | 1 |

结果说明：当前图中共有 3 名教师，其中副教授 2 名（李老师、赵老师），教授 1 名（王老师），分组计数与实际数据一致。

> **待补充**：在 TuGraph 语句查询框执行上述聚合语句后，将结果截图放入 `images/` 目录，并在此处插入图片引用。

除按职称分组计数外，还使用 `sum()`、`avg()`、`max()` 等聚合函数对课程学分做统计：

```cypher
MATCH (c:course)
RETURN sum(c.credit) AS 总学分, avg(c.credit) AS 平均学分, max(c.credit) AS 最高学分
```

运行结果：总学分 10，平均学分约 3.33，最高学分 4。

## 五、报告提交（得分点 4）

按照作业要求，本报告通过 GitHub 或 CSDN 发布后，将文章链接填写到学习通作业回答中。

- CSDN / GitHub 报告链接：`<待填写>`

## 六、实验小结

本次实验完成了 TuGraph 图数据库的 Docker 部署、Web 端登录、图模型定义、数据导入以及节点与关系的增删改查，并设计了按职称分组计数的聚合查询。

实验过程中体会到图数据库以"点—边—属性"组织数据的特点，Cypher 通过 `MATCH` 匹配模式、`CREATE` 建点建边、`SET` 改属性、`DELETE` 删点删边完成数据操作。

需要注意的三点：

1. TuGraph 查询框一次只能执行一条 Cypher 语句；
2. 删除节点前应先删除其关联关系；
3. 强类型模式下，点、边类型及其属性需先定义再写入数据。

## 附：仓库结构

```text
.
├── README.md
└── images/
    ├── fig-1-1-login.png
    ├── fig-3-1-schema.png
    ├── fig-3-2-initial-query.png
    ├── fig-3-3-insert-edge.png
    ├── fig-3-4-update-set.png
    ├── fig-3-5-delete-edge.png
    ├── fig-3-6-delete-vertex.png
    └── fig-3-7-final-query.png
```
