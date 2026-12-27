# LMili-plugins

为 [LMili](https://github.com/MiliMCL/LMili) 适配的开源插件移植组织。

LMili 是 Folia 系的区域并行核心，插件走代码级统一调度、禁止自建线程。
主流插件大多按 Bukkit/Paper 的调度模型写，直接放上去跑不起来或不安全。
这里收录的是按 LMili 标准适配过的移植版：调度改走统一调度，通用插件在
`lmili.json` 中声明 `mainClass` 供 LMili 检查，原仓库的 LICENSE 与署名保留。
LMili 稳定后，适配改动将以 PR 形式回馈各插件原仓库。

## 插件索引

全部插件、下载地址与原仓库指引见索引站：
**https://lmili-plugins.github.io/index/**

索引仓库：[LMili-plugins/index](https://github.com/LMili-plugins/index)

每个适配仓库的 `README-LMili.md` 写明原仓、协议、适配改动、已知限制与验证口径；
发布页 jar 由各仓库 CI 构建。未做实机运行验证的插件会在其 README 中如实标注，
不会把构建通过说成运行通过。

## 收录方式

新插件进入索引有两条路：

1. **PR**：给 [index 仓库](https://github.com/LMili-plugins/index) 提 PR，
   在索引表与网页数据中各加一行，并说明适配仓库地址。
2. **Issue**：在 index 仓库用「适配请求」模板提交，附原仓库链接、协议与用途说明；
   维护者适配并建仓后补入索引。优先 MIT / GNU 协议、体量适中的常用插件。

插件 bug 请到对应插件仓库提 issue，写清 LMili 版本、插件版本、复现步骤与日志；
不确定归属时在 index 仓库用「Bug 反馈」模板提交。

## 适配标准

- 调度走 LMili 统一调度（`Mili.scheduler()`），禁止自建线程与线程池；
  上游无法替换的线程池（如渲染、内嵌 Web 服务）必须在 README-LMili 中如实写明。
- 通用插件在 `lmili.json` 中声明 `mainClass`；原生 LMili 插件不声明。
  插件 id 为两段小写 `publisher.plugin`。
- `plugin.yml` 声明 `folia-supported: true` 与 `mili-supported: true`。
- 保留原仓库 LICENSE 与署名；适配改动、已知限制、验证口径写进 `README-LMili.md`。
- 每个仓库带 CI 构建，发布页提供可用 jar；jar 内含 `plugin.yml` 与 `lmili.json`。

## 关于 AI 移植

我们支持，鼓励 ai 移植，但我们不鼓励毫无检查的 ai 移植，若你使用的是 ai 移植，请在 ci 流程中添加严格的验证和测试

也就是说：用 AI 帮忙改调度、补描述符、写 CI 都没问题，但提交前要有人
（或严格的自动化检查）核对改动是否真的生效——构建通过不等于能跑，
更不等于调度改对了。CI 里请至少包含：构建、jar 内容校验
（`plugin.yml` / `lmili.json` 齐全且字段正确）、以及能覆盖的测试；
没做实机验证的，在 README 里如实写，不要含糊带过。

---

# LMili-plugins (English)

An organization for open-source plugins ported to [LMili](https://github.com/MiliMCL/LMili).

LMili is a Folia-based, region-parallel server core. Plugins use code-level
unified scheduling and must not create their own threads. Most mainstream
plugins are written against the Bukkit/Paper scheduling model and will not run
safely on LMili as-is. This organization hosts ports adapted to the LMili
standard: scheduling goes through unified scheduling, universal plugins declare
`mainClass` in `lmili.json` for LMili to verify, and the original LICENSE and
attribution are preserved. Once LMili is stable, the adaptation changes will be
contributed back to each plugin's upstream repository as pull requests.

## Plugin Index

All plugins, download links, and pointers to upstream repositories are on the
index site: **https://lmili-plugins.github.io/index/**

Index repository: [LMili-plugins/index](https://github.com/LMili-plugins/index)

Each port repository's `README-LMili.md` documents the upstream repo, license,
adaptation changes, known limitations, and how it was verified. Release jars are
built by each repository's CI. Plugins that have not been tested on a live
server say so plainly in their README — a passing build is never presented as
a passing runtime test.

## How to Get a Plugin Listed

There are two ways for a new plugin to enter the index:

1. **Pull request**: open a PR against the
   [index repository](https://github.com/LMili-plugins/index), adding one row to
   the index table and one entry to the website data, with a link to the port
   repository.
2. **Issue**: submit the "adaptation request" template in the index repository
   with the upstream link, license, and a short description. Maintainers will
   port it, create the repository, and add it to the index. MIT / GNU-licensed,
   reasonably sized, commonly used plugins are preferred.

Report plugin bugs in the corresponding plugin repository, including your LMili
version, plugin version, reproduction steps, and logs. If you are not sure where
a bug belongs, use the "bug report" template in the index repository.

## Adaptation Standard

- Scheduling goes through LMili unified scheduling (`Mili.scheduler()`); no
  self-created threads or thread pools. Upstream thread pools that cannot be
  replaced (e.g. rendering, embedded web servers) must be documented honestly
  in `README-LMili.md`.
- Universal plugins declare `mainClass` in `lmili.json`; native LMili plugins
  do not. Plugin IDs are two lowercase segments: `publisher.plugin`.
- `plugin.yml` declares `folia-supported: true` and `mili-supported: true`.
- The original LICENSE and attribution are preserved; adaptation changes, known
  limitations, and verification status go into `README-LMili.md`.
- Every repository has a CI build and publishes a usable jar on its Releases
  page; the jar contains both `plugin.yml` and `lmili.json`.

## On AI-Assisted Porting

我们支持，鼓励 ai 移植，但我们不鼓励毫无检查的 ai 移植，若你使用的是 ai 移植，请在 ci 流程中添加严格的验证和测试

(We support and encourage AI-assisted porting, but we do not encourage
AI porting without any checking. If you use AI to port a plugin, please add
strict verification and testing to your CI pipeline.)

In other words: using AI to rewrite scheduling calls, fill in descriptors, or
write CI is fine, but before submitting, a human (or strict automated checks)
must verify that the changes actually take effect — a passing build does not
mean it runs, and it certainly does not mean the scheduling is correct. CI
should at least include: the build itself, jar content verification
(`plugin.yml` / `lmili.json` present with correct fields), and whatever tests
can be covered. If it has not been tested on a live server, say so in the
README instead of glossing over it.
