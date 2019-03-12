# 目标
您希望使用Linux和OpenSSH来自动执行任务。因此，您需要从主机A /用户a到主机B /用户b 的自动登录。您不想输入任何密码，因为您想 从shell脚本中调用ssh。

# 步骤

首先以用户a身份登录A并生成一对身份验证密钥。不要输入密码：
```
a@A:~> ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/a/.ssh/id_rsa): 
Created directory '/home/a/.ssh'.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/a/.ssh/id_rsa.
Your public key has been saved in /home/a/.ssh/id_rsa.pub.
The key fingerprint is:
3e:4f:05:79:3a:9f:96:7c:3b:ad:e9:58:37:bc:37:e4 a@A
```

现在使用ssh在B上创建一个目录 ~/.ssh作为用户b。（该目录可能已经存在）：

```
a@A:~> ssh b@B mkdir -p .ssh
b@B's password: 
```

最后将一个新的公钥附加到 b@B:.ssh/authorized_keys 并最后一次输入b的密码：
```
a@A:~> cat .ssh/id_rsa.pub | ssh b@B 'cat >> .ssh/authorized_keys'
b@B's password:
```
从现在开始，您可以从A登录B作为b，无密码：
```
a@A:~> ssh b@B
```

根据您的SSH版本，可能还需要做到以下几点变化：

- 将公钥放在 .ssh/authorized_keys2 中
- 将.ssh的权限更改为700
- 将.ssh/authorized_keys2 的权限更改为640
