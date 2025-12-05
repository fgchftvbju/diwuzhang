# Matplotlib 子图与布局练习

一个展示数据可视化中子图与布局技术的交互式网页项目，包含5个完整的练习示例。

## 📊 项目简介

本项目是数据可视化课程的练习作品，主要展示了使用Chart.js实现的Matplotlib子图与布局技术。通过交互式的数据控制面板，用户可以实时调整数据并观察图表的变化。

## 🎯 功能特点

- **交互式数据可视化**：实时调整数据，图表即时更新
- **响应式设计**：适配不同屏幕尺寸
- **现代化UI**：采用渐变色和阴影效果的精美界面
- **平滑滚动导航**：快速定位到不同练习模块

## 📝 练习内容

### 练习1：plt.subplot() 基础布局
- 展示智能手表和蓝牙耳机的季度销量数据
- 使用垂直排列的子图布局
- 支持实时数据编辑

### 练习2：plt.subplots() 坐标轴共享
- 展示不同社交平台的男女用户比例
- 共享Y轴的并排子图设计
- 水平条形图展示

### 练习3：plt.subplot2grid() 非对称布局
- 网站流量分析数据展示
- 饼图和条形图的组合布局
- 2023年与2024年流量来源对比

### 练习4：ax.twinx() 双坐标轴
- 股票价格与成交量的双轴展示
- 折线图与条形图的组合
- 左右双Y轴设计

### 练习5：GridSpec 自定义布局
- 大学年度招生情况展示
- 总招生趋势线图
- 各学院分布饼图和条形图

## 🛠️ 技术栈

- **HTML5**：页面结构
- **CSS3**：样式设计，使用CSS Grid和Flexbox布局
- **JavaScript**：交互逻辑
- **Chart.js**：图表绘制库
- **响应式设计**：移动端适配

## 🚀 快速开始

### 直接访问
直接打开 `index.html` 文件在浏览器中查看项目。

### 本地服务器
推荐使用本地服务器来避免跨域问题：

```bash
# 使用Python
python -m http.server 8000

# 使用Node.js
npx serve .

# 使用PHP
php -S localhost:8000
```

然后在浏览器中访问 `http://localhost:8000`

## 📁 项目结构

```
子图与布局/
├── index.html                 # 主页面文件
├── 022340514EX4.html          # 练习作业页面
├── 022340514EX4.ipynb         # Jupyter notebook文件
├── Ex4Chpt5子图与布局练习题.pdf     # 练习题文档
├── Ex4Chpt5Matplotlib子图与布局练习题.pdf  # Matplotlib练习文档
└── README.md                  # 项目说明文档
```

## 🎨 界面预览

- **渐变背景**：紫色系渐变背景，现代感十足
- **卡片式布局**：每个练习模块采用独立卡片设计
- **数据控制面板**：每个图表都配有实时数据编辑功能
- **导航菜单**：固定顶部导航，支持平滑滚动

## 🔧 自定义配置

### 修改图表样式
可以在JavaScript代码中修改Chart.js的全局配置：

```javascript
Chart.defaults.font.family = "'Microsoft YaHei', Arial, sans-serif";
Chart.defaults.color = '#2c3e50';
```

### 添加新的数据
在HTML的data-panel中添加新的输入控件，并在对应的updateExercise函数中添加更新逻辑。

## 📚 学习要点

通过本项目可以学习到：

1. **Chart.js基础用法**：如何创建各种类型的图表
2. **子图布局技术**：不同布局方式的实现方法
3. **数据绑定**：如何将数据与图表动态绑定
4. **响应式设计**：适配不同设备的界面设计
5. **交互设计**：用户交互与数据更新的实现

## 🤝 贡献指南

欢迎提交Issue和Pull Request来改进项目：

1. Fork 本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 📧 联系方式

如有问题或建议，请通过以下方式联系：

- 📧 Email: [your-email@example.com]
- 🐛 Issues: [GitHub Issues页面]

---

⭐ 如果这个项目对你有帮助，请给它一个星标！

📚 更多数据可视化相关内容，请关注我的GitHub主页