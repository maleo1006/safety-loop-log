---
tags:
  - 接口
  - apifox
  - 脚本
  - 后置操作
  - safety-loop
---
# 写脚本自动填 token：一次登录，40 个接口不用手贴
## 一、手填 token 到底有多烦

### 1.1 一次完整的"手填流程"

```
1. 打开【登录】接口 → 发送
2. 在响应里找到 data.token → 双击选中 → Ctrl+C
3. 打开【项目列表】接口 → Headers 页签
4. 参数名手打：Authorization
5. 参数值手打：Bearer + 空格 + 粘贴
6. 发送
```
### 1.2 我想要的
```
点一次【登录】 → 发送 → 后面所有接口，直接发送就能过
```
要做到这个，只需要两段脚本 + 两处设置。

## 二、先搞清 Apifox 里 token 该存哪

Apifox 有三种地方能存变量，作用域和生命周期完全不同：

| 变量类型     | 怎么写                    | 作用范围      | 生命周期           | 适合放什么                       |
| -------- | ---------------------- | --------- | -------------- | --------------------------- |
| **环境变量** | `pm.environment.set()` | 当前选中的"环境" | 跟着环境走，切换环境互不影响 | **token**、baseUrl、projectId |
| 全局变量     | `pm.globals.set()`     | 所有环境      | 全局共享，一直存在      | 跨环境通用的小配置（少用）               |
| 局部变量     | `pm.variables.set()`   | 当前这次请求    | 请求结束就没         | 临时中间值                       |

**为什么 token 一定放环境变量**：因为我有 `dev` 和 `prod` 两个环境。dev 的 token 拿到 prod 上用，属于跨环境污染，出了问题排查起来是噩梦。放环境变量，切环境就切 token，天然隔离。

## 三、第一步：登录接口加【后置操作】

### 3.1 为什么是"后置"不是"前置"

后置操作在**响应回来之后**执行，此时 `pm.response` 拿到响应。

**所以"取 token 并保存"放在登录接口的后置操作里。**

### 3.2 脚本

位置：`登录接口` → 【后置操作】→ 新建"自定义脚本"

```javascript
// 登录后置脚本
let res = pm.response.json();
if (res.code === 0 && res.data.token) {
    pm.environment.set("token", res.data.token);
    console.log("Token 保存成功：", res.data.token);
} else {
    pm.environment.unset("token");
    console.log("登录失败，清除 token");
}
```

| 代码                                 | 作用            | 为什么这么写                      |
| ---------------------------------- | ------------- | --------------------------- |
| `pm.response.json()`               | 把响应体解析成 JS 对象 | 响应是字符串，不解析取不到 `data`        |
| `res.code === 0`                   | 判断业务成功        | 登录失败时 code=20001，不能存坏 token |
| `res.data.token`                   | 取出 token      | **契约规定 token 在 `data` 这一层** |
| `pm.environment.set("token", ...)` | 写进环境变量        | 后面所有接口靠 `{{token}}` 引用它     |
| `pm.environment.unset("token")`    | 删掉环境变量        | 防止后面出现问题对不上                 |
## 四、第二步：在根目录加【前置操作】统一带 Header

Apifox 的目录（文件夹）支持**继承**：在根目录（或整个集合）上配一次前置操作，**下面所有接口都会执行**。
### 4.1 脚本

位置：集合根目录 → 【前置操作】

```javascript
// 自动携带 Bearer Token；跳过登录接口；先清旧头防止叠加
const token = pm.environment.get("token");
// 强制删掉旧的 Authorization，避免多条同名 header 叠加
pm.request.headers.remove("Authorization");
// 登录接口本身不需要 token，直接跳过
if (pm.request.url.pathname === "/api/auth/login") {
    console.log("当前是登录接口，跳过添加 token");
    return;
}
if (token) {
    pm.request.headers.add({
        key: "Authorization",
        value: "Bearer " + token
    });
    console.log("已装载 token：", token);
} else {
    console.log("无 token，请先执行登录");
}
```
## 五、第三步（最关键的一坑）：把目录的 Auth 鉴权改成`无需鉴权`

### 5.1 现象

脚本执行了，`console.log` 明明打印"已装载 token：eyJ..."，环境变量里也确实有值，但接口就是返回：
```
{"code":20001,"msg":"未登录或登录已过期"}
```
### 5.2 原因

Apifox 有自己的一套 **Auth（鉴权）配置**，层级是：

```
项目 → 目录 → 接口
```

新建目录/项目时，如果 Auth 选了 `Bearer Token` 但里面**没填值**，Apifox 会在发请求时**自己往 Header 里塞一个空的 `Authorization`**。这和我脚本里加的那个冲突了：

| 谁加的 | 值 |
|---|---|
| Apifox 的 Auth 机制 | `Authorization: Bearer `（空） |
| 我的前置脚本 | `Authorization: Bearer eyJ...`（有值） |
同名 Header 出现两个，**优先级更高的那个（Auth 机制生成的）把有用的那个盖掉了**，后端只看到一个空 token。

**解决：Auth 设置成 `无需鉴权`**

> 这里一定要分清：**Apifox 里"无需鉴权"只是不发鉴权头，不代表后端不校验。** 后端该 401 还是 401，该 `20001` 还是 `20001`。它只影响"这个工具要不要帮你自动加认证信息"。





