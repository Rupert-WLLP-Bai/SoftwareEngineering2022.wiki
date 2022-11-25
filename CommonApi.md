# Common API
请求地址为: {baseUrl}/api/xxx

## CurrentUserInfo
获取当前用户的信息

- IP地址

    用Microsoft.AspNetCore.HttpOverrides中的Request.HttpContext.Connection.RemoteIpAddress获取IP地址, **注意Controller需要继承ControllerBase才能拿到Request** (2022/11/25)