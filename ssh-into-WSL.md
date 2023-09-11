# setup SSH into a WSL

## on host machine
run the below command in Windows PowerShell to [create the file with the correct permissions](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)
```powershell
New-Item -Force -ItemType Directory -Path $env:USERPROFILE\.ssh;
Add-Content -Force -Path $env:USERPROFILE\.ssh\authorized_keys -Value '[publickey]';
```

comment out these lines in `%PROGRAMDATA%/ssh/sshd_config` ([explanation](https://github.com/PowerShell/Win32-OpenSSH/issues/1324#issuecomment-519199468))
```
#Match Group administrators  
#      AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
```

Open a Windows PowerShell as admin and [setup OpenSSH](https://www.hanselman.com/blog/the-easy-way-how-to-ssh-into-bash-and-wsl2-on-windows-10-from-an-external-machine)
```powershell
Set-Service -Name sshd -StartupType 'Automatic';
Start-Service sshd;
```

## on client machine

change `openssh-server` port to `2222`

add to `.ssh/config`
```
Host wsl-win
  HostName [host machine hostname]
  User [host windows username]

Host wsl
  ProxyJump wsl-win
  HostName localhost
  Port 2222
  User [wsl username]
```