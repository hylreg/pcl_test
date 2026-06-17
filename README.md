# PCL Unit Tests

Point Cloud Library (PCL) 全局单元测试项目。

## 依赖

- PCL ≥ 1.14（Homebrew: `brew install pcl`）
- GoogleTest（Homebrew: `brew install googletest`）
- CMake ≥ 3.10

## 构建

```bash
# 若 build 目录已存在，建议清空重来
rm -rf build && mkdir build && cd build && cmake .. && make -j$(sysctl -n hw.ncpu)
```

## 运行所有测试

```bash
cd build && ctest --output-on-failure
```

## 按模块运行

```bash
# common — 通用功能（25 个测试）
ctest -R "^common_" --output-on-failure

# features — 特征估计（3 个测试）
ctest -R "^feature" --output-on-failure

# filters — 滤波器（8 个测试）
ctest -R "^filters_" --output-on-failure

# geometry — 几何（11 个测试）
ctest -R "^geometry_" --output-on-failure

# io — 输入输出（8 个测试）
ctest -R "^(timestamp|io_|point_cloud)" --output-on-failure

# ml — 机器学习（1 个测试）
ctest -R "^ml_" --output-on-failure

# octree — 八叉树（2 个测试）
ctest -R "^a_octree" --output-on-failure

# outofcore — 外存八叉树（1 个测试）
ctest -R "outofcore" --output-on-failure

# people — 行人检测（1 个测试）
ctest -R "^a_people" --output-on-failure

# registration — 配准（2 个测试）
ctest -R "(registration_warp|correspondence)" --output-on-failure

# sample_consensus — 采样一致性（3 个测试）
ctest -R "^sample_consensus" --output-on-failure

# search — 搜索（4 个测试）
ctest -R "_search$|flann|organized_neighbor|octree_search" --output-on-failure

# segmentation — 分割（4 个测试）
ctest -R "(random_walker|segmentation|prism|non_linear)" --output-on-failure
```

> **注意**：`2d/`、`kdtree/`、`isc_recognition/` 模块因依赖 PCL 内部头文件或库（`pcl_2d` 未随 Homebrew 发布），当前版本默认禁用。`surface/` 和 `visualization/` 因依赖被禁用的模块或 `VTK` 环境问题，暂无可用测试。

## 目录结构

```
2d/             - 2D 图像处理测试（已禁用）
common/         - 通用功能测试（点类型、PCA、变换等）
features/       - 特征估计测试（法线、PFH、SHOT、BRISK 等）
filters/        - 滤波器测试（双边、裁剪、采样等）
geometry/       - 几何测试（网格、多边形、迭代器）
gpu/            - GPU 加速测试（默认禁用）
io/             - 输入输出测试（PLY、PCD、获取器等）
kdtree/         - KD 树测试（已禁用）
keypoints/      - 关键点检测测试（ISS3D 等 — 作为 features 依赖编译）
ml/             - 机器学习测试（K-means）
octree/         - 八叉树测试
outofcore/      - 外存八叉树测试
people/         - 行人检测测试
recognition/    - 识别测试（CG 已禁用、ISM 已禁用）
registration/   - 配准测试（ICP、NDT、FPCS 等 — 部分禁用）
sample_consensus/ - 采样一致性测试（RANSAC 等）
search/         - 搜索测试（FLANN、八叉树、有序点云）
segmentation/   - 分割测试
surface/        - 曲面重建测试（暂时不可用）
visualization/  - 可视化测试（默认禁用）
```
