## 第一次配置（全流程，一辈子搞一次）

```bash
# 1. 全局配置身份
git config --global user.email "2293536553@qq.com"
git config --global user.name "0bantouming"

# 2. 生成 SSH 密钥（-C 只是备注，随便写）
ssh-keygen -t ed25519 -C "2293536553@qq.com" -f C:\Users\banto\.ssh\id_ed25519

# 3. 把公钥添加到 GitHub
# 路径：C:\Users\banto\.ssh\id_ed25519.pub
# 打开：https://github.com/settings/keys → New SSH Key → 粘贴保存

# 4. 进入项目目录，初始化并上传
cd 你的项目路径
git init
git add -A
git commit -m "提交说明"
git remote add origin git@github.com:你的用户名/仓库名.git
git push -u origin master
```

---

## 之后新建仓库（上面配过一次之后，只需这几步）

```bash
cd 你的项目路径
git init
git add -A
git commit -m "提交说明"
git remote add origin git@github.com:你的用户名/仓库名.git
git push -u origin master
```

### 现有仓库日常更新

```bash
git add -A
git commit -m "更新说明"
git push
```
