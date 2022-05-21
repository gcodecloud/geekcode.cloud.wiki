
![rocket](./assets/rocket-icon.svg)
# Usage
![compile0](./assets/compile0.png)
## 0. Select build hardware
![compile1](./assets/compile1.png)
## 1. Set compile command
![compile2](./assets/compile2.png)
## 2. Waiting for results
![compile3](./assets/compile3.png)

# Notes

## Github accelerated download

If you need to increase the download speed of Github, you can use the internal network

E.g：
```bash
export https_proxy=http://pod-proxy-svc:7890 http_proxy=http://pod-proxy-svc:7890 all_proxy=socks5://pod-proxy-svc:7891
```