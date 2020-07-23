# install WSL2 & ubuntu on WSL2

## install
> https://www.44bits.io/ko/post/wsl2-install-and-basic-usage

ubuntu 설치 후에 reboot 후 버전 바꾸어 주기

```
> wsl -l -v
  NAME                   STATE           VERSION
* Ubuntu-18.04           Running         1

> wsl --set-version Ubuntu-18.04 2
변환이 진행 중입니다. 몇 분 정도 걸릴 수 있습니다...
WSL 2와의 주요 차이점에 대한 자세한 내용은 https://aka.ms/wsl2를 참조하세요
변환이 완료되었습니다.

> wsl -l -v
  NAME                   STATE           VERSION
* Ubuntu-18.04           Running         2

> wsl --set-default-version 2
```

## using gpu (TBD)
> https://devblogs.microsoft.com/commandline/gpu-compute-wsl-install-and-wsl-update-arrive-in-the-windows-insiders-fast-ring-for-the-windows-subsystem-for-linux/
