# 腕上验证器 AstroBox 插件

小米手环/手表「腕上验证器」配套 AstroBox 插件 v1.5.12：插件分「账号配置」「完整版功能」「激活」三个页签（未激活时完整版功能置灰），配置 2FA 分组与密钥（支持标准 TOTP/HOTP：手动 Base32 密钥按 TOTP/SHA1/6位添加，或粘贴 otpauth://totp、otpauth://hotp 链接导入，支持 SHA1/SHA256/SHA512 与 6/8 位；也支持本应用 JSON 备份。不支持 Steam 令牌、推送/短信验证码、Passkey、Google 迁移二维码及其它 App 加密备份），导入手环后手环本地生成 TOTP 验证码（默认 6 位 / 30 秒），支持 8 位、自定义周期、SHA1/SHA256/SHA512、HOTP 计数器型；密钥导入手环确认后插件本地自动删除、不保留。免费版限 3 个账号、周期固定 30 秒；完整版无限账号 + 应用密码 + 周期设置 + 密钥备份导出（只从手环读取，先读取手环密钥列表，再导出选中/全部密钥，匹配绑定型号才可导出），通过爱发电「腕上验证器完整版解锁」激活（绑定爱发电账号一键激活，或订单号 / 激活码激活；激活绑定 AstroBox 账号与手环型号）。

- 手环快应用包名：`com.linote.authenticator`
- 插件安装：AstroBox 插件页搜索「腕上验证器」，或手动导入发行版 zip 里的 `.abp`
- 购买完整版：https://afdian.com/item/5386980cfcff11f1a2fe525400c8052f
- 官网：https://www.linote.top

本仓库为 AstroBox 插件索引仓库：根目录 `index.txt` 指向 `dist/`，其中为 `manifest.json`、`icon.png`、`plugin.wasm`。
