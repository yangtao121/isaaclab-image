# IsaacLab Docker 镜像

基于 NVIDIA Isaac Sim 5.1.0 的 IsaacLab Docker 镜像，配置了国产源加速，方便快速部署和开发。

## 镜像特性

- 基于 `192.168.5.54:5000/nvidia/isaac-sim:5.1.0`
- 使用清华大学 pip 源和阿里云 apt 源加速
- 预安装所有 IsaacLab 扩展和学习框架
- 包含学习框架：rl_games, rsl_rl, sb3, skrl, robomimic
- 支持 GPU 加速
- 提供图形界面和无头模式两种运行方式

## 前置要求

- Docker
- NVIDIA Docker Runtime (nvidia-container-toolkit)
- NVIDIA GPU 驱动（推荐最新版本）

### 安装 NVIDIA Docker Runtime

```bash
# Ubuntu/Debian
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
```

## 构建镜像

### 方式一：使用 Docker 构建命令

```bash
# 进入项目目录
cd /home/openclaw/isaaclab-image

# 构建镜像
docker build -t 192.168.5.54:5000/aquatao/isaaclab:latest .

# 推送到私有仓库（可选）
docker push 192.168.5.54:5000/aquatao/isaaclab:latest
```

### 方式二：使用 Docker Compose 构建

```bash
# 构建镜像
docker-compose build

# 推送到私有仓库
docker push 192.168.5.54:5000/aquatao/isaaclab:latest
```

## 使用镜像

### 图形界面模式

启动容器后可以运行带有图形界面的 IsaacLab 应用：

```bash
# 使用 Docker Compose 启动
docker-compose up -d isaaclab

# 进入容器
docker exec -it isaaclab bash

# 或者直接使用 Docker 命令
docker run -it --rm \
  --runtime=nvidia \
  --gpus all \
  --network host \
  --privileged \
  -e DISPLAY=${DISPLAY} \
  -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
  -v $(pwd)/workspace:/workspace/user-workspace \
  192.168.5.54:5000/aquatao/isaaclab:latest \
  /bin/bash
```

**重要**：在宿主机上需要允许 X11 连接：
```bash
xhost +local:docker
```

使用完毕后恢复权限：
```bash
xhost -local:docker
```

### 无头模式（推荐用于训练）

无头模式适合长时间训练任务，不需要图形界面：

```bash
# 使用 Docker Compose 启动
docker-compose up -d isaaclab-headless

# 进入容器
docker exec -it isaaclab-headless bash

# 或者直接使用 Docker 命令
docker run -it --rm \
  --runtime=nvidia \
  --gpus all \
  --network host \
  --privileged \
  -e OMPI_MCA_btl_vader_single_copy_mechanism=none \
  -v $(pwd)/workspace:/workspace/user-workspace \
  192.168.5.54:5000/aquatao/isaaclab:latest \
  /bin/bash
```

## 验证安装

进入容器后，运行以下命令验证安装是否成功：

```bash
# 进入 IsaacLab 目录
cd /workspace/IsaacLab

# 运行测试脚本
./isaaclab.sh -p scripts/tutorials/00_sim/create_empty.py
```

如果看到模拟器窗口（或在无头模式下无错误退出），说明安装成功。

## 使用示例

### 训练 Ant 机器人

```bash
# 无头模式训练（推荐）
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py \
  --task=Isaac-Ant-v0 \
  --headless

# 带图形界面训练
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py \
  --task=Isaac-Ant-v0
```

### 训练 ANYmal 四足机器人

```bash
# 无头模式训练
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py \
  --task=Isaac-Velocity-Rough-Anymal-C-v0 \
  --headless
```

### 运行其他示例

```bash
# 查看所有可用示例
ls scripts/tutorials/

# 运行特定示例
./isaaclab.sh -p scripts/tutorials/00_sim/create_empty.py
./isaaclab.sh -p scripts/tutorials/01_sim/add_cubes.py
```

## 目录结构

```
isaaclab-image/
├── Dockerfile              # Docker 镜像构建文件
├── docker-compose.yml      # Docker Compose 配置
├── .dockerignore          # Docker 构建忽略文件
├── README.md              # 本文档
├── workspace/             # 用户工作目录（挂载卷）
└── IsaacLab/              # IsaacLab 源码（可选挂载）
```

## 挂载卷说明

- `/workspace/user-workspace` - 用户的工作目录，用于存放代码和数据
- `/workspace/IsaacLab` - IsaacLab 源码目录，可以修改后重新安装
- `/tmp/.X11-unix` - X11 socket，用于图形显示（仅图形模式需要）

## 常用命令

```bash
# 查看容器日志
docker-compose logs -f isaaclab

# 停止容器
docker-compose down

# 重启容器
docker-compose restart

# 删除容器
docker-compose rm -f

# 清理未使用的镜像和容器
docker system prune -a
```

## 环境变量

在容器中可以使用的环境变量：

- `ISAACSIM_PATH` - Isaac Sim 安装路径（默认：/isaac-sim）
- `ISAACSIM_PYTHON_EXE` - Isaac Sim Python 可执行文件（默认：/isaac-sim/python.sh）
- `OMPI_MCA_btl_vader_single_copy_mechanism` - MPI 配置，用于多 GPU 训练（无头模式设置：none）

## 故障排除

### X11 连接错误

如果在图形模式下遇到 X11 连接错误：

```bash
# 在宿主机上运行
xhost +local:docker

# 重新启动容器
docker-compose restart isaaclab
```

### GPU 不可用

```bash
# 检查 NVIDIA 运行时是否安装
docker run --rm --gpus all nvidia/cuda:11.8.0-base-ubuntu22.04 nvidia-smi

# 如果报错，检查 NVIDIA 驱动和容器工具包
nvidia-smi
```

### 依赖安装失败

```bash
# 重新进入容器手动安装
docker exec -it isaaclab bash
cd /workspace/IsaacLab
./isaaclab.sh --install
```

## 性能优化建议

1. **使用无头模式**：训练任务推荐使用 `--headless` 参数，避免图形渲染开销
2. **调整批大小**：根据 GPU 显存调整 `--num_envs` 参数
3. **使用数据持久化**：将训练数据存储在挂载卷中，避免数据丢失
4. **多 GPU 训练**：使用 `CUDA_VISIBLE_DEVICES` 环境变量指定使用的 GPU

## 参考资源

- [IsaacLab 官方文档](https://isaac-sim.github.io/IsaacLab/)
- [Isaac Sim 文档](https://docs.omniverse.nvidia.com/isaac-sim/)
- [IsaacLab GitHub](https://github.com/isaac-sim/IsaacLab)

## 许可证

本镜像基于 IsaacLab 和 Isaac Sim 的许可证。请参考相关项目的许可证文件。
