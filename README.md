# PCL Unit Tests

Point Cloud Library (PCL) 全局单元测试项目。

## 构建

```bash
mkdir build && cd build
cmake ..
make
```

## 运行测试

```bash
make tests
```

或使用 CTest：

```bash
ctest -V
```

## 目录结构

```
2d/             - 2D 图像处理测试
common/         - 通用功能测试（点类型、PCA、变换等）
features/       - 特征估计测试（法线、PFH、SHOT、BRISK 等）
filters/        - 滤波器测试（双边、裁剪、采样等）
geometry/       - 几何测试（网格、多边形、迭代器）
gpu/            - GPU 加速测试
io/             - 输入输出测试（PLY、PCD、获取器等）
kdtree/         - KD 树测试
keypoints/      - 关键点检测测试（ISS3D 等）
ml/             - 机器学习测试（K-means）
octree/         - 八叉树测试
outofcore/      - 外存八叉树测试
people/         - 行人检测测试
recognition/    - 识别测试（CG、ISM）
registration/   - 配准测试（ICP、NDT、FPCS 等）
sample_consensus/ - 采样一致性测试（RANSAC 等）
search/         - 搜索测试（FLANN、八叉树、有序点云）
segmentation/   - 分割测试
surface/        - 曲面重建测试（泊松、移动最小二乘、行进立方体等）
visualization/  - 可视化测试
```
