# OceanBase中存储过程耗时分析
**本文档针对OceanBase中存储过程耗时高的问题进行简单的探讨。不同于ORACLE中对于存储过程的标记，oracle通过sql_id和top_level_sql_id关联存储过程和其内部的SQL,而OceanBase则是通过trace_id和pl_trace_id将两者关联。** 
## 查看gv$ob_processlist  
首先通过会话视图查找存储过程运行中的SQL(根据sql文本或会话id),拿到trace_id  

    select sql_id,trace_id,info,top_info from gv$ob_processlist where info like '%%' (top_info like '%%')  (id='***')
## 查找gv$ob_sql_audit
根据上一步拿到的trace_id去
gv$ob_sql_audit中找到存储过程的pl_trace_id

    select pl_trace_id from gv$ob_sql_audit where trace_id='***'
## 分析相关sql总耗时和平均耗时
    create table sql_audit_20250403_SP_35_CREATEMONTHDYZF_NJ_all as 
    select * from  gv$ob_sql_audit where pl_trace_id='YB420A08E3B1-00062F4AE96D63E9-0-0' and query_sql is not null
    and  usec_to_time(request_time)>date_format('2025-04-03 09:00:00','%Y-%m-%d %H:%i:%f') 
    order by elapsed_time/1000 desc;


    select sql_id,query_sql,sum(elapsed_time/1000),count(*),avg(elapsed_time/1000)
    from sql_audit_20250403_SP_35_CREATEMONTHDYZF_NJ_all  where plan_id>0
    group by sql_id,query_sql order by 3 desc

---

## OceanBase 4.3.5.1 Oracle 租户存储过程性能排查

上面的示例使用了 `USEC_TO_TIME` 和 `DATE_FORMAT`。在 Oracle 租户中，时间转换和 `QUERY_SQL` 的分组方式需要调整。下面以同一个存储过程为例，先用 `TRACE_ID` 锁定一次调用，再按 `PL_TRACE_ID` 找到它直接执行的 SQL，最后按 `SQL_ID` 汇总。排查时既要看单次执行很慢的 SQL，也要看每次只耗时几毫秒、却在循环里执行了几万次的 SQL。

**快速入口**　[01 定位正在执行的存储过程](#01-定位正在执行的存储过程) · [02 按时间查找已结束的调用](#02-按时间查找已结束的调用) · [04 核实整次调用耗时](#04-核实整次调用耗时) · [06 按 SQL_ID 汇总内部 SQL 耗时](#06-按-sql_id-汇总内部-sql-耗时) · [08 按节点和计划拆解耗时](#08-按节点和计划拆解耗时) · [11 对比慢批次和正常批次](#11-对比慢批次和正常批次)

| 已有线索 | 脚本顺序 | 要留下的证据 |
|---|---|---|
| 正在执行 | 01 → 03 → 05、06，结束后补 04 | 记录采样时刻、节点、服务端 SID、入口文本、当前文本和 TRACE_ID。长过程尽早导出 |
| 已结束，知道大致时间 | 02 → 04 → 05 → 06 | 按登录用户、开始时间、调用文本确认一次调用。多条同名调用逐条区分 |
| 已有某条内部 SQL 的 TRACE_ID | 03 → 04 → 06 | 读取它的 PL_TRACE_ID，向上核对入口 |
| 已有入口 TRACE_ID | 04 → 05 → 06 → 07～10 | 先看过程总时间与 SQL 排名，再取热点请求的文本、计划和等待 |
| 慢批与正常批都有证据 | 两批各查 04、05，再查 11 | 在相近业务量、参数范围和并发条件下，比较执行次数和单次成本 |

在目标 Oracle 租户中使用有权查询相关 `SYS` 视图的账号。编号 01～11 都是只读查询，请按需逐段运行。单独列出的快照示例会创建表。示例日期按北京时间（UTC+8）解释，执行前替换用户名、过程名和时间范围。

| 占位值 | 替换为 |
|---|---|
| `OBSERVED_TRACE` | 第 01 段采样的 TRACE_ID，或已知的子 SQL TRACE_ID |
| `ROOT_TRACE` | 本次目标调用的入口 TRACE_ID，替换同一段内的所有同名占位值 |
| `HOT_SQL_ID` | 第 06 段排名中要继续分析的 SQL_ID |
| `BASE_TRACE` | 正常批次的入口 TRACE_ID，用于第 11 段对比 |

### 先看一次调用如何关联多条 SQL

假设审计中有以下记录，字母代表 Trace ID。示例只解释关联关系。

| TRACE_ID | PL_TRACE_ID | 内容 | 统计方式 |
|---|---|---|---|
| R | R 或空 | `BEGIN PKG.P(:1); END;` | 入口，用它的 ELAPSED_TIME 读整次请求耗时 |
| A | R | 第一次执行 SQL_ID=X | 计入 X |
| B | R | 第二次执行 SQL_ID=X | 计入 X |
| C | R | 调用另一段 PL 或含函数的 SQL | 计入第一层，可能已包含下层耗时 |
| D | C | C 里面的一条 SQL | 单独把 C 作为查询起点展开 |
| 其他 | R | 执行器 RPC | 不加入直属请求排名 |

`SQL_ID` 用于合并同类语句。相同过程同时运行十次，入口 SQL_ID 可以相同，每次请求要靠各自的 TRACE_ID 区分。官方把 `PL_TRACE_ID` 定义为外层 PL 的 Trace。存在嵌套调用时，按实际审计链逐层检查，不保证每个 PL 子程序都生成一条独立记录。若入口是包含多个过程调用的匿名块，排名覆盖整个块，仅凭入口 ID 无法把同一 SQL_ID 精确分摊给每个子程序。[Oracle 模式 GV$OB_SQL_AUDIT](https://docs.oceanbase.com/oceanbase-database/V4.3.5-gv-ob_sql_audit-oracle-compatible-mode)

### 01 定位正在执行的存储过程

**正在执行时**，在另一个会话看 `TOP_INFO` 和 `INFO`。前者帮助识别顶层调用，后者显示当前命令。BP1 可用 TOP_INFO，`TOP_TIME`、`TOP_TRACE_ID` 从 BP5 才有。BP1 的审计 SID 是服务端会话号，ODP 场景请结合服务端节点、时间和调用文本核实。[Oracle 模式 GV$OB_PROCESSLIST](https://docs.oceanbase.com/oceanbase-database/V4.3.5-gv-ob_processlist-oracle-compatible-mode) · [SID 版本差异](https://docs.oceanbase.com/oceanbase-database/V4.3.5-gv-ob_sql_audit-oracle-compatible-mode)

```sql
-- 01 另一会话中找正在执行的过程。也可把 WHERE 改成 p.id = 服务端会话号。
SELECT p.svr_ip, p.svr_port, p.id AS server_sid, p."USER" AS login_user,
       p.sql_id, p.trace_id, p.time AS current_sec, p.state,
       SUBSTR(p.top_info, 1, 500) AS outer_text,
       SUBSTR(p.info, 1, 500) AS current_text
FROM SYS.GV$OB_PROCESSLIST p
WHERE p."USER" = 'APP_USER'
  AND (INSTR(UPPER(p.top_info), 'SP_35_CREATEMONTHDYZF_NJ') > 0
    OR INSTR(UPPER(p.info), 'SP_35_CREATEMONTHDYZF_NJ') > 0)
ORDER BY p.time DESC;
```

### 02 按时间查找已结束的调用

**已执行结束时**，第 02 段按开始时间找候选。若告警在 09:10 出现，SP 可能 08:40 就开始，要前移下界。脚本假定北京时间，以 `1970-01-01 08:00:00` 为基准，筛选时把起止日期换成微秒，展示时加 `NUMTODSINTERVAL(request_time / 1000000,'SECOND')`。其他时区要同步调整两边。脚本只搜索入口前 800 字符，名称靠后、由包装过程调用或文本缺失时，改用已知入口 SQL_ID，或者替换文本条件为节点和 SID，再核对入口。查询本身也可能包含过程名，应排除诊断 SQL。[官方知识库的 REQUEST_TIME 转换说明](https://www.oceanbase.com/knowledge-base/oceanbase-database-1000000004753414)

```sql
-- 02 已完成的入口候选。按请求开始时间筛选，左闭右开。入口可能早于告警。
-- 已知入口 SQL_ID 时把最后的 INSTR 条件改成 a.sql_id = '入口SQL_ID'。
SELECT a.svr_ip, a.svr_port, a.sid, a.request_id, a.sql_id,
       a.trace_id, a.pl_trace_id, a.request_type, a.ret_code,
       TIMESTAMP '1970-01-01 08:00:00' +
         NUMTODSINTERVAL(a.request_time / 1000000, 'SECOND') AS start_cn,
       ROUND(a.elapsed_time / 1000, 3) AS elapsed_ms,
       CAST(SUBSTR(a.query_sql, 1, 240) AS VARCHAR2(1000)) AS entry_text
FROM SYS.GV$OB_SQL_AUDIT a
WHERE a.request_time >= (TO_DATE('2025-04-03 09:00:00','YYYY-MM-DD HH24:MI:SS')
                       - TO_DATE('1970-01-01 08:00:00','YYYY-MM-DD HH24:MI:SS')) * 86400000000
  AND a.request_time <  (TO_DATE('2025-04-03 09:30:00','YYYY-MM-DD HH24:MI:SS')
                       - TO_DATE('1970-01-01 08:00:00','YYYY-MM-DD HH24:MI:SS')) * 86400000000
  AND a.user_name = 'APP_USER'
  AND a.is_executor_rpc = 0 AND a.request_type <> 5
  AND INSTR(UPPER(CAST(SUBSTR(a.query_sql, 1, 800) AS VARCHAR2(3200))),
            'SP_35_CREATEMONTHDYZF_NJ') > 0
ORDER BY a.elapsed_time DESC;
```

### 03 从子语句反查入口

```sql
-- 03 用 01 的 TRACE_ID 或任意一条已知子 SQL 的 TRACE_ID 反查。
-- 对命中的子 SQL，拿其 PL_TRACE_ID 再查本段，直到看见真正的入口。
-- 如采样值为仍在执行的入口，先把采样值当作候选 ROOT_TRACE 查 05、06。
SELECT a.svr_ip, a.svr_port, a.sid, a.request_id, a.request_time,
       a.sql_id, a.trace_id, a.pl_trace_id, a.request_type,
       a.is_executor_rpc, a.is_inner_sql, a.ret_code,
       ROUND(a.elapsed_time / 1000, 3) AS elapsed_ms,
       SUBSTR(a.query_sql, 1, 500) AS sql_text
FROM SYS.GV$OB_SQL_AUDIT a
WHERE a.trace_id = 'OBSERVED_TRACE'
ORDER BY a.is_executor_rpc, a.request_time, a.request_id;
```

根据查询结果确定入口 Trace。

- 命中入口文本时，以该行 TRACE_ID 为 R。不要强求入口的 PL_TRACE_ID 为空。
- 命中一条子 SQL 且 PL_TRACE_ID 为另一值时，拿这个值继续查第 03 段，直到定位到目标调用。遇到相等、空值或重复的 Trace 时停止向上查，回到文本和时间核实。
- 没有记录时，当前语句或入口可能还没结束。可先用采样 Trace 作为候选 R 查看已完成的直属行，再按服务端 SID 和时间查近期已结束的业务语句。若早期记录已淘汰，标注数据不完整。

#### 正在执行但查不到入口时

例如，入口仍未结束且第 03 段没有匹配行时，可用下面的查询找同一会话最近出现的外层 Trace。把节点、端口、SID 和时间换成第 01 段对应的现场值。会话复用和嵌套可能产生多个候选。按时间与已知调用核对，不能直接认定累计最大的一组就是目标过程。

```sql
SELECT pl_trace_id, COUNT(*) AS audit_cnt,
       MIN(request_time) AS first_us,
       MAX(request_time + elapsed_time) AS last_end_us,
       ROUND(SUM(elapsed_time) / 1000, 3) AS visible_ms
FROM SYS.GV$OB_SQL_AUDIT
WHERE svr_ip = '192.0.2.10' AND svr_port = 2882 AND sid = 123456
  AND request_time >= (TO_DATE('2025-04-03 09:00:00','YYYY-MM-DD HH24:MI:SS')
                     - TO_DATE('1970-01-01 08:00:00','YYYY-MM-DD HH24:MI:SS')) * 86400000000
  AND pl_trace_id IS NOT NULL AND trace_id <> pl_trace_id
  AND is_executor_rpc = 0 AND request_type <> 5
GROUP BY pl_trace_id
ORDER BY last_end_us DESC;
```

### 04 核实整次调用耗时

核对调用文本、时间、节点和 SID。入口尚未结束时，先分析已完成的内部请求，待结束后再取整次耗时。

```sql
-- 04 核实入口。只读取匹配调用文本的那一行，不对入口求和。
SELECT a.svr_ip, a.svr_port, a.sid, a.request_id, a.sql_id,
       a.trace_id, a.pl_trace_id, a.request_type, a.ret_code,
       a.request_time AS start_us, a.request_time + a.elapsed_time AS end_us,
       ROUND(a.elapsed_time / 1000, 3) AS sp_ms,
       ROUND(a.plsql_exec_time / 1000, 3) AS pl_ms,
       ROUND(a.plsql_compile_time / 1000, 3) AS compile_ms,
       ROUND(a.queue_time / 1000, 3) AS queue_ms,
       a.retry_cnt, a.event, SUBSTR(a.query_sql, 1, 500) AS entry_text
FROM SYS.GV$OB_SQL_AUDIT a
WHERE a.trace_id = 'ROOT_TRACE' AND a.is_executor_rpc = 0
  AND a.request_type <> 5
ORDER BY a.request_time, a.request_id;
```

- **SP_MS** 取第 04 段确认过的单条入口 ELAPSED_TIME。它表示服务端收到请求到执行结束的时间。应用日志还可能包括取连接、代理、网络和客户端处理。

- **PL_MS** 取入口 PLSQL_EXEC_TIME，官方口径排除了 SQL 执行时间。**COMPILE_MS** 单独看 PL 编译。两者都用于判断排查方向，不要把 PL、编译、等待、执行和入口耗时相加。

### 05 检查审计覆盖范围

先检查 `ROOT_OR_SAME_TRACE`、`RPC` 和 `PREPARE` 中有哪些记录。下文把直接关联到入口、排除入口自身及执行器 RPC 和 Prepare 的审计行称为直属记录（`DIRECT`）。

```sql
-- 05 核对样本。DIRECT 才进入下方排名。其余分类仅用于解释差异。
WITH audit_rows AS (
  SELECT CASE WHEN is_executor_rpc = 1 THEN 'RPC'
              WHEN request_type = 5 THEN 'PREPARE'
              WHEN trace_id = 'ROOT_TRACE' THEN 'ROOT_OR_SAME_TRACE'
              WHEN trace_id IS NULL THEN 'NO_TRACE'
              ELSE 'DIRECT' END AS row_kind,
         request_type, is_inner_sql, plan_id, sql_id, query_sql,
         elapsed_time, ret_code, request_time
  FROM SYS.GV$OB_SQL_AUDIT
  WHERE trace_id = 'ROOT_TRACE' OR pl_trace_id = 'ROOT_TRACE'
)
SELECT row_kind, request_type, is_inner_sql, COUNT(*) AS audit_cnt,
       SUM(CASE WHEN plan_id > 0 THEN 0 ELSE 1 END) AS no_pos_plan_cnt,
       SUM(CASE WHEN sql_id IS NULL THEN 1 ELSE 0 END) AS no_id_cnt,
       SUM(CASE WHEN query_sql IS NULL THEN 1 ELSE 0 END) AS no_text_cnt,
       SUM(CASE WHEN ret_code <> 0 THEN 1 ELSE 0 END) AS error_cnt,
       ROUND(SUM(elapsed_time) / 1000, 3) AS sum_ms,
       MIN(request_time) AS first_us, MAX(request_time + elapsed_time) AS last_end_us
FROM audit_rows
GROUP BY row_kind, request_type, is_inner_sql
ORDER BY row_kind, request_type, is_inner_sql;
```

各节点按租户保存内存审计，达到容量或记录数阈值后会淘汰旧记录。长过程可能只剩后半段。请检查集群配置 `enable_sql_audit`、租户变量 `ob_enable_sql_audit` 和 `ob_sql_audit_percentage`，确认过程执行期间有采集。事后开启无法补回历史记录。第 05 段的首末时间可提示缺口，首条 SQL 距开始较远也可能是前置 PL 逻辑，单凭间隔不能证明淘汰。[官方 SQL Audit 说明](https://docs.oceanbase.com/oceanbase-database/V4.3.5-sql-audit)

#### 保存审计快照（可选，会建表）

若能确认 R，优先导出一次样本后复用。以下是可选的持久化示例，只在获准的诊断 schema 和独立连接中使用。DDL 可能隐式提交，表名应按事件另取。SQL 文本可能含业务数据，应限制访问、对外脱敏，用后按现场留存要求清理。

```sql
CREATE TABLE sp_audit_case01 AS
SELECT svr_ip, svr_port, sid, request_id, request_time,
       trace_id, pl_trace_id, sql_id, query_sql, request_type, stmt_type,
       is_inner_sql, is_executor_rpc, ret_code, retry_cnt,
       plan_id, plan_hash, plan_type, is_hit_plan,
       elapsed_time, plsql_exec_time, plsql_compile_time,
       queue_time, get_plan_time, execute_time, event, wait_class,
       wait_time_micro, total_wait_time_micro, application_wait_time,
       concurrency_wait_time, user_io_wait_time, network_wait_time,
       rpc_count, partition_cnt, disk_reads, table_scan,
       total_memstore_read_row_count, total_ssstore_read_row_count,
       return_rows, affected_rows
FROM SYS.GV$OB_SQL_AUDIT
WHERE trace_id = 'ROOT_TRACE' OR pl_trace_id = 'ROOT_TRACE';
```

这个快照只含入口及直接关联行。需要第 11 段时把两处等号条件都改为 `IN ('ROOT_TRACE', 'BASE_TRACE')`。已知还需展开 C 时也把 C 加入两个列表。长过程分批采集时保留采集时刻，合并前用节点、端口、REQUEST_ID、REQUEST_TIME 核对重叠行，避免重复累加。运行中保存的快照不会自动补齐后续请求。分析快照时替换 04～09、11 的审计视图名，第 10 段仍访问当前计划缓存。

### 06 按 SQL_ID 汇总内部 SQL 耗时

先按 `TOTAL_MS` 降序找出占用时间最多的 SQL，再结合 `AUDIT_CNT`、`AVG_MS`、`P95_MS` 和 `MAX_MS` 区分执行次数多、单次普遍慢和少量极慢请求。

```sql
-- 06 核心排名。按 SQL_ID 合并，附一段样例文本。P95 是最近秩，单位毫秒。
-- pct_direct 的分母是所有纳入排名的直属审计行累计耗时，含无 SQL_ID 的行。
WITH detail AS (
  SELECT sql_id, elapsed_time, ret_code, retry_cnt, plan_hash,
         CAST(SUBSTR(query_sql, 1, 200) AS VARCHAR2(800)) AS sample_text,
         ROW_NUMBER() OVER (PARTITION BY sql_id ORDER BY elapsed_time) AS rn,
         COUNT(*) OVER (PARTITION BY sql_id) AS n
  FROM SYS.GV$OB_SQL_AUDIT
  WHERE pl_trace_id = 'ROOT_TRACE' AND trace_id <> 'ROOT_TRACE'
    AND is_executor_rpc = 0 AND request_type <> 5
), agg AS (
  SELECT sql_id, COUNT(*) AS audit_cnt, SUM(elapsed_time) AS total_us,
         AVG(elapsed_time) AS avg_us, MAX(elapsed_time) AS max_us,
         MAX(CASE WHEN rn = CEIL(0.95 * n) THEN elapsed_time END) AS p95_us,
         SUM(CASE WHEN ret_code <> 0 THEN 1 ELSE 0 END) AS error_cnt,
         SUM(retry_cnt) AS retries,
         COUNT(DISTINCT CASE WHEN plan_hash > 0 THEN plan_hash END) AS plan_hashes,
         MAX(sample_text) AS sample_text
  FROM detail
  GROUP BY sql_id
)
SELECT sql_id, audit_cnt, ROUND(total_us / 1000, 3) AS total_ms,
       ROUND(100 * total_us / NULLIF(SUM(total_us) OVER (), 0), 2) AS pct_direct,
       ROUND(avg_us / 1000, 3) AS avg_ms, ROUND(p95_us / 1000, 3) AS p95_ms,
       ROUND(max_us / 1000, 3) AS max_ms, error_cnt, retries, plan_hashes, sample_text
FROM agg
ORDER BY total_us DESC, sql_id;
```

- **TOTAL_MS** 是同一 SQL_ID 的直属审计耗时之和。**PCT_DIRECT** 的分母是所有入选直属记录的累计时间。**P95_MS** 为耗时升序后第 `CEIL(0.95 × 条数)` 个值，小样本的 P95 可能等于最大值。
- **时间差** 不能直接认定为 PL 自身耗时。先核对审计覆盖范围、运行中尚未结束的语句、嵌套调用和时间重叠。子层累计也不能再加回上层。若要看真实先后，按第 07 段的请求开始时间和持续时间还原。

假设入口为 120 秒，PL 执行为 18 秒。以下为教学样例，与现场数据无关。

| SQL_ID | 记录数 | 平均 | 累计 | 占直属累计 | 优先检查 |
|---|---:|---:|---:|---:|---|
| X | 30,000 | 2 ms | 60 s | 60% | 循环逐行查表，能否集合化 |
| Y | 2 | 15,000 ms | 30 s | 30% | 单次计划、扫描和等待 |
| Z | 100 | 100 ms | 10 s | 10% | 是否存在少数异常请求 |

如果目标是缩短整批时间，先查 X。它每次只要 2 ms，但累计占直属审计时间 60%，相对入口 120 秒的比值为 50%。若业务量不变且每次节省 1 ms，理论累计可少 30 秒，实际收益需复测。这里不能把 120−100 得到的 20 秒写成 PL 耗时。

#### 数据量大时先做简化汇总

把下面的 `ROOT_TRACE` 替换为确认过的 R。下面的简化版与第 06 段采用相同范围，省掉 P95 排序，适合先定位热点。若行数很大，可去掉样例文本列，按第 09 段回查。

```sql
SELECT sql_id,
       COUNT(*) AS audit_cnt,
       ROUND(SUM(elapsed_time) / 1000, 3) AS total_ms,
       ROUND(AVG(elapsed_time) / 1000, 3) AS avg_ms,
       ROUND(MIN(elapsed_time) / 1000, 3) AS min_ms,
       ROUND(MAX(elapsed_time) / 1000, 3) AS max_ms,
       ROUND(100 * SUM(elapsed_time)
             / NULLIF(SUM(SUM(elapsed_time)) OVER (), 0), 2) AS pct_direct,
       SUM(CASE WHEN ret_code <> 0 THEN 1 ELSE 0 END) AS error_cnt,
       MAX(CAST(SUBSTR(query_sql, 1, 200) AS VARCHAR2(800))) AS sample_text
FROM SYS.GV$OB_SQL_AUDIT
WHERE pl_trace_id = 'ROOT_TRACE'
  AND trace_id <> 'ROOT_TRACE'
  AND is_executor_rpc = 0
  AND request_type <> 5
GROUP BY sql_id
ORDER BY SUM(elapsed_time) DESC;
```

#### Oracle 租户中的过滤和分组注意事项

| 原文或常见做法 | 在 4.3.5.1 Oracle 租户中的处理 |
|---|---|
| 只按 PL_TRACE_ID 过滤 | 外层 PL 行可能自指。显式排除同 Trace 行，并用第 05 段检查同 Trace、缺 Trace 等记录 |
| 用 IS_INNER_SQL=1 取业务 SQL | 该标志描述数据库内部请求。BP1 公开实现对 PL 发起的 SQL 可设为 0。保留两种值，按关联关系判断 |
| 只保留 PLAN_ID>0 | 可能丢掉 COMMIT 等无计划请求、部分失败记录。先看全部直属行，若只关心有计划 SQL，再加该条件并重算分母 |
| 只保留 QUERY_SQL 非空，按 SQL_ID、QUERY_SQL 分组 | Oracle 视图中 QUERY_SQL 是 CLOB。按 SQL_ID 汇总，截取后转成 VARCHAR2 仅供辨认。MAX 取一个文本样例，未必对应最慢行。SQL_ID 为空时同组可能混有多种语句，按第 07、09 段拆查 |
| 混合 RPC、Prepare 和 SQL 执行 | 排除执行器 RPC 和 REQUEST_TYPE=5 的 Prepare，避免把准备或执行器任务当成一次业务执行。第 05 段另列这些记录。不要限定 REQUEST_TYPE IN (2,6) |
| 把 COUNT(*) 当业务处理行数 | 它统计入选审计记录。普通逐次 SQL 可据此估计执行次数，游标、批量绑定、重试时结合 TRACE_ID、RETRY_CNT、RETURN_ROWS、AFFECTED_ROWS 和业务行数复核 |

上述语义可对照 [Oracle 模式字段定义](https://docs.oceanbase.com/oceanbase-database/V4.3.5-gv-ob_sql_audit-oracle-compatible-mode) 和 [SQL Audit 的计划及等待说明](https://docs.oceanbase.com/oceanbase-database/V4.3.5-sql-audit)。公开的 [4.3.5.1 版本标识](https://github.com/oceanbase/oceanbase/blob/v4.3.5_CE_BP1/CMakeLists.txt#L6-L10)、[入口赋值](https://github.com/oceanbase/oceanbase/blob/v4.3.5_CE_BP1/src/observer/mysql/obmp_query.cpp#L1273-L1278)、[内部 SQL 记录外层 Trace](https://github.com/oceanbase/oceanbase/blob/v4.3.5_CE_BP1/src/pl/diagnosis/ob_pl_sql_audit_guard.cpp#L90-L112)、[游标 Trace 复用](https://github.com/oceanbase/oceanbase/blob/v4.3.5_CE_BP1/src/sql/ob_spi.cpp#L1628-L1654) 和 [IS_INNER_SQL 赋值](https://github.com/oceanbase/oceanbase/blob/v4.3.5_CE_BP1/src/observer/ob_inner_sql_connection.cpp#L707-L717) 可辅助解释这些现象。社区版公开代码用于交叉检查，企业版 Oracle 租户以现场记录为准。

### 07 按时间还原执行顺序

同一 SQL_ID 连续出现时，结合前后语句、行数和时间间隔判断是否存在逐行处理。若要展开上例中的 C，把第 06、07 段的 `ROOT_TRACE` 都换为 C 的 TRACE_ID，单独查看下一层。

```sql
-- 07 按发生顺序看直属行。按最慢排序时把 ORDER BY 换为 elapsed_time DESC。
-- 记录很多时先用 06，再按 sql_id 或时间范围缩小结果。
SELECT TIMESTAMP '1970-01-01 08:00:00' +
         NUMTODSINTERVAL(request_time / 1000000, 'SECOND') AS start_cn,
       svr_ip, svr_port, sid, request_id, trace_id, sql_id, stmt_type,
       plan_id, plan_hash, plan_type, ret_code, retry_cnt,
       ROUND(elapsed_time / 1000, 3) AS elapsed_ms,
       ROUND(execute_time / 1000, 3) AS exec_ms,
       event, ROUND(wait_time_micro / 1000, 3) AS event_ms,
       return_rows, affected_rows, SUBSTR(query_sql, 1, 300) AS sql_text
FROM SYS.GV$OB_SQL_AUDIT
WHERE pl_trace_id = 'ROOT_TRACE' AND trace_id <> 'ROOT_TRACE'
  AND is_executor_rpc = 0 AND request_type <> 5
ORDER BY request_time, svr_ip, svr_port, request_id;
```

### 08 按节点和计划拆解耗时

同一 SQL_ID 可能对应多个计划。先按节点、端口、PLAN_ID 和 PLAN_HASH 分组，再比较平均耗时、读行数、等待时间及计划缓存命中情况。

```sql
-- 08 用排名中的 SQL_ID 看节点与计划。同一 SQL 的不同计划分开看。
SELECT svr_ip, svr_port, sql_id, plan_id, plan_hash, plan_type,
       COUNT(*) AS audit_cnt,
       ROUND(SUM(elapsed_time) / 1000, 3) AS total_ms,
       ROUND(AVG(elapsed_time) / 1000, 3) AS avg_ms,
       ROUND(MAX(elapsed_time) / 1000, 3) AS max_ms,
       SUM(CASE WHEN is_hit_plan = 0 THEN 1 ELSE 0 END) AS miss_cnt,
       ROUND(SUM(queue_time) / 1000, 3) AS queue_ms,
       ROUND(SUM(get_plan_time) / 1000, 3) AS get_plan_ms,
       ROUND(SUM(execute_time) / 1000, 3) AS exec_ms,
       ROUND(SUM(total_wait_time_micro) / 1000, 3) AS wait_ms,
       ROUND(SUM(application_wait_time) / 1000, 3) AS app_ms,
       ROUND(SUM(concurrency_wait_time) / 1000, 3) AS concurrency_ms,
       ROUND(SUM(user_io_wait_time) / 1000, 3) AS io_ms,
       ROUND(SUM(network_wait_time) / 1000, 3) AS network_ms,
       SUM(rpc_count) AS rpc_cnt, SUM(disk_reads) AS disk_reads,
       SUM(CASE WHEN table_scan = 1 THEN 1 ELSE 0 END) AS scan_cnt,
       SUM(total_memstore_read_row_count) AS mem_rows,
       SUM(total_ssstore_read_row_count) AS ss_rows,
       SUM(return_rows) AS returned, SUM(affected_rows) AS affected,
       SUM(retry_cnt) AS retries
FROM SYS.GV$OB_SQL_AUDIT
WHERE pl_trace_id = 'ROOT_TRACE' AND trace_id <> 'ROOT_TRACE'
  AND is_executor_rpc = 0 AND request_type <> 5
  AND sql_id = 'HOT_SQL_ID'
GROUP BY svr_ip, svr_port, sql_id, plan_id, plan_hash, plan_type
ORDER BY SUM(elapsed_time) DESC;
```

`EVENT` 是单条记录中最长的等待事件，`WAIT_TIME_MICRO` 对应这个事件，`TOTAL_WAIT_TIME_MICRO` 涵盖该记录的全部等待。按 EVENT 分组后累加 TOTAL_WAIT_TIME_MICRO 会把其他等待也归入该事件。等待可以发生在执行阶段，不能叠加到 EXECUTE_TIME 上。第 08 段的各列用于分别定位原因。[官方等待字段解释](https://docs.oceanbase.com/oceanbase-database/V4.3.5-sql-audit)

### 09 回查最慢的十条请求

用 `TRACE_ID` 定位具体慢请求，核对 SQL 原文、返回码、读行数和等待事件。需要快请求作对照时，将内层排序的 `elapsed_time DESC` 改成 `elapsed_time ASC`。

```sql
-- 09 该 SQL 最慢的 10 条。可将 sql_id 条件换为 trace_id = '某次子请求'。
-- 缺 SQL_ID 时换为 sql_id IS NULL。QUERY_SQL 保留审计可见原文，分享前脱敏。
SELECT *
FROM (
  SELECT svr_ip, svr_port, sid, request_id, request_time, trace_id,
         sql_id, plan_id, plan_hash, plan_type, is_hit_plan, ret_code, retry_cnt,
         ROUND(elapsed_time / 1000, 3) AS elapsed_ms,
         ROUND(queue_time / 1000, 3) AS queue_ms,
         ROUND(get_plan_time / 1000, 3) AS get_plan_ms,
         ROUND(execute_time / 1000, 3) AS exec_ms,
         event, wait_class, ROUND(wait_time_micro / 1000, 3) AS event_ms,
         ROUND(total_wait_time_micro / 1000, 3) AS wait_ms,
         rpc_count, partition_cnt, disk_reads, table_scan, return_rows, affected_rows,
         total_memstore_read_row_count, total_ssstore_read_row_count, query_sql
  FROM SYS.GV$OB_SQL_AUDIT
  WHERE pl_trace_id = 'ROOT_TRACE' AND trace_id <> 'ROOT_TRACE'
    AND is_executor_rpc = 0 AND request_type <> 5
    AND sql_id = 'HOT_SQL_ID'
  ORDER BY elapsed_time DESC, request_time, request_id
) slow_rows
WHERE ROWNUM <= 10;
```

### 10 查看缓存中的执行计划

第 10 段按同一节点、RPC 端口和 PLAN_ID 读取缓存计划。计划可能已被淘汰，查不到时保留原 PLAN_HASH 和审计证据，重新 EXPLAIN 得到的也未必是当时的计划。[BP1 对应的 Oracle 计划视图定义](https://github.com/oceanbase/oceanbase/blob/v4.3.5_CE_BP1/src/share/inner_table/ob_inner_table_schema.28001_28050.cpp#L369)

```sql
-- 10 取 08 或 09 的节点、RPC 端口、正数 PLAN_ID 替换以下三个示例值。
SELECT plan_line_id, plan_depth, operator, name, "ROWS" AS est_rows, cost, property
FROM SYS.GV$OB_PLAN_CACHE_PLAN_EXPLAIN
WHERE svr_ip = '192.0.2.10' AND svr_port = 2882 AND plan_id = 12345
ORDER BY plan_line_id;
```

### 11 对比慢批次和正常批次

先对两次调用分别执行第 04、05 段，核对业务量和审计覆盖范围。`DELTA_MS` 等于慢批累计耗时减去正常批累计耗时。仅一侧出现的 SQL_ID 会保留另一侧的 NULL，需单独检查业务分支和审计缺失。

```sql
-- 11 对照两次已核实的调用，ROOT_TRACE 是慢批，BASE_TRACE 是正常批。
-- 如果一个 SQL_ID 只出现在一边，另一边显示 NULL。先核对两批的审计覆盖情况。
WITH per_run AS (
  SELECT pl_trace_id AS run_trace, sql_id, COUNT(*) AS audit_cnt,
         SUM(elapsed_time) AS total_us, AVG(elapsed_time) AS avg_us
  FROM SYS.GV$OB_SQL_AUDIT
  WHERE pl_trace_id IN ('ROOT_TRACE', 'BASE_TRACE')
    AND trace_id <> pl_trace_id AND is_executor_rpc = 0 AND request_type <> 5
  GROUP BY pl_trace_id, sql_id
), cmp AS (
  SELECT sql_id,
         MAX(CASE WHEN run_trace = 'ROOT_TRACE' THEN audit_cnt END) AS slow_cnt,
         MAX(CASE WHEN run_trace = 'BASE_TRACE' THEN audit_cnt END) AS base_cnt,
         MAX(CASE WHEN run_trace = 'ROOT_TRACE' THEN total_us END) AS slow_us,
         MAX(CASE WHEN run_trace = 'BASE_TRACE' THEN total_us END) AS base_us,
         MAX(CASE WHEN run_trace = 'ROOT_TRACE' THEN avg_us END) AS slow_avg_us,
         MAX(CASE WHEN run_trace = 'BASE_TRACE' THEN avg_us END) AS base_avg_us
  FROM per_run
  GROUP BY sql_id
)
SELECT sql_id, slow_cnt, base_cnt, ROUND(slow_us / 1000, 3) AS slow_ms,
       ROUND(base_us / 1000, 3) AS base_ms,
       ROUND((slow_us - base_us) / 1000, 3) AS delta_ms,
       ROUND(slow_avg_us / 1000, 3) AS slow_avg_ms,
       ROUND(base_avg_us / 1000, 3) AS base_avg_ms
FROM cmp
ORDER BY delta_ms DESC NULLS LAST, slow_ms DESC NULLS LAST;
```

### 根据查询结果确定下一步

| 证据 | 下一步 |
|---|---|
| 第 11 段 SLOW_CNT 明显上升，平均相近 | 对比输入行数、循环次数、重复查字典和逐行 DML。比较每千笔业务的 SQL 次数，再评估集合化改写或批量操作 |
| 平均上升，P95 或最大值异常 | 第 09 段比较慢、快请求的 Trace、节点、返回行、影响行、参数范围和时间。观察是否只在部分输入或某个节点变慢 |
| 同一 SQL 有不同 PLAN_HASH | 第 08 段按节点和计划拆开比较。若扫描行数、耗时同时改变，看第 10 段的访问路径、连接顺序、分区裁剪及估算行数，检查统计信息和数据倾斜 |
| QUEUE_MS 高 | 查同一时段租户 CPU、工作线程和并发排队。对照入口和其他 SQL 是否一起变慢 |
| GET_PLAN_MS 高且 MISS_CNT 多 | 查计划缓存命中、失效、动态 SQL 文本变化。仅凭一次未命中不能断定缓存问题 |
| IO_MS、物理读、扫描行数高，返回行少 | 对照计划和过滤条件，检查访问范围、索引选择、回表和分区。聚合查询本来就可能读多行只返回一行 |
| APP_MS 或 CONCURRENCY_MS 高 | 回查第 09 段最长等待事件与具体时间，出现锁等待证据时再定位阻塞事务。等待类别本身无法确定阻塞者 |
| NETWORK_MS、RPC_CNT 高 | 结合 PLAN_TYPE、PARTITION_CNT 检查远程访问和分布式查询。PLAN_TYPE 的 0、1、2、3 分别表示无计划、本地、远程、分布式 |
| PL_MS 高而 SQL 排名解释不了 | 先核实样本，再检查 PL 内循环、函数、字符串处理及异常路径。在可控环境使用 DBMS_PROFILER 按源码行分析，避免直接重跑会写业务数据的过程 |

### 记录排查结论

建议留存入口 Trace、节点和起止时刻、业务处理量、SP_MS、PL_MS、COMPILE_MS、直属累计时间、前三条 SQL_ID 的次数与总耗时、最慢子请求 Trace、节点和计划、最长等待事件，以及正常批次对照。把缺失记录、入口未结束、快照不完整等情况写进结论。改动后用同等输入与并发重新测量入口耗时、热点次数和单次成本。

### 官方文档与版本依据

- [GV$OB_SQL_AUDIT（V4.3.5 Oracle 模式）](https://docs.oceanbase.com/oceanbase-database/V4.3.5-gv-ob_sql_audit-oracle-compatible-mode)
- [GV$OB_PROCESSLIST（V4.3.5 Oracle 模式）](https://docs.oceanbase.com/oceanbase-database/V4.3.5-gv-ob_processlist-oracle-compatible-mode)
- [如何转换 SQL_AUDIT 表内的 REQUEST_TIME 时间（OceanBase 知识库）](https://www.oceanbase.com/knowledge-base/oceanbase-database-1000000004753414)
- [SQL Audit（V4.3.5）](https://docs.oceanbase.com/oceanbase-database/V4.3.5-sql-audit)

字段还可对照 [4.3.5 BP1 公开源码中的 Oracle 审计视图定义](https://github.com/oceanbase/oceanbase/blob/v4.3.5_CE_BP1/src/share/inner_table/ob_inner_table_schema.28001_28050.cpp#L63)。以上 SQL 已用模拟数据检查汇总逻辑，未在 4.3.5.1 企业版 Oracle 租户实跑。实际排查时请先核对当前补丁版本的视图字段和采集结果。


---

## 用 DBMS_PROFILER 定位 PL/SQL 源码热点

本节适用于 OceanBase 4.3.5.1 企业版 Oracle 租户。入口审计的 `PLSQL_EXEC_TIME` 偏高时，用 Profiler 记录一次调用的行级统计。过程已经长时间运行时，先在另一个连接采集 ASH 和 SQL Audit。能稳定复现后，再做限时采集或给过程加阶段标记。

| 场景 | 排查入口 |
|---|---|
| 过程能在合理时间内跑完 | [采集一次调用](#采集一次调用并查找-runid) → [查最耗时的源码行](#按累计耗时排列源码行) |
| 生产调用仍在运行 | [用 ASH 查看运行现场](#过程长时间未返回时先查-ash) |
| 可复现，但无法等待正常结束 | [设置 PL 执行时限](#限时采集并保留已有-profiler-结果) |
| 超时样本没有覆盖卡住的代码 | [增加阶段标记](#用阶段标记缩小排查范围) |

示例沿用 `APP_USER.SP_35_CREATEMONTHDYZF_NJ`。替换其中的属主、过程名、参数、节点、会话号和时间。若过程会写数据或自行提交，用独立测试连接和可复现的数据做采集。

### 采集一次调用并查找 RUNID

在用于采集的账号下初始化统计对象。包按调用者权限执行，初始化会创建所需的表和序列。沿用默认的 `force_create => FALSE` 可以保留已有采集数据。 [DBMS_PROFILER 概述（V4.3.5）](https://docs.oceanbase.com/jp/oceanbase-database/V4.3.5-dbms_profiler-overview-oracle-compatible-mode) · [OB_INIT_OBJECTS（V4.3.5）](https://docs.oceanbase.com/jp/oceanbase-database/V4.3.5-ob_init_objects-oracle-compatible-mode)

```sql
-- 首次使用时执行。在有创建统计对象权限的诊断账号下操作。
CALL DBMS_PROFILER.OB_INIT_OBJECTS();
```

在同一物理连接逐条执行以下语句。每次采集换一个注释，便于准确查到本次 `RUNID`。目标调用报错时，仍在原连接执行 `STOP_PROFILER`，然后检查采集结果。目标过程的参数需替换成现场值，无参过程使用空括号。

```sql
CALL DBMS_PROFILER.START_PROFILER(run_comment => 'sp_month_case_001');

CALL APP_USER.SP_35_CREATEMONTHDYZF_NJ(/* 填写实际参数 */);

CALL DBMS_PROFILER.STOP_PROFILER();

SELECT runid, run_owner, run_date, run_comment
FROM plsql_profiler_runs
WHERE run_comment = 'sp_month_case_001'
ORDER BY runid DESC;
```

`PLSQL_PROFILER_RUNS` 记录采集批次，`PLSQL_PROFILER_UNITS` 记录本次采集涉及的 PL 单元，`PLSQL_PROFILER_DATA` 记录各单元的行级统计。三张表按 `RUNID` 对应。单元表和行表还要同时用 `UNIT_NUMBER` 关联。 [DBMS_PROFILER 统计表和采集示例](https://www.oceanbase.com/docs/common-oceanbase-database-cn-1000000001433006)

### 按累计耗时排列源码行

把 `123` 换成查到的 `RUNID`。先查所有执行过的单元，热点可能落在子过程、函数或包体中。

```sql
SELECT *
FROM (
  SELECT u.unit_owner, u.unit_name, u.unit_type,
         d.line# AS line_no,
         d.total_occur AS executions,
         ROUND(d.total_time / 1000000, 3) AS total_ms,
         ROUND(d.total_time / NULLIF(d.total_occur, 0) / 1000000, 3) AS avg_ms,
         ROUND(d.min_time / 1000000, 3) AS min_ms,
         ROUND(d.max_time / 1000000, 3) AS max_ms
  FROM plsql_profiler_data d
  JOIN plsql_profiler_units u
    ON u.runid = d.runid
   AND u.unit_number = d.unit_number
  WHERE d.runid = 123
    AND d.total_occur > 0
  ORDER BY d.total_time DESC, d.unit_number, d.line#
)
WHERE ROWNUM <= 20;
```

Profiler 行级耗时以**纳秒**记录，除以 `1,000,000` 得到毫秒。SQL Audit 的 `PLSQL_EXEC_TIME` 以**微秒**记录，除以 `1,000` 得到毫秒。Profiler 的调用行可能涵盖下层调用的耗时，和被调单元的行耗时一起求和会重复计时。 [Profiler 时间字段](https://www.oceanbase.com/docs/common-oceanbase-database-cn-1000000003382705) · [SQL Audit 时间字段（V4.3.5 Oracle 模式）](https://docs.oceanbase.com/oceanbase-database/V4.3.5-gv-ob_sql_audit-oracle-compatible-mode)

| 排名结果 | 下一步 |
|---|---|
| 第 87 行执行 30,000 次，累计 9 秒，平均 0.3 毫秒 | 检查循环内的逐行 SQL、重复计算和业务处理量 |
| 第 142 行执行 1 次，累计 6 秒 | 查看该行的语句和输入。若是子程序调用，展开同一 RUNID 下的被调用单元 |
| 平均耗时低，最大值偏高 | 用相同输入范围复测，核对是否为部分参数或分支触发 |
| 热点行是 SELECT、DML 或动态 SQL | 回到本次调用的入口 TRACE_ID，使用前文的 SQL Audit 脚本查子 SQL 的计划和等待 |

### 在 4.3.5.1 将 CLOB 对应到源码行

用排名中的属主和对象名查源码。独立过程用 `TYPE = 'PROCEDURE'`，独立函数用 `TYPE = 'FUNCTION'`。若热点在包内实现，用**包名**和 `TYPE = 'PACKAGE BODY'`，在包体中按行号找对应代码。

```sql
SELECT line, text
FROM all_source
WHERE owner = 'APP_USER'
  AND name  = 'SP_35_CREATEMONTHDYZF_NJ'
  AND type  = 'PROCEDURE'
ORDER BY line;
```

4.3.5.1 对应的 BP1 公开源码中，`ALL_SOURCE` 对独立过程、函数和包返回的 `LINE` 为 1，`TEXT` 是包含原始换行的源码 CLOB。如果现场查询返回这种形态，Profiler 的 `LINE#` 对应 **CLOB 内部从 1 开始计数的行号**。把 `ALL_SOURCE.LINE` 与 `LINE#` 直接连接，会漏掉第 2 行以后的命中。查询返回多条源码行时，则可以用行号直接定位。 [BP1 的 ALL_SOURCE 视图定义](https://github.com/oceanbase/oceanbase/blob/v4.3.5_CE_BP1/src/share/inner_table/ob_inner_table_schema.25051_25100.cpp#L471)

可以将 CLOB 原样导出到编辑器，保留空行和换行。也可以在 OBClient 运行下面的块，直接打印目标行及前后 3 行。示例适用于 `LINE = 1` 返回整段源码的情况，按 LF 分行，并去除 CRLF 的行尾 CR。每行最多显示 1000 字符。换成采集时对应的源码版本，避免后续发布造成行号偏移。 [OBClient 的 DBMS_OUTPUT 用法](https://docs.oceanbase.com/oceanbase-database/V4.3.5-main-functions-pl)

```sql
SET SERVEROUTPUT ON;

DECLARE
  v_source      CLOB;
  v_source_len  INTEGER;
  v_start       INTEGER := 1;
  v_end         INTEGER;
  v_line_text   VARCHAR2(4000);
  v_target      CONSTANT PLS_INTEGER := 87;  -- Profiler 的 LINE_NO
  v_context     CONSTANT PLS_INTEGER := 3;
BEGIN
  SELECT text INTO v_source
  FROM all_source
  WHERE owner = 'APP_USER'
    AND name  = 'SP_35_CREATEMONTHDYZF_NJ'
    AND type  = 'PROCEDURE'
    AND line  = 1;

  v_source_len := DBMS_LOB.GETLENGTH(v_source);

  FOR v_line IN 1 .. v_target + v_context LOOP
    EXIT WHEN v_start > v_source_len;
    v_end := DBMS_LOB.INSTR(v_source, CHR(10), v_start, 1);
    IF v_end = 0 THEN
      v_end := v_source_len + 1;
    END IF;

    IF v_line >= GREATEST(1, v_target - v_context) THEN
      v_line_text := NULL;
      IF v_end > v_start THEN
        v_line_text := RTRIM(
          DBMS_LOB.SUBSTR(v_source, LEAST(1000, v_end - v_start), v_start),
          CHR(13)
        );
      END IF;

      IF v_line = v_target THEN
        DBMS_OUTPUT.PUT_LINE('> ' || v_line || ' | ' || v_line_text);
      ELSE
        DBMS_OUTPUT.PUT_LINE('  ' || v_line || ' | ' || v_line_text);
      END IF;
    END IF;

    v_start := v_end + 1;
  END LOOP;
END;
/
```

若目标行超出 CLOB 的范围，核对对象类型、包体版本与统计批次。若拿不到源码，确认采集账号能否通过 `ALL_SOURCE` 查看该对象，或由对象属主导出对应版本。匿名块的源码应使用当时提交的块文本。

### 过程长时间未返回时先查 ASH

在连接 B 观察仍在运行的连接 A。结合登录用户、`TOP_INFO` 和当前 `INFO` 确认会话，记录节点、服务端 `ID`、当前 `TRACE_ID` 和 `ACTION`。`TRACE_ID` 可能属于当前内部 SQL，入口确认方法见前文第 03 段。 [GV$OB_PROCESSLIST（V4.3.5 Oracle 模式）](https://docs.oceanbase.com/oceanbase-database/V4.3.5-gv-ob_processlist-oracle-compatible-mode)

```sql
-- 连接 B，先定位目标会话，也可以用已知的 p.id 过滤。
SELECT p.svr_ip, p.svr_port, p.id AS server_sid, p."USER" AS login_user,
       p.time AS current_sec, p.state, p.sql_id, p.trace_id, p.action,
       SUBSTR(p.top_info, 1, 400) AS outer_text,
       SUBSTR(p.info, 1, 400) AS current_text
FROM sys.gv$ob_processlist p
WHERE p."USER" = 'APP_USER'
  AND (INSTR(UPPER(p.top_info), 'SP_35_CREATEMONTHDYZF_NJ') > 0
    OR INSTR(UPPER(p.info), 'SP_35_CREATEMONTHDYZF_NJ') > 0)
ORDER BY p.time DESC;
```

把节点和会话号替换为查询结果。下面按最近 5 分钟的 ASH 样本分组，包含阶段标记 `ACTION`。若会话在窗口内执行过其他调用，把采样下界收紧到本次过程的开始时刻。 [GV$OB_ACTIVE_SESSION_HISTORY（V4.3.5 Oracle 模式）](https://docs.oceanbase.com/oceanbase-database/V4.3.5-gv-ob_active_session_history-oracle-compatible-mode)

```sql
SELECT action, session_state, event, blocking_session_id,
       sql_id, plsql_object_id, plsql_subprogram_name,
       in_plsql_execution, in_sql_execution,
       COUNT(*) AS samples,
       MIN(sample_time) AS first_sample,
       MAX(sample_time) AS last_sample
FROM sys.gv$ob_active_session_history
WHERE svr_ip = '192.0.2.10'
  AND svr_port = 2882
  AND session_id = 123456
  AND sample_time >= CAST(SYSTIMESTAMP AS TIMESTAMP) - INTERVAL '5' MINUTE
GROUP BY action, session_state, event, blocking_session_id,
         sql_id, plsql_object_id, plsql_subprogram_name,
         in_plsql_execution, in_sql_execution
ORDER BY samples DESC, last_sample DESC;
```

- `WAITING` 样本集中在锁等待且有 `BLOCKING_SESSION_ID` 时，优先查阻塞事务，保存阻塞会话和等待时段。
- `IN_SQL_EXECUTION = 'Y'` 的样本集中在某个 `SQL_ID` 时，先定位该子 SQL。仍在执行的请求可能尚未写入 SQL Audit，其余已完成的请求仍可按前文用 `PL_TRACE_ID` 汇总。
- `ON CPU` 样本集中在某个 PL 子程序且 `IN_SQL_EXECUTION = 'N'` 时，重点检查该子程序的循环、计算或集合处理，再安排行级采集。
- `SAMPLES` 是采样次数，用于判断时间集中在哪个阶段。ASH 的 `SQL_PLAN_LINE_ID` 是计划算子行号，PL 源码行号来自 Profiler 的 `LINE#`。

### 限时采集并保留已有 Profiler 结果

复现连接 A 可以用会话变量 `ob_pl_block_timeout` 给顶层 PL 调用设置时限。下面的 60 秒是示例，单位为微秒。让客户端超时晚于服务端限制，并确认调用返回后工具能继续使用原物理连接。用专用连接隔离这项会话设置。 [OceanBase V4.3.5 系统变量总览](https://www.oceanbase.com/docs/common-oceanbase-database-cn-1000000002013480) · [BP1 顶层 PL 超时实现](https://github.com/oceanbase/oceanbase/blob/v4.3.5_CE_BP1/src/pl/ob_pl.cpp#L634)

```sql
-- 连接 A，首次使用时先执行前面的 OB_INIT_OBJECTS。
ALTER SESSION SET ob_pl_block_timeout = 60000000;

CALL DBMS_PROFILER.START_PROFILER(run_comment => 'sp_month_60s_001');

CALL APP_USER.SP_35_CREATEMONTHDYZF_NJ(/* 填写实际参数 */);

-- 逐条执行。即使上一条返回超时错误，也用连接 A 停止和保存采集。
CALL DBMS_PROFILER.STOP_PROFILER();

SELECT runid, run_owner, run_date, run_comment
FROM plsql_profiler_runs
WHERE run_comment = 'sp_month_60s_001'
ORDER BY runid DESC;
```

`STOP_PROFILER` 会尝试写入本会话已收集的数据。按查到的 `RUNID` 执行前面的排名。把结论标成部分样本，卡住的那条语句可能还没有完整记录。超时触发后也可能有取消和事务清理时间。过程已提交的业务写入会保留。 [BP1 的 STOP_PROFILER 实现](https://github.com/oceanbase/oceanbase/blob/v4.3.5_CE_BP1/src/share/inner_table/sys_package/dbms_profiler_body.sql#L112-L124)

如果需要主动中断这次采集，先保存连接 B 的现场查询结果。确认节点、会话号、过程文本和权限后，可以从连接 B 取消指定语句。下面的会话号是示例，请替换为已核实的服务端会话号。等待连接 A 返回，再回到 A 执行上面的 `STOP_PROFILER`。 [Oracle 模式 KILL（V4.3.5）](https://docs.oceanbase.com/oceanbase-database/V4.3.5-kill-oracle-compatible-mode)

```sql
-- 连接 B，仅在确认并获准中断该语句后执行。
KILL QUERY 123456;
```

Profiler 采集状态属于连接 A。连接已经被关闭时，仅能使用此前已成功写入的统计数据、ASH 和 SQL Audit。若仍有连接但统计表为空，检查本次调用是否已结束、是否在原物理连接停止采集，以及统计对象是否建在执行采集的 schema 下。

### 用阶段标记缩小排查范围

如果 ASH 只能定位到 PL 子程序，而限时采集又没覆盖卡住的那行，可在测试版过程的业务阶段入口调用 `DBMS_APPLICATION_INFO.SET_ACTION`。连接 B 可以在前面的 PROCESSLIST 和 ASH SQL 中看到 `ACTION`。先标记几个大阶段，经复现找到耗时集中阶段后，再在该阶段内部细分。放在阶段或批次入口即可，避免在高频循环每次迭代都写标记。 [SET_ACTION 文档](https://docs.oceanbase.com/oceanbase-database/V4.2.1-set_action-oracle-compatible-mode) · [V4.3.5 ASH 的 ACTION 字段](https://docs.oceanbase.com/oceanbase-database/V4.3.5-gv-ob_active_session_history-oracle-compatible-mode)

下面是可执行的标记示例。在目标过程的测试副本中，将各条 `SET_ACTION` 放到对应的现有代码之前，用同一批输入复现。

```sql
SET SERVEROUTPUT ON;

DECLARE
  v_rows  PLS_INTEGER;
  v_total NUMBER := 0;
BEGIN
  DBMS_APPLICATION_INFO.SET_ACTION('SP_MONTH:LOAD_DATA');
  SELECT COUNT(*) INTO v_rows FROM dual;

  DBMS_APPLICATION_INFO.SET_ACTION('SP_MONTH:CALC_MONTH');
  FOR i IN 1 .. 1000 LOOP
    v_total := v_total + i * v_rows;
  END LOOP;

  DBMS_APPLICATION_INFO.SET_ACTION('SP_MONTH:OUTPUT');
  DBMS_OUTPUT.PUT_LINE('total=' || v_total);

  DBMS_APPLICATION_INFO.SET_ACTION(NULL);
EXCEPTION
  WHEN OTHERS THEN
    DBMS_APPLICATION_INFO.SET_ACTION(NULL);
    RAISE;
END;
/
```

如果复现已经启用了 Profiler，并且需要在长阶段开始前保存已完成阶段的数据，可以在测试版过程的阶段边界加入下面这一行。让采集连接 A 执行到这个位置，并保持其使用初始化统计对象的账号上下文。过程卡在阶段中间时，连接 B 仍可通过 `ACTION` 查看大致位置，已保存的数据覆盖此前到达的采集点。 [DBMS_PROFILER 的 FLUSH_DATA 说明](https://docs.oceanbase.com/jp/oceanbase-database/V4.3.5-dbms_profiler-overview-oracle-compatible-mode)

```sql
-- 加到连接 A 执行的测试版 PL 过程体中。
DBMS_PROFILER.FLUSH_DATA();
```

**验证范围**　接口和版本相关字段已对照官方文档及 BP1 公开源码。已用模拟数据检查行级排名、ASH 筛选与 CLOB 换行定位逻辑。示例尚未在 4.3.5.1 企业版 Oracle 租户执行。
