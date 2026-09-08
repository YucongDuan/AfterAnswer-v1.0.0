[English project overview](README.md)

# AfterAnswer v1.0.0 交付说明 / Delivery Guide

Created by Yucong Duan (段玉聪).

## 中文

这不是第364个仓库。系统用于把现有 `Open-Evidence-to-Value-Commercialization-and-Paid-Pilot-Studio` 仓库原地改造成AfterAnswer，旧文件保存在同一仓库的`legacy/`目录，迁移脚本不自动Push、不自动更名。

### 最短执行

```bash
unzip AfterAnswer_v1.0.0_原地迁移零信任开源系统.zip
python afteranswer/migration/apply_to_existing_repo.py /path/to/Open-Evidence-to-Value-Commercialization-and-Paid-Pilot-Studio
```

人工审阅后：

```bash
git add -A
git commit -m "Transform existing commercial front door into AfterAnswer v1.0.0"
git push
```

随后可在GitHub Settings中把现有仓库更名为`afteranswer`，重新配置项目Pages。仓库数量不增加。

### 系统包含

- 一分钟中英文网页产品；
- 标准库Python CLI、Wheel和Standalone PYZ；
- 结果收据Schema与5个正/负/待观察示例；
- 稳定来源URN、NOTICE、CITATION、CODEOWNERS和发行证明；
- 零信任威胁模型与协作协议；
- 付费试点、验证标记和赞助防火墙；
- 363仓库压缩器与新仓库阻断门；
- 原地迁移、旧文件备份、迁移收据和回滚基础；
- 维护者生命能量预算。

## English

AfterAnswer is an in-place transformation of the existing commercial-front-door repository, not repository 364. The migration tool preserves tracked legacy files, writes a migration receipt, installs and tests the system, and never pushes or renames automatically.

```bash
python afteranswer/migration/apply_to_existing_repo.py /path/to/existing-repository
```

After review, commit and push. Optionally rename the existing GitHub repository to `afteranswer` and reconfigure project Pages.
