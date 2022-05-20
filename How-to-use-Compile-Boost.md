

# Usage

## 0. Select build hardware
![compile1](./assests/compile1.png)
## 1. Set compile command
![compile2](./assests/compile2.png)
## 2. Waiting for results
![compile3](./assests/compile3.png)

# Notes

## Github accelerated download

If your Github needs to increase the download speed, you can use the internal acceleration proxy

E.g：
```bash
git config --global http.proxy 'socks5://pod-proxy-svc:7890'
```

```bash
export all_proxy=socks5://pod-proxy-svc:7890
```