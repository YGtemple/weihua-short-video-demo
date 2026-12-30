# 卫华短视频流水线 · 预置工程演示

我把五套短视频工程的阶段产物放在这张工作台上，让创意、剧本、美术、分镜、视频任务包与最终成片之间的关系更直观。这里可以逐节点查看，也可以连续播放已经准备好的镜头。

**[查看项目演示](https://ygtemple.github.io/weihua-short-video-demo/)**

## 从这里开始

| 文件或目录 | 内容 |
| --- | --- |
| [index.html](index.html) | 演示页面 |
| [data/projects.json](data/projects.json) | 预置工程索引 |
| [full-program/G-短视频流水线/](full-program/G-%E7%9F%AD%E8%A7%86%E9%A2%91%E6%B5%81%E6%B0%B4%E7%BA%BF/) | 完整本机程序源码 |
| [scripts/build_static_demo.py](scripts/build_static_demo.py) | 构建静态演示 |
| [scripts/verify_static.py](scripts/verify_static.py) | 校验静态文件 |
| [GUIDE.md](GUIDE.md) | 详细使用指南与资源清单 |

## 使用方法

根目录运行以下命令，再访问 http://127.0.0.1:8180/：

```sh
python -m http.server 8180
```

本机完整程序使用 Node.js 22+，进入 full-program/G-短视频流水线 后运行 npm start。完整目录说明与重新构建方法见 [GUIDE.md](GUIDE.md)。

## 当前状态

Pages 页面只浏览预置项目，不调用实时模型，也不保存工程或配置通道。五套成片是提前制作后回填的资产；实时视频生成和自建工程自动合片仍为预留接口。
