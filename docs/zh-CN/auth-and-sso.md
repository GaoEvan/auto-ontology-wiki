# 4.2 身份验证、授权与单点登录

[目录](../../README.md) · [上一章：Next.js 路由处理程序与 OpenAPI 生成](./nextjs-and-openapi.md) · [下一章：MCP 服务与智能体技能](./mcp-and-skills.md)

> 英文原文：[Authentication, Authorization and SSO](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 4.2 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [auto_ontology/server/models.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/models.py)
- [auto_ontology/server/users/access.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/access.json)
- [auto_ontology/server/users/permissions.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/permissions.py)
- [auto_ontology/server/users/postgres_dal.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/postgres_dal.py)
- [auto_ontology/server/users/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/router.py)
- [auto_ontology/server/users/tests/test_permissions.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/tests/test_permissions.py)
- [auto_ontology/server/users/tests/test_router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/tests/test_router.py)
- [frontend/api/invitations.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/invitations.ts)
- [frontend/app/.well-known/oauth-authorization-server/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/.well-known/oauth-authorization-server/route.ts)
- [frontend/app/account/api-tokens/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/account/api-tokens/page.tsx)
- [frontend/app/account/layout.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/account/layout.tsx)
- [frontend/app/admin/layout.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/admin/layout.tsx)
- [frontend/app/api/auth/[...all]/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/auth/%5B...all%5D/route.ts)
- [frontend/app/api/invitations/[token]/accept/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/invitations/%5Btoken%5D/accept/openapi.ts)
- [frontend/app/api/invitations/[token]/accept/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/invitations/%5Btoken%5D/accept/route.ts)
- [frontend/app/api/invitations/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/invitations/openapi.ts)
- [frontend/app/api/sql-attributes/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sql-attributes/route.ts)
- [frontend/app/api/sso-discovery/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sso-discovery/route.ts)
- [frontend/app/api/sso-providers/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sso-providers/route.ts)
- [frontend/app/invite/[token]/InviteSetPassword.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/invite/%5Btoken%5D/InviteSetPassword.tsx)
- [frontend/app/invite/[token]/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/invite/%5Btoken%5D/page.tsx)
- [frontend/app/login/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/login/page.tsx)
- [frontend/app/oauth/OauthStatus.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/oauth/OauthStatus.tsx)
- [frontend/app/oauth/consent/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/oauth/consent/page.tsx)
- [frontend/app/oauth/handoff/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/oauth/handoff/page.tsx)
- [frontend/auth/access.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/access.json)
- [frontend/auth/auth-access.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts)
- [frontend/auth/auth.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts)
- `frontend/auth/bearer.ts`
- [frontend/auth/oauth-loopback.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/oauth-loopback.ts)
- [frontend/auth/oauth-token.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/oauth-token.ts)
- [frontend/auth/resolve-user.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/resolve-user.ts)
- [frontend/common/UserMenu.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/UserMenu.tsx)
- [frontend/enums/invitation.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/invitation.ts)
- [frontend/lib/invitations.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/invitations.ts)
- [frontend/proxy.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts)

</details>

本页详细介绍了 Auto Ontology 代码库中实现的身份验证、授权和单点登录 (SSO) 机制。它涵盖了使用 Better Auth 进行核心身份验证、用于访问控制的代理中间件、基于角色的访问控制 (RBAC) 矩阵、API 令牌管理、OAuth 提供程序流程以及 SSO 发现和用户解析。

## Better Auth设置

Auto Ontology 利用 `better-auth` 库来满足其身份验证和授权需求。该库提供了一个强大的框架，用于管理用户会话、处理各种身份验证方法以及与外部身份提供商集成。

核心`betterAuth`配置在`frontend/auth/auth.ts`[frontend/auth/auth.ts:65-171](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L65-L171)中定义。它与 Prisma 集成以实现数据库持久化 [frontend/auth/auth.ts:79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L79)，使用 `prismaAdapter` [frontend/auth/auth.ts:79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L79) 将用户、会话和帐户信息存储在 PostgreSQL 数据库中。

关键配置包括：
*   **秘密和基本 URL**：对于安全令牌签名和回调 URL [frontend/auth/auth.ts:68-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L68-L69) 至关重要。
*   **受信任的来源**：指定允许的 OAuth 重定向来源，包括桌面客户端的`cursor://` 和环回地址 [frontend/auth/auth.ts:72-78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L72-L78)。
*   **速率限制**：自定义规则应用于`/sign-in/*`路径（每10秒20个请求），以防止合法突发被限制 [frontend/auth/auth.ts:84-88](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L84-L88)。
*   **Email/Password 身份验证**：启用登录，但禁用自助注册 (`disableSignUp: true`)。凭证帐户来自引导管理员或管理员邀请链接 [frontend/auth/auth.ts:89-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L89-L92)。
*   **钩子**：`before`钩子拦截动态客户端注册（`/oauth2/register`）的请求，以强制执行`application_type: 'native'`和过滤重定向URI，以及保护角色更改和用户删除不变量 [frontend/auth/auth.ts:104-171](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L104-L171)。

### 用于身份验证的 Prisma 架构

Better Auth 使用的数据库模型包括 `User`、`Session`、`Account`、`Verification`、`SsoProvider`、`Apikey`、`OauthClient`、`OauthAccessToken`、`OauthRefreshToken` 和`OauthConsent`。这些表由 Prisma 管理，与 Alembic 管理的 `auto_ontology` 模式不同。

```mermaid
erDiagram
    User {
        String id PK
        String name
        String email UK
        Boolean emailVerified
        String image "可空"
        DateTime createdAt
        DateTime updatedAt
        String role "可空"
        Boolean banned "可空"
        String banReason "可空"
        DateTime banExpires "可空"
    }
    Session {
        String id PK
        DateTime expiresAt
        String token UK
        DateTime createdAt
        DateTime updatedAt
        String ipAddress "可空"
        String userAgent "可空"
        String userId FK
        String impersonatedBy "可空"
    }
    Account {
        String id PK
        String accountId
        String providerId
        String userId FK
        String accessToken "可空"
        String refreshToken "可空"
        String idToken "可空"
        DateTime accessTokenExpiresAt "可空"
        DateTime refreshTokenExpiresAt "可空"
        String scope "可空"
        String password "可空"
        DateTime createdAt
        DateTime updatedAt
    }
    Verification {
        String id PK
        String identifier
        String value
        DateTime expiresAt
        DateTime createdAt
        DateTime updatedAt
    }
    SsoProvider {
        String id PK
        String issuer
        String oidcConfig "可空"
        String samlConfig "可空"
        String userId FK "可空"
        String providerId UK
        String organizationId "可空"
        String domain
    }
    Apikey {
        String id PK
        String userId FK
        String name
        String prefix
        String hash
        DateTime createdAt
        DateTime expiresAt "可空"
        DateTime lastUsedAt "可空"
        String lastUsedIp "可空"
        String lastUsedUserAgent "可空"
    }
    OauthClient {
        String id PK
        String userId FK
        String name
        String clientId UK
        String clientSecret
        String clientSecretExpiresAt "可空"
        String redirectUris "可空"
        String grants "可空"
        String scopes "可空"
        String applicationType "可空"
        String tokenEndpointAuthMethod "可空"
        String jwksUri "可空"
        String jwks "可空"
        String sectorIdentifierUri "可空"
        String subjectType "可空"
        String idTokenSignedResponseAlg "可空"
        String idTokenEncryptedResponseAlg "可空"
        String idTokenEncryptedResponseEnc "可空"
        String userinfoSignedResponseAlg "可空"
        String userinfoEncryptedResponseAlg "可空"
        String userinfoEncryptedResponseEnc "可空"
        String requestObjectSigningAlg "可空"
        String requestObjectEncryptionAlg "可空"
        String requestObjectEncryptionEnc "可空"
        String tokenEndpointAuthSigningAlg "可空"
        String defaultMaxAge "可空"
        String requireAuthTime "可空"
        String defaultACRValues "可空"
        String initiateLoginUri "可空"
        String requestUris "可空"
        String postLogoutRedirectUris "可空"
        String createdAt "可空"
        String updatedAt "可空"
    }
    OauthAccessToken {
        String id PK
        String userId FK
        String sessionId FK "可空"
        String oauthClientId FK
        String codeId FK "可空"
        String refreshTokenId FK "可空"
        String accessToken UK
        String scope "可空"
        DateTime expiresAt
        DateTime createdAt
        DateTime updatedAt
    }
    OauthRefreshToken {
        String id PK
        String userId FK
        String sessionId FK "可空"
        String oauthClientId FK
        String oauthAccessTokenId FK "可空"
        String refreshToken UK
        String scope "可空"
        DateTime expiresAt
        DateTime createdAt
        DateTime updatedAt
    }
    OauthConsent {
        String id PK
        String userId FK
        String oauthClientId FK
        String scope "可空"
        DateTime createdAt
        DateTime updatedAt
    }

    User ||--o{ Session : "has"
    User ||--o{ Account : "has"
    User ||--o{ SsoProvider : "manages"
    User ||--o{ Apikey : "owns"
    User ||--o{ OauthClient : "owns"
    User ||--o{ OauthAccessToken : "owns"
    User ||--o{ OauthRefreshToken : "owns"
    User ||--o{ OauthConsent : "grants"
    Session ||--o{ OauthAccessToken : "has"
    Session ||--o{ OauthRefreshToken : "has"
    OauthClient ||--o{ OauthAccessToken : "issues"
    OauthClient ||--o{ OauthRefreshToken : "issues"
    OauthClient ||--o{ OauthConsent : "receives"
    OauthAccessToken ||--o{ OauthRefreshToken : "refreshes"
```
源码出处：
- [frontend/auth/auth.ts:65-171](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L65-L171)
- [frontend/auth/auth.ts:79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L79)
- [frontend/auth/auth.ts:68-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L68-L69)
- [frontend/auth/auth.ts:72-78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L72-L78)
- [frontend/auth/auth.ts:84-88](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L84-L88)
- [frontend/auth/auth.ts:89-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L89-L92)
- [frontend/auth/auth.ts:104-171](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L104-L171)

## 代理中间件

`frontend/proxy.ts` [frontend/proxy.ts:1-71](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L1-L71) 文件实现了 Next.js 中间件，充当乐观的、仅限 cookie 的身份验证门。它将未经身份验证的用户重定向到 `/login` 页面，并确保经过身份验证的用户不会重定向回登录页面。

`proxy`函数 [frontend/proxy.ts:53](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L53)是中间件的入口点。它首先检查请求是否针对 API 路由 [frontend/proxy.ts:56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L56)。 API 路由直接通过，因为每个路由处理程序通过 `withPublic` 或 `withPermission` 强制执行自己的访问控制，这充当单一事实来源 [frontend/proxy.ts:56-61](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L56-L61)。对于所有其他请求，它调用 `guardPage` [frontend/proxy.ts:64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L64)。

`guardPage` 函数 [frontend/proxy.ts:30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L30) 使用 `better-auth/cookies` 中的 `getSessionCookie` [frontend/proxy.ts:32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L32) 检查会话 cookie 是否存在。如果未找到会话且路径不是公开的（在 `PUBLIC_PATHS` 中定义为 `['/login', '/invite', '/.well-known', '/oauth']` [frontend/proxy.ts:13](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L13)），则用户将使用 `next` 查询参数 [frontend/proxy.ts:35-39](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L35-L39) 重定向到 `/login`。

```mermaid
graph TD
    IncomingRequest["传入请求"] --> IsApiRoute{"是API路由吗？"}
    IsApiRoute -- "Yes" --> PassThroughApi["传递到 API 处理程序"]
    IsApiRoute -- "No" --> HasSession{"有会话 Cookie 吗？"}
    HasSession -- "No" --> IsPublicPath{"是公共路径吗？"}
    IsPublicPath -- "No" --> RedirectLogin["使用下一个参数重定向到 /login"]
    IsPublicPath -- "Yes" --> PassThroughPage["使用路径名标头传递"]
    HasSession -- "Yes" --> PassThroughPage
    PassThroughApi --> RequestProcessed["请求已处理"]
    PassThroughPage --> RequestProcessed
    RedirectLogin --> RequestProcessed
```
源码出处：
- [frontend/proxy.ts:1-71](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L1-L71)
- [frontend/proxy.ts:53](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L53)
- [frontend/proxy.ts:56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L56)
- [frontend/proxy.ts:64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L64)
- [frontend/proxy.ts:30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L30)
- [frontend/proxy.ts:32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L32)
- [frontend/proxy.ts:13](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L13)
- [frontend/proxy.ts:35-39](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/proxy.ts#L35-L39)

## 访问控制矩阵和角色

Auto Ontology中的授权是通过`frontend/auth/auth-access.ts`[frontend/auth/auth-access.ts:1-107](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts#L1-L107)中定义的基于角色的访问控制（RBAC）系统进行管理，并通过`auto_ontology/server/users/access.json`[auto_ontology/server/users/access.json:1-33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/access.json#L1-L33)和`auto_ontology/server/users/permissions.py`[auto_ontology/server/users/permissions.py:1-94](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/permissions.py#L1-L94)镜像到后端。

有两个主要角色：`admin` 和 `viewer` [frontend/auth/auth-access.ts:62-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts#L62-L64)。
*   **管理员**：拥有完整的用户和会话管理功能，以及跨Auto Ontology资源的所有权限，包括区域管理、用户组、语义编译和模型交换 [frontend/auth/auth-access.ts:15-33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts#L15-L33)＆[frontend/auth/auth-access.ts:62](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts#L62)。
*   **查看者**：对某些资源（e.g.、术语表、提示、连接、区域、标签）、聊天使用情况、对话历史记录和数据目录浏览具有只读访问权限。查看者无法修改连接、区域或执行管理任务 [frontend/auth/auth-access.ts:63](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts#L63) 和 [frontend/auth/access.json:21-32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/access.json#L21-L32)。

`applicationStatements` 对象定义了资源和操作词汇 [frontend/auth/auth-access.ts:15-33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts#L15-L33)，它根据`access.json` 进行验证，并通过`createAccessControl` [frontend/auth/auth-access.ts:90](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts#L90) 转换为Better Auth访问控制角色。

```mermaid
graph TD
    subgraph Roles
        AdminRole["管理员角色"]
        ViewerRole["观众角色"]
    end

    subgraph Resources
        AnalyticsResource["分析（阅读）"]
        AcronymResource["首字母缩略词 (CRUD)"]
        PromptResource["提示（CRUD）"]
        SsoResource["SSO（读取、管理）"]
        ConversationResource["对话（读、写、删除）"]
        ChatResource["聊天（使用）"]
        AnalysisResource["分析（阅读、管理）"]
        CatalogResource["目录（阅读、编辑）"]
        ConnectionResource["连接（读取、管理）"]
        ZoneResource["区域（读取、管理）"]
        TagResource["标签（阅读、管理）"]
        SemanticCompResource["语义编译（阅读、管理）"]
        ApiTokenResource["API令牌（管理）"]
    end

    AdminRole --> AnalyticsResource
    AdminRole --> AcronymResource
    AdminRole --> PromptResource
    AdminRole --> SsoResource
    AdminRole --> ConversationResource
    AdminRole --> ChatResource
    AdminRole --> AnalysisResource
    AdminRole --> CatalogResource
    AdminRole --> ConnectionResource
    AdminRole --> ZoneResource
    AdminRole --> TagResource
    AdminRole --> SemanticCompResource
    AdminRole --> ApiTokenResource

    ViewerRole --> AcronymResource
    ViewerRole --> PromptResource
    ViewerRole --> ConversationResource
    ViewerRole --> ChatResource
    ViewerRole --> AnalysisResource
    ViewerRole --> CatalogResource
    ViewerRole --> ConnectionResource
    ViewerRole --> ZoneResource
    ViewerRole --> TagResource
    ViewerRole --> ApiTokenResource
```
源码出处：
- [frontend/auth/auth-access.ts:1-107](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts#L1-L107)
- [auto_ontology/server/users/access.json:1-33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/access.json#L1-L33)
- [auto_ontology/server/users/permissions.py:1-94](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/permissions.py#L1-L94)
- [frontend/auth/auth-access.ts:15-33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts#L15-L33)
- [frontend/auth/auth-access.ts:62-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts#L62-L64)
- [frontend/auth/auth-access.ts:90](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth-access.ts#L90)

## Bearer/API代币

Auto Ontology支持使用API令牌和不记名令牌的机器对机器身份验证。

### API 令牌

API 令牌为脚本编写和自动化提供长期凭证。 `better-auth` 中的 `apiKey` 插件管理它们的创建、散列、过期和撤销。
*   令牌以`auto_ontology_`为前缀以进行识别。
*   如果用户拥有`apiToken: manage`权限 [frontend/common/UserMenu.tsx:32-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/UserMenu.tsx#L32-L35)，则可以通过用户菜单下拉菜单（`UserMenu.tsx`）管理自己的API令牌。

### 承载令牌（SSO ID 令牌）

对于服务到服务的调用，不记名令牌（特别是 SSO ID 令牌）使用 `frontend/auth/bearer.ts` 进行验证。
*   `verifyBearer` 函数从 `Authorization` 标头中提取令牌，并根据配置的 SSO 提供商的 JWKS 端点对其进行验证。
*   如果有效，则返回包含主题、电子邮件和姓名的 `BearerPrincipal` 以授权 API 事务。

源码出处：
- [frontend/auth/auth.ts:111-135](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L111-L135)
- [frontend/common/UserMenu.tsx:32-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/UserMenu.tsx#L32-L35)
- `frontend/auth/bearer.ts:1-128`

## OAuth 提供商流程

Auto Ontology 通过 Better Auth [frontend/auth/auth.ts:12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L12) 中的 `mcp` 插件充当 MCP 客户端（例如 Cursor 或 Python SDK）的 OAuth 授权服务器。

*   **动态客户端注册 (DCR)**：MCP 客户端自动注册，并将其客户端配置存储在 PostgreSQL [frontend/auth/auth.ts:106-120](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L106-L120) 中。
*   **OAuth 环回切换**：使用环回侦听器进行重定向的桌面客户端被 `frontend/auth/oauth-loopback.ts` 拦截，并通过 `/oauth/handoff` 进行切换，以将令牌传递回侦听客户端应用程序 [frontend/auth/oauth-loopback.ts:1-193](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/oauth-loopback.ts#L1-L193) 和 [frontend/app/oauth/handoff/page.tsx:1-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/oauth/handoff/page.tsx#L1-L64)。

```mermaid
sequenceDiagram
    participant MCPClient as "MCP 客户端"
    participant User as "用户"
    participant AutoOntology as "自动本体前端"
    participant BetterAuth as "Better Auth"

    MCPClient->>User: “启动 OAuth 流程”
    User->>AutoOntology: “授权请求（/api/auth/oauth2/authorize）”
    AutoOntology->>User: “如果未经身份验证，则重定向到/login”
    User->>AutoOntology: “通过密码或 SSO 进行身份验证”
    AutoOntology->>BetterAuth: 「生成授权码」
    BetterAuth-->>AutoOntology: 「授权码已发出」
    AutoOntology->>AutoOntology: “检查重定向 URI 是否有环回”
    alt 环回客户端切换
        AutoOntology->>User: “重定向至/oauth/handoff”
        User->>AutoOntology: “请求/oauth/handoff”
        AutoOntology->>MCPClient: “通过环回监听器传递回调”
    else 标准网页重定向
        AutoOntology->>MCPClient: “重定向至已注册的redirect_uri”
    end
```
源码出处：
- [frontend/auth/auth.ts:12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L12)
- [frontend/auth/auth.ts:106-120](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L106-L120)
- [frontend/auth/oauth-loopback.ts:1-193](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/oauth-loopback.ts#L1-L193)
- [frontend/app/oauth/handoff/page.tsx:1-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/oauth/handoff/page.tsx#L1-L64)

## SSO 发现和用户解析

### 单点登录发现

自动本体通过`/.well-known/oauth-authorization-server`公开SSO发现元数据，以允许OIDC/OAuth客户端发现端点和配置选项。助手`isSsoConfigured`查询数据库以检查是否存在`SsoProvider`记录 [frontend/auth/auth.ts:63](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L63)。

### 用户分辨率

用户身份通过三个主要途径解析：
1.  **会话 Cookie**：通过客户端视图上的 Better Auth 的 `useSession()` 以及服务器端点上的权威上下文检查 [frontend/app/login/page.tsx:77](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/login/page.tsx#L77) 进行验证。
2.  **不记名令牌**：通过用于编程和 AI 代理调用的 JWKS 解析进行验证。
3.  **邀请和配置流程**：由 `frontend/lib/invitations.ts` 处理，它管理邀请令牌生成、TTL 过期（48 小时）、密码哈希和 Prisma [frontend/lib/invitations.ts:1-306](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/invitations.ts#L1-L306) 中的帐户创建。

```mermaid
graph TD
    AuthMethod["传入认证"] --> IsSession{"会话 Cookie 存在吗？"}
    IsSession -- "Yes" --> ValidateSession["通过Better Auth验证会话"]
    IsSession -- "No" --> IsBearer{"存在不记名令牌？"}
    IsBearer -- "Yes" --> ValidateBearer["根据 JWKS 验证 JWT"]
    IsBearer -- "No" --> IsSso{"SSO 重定向/回调？"}
    IsSso -- "Yes" --> ProvisionUser["在 Prisma"]
    IsSso -- "No" --> Reject["中配置/查找用户

未经身份验证/重定向到登录"]
    ValidateSession --> Authorized["授权校长"]
    ValidateBearer --> Authorized
    ProvisionUser --> Authorized
```
源码出处：
- [frontend/app/.well-known/oauth-authorization-server/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/.well-known/oauth-authorization-server/route.ts)
- [frontend/auth/auth.ts:63](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/auth.ts#L63)
- [frontend/app/login/page.tsx:77](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/login/page.tsx#L77)
- [frontend/lib/invitations.ts:1-306](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/invitations.ts#L1-L306)
