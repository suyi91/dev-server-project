```mermaid
graph TD
    A["前端发起请求 A"] --> B{"请求是否需要授权?"};
    B -- 是 --> C["携带 Access Token"];
    C --> D["发送请求给后端"];
    
    D --> E{"后端校验 Access Token?"};
    
    E -- "校验成功 (有效)" --> F["后端处理业务逻辑并返回数据"];
    F --> G["请求 A 成功, 前端继续"];
    
    E -- "校验失败 (已过期)" --> H["后端返回 HTTP 401 Unauthorized"];
    
    H --> I{"前端捕获 401 错误"};
    
    I --> J["检查 Refresh Token 是否存在/可用?"];
    
    J -- "不可用/不存在" --> K["强制跳转到登录页 (Login)"];
    
    J -- 可用 --> L["发起独立的 Refresh Token 刷新请求"];
    L --> M["发送 Refresh Token 给后端 /refresh 端点"];
    
    M --> N{"后端验证 Refresh Token?"};
    
    N -- "验证失败 (已过期/吊销)" --> K;
    
    N -- 验证成功 --> O["后端签发新的 Access Token 和 Refresh Token"];
    
    O --> P["前端接收并存储新的 Access/Refresh Token"];
    
    P --> Q["使用新的 Access Token 重试原请求 A"];
    Q --> F;

    B -- 否 --> D;

```